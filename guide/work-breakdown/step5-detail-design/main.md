# Step 5: 詳細設計（API / DB / 認可 / セキュリティ / ファイル / 監視 / 画面詳細） — 作業分解

## 目的

Step 4 で確定した画面一覧と画面遷移を元に、実装者・テスト設計者が追加解釈なしで作業できる仕様レベルまで各成果物を確定する。

この Step で決めるのは、次の点である。

- 全エンドポイントの入出力・認可条件（OpenAPI）
- 全業務テーブルの DDL・RLS ポリシー・インデックス
- 認可モデルとチェック実行順序
- 認証・セキュリティ基盤の実装方針
- 添付ファイルの S3 構成とフロー
- 監視・ログの計測対象とアラーム条件
- 画面単位の入力項目・バリデーション・API 入出力・例外 UI

## この Step で決めること

- 各エンドポイントの HTTP メソッド・パス・リクエスト/レスポンス・ステータスコード
- 各エンドポイントの認可条件（許可ロール・所有権チェック要否）と対応要件 ID
- 全業務テーブルの DDL・RLS ポリシー・インデックス・要件 ID コメント
- 認可チェックの責務（ミドルウェア / サービス層 / リポジトリ層）と実行順序
- JWT の構造・鍵管理・有効期限、パスワードハッシュ、レート制限、CORS
- S3 構成・アップロード/ダウンロードフロー・MIME 検証・削除戦略
- 監視対象・アラーム閾値・ログフィールド定義・アラート通知フロー
- 画面単位の入力項目・バリデーション・エラー表示・ロール別差異・処理シーケンス

## 上流成果物（入力）

[`review.md`](review.md) を参照。

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| OpenAPI 定義 | `deliverables/docs/50_detail_design/openapi.yaml` |
| DB スキーマ設計 | `deliverables/docs/50_detail_design/db_schema.md` |
| 認可設計 | `deliverables/docs/50_detail_design/authz.md` |
| セキュリティ設計 | `deliverables/docs/50_detail_design/security.md` |
| 添付ファイル設計 | `deliverables/docs/50_detail_design/files.md` |
| 監視・ログ設計 | `deliverables/docs/50_detail_design/monitoring.md` |
| UI デザインガイドライン | `deliverables/docs/50_detail_design/ui-guidelines.md` |
| 画面詳細仕様 | `deliverables/docs/50_detail_design/screens/*.md` |

## 各成果物の責務

### openapi.yaml

- 目的:
  - 全 MVP エンドポイントの入出力・認可条件を機械可読な形式で定義する
- 含めるべき内容:
  - エンドポイント（HTTP メソッド・パス・リクエスト/レスポンス・ステータスコード）
  - 認可条件（許可ロール、所有権チェック要否、テナント境界）を `x-authz` または `description` に記載
  - 対応する要件 ID を各エンドポイントの `description` またはコメントに記載
  - エラーレスポンス定義（400, 401, 403, 404, 409, 422 の使い分け）
- 含めない内容:
  - 認可ロジックの実装詳細（authz.md に委譲）
  - DB スキーマ定義（db_schema.md に委譲）
  - 画面の入力バリデーション詳細（screens/*.md に委譲）

### db_schema.md

- 目的:
  - 全業務テーブルの DDL・RLS ポリシー・インデックスを定義し、実装者が追加判断なしに DDL を書けるようにする
- 含めるべき内容:
  - 全テーブルの DDL（列定義・型・制約・デフォルト値）
  - RLS ポリシー（全対象テーブル・全操作 SELECT / INSERT / UPDATE / DELETE）
  - インデックス定義（`tenant_id` を先頭に配置する方針を含む）
  - 主要テーブル・RLS ポリシー・インデックスに対応する要件 ID をコメントで記載
  - domain_model.md のエンティティとのテーブル対応表
  - 論理削除方針（`deleted_at` の対象テーブル）
  - 楽観的ロック方針（`updated_at`）
  - RLS バイパスが必要なケースの明示（認証系・マイグレーション限定）
- 含めない内容:
  - 認可チェックのロジック（authz.md に委譲）
  - アプリケーション層のバリデーション（openapi.yaml・screens/*.md に委譲）
  - 障害対応・バックアップ/リストア手順（Step 7 の運用設計に委譲）

### authz.md

- 目的:
  - 認可モデルと認可チェックの実行順序を定義する。認可に関する唯一の正本。
- 含めるべき内容:
  - 認可モデル（RBAC ミドルウェア・Authorizer の構成）
  - ロールチェック・所有権チェック・テナント境界チェックの責務分担
  - 認可チェックの実行順序（ミドルウェア → サービス層 → リポジトリ層）
  - 各認可チェックが対応する要件 ID・ルール ID の参照
  - テナント分離の認可側面（全業務テーブルへの `tenant_id` 適用、テナント越え = 404）
- 含めない内容:
  - 認証（JWT・パスワードハッシュ）の実装詳細（security.md に委譲）
  - レート制限・CORS・エラーコード（security.md に委譲）
  - RLS ポリシーの DDL（db_schema.md に委譲）

### security.md

- 目的:
  - 認証とセキュリティ基盤の実装方針を定義する。認証・セキュリティに関する唯一の正本。
  - 認可チェックの層別責務は authz.md に委譲し、security.md には書かない。
- 含めるべき内容:
  - JWT の実装詳細（アルゴリズム・鍵管理・クレーム構造・有効期限）
  - パスワードハッシュのパラメータ（Argon2id 等）
  - レート制限の具体値と実装方式
  - CORS ポリシー（環境別設定）
  - エラーコード定義（HTTP ステータスと業務エラーコードの対応）
  - DB ロール分離（`expense_owner` vs `expense_app`）の用途境界
  - 対応する要件 ID の参照
- 含めない内容:
  - 認可チェックの層別責務・実行順序（authz.md を参照するのみ）
  - RLS ポリシーの DDL（db_schema.md に委譲）
  - 障害対応・インシデント対応手順（Step 7 の運用設計に委譲）

### files.md

- 目的:
  - 添付ファイルの S3 構成とアップロード/ダウンロードフロー全体を定義する
- 含めるべき内容:
  - S3 バケット構成（キーフォーマット・暗号化・パブリックアクセスブロック設定）
  - アップロードフロー（API 経由マルチパートアップロード・サーバーサイド検証・S3 転送）
  - ダウンロードフロー（署名付き URL 発行・認可チェック・有効期限）
  - MIME バリデーション・ファイルサイズ制限（requirements.md の要件 ID を参照）
  - 削除戦略（論理削除・S3 オブジェクト削除タイミング）
  - 対応する要件 ID の参照
- 含めない内容:
  - RLS ポリシーの DDL（db_schema.md に委譲）
  - 認可チェックの実装詳細（authz.md に委譲）
  - S3 バックアップ・ライフサイクルポリシーの運用手順（Step 7 の運用設計に委譲）

### monitoring.md

- 目的:
  - 何を計測し、どう検知するかの正本。監視・ログ・アラートの実装仕様を定義する。
- 含めるべき内容:
  - 監視対象一覧（メトリクス種別・収集元・収集間隔）
  - アラーム閾値（各メトリクスの警告/重大の閾値と根拠）
  - ログフィールド定義（構造化ログのスキーマ・ログレベル方針）
  - アラート通知フロー（検知 → 通知先 → エスカレーション経路）
  - 対応する要件 ID の参照
- 含めない内容:
  - 障害対応の一次対応手順（Step 7 の runbook.md に委譲）
  - リリース手順・ロールバック条件（Step 7 の release.md に委譲）
  - バックアップ/リストア手順（Step 7 の backup_restore.md に委譲）

### ui-guidelines.md

- 目的:
  - フロントエンド実装者が MUI テーマ・コンポーネントを統一的に使うための方針を定義する
- 含めるべき内容:
  - MUI テーマ設定（カラーパレット・タイポグラフィ・スペーシング）
  - コンポーネント使用ガイド（使用 OK / 非推奨 / カスタム必要の区分）
  - レスポンシブ対応方針
  - フォーム・テーブル・モーダル等の共通 UI パターン
- 含めない内容:
  - 画面固有の入力項目・バリデーション（screens/*.md に委譲）
  - 画面遷移の定義（ui_flow.md に委譲）

### screens/*.md

- 目的:
  - 画面単位の詳細仕様を定義する。1 画面（1 機能）= 1 ファイル。
  - テスト設計者・実装者が画面単位でパイプラインを回せる粒度にする。
- 含めるべき内容:
  - 画面 ID・URL・対応 UC（screens.md の定義と一致させる）
  - 入力項目定義（フィールド名・型・必須/任意・制約）
  - バリデーションルールとエラーメッセージ
  - API 入出力（対応エンドポイント・リクエスト/レスポンス例）
  - ロール別の表示差異
  - 例外時の UI 挙動（エラー表示・リダイレクト・無効化条件）
  - 主要操作の処理シーケンス図（ボタン押下 → API → サービス → ドメイン → リポジトリ → DB）
  - 複雑なバリデーション・権限チェックのフローチャート
- 含めない内容:
  - 全画面共通の UI ガイドライン（ui-guidelines.md に委譲）
  - 画面間の遷移定義（ui_flow.md に委譲）
  - API の詳細定義（openapi.yaml に委譲）

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| エンドポイント定義 | `openapi.yaml` | `screens/*.md`, テスト文書 |
| 認可条件（ロール・所有権） | `authz.md` | `openapi.yaml`（x-authz に要約）, テスト文書 |
| テナント分離（認可側面） | `authz.md` | `db_schema.md`（RLS として実装）, `openapi.yaml` |
| DDL・RLS ポリシー・インデックス | `db_schema.md` | `openapi.yaml`（型参照）, テスト文書 |
| 認証（JWT・パスワード） | `security.md` | `openapi.yaml`（securitySchemes）, テスト文書 |
| レート制限・CORS | `security.md` | `architecture.md`（方針要約）|
| エラーコード定義 | `security.md` | `openapi.yaml`（レスポンス定義）, `screens/*.md` |
| 添付ファイルフロー | `files.md` | `screens/*.md`（操作フロー要約）, テスト文書 |
| 監視・ログ・アラーム | `monitoring.md` | `architecture.md`（方針要約）|
| 障害対応・リリース・バックアップ | Step 7 の運用設計 | `monitoring.md`（検知部分のみ） |
| 画面入力・バリデーション詳細 | `screens/*.md` | テスト文書 |
| UI テーマ・コンポーネント方針 | `ui-guidelines.md` | `screens/*.md`（参照するのみ） |

## 成果物粒度原則

- 1 画面（1 機能）= 1 ファイル（`screens/*.md`）
- 画面一覧（Step 4 の `screens.md`）は全体俯瞰用であり、詳細仕様は本 Step の `screens/*.md` に分離する
- 抽象度が異なるため、Step 4 の成果物と Step 5 の成果物を同一ファイルに混在させない

## トレーサビリティ要件

- `openapi.yaml`: 各エンドポイントに対応する要件 ID を `description` またはコメントに記載する
- `openapi.yaml`: 認可条件（許可ロール・所有権チェック要否）を `x-authz` フィールドまたは `description` に記載する
- `db_schema.md`: 主要テーブル・RLS ポリシー・インデックスに対応する要件 ID を SQL コメントで記載する
- `db_schema.md`: domain_model.md のエンティティとの対応表を冒頭に含める
- `authz.md`, `security.md`, `files.md`, `monitoring.md`: 各設計判断に対応する要件 ID・ルール ID を参照する
- `screens/*.md`: 対応する UC-ID と要件 ID を冒頭に記載する

## チケット起票手順

Step 着手時に、指揮役が以下の手順でチケットを起票し、progress.md に進捗一覧を記載する。

1. 本 work-breakdown の「タスク一覧」から起票対象の成果物を確認する
2. 各成果物について、チケットテンプレート（`templates/ticket-template.md`）に従いチケットファイルを作成する
   - 「責務」欄: 本 work-breakdown の「各成果物の責務」から該当成果物の内容を転記する
   - 「入力」欄: 本 work-breakdown の「タスク詳細」セクションにある該当タスクの「入力」を転記する
   - 「完了条件」欄: 本 work-breakdown の「完了条件」から該当成果物に関する条件を抽出する
   - 「テンプレート」欄: 出力フォーマットのテンプレートがあれば記載する（例: `templates/docs-v2/50_detail_design/screens/screen-detail-template.md`）
   - 「依存」欄: 本 work-breakdown の「タスク一覧」の依存列を参照する
3. `progress-management/progress.md` の該当 Step セクションにチケット一覧と状態を記載する

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 5-1 | 画面詳細仕様作成（全画面） | screens.md, usecases.md, ui_flow.md | `screens/*.md` | - | Yes（画面間） | 未着手 |
| 5-2 | DB スキーマ設計 | domain_model.md, state_machine.md, requirements.md | `db_schema.md` | - | Yes | 未着手 |
| 5-3 | セキュリティ設計 | architecture.md, requirements.md, policies.md | `security.md` | - | Yes | 未着手 |
| 5-4 | OpenAPI 定義 | usecases.md, policies.md, 5-1, 5-2, 5-3 | `openapi.yaml` | 5-1, 5-2, 5-3 | No | 未着手 |
| 5-5 | 認可設計 | policies.md, openapi.yaml, db_schema.md | `authz.md` | 5-4 | No | 未着手 |
| 5-6 | 添付ファイル設計 | requirements.md, architecture.md, db_schema.md | `files.md` | 5-2 | Yes | 未着手 |
| 5-7 | 監視・ログ設計 | requirements.md, architecture.md | `monitoring.md` | - | Yes | 未着手 |
| 5-8 | UI デザインガイドライン | architecture.md, ui_flow.md | `ui-guidelines.md` | - | Yes | 未着手 |
| 5-9 | Step 5 横断レビュー | Step 5 成果物全体 | レビュー完了状態 | 5-1〜5-8 | No | 未着手 |
