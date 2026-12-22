# アーキテクチャとデータフロー

[← README に戻る](../README_JP.md)

## システム構成

```
                      Cloudflare DNS (i-dolly-app.site)
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
   i-dolly-app.site (Vercel)          api.i-dolly-app.site (Render)
 ┌──────────────────────────┐        ┌───────────────────────────┐
 │ Frontend                 │  HTTPS │ Backend API               │
 │ Vue 3 + Vite + Pinia     │ ─────▶ │ FastAPI (Python 3.12)     │
 │ (i-dolly-frontend)       │  JSON  │ (i-dolly-backend)         │
 └──────────────────────────┘        └──────┬──────────┬─────────┘
                                            │          │
                                            ▼          ▼
                                ┌──────────────┐  ┌─────────────────────┐
                                │ PostgreSQL   │  │ Redis               │
                                │ (Supabase)   │  │ cache · rate limits │
                                │ OLTP tables  │  │ Celery broker       │
                                │ + analytics  │  └──────────┬──────────┘
                                │   schema     │             ▼
                                └──────▲───────┘  ┌──────────────────────────┐
                                       │          │ Celery worker (1 inst.)  │
                                       └──────────│ lottery draw · email     │
                                                  │ Beat: expiry sweep 5 min │
                                                  │ · analytics ETL 60 s     │
                                                  │ · audit prune daily      │
                                                  └──────────────────────────┘

  外部サービス: PayPal（サンドボックス決済 + Webhook）· Resend（mail.i-dolly-app.site からのメール送信）
              · S3 互換ストレージ（アイドル／商品画像）
```

フロントエンドとバックエンドは別々にデプロイされ、HTTP のみで通信します。API はフロントエンドの
ドメインのサブドメイン上にあるため、リフレッシュトークンの Cookie は Safari や Firefox がブロックする
サードパーティ Cookie ではなく、ファーストパーティ Cookie として扱われます。

## バックエンドの内部構造

すべての機能は、ドメインパッケージ（`identity/`、`talent/`、`events/`、`marketplace/`、および
`shared/`）の中で同じ 3 層構造に従います。

| レイヤー | 場所 | 責務 |
|---|---|---|
| Router | `app/router/<domain>/` | ルートとその依存関係（DB セッション、現在のユーザー、レート制限）およびレスポンスモデルを宣言し、サービスメソッドを 1 つ呼び出し、`ServiceError` を対応する HTTP ステータスに変換する |
| Service | `app/services/<domain>/` | ビジネスルール、会社スコープ、行ロック、トランザクションを扱い、`NotFoundError` / `ForbiddenError` / `BadRequestError` を送出する |
| Model / schema | `app/db/models/`、`app/schema/` | SQLAlchemy のテーブル定義と Pydantic のリクエスト／レスポンスモデル（レスポンスは常に ORM モデルとは別クラス） |

横断的な仕組み:

- **ルートハンドラーは通常の `def`。** SQLAlchemy、bcrypt、PayPal、boto3 の呼び出しはすべて
  同期処理なので、FastAPI は各ハンドラーをイベントループではなくスレッドプール上で実行します。
  本当に非同期なのは PayPal Webhook の生ボディを読み取る処理だけで、これは非同期の依存関係として実装しています。
- **エラーの経路は 2 つ、ルーターのパターンは 1 つ。** サービスのルール違反は `ServiceError` の
  サブクラスを送出します。データベーストリガーによる拒否は `commit_or_raise()` / `flush_or_raise()` が
  `TriggerViolationError` のサブクラスに変換します。どちらも自身の HTTP ステータスコードを持ちます。
- **キャッシュは 2 つに分割。** `app/cache/invalidation.py` はキャッシュキーと `delete_cached_*`
  メソッドを持ち、Redis にのみ依存するため、サービスは自身の処理の中でキャッシュを無効化できます。
  `CacheService`（サービスを呼び出すリードスルーの `get_cached_*` メソッド）はこれを継承し、
  ルーターからのみ使用されます。これによりインポートの方向が一方向に保たれます。
- **バックグラウンド処理は Celery 経由:** 抽選処理とすべてのトランザクションメール、さらに 1 つのワーカーに
  内蔵した Celery Beat が実行する 3 つの定期ジョブ。どのジョブも 2 回実行しても安全です（行ロック、
  `SKIP LOCKED`、対象の状態のままの行にだけ作用）。
- **流入制御:** ミドルウェアが処理中のリクエストをワーカースレッド数より少なく保つので、アクセスが急増しても
  スレッドと接続プールがデッドロックせず、リクエストは並んで待ちます（バグ #38）。10 秒以上待つと
  503 `server_busy` になります。ヘルスチェックは対象外です。
- **1 つの認可モジュール（`app/authz`）:** スタッフ用のルートはすべて権限を宣言し、ロールから権限への対応と
  事務所の確認は 1 か所にあります。ユーザーを必要とするルートが権限を宣言していないと、契約テストが失敗します。
- **分析のアウトボックス:** サービスは、販売や抽選のイベントと同じトランザクションで `domain_events` に行を
  追加します。レポートのために OLTP のテーブルを読むものはありません。

<a id="data-flow"></a>
## データフロー

**キャッシュ付き・レート制限付きの読み取り**（例: `GET /products/store-page`）:

```
Frontend → FastAPI router
             │
             ├─ rate_limit() 依存関係: ルート + 識別子のキーに対して Redis INCR（キー作成時に
             │  有効期限を設定）、上限超過で 429、Redis 自体がエラーの場合はフェイルオープン
             │
             ├─ キャッシュヒット → キャッシュされたペイロードを msgpack デコードして返す — DB クエリは一切なし
             │
             └─ キャッシュミス → サービスがレスポンスを構築し、実際のレスポンススキーマで検証、
                msgpack エンコード + 5 分の TTL で SETEX して返す
```

書き込み処理はコミット直後に影響するキーを無効化するため、TTL は鮮度を保つ仕組みではなく
あくまで保険です。

**モックゲートウェイでの一般販売チケット購入**（`POST /tickets/checkout`、ユーザーごとに 60 秒あたり
3 リクエスト）:

1. ファン以外、再利用された冪等性キー、販売期間中でないティア、売り切れのティア、その公演の有効な
   チケットをすでに持っているファン、その公演の抽選エントリーが未確定のファンを拒否します。
2. `ticket_types` の行をロックし（`SELECT … FOR UPDATE`）、金額（価格 + 10 % の税）を確認して、
   チケットと支払いを作成します。
3. 支払いが成功した場合、`sold_quantity` をインクリメントし、`ticket_confirmation` 通知を追加します —
   すべて 1 回のコミットで行います。
4. コミット後: キャッシュされた公演詳細を無効化し、確認メールをキューに入れます。

**PayPal でのチケット購入** — ロック、Webhook、キャッシュ無効化がすべて関わるフロー:

1. `POST /tickets/checkout` が `pending_payment` のチケットと `pending` の支払いを作成し、PayPal に
   注文の作成を依頼してコミットします。この時点では座席はまだカウントされません。
2. フロントエンドはファンを PayPal の承認ページにリダイレクトし、PayPal はファンを
   `https://i-dolly-app.site/payment/paypal/return` に戻します。
3. フロントエンドが `POST /payment/paypal/capture/{pg_order_id}` を呼び出します。PayPal も同じ支払いに
   対して `POST /payment/paypal/webhook`（署名検証済み）を呼び出すことがあります。どちらも
   `finalize_paypal_payment()` を通ります。
4. この関数は支払い、チケット、チケット種別の行をロックし、支払いがまだ `pending` でなければ
   即座に戻ります — このチェックが冪等性ガードです。残り在庫を再確認し、PayPal で支払いをキャプチャ
   した後、支払いを `success`（返金の際に使う PayPal のキャプチャ ID を保存）、チケットを `paid` にし、
   `sold_quantity` をインクリメントするまでを 1 回のコミットで行います。2 番目の呼び出し元は
   pending でない支払いを見つけ、何もしません。

キャプチャの成否は、注文ではなく *キャプチャ自体* のステータスで判断します: `DECLINED` は決済を失敗にし、
`PENDING` は pending のまま残し、キャプチャの時点で席や在庫がなくなっていれば、何もキャプチャする前に決済を
失敗にします。PayPal で取りやめたファンや、もう一度購入手続きをしたファンの放置された購入手続きはキャンセル
されるので、もう妨げになりません。

既知の課題: PayPal のキャプチャ呼び出しが行ロックを保持したまま実行されること、また PayPal 側ではキャプチャが
成功したがこちら側でコミットに失敗した場合に照合されないこと（バックエンド `docs/bugs.md` #8、#30）。

**抽選処理**（`PUT /concerts/lottery-draw/{id}`）: ルーターはマネージャーの所属会社を確認し、
その会社のマネージャーに抽選開始を通知して、`app.tasks.lottery.draw_lottery` をキューに入れます。
ワーカーは公演のチケット種別、受付中のキャンペーン、未確定のエントリーをロックし、
ランクのカスケード処理を実行します（[ビジネスロジック](business-logic_JP.md#lottery)を参照）。
各当選者に支払期限付きの `pending_payment` チケットを作成し、それ以外のエントリーをすべて `lost`、
キャンペーンを `drawn` にして、1 回だけコミットします。その後、完了または失敗をマネージャーに通知します。
シーケンス図の全体:
[`database-design.md` §5.2](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/database-design.md)。

**分析のパイプライン**（アウトボックス → ETL → ファクト）:

```
購入手続き／抽選（1 つのトランザクション）
  ├─ ビジネスの書き込み（チケットの支払い、注文の確定、応募の作成や結果）
  └─ INSERT domain_events（種類、ファクトに必要なものを持つペイロード）   ← 一緒にコミット
                │
ワーカー、60 秒ごと（Celery Beat）
  BEGIN
    SELECT … FROM domain_events WHERE processed_at IS NULL
      ORDER BY id LIMIT 500 FOR UPDATE SKIP LOCKED
    各イベント: INSERT … ON CONFLICT DO UPDATE SET col = col + EXCLUDED.col   (analytics.fact_*)
    UPDATE domain_events SET processed_at = now()
  COMMIT                                                                    ← ちょうど 1 回
                │
GET /analytics/concerts/{id}  → analytics.fact_* だけを読む（事務所スコープ）
```

ファクトは日本時間の日付をキーにし、購入から最大で ETL の 1 間隔遅れます。この形にした理由:
[設計判断](engineering-decisions_JP.md#analytics)。

