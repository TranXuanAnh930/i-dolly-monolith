# i-dolly-monolith

[English](README.md) | 日本語

**I-Dolly** はアイドル公演の **チケット予約** プラットフォーム（一般販売と抽選）で、**アルバムとグッズの
マーケットプレイス** を備えています。スキーマ設計、同時実行とお金の正しさ、認可、データパイプライン、負荷テストまで、
バックエンドのエンジニアリングを通して示すために作り、その上に Vue 3 の SPA を載せています。このアンブレラ
リポジトリは 2 つのアプリを git サブモジュールとしてまとめる、最初に訪れる場所です。各アプリは独自の README、
ドキュメント、CI、デプロイ先を持っています。

2026 年 9 月から **一人で開発・保守しています**。以下の判断はすべて、その時点の理由とともに記録しています。土台として
2 つのスターターをフォークしており、[ライセンス](#ライセンス) に記載しています: バックエンドの汎用的なショップ
（カート、注文、決済、配送）と、フロントエンドの Vue の土台です。I-Dolly 固有の部分はすべて自分の作業です: チケット販売、
抽選、RBAC、分析、定期ジョブ、負荷テスト、バグログの修正。

**本番システムではありません。** 未完成の部分はドキュメントに明記しています
（[現状とロードマップ](docs/status-and-roadmap_JP.md)）。現在のリリース: **1.7.0**（両アプリ）。
**PayPal は Sandbox 環境のみで動作**し、照合処理は未実装です。PayPal 側で成功したキャプチャが
こちらでコミットできなかった場合、自動では復旧されません。

**🚀 ライブデモ** — [i-dolly-app.site](https://i-dolly-app.site) · API
[api.i-dolly-app.site](https://api.i-dolly-app.site) · [API ドキュメント](https://api.i-dolly-app.site/docs)

API は Render の無料プランで動いており、15 分アクセスがないとスリープします: 起動するまで、最初のリクエストに
約 1 分かかることがあります。

<img width="1919" height="1030" alt="公演ページ" src="https://github.com/user-attachments/assets/8480700a-cecc-4360-865b-7f151fd360ec" />

<img width="1918" height="1013" alt="ストアページ" src="https://github.com/user-attachments/assets/a4502c75-a702-4325-9dec-034a520b6772" />

---

## エンジニアリングのハイライト

レビュアーに最も見てほしい判断と、それを裏付けるものです。理由と代償の全体:
[設計判断](docs/engineering-decisions_JP.md)。

| 問題 | 判断 | 裏付け |
|---|---|---|
| 何百人ものファンが同じ秒に同じ券種を買う | [決まった順序の行ロックと、ロック下でのルールの再確認](docs/engineering-decisions_JP.md#concurrency)、さらに [お金と席のルールすべての背後に Postgres のトリガー](docs/engineering-decisions_JP.md#rules-enforced-twice) | 25 席に 200 人 → ちょうど 25 件が売れ、175 件が `sold_out`。ロックを外すと競合テストが失敗 |
| 約 50 件のリクエストの集中で API 全体が止まった（負荷テストで発見） | プールを大きくするのではなく、[ワーカースレッド数未満に抑える流入制御](docs/engineering-decisions_JP.md#sync-handlers) | 同時に 100 / 200 / 400 人: HTTP 500 が 80 件からエラー 0 に、400 人時の p99 は 1.9 秒 |
| レポートが購入手続きを遅くしてはいけない | `analytics` スキーマへの [トランザクションアウトボックス + exactly-once の ETL](docs/engineering-decisions_JP.md#analytics) | 300 件のイベントに 4 つの並行 ETL で各イベントを 1 回だけ集計。一括の途中で落ちても中途半端なファクトは残らない |
| 粗いロールとコピーされたスコープの確認が、本当のデータ漏えいを隠していた | [権限はコードに、事務所ロールは 2 つの列に、デフォルト拒否の契約テスト](docs/engineering-decisions_JP.md#authorization) | owner / editor / viewer、招待、監査ログ。権限のないルートは CI で失敗 |
| PayPal は、お金が動いていなくても「COMPLETED」と言うことがある | [注文ではなくキャプチャで判断](docs/engineering-decisions_JP.md#paypal-capture)、[イベントの台帳ではなくドメインから得る冪等性](docs/engineering-decisions_JP.md#webhooks) | `PENDING` のキャプチャは pending のまま（UI では「処理中」）。重複した Webhook は何もしない |
| 放置された抽選の当選が席をいつまでも押さえていた | 既存のワーカー上で追加費用なしに動く [2 回実行しても安全な定期ジョブ](docs/engineering-decisions_JP.md#scheduled-jobs) | ロック順序 + `SKIP LOCKED` + 再確認。どれか 1 つを外すとテストが失敗 |
| データベースのコピーが漏れるとセッションを渡してしまう | [リフレッシュトークンを SHA-256 で保存](docs/engineering-decisions_JP.md#sessions)し、その場でマイグレーション | マイグレーションで誰もログアウトされず、リセットリンクは 1 回だけ使える |
| Redis が落ちるとサイトが止まった | [Redis の使い道ごとに、どう機能を落とすかを決める](docs/engineering-decisions_JP.md#redis-outage) | ページは Postgres から作り、タイムアウトは 1 秒。黙って失敗するほうが悪い場所でだけ明確な 503 |

## 数字で見る（リリース 1.7.0）

| | バックエンド | フロントエンド |
|---|---|---|
| テスト | ユニット 1,088 件、本物の Postgres + Redis での結合 688 件、マイグレーションの往復 | ユニット 164 件、モックのエンドツーエンド 103 件、ライブのエンドツーエンドのスイート |
| CI | すべての PR で lint + 両方のスイート | すべての PR で lint、型チェック、ユニット、ビルド、エンドツーエンド |
| 監査のバックログ | バグ 42 件を修正、未解決 3 件（`docs/bugs.md`） | — |
| 負荷テスト | キャッシュされた読み取り 650 件/秒（p99 約 300 ms）、同時 400 件の購入でエラー 0 | — |
| スキーマ | 37 テーブル、1 本の直線的なマイグレーションチェーン、トリガーと `CHECK` 制約 | — |

## 10 分で見るなら

1. [アーキテクチャとデータフロー](docs/architecture_JP.md): システム構成図、次にロック、Webhook、キャッシュが
   交わる PayPal での購入の流れ。
2. [設計判断](docs/engineering-decisions_JP.md): *同期のハンドラー*（負荷テストで見つけ、直して測り直した
   デッドロック）と *分析*（アウトボックスと exactly-once の ETL）。
3. [ビジネスロジック](docs/business-logic_JP.md): すべてのルールと、それを強制している場所。
4. バックエンドの [`docs/bugs_JP.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/bugs_JP.md):
   問題をどう見つけ、優先順位を付け、閉じたか。まだ未解決のものも含めて。

## 目次

| ドキュメント | 内容 |
|---|---|
| [概要](docs/overview_JP.md) | ドメインとそのテーブル、アカウント種別と事務所ロール、機能、技術スタック |
| [アーキテクチャとデータフロー](docs/architecture_JP.md) | システム構成図、バックエンドのレイヤー構造、キャッシュ付きの読み取り、モックおよび PayPal での購入、抽選処理、分析のパイプライン |
| [設計判断](docs/engineering-decisions_JP.md) | 理由: ロック、トリガーによるバックストップ、流入制御、Redis 障害時の縮退、レート制限、認可、トークン、決済、円の整数のお金、アウトボックスと ETL、スキーマから生成する API の型、キャッシュ、論理削除、テスト |
| [ビジネスロジック](docs/business-logic_JP.md) | すべてのルールとデータベーストリガーによる裏付けの有無、抽選アルゴリズム、ステータスのライフサイクル |
| [ユースケースフロー](docs/use-case-flows_JP.md) | エンドポイントごとの 7 つの流れ: パスワードリセット、購入手続き、抽選、一般販売チケット、公演の準備、発送、お問い合わせ |
| [ローカルでの実行](docs/local-development_JP.md) | 両アプリを 1 コマンドで起動する Docker 構成、`.env` の要点、ポート、シードデータ、テストの実行 |
| [デプロイ](docs/deployment_JP.md) | 何がどこで動き、いくらかかるか、DNS、サービス間の設定、CI/CD |
| [現状とロードマップ](docs/status-and-roadmap_JP.md) | 既知の制限、検証の方法、未解決の問題、今後の作業 |

## 構成

サブモジュールベースのモノレポであり、共有コードベースではありません: バックエンドとフロントエンドは互いに
インポートせず、HTTP でのみ通信します。

- [`i-dolly-backend/`](https://github.com/TranXuanAnh930/i-dolly-backend) — FastAPI + PostgreSQL +
  Redis + Celery の API
- [`i-dolly-frontend/`](https://github.com/TranXuanAnh930/i-dolly-frontend) — Vue 3 + Vite + Pinia
  の SPA

### クローン

```bash
git clone --recurse-submodules https://github.com/TranXuanAnh930/i-dolly-monolith.git
```

`--recurse-submodules` を付けずにクローンした場合:

```bash
git submodule update --init --recursive
```

各サブモジュールはそれぞれのリポジトリのコミットに固定されています（ここでは各 `main` の 1.7.0 リリース）。
`git submodule update --remote` で各サブモジュールの `main` の最新を取得します。

### Docker ですべてを起動する

```bash
cp i-dolly-backend/.env.example i-dolly-backend/.env   # その後シークレットを設定
docker compose up --build
```

フロントエンドは `http://localhost:8080`、API ドキュメントは `http://localhost:8000/docs` です。
`.env` の設定、シードデータ、テストについては [ローカルでの実行](docs/local-development_JP.md) を参照してください。

## サブモジュールのドキュメント

各サブモジュールが自身のドキュメントを管理しており、ここでは何も重複させていません:

| リポジトリ | ドキュメント |
|---|---|
| バックエンド | [`database-design_JP.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/database-design_JP.md)（スキーマ、ER 図、抽選ロジック、分析のスキーマ）、[`architecture_JP.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/architecture_JP.md)（レイヤー構造、規約）、[`api-spec_JP.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/api-spec_JP.md)（全ルートとその権限）、[`project_status_JP.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/project_status_JP.md)、[`bugs_JP.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/docs/bugs_JP.md)、[`plans/`](https://github.com/TranXuanAnh930/i-dolly-backend/tree/main/docs/plans)（設計ドキュメント、例: RBAC の再設計）、[`benchmark/`](https://github.com/TranXuanAnh930/i-dolly-backend/tree/main/benchmark)、[`CHANGELOG_JP.md`](https://github.com/TranXuanAnh930/i-dolly-backend/blob/main/CHANGELOG_JP.md) |
| フロントエンド | [`architecture.md`](https://github.com/TranXuanAnh930/i-dolly-frontend/blob/main/docs/architecture.md)、[`business_logic.md`](https://github.com/TranXuanAnh930/i-dolly-frontend/blob/main/docs/business_logic.md)、[`CHANGELOG.md`](https://github.com/TranXuanAnh930/i-dolly-frontend/blob/main/CHANGELOG.md) |

## ライセンス

**レビューのためにソースを公開しています。再利用のライセンスは付与していません。** 評価のために読む、クローンする、
動かすのは自由ですが、ご自身のプロジェクトでの再利用はご遠慮ください。

フォークした土台のクレジット:
- フロントエンドは Oleksandr Zmiievets による **beauty-vuejs-boilerplate**（MIT ライセンス）から始まりました。
  そこから残っている部分には、その著作権表示と MIT の許諾表示が引き続き適用されます。
- バックエンドは [VinayParmar555](https://github.com/VinayParmar555/E-commerce) による FastAPI の
  **E-commerce** プロジェクトから始まりました: 汎用的なショップ（ユーザー、カート、注文、決済、配送）。
