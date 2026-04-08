## 上流成果物（入力）

| 成果物 | パス | 用途 |
|--------|------|------|
| 画面一覧 | `deliverables/docs/40_basic_design/screens.md` | 画面 ID・URL・対応 UC の正本 |
| 画面遷移図 | `deliverables/docs/40_basic_design/ui_flow.md` | 遷移・認証状態制御の正本 |
| ドメインモデル | `deliverables/docs/20_domain/domain_model.md` | エンティティ構造・不変条件 |
| 状態遷移 | `deliverables/docs/20_domain/state_machine.md` | 状態値・遷移条件 |
| 機能要求・非機能要求 | `deliverables/docs/10_requirements/requirements.md` | 要件 ID の正本 |
| ユースケース | `deliverables/docs/10_requirements/usecases.md` | 正常系・代替系・例外系 |
| ポリシー定義 | `deliverables/docs/10_requirements/policies.md` | RBAC・業務ルール・エラー方針 |
| アーキテクチャ | `deliverables/docs/30_arch/architecture.md` | 共通方式・非機能実現方針 |
| ADR | `deliverables/docs/30_arch/adr/` | 技術判断の根拠 |

## 完了条件

- 全 MVP エンドポイントが openapi.yaml に定義され、認可条件と要件 ID が記載されている
- 全業務テーブルの DDL・RLS ポリシー・インデックスが db_schema.md に定義されている
- db_schema.md に domain_model.md との対応表が含まれている
- 認可チェックの責務（ミドルウェア / サービス層 / リポジトリ層）と実行順序が authz.md に定義されている
- JWT・パスワードハッシュ・レート制限・CORS が security.md に定義されている（認可チェックは authz.md を参照するのみ）
- S3 構成・アップロード/ダウンロードフロー・MIME 検証・削除戦略が files.md に定義されている
- 監視対象・アラーム閾値・ログフィールド・アラート通知フローが monitoring.md に定義されている
- 全画面に screens/*.md が存在し、入力項目・バリデーション・API 入出力・例外 UI が定義されている
- 各画面の主要操作に処理シーケンス図が含まれている
- 複雑なバリデーション・権限チェックにフローチャートが含まれている
- Step 6 と Step 10 の担当者が、追加ヒアリングなしで着手できる

## 品質ゲート

- PASS 条件:
  - Step 6 がテストケースを要件 ID・設計 ID から追跡できる
  - Step 10 が openapi.yaml・db_schema.md・screens/*.md を見て実装できる
  - authz.md と security.md の境界が明確で、同じ情報が両方に書かれていない
- FAIL 条件:
  - openapi.yaml に認可条件または要件 ID が記載されていないエンドポイントがある
  - db_schema.md に RLS ポリシーが未定義のテーブルがある
  - authz.md と security.md の間で認可チェックの責務が重複または矛盾している
  - monitoring.md に障害対応手順が混入している（Step 7 未委譲）
  - screens/*.md が存在しない画面がある

## レビュー観点

成果物内の「品質チェック」は作成者のセルフチェック。以下は reviewer が検証する観点。

### 1. 上流整合性

- 各成果物が参照している要件 ID・ルール ID（WFL-xxx, RBC-xxx, TNT-xxx 等）の定義元が実際に存在するか
- Step 1 の要件定義・Step 2 のドメイン設計・Step 3 のアーキテクチャ設計と矛盾する記述がないか
- テナント分離（全業務テーブルに `tenant_id`、RLS ポリシー、テナント境界越え = 404）が反映されているか
- state_machine.md の状態値と db_schema.md の CHECK 制約が一致しているか

### 2. 内部整合性（Step 5 成果物間）

- openapi.yaml のエンドポイント定義と screens/*.md の API 呼び出し先が一致しているか
- db_schema.md のテーブル定義と openapi.yaml のリクエスト/レスポンスフィールドが整合しているか
- authz.md の認可ルールと openapi.yaml の各エンドポイントの認可条件が一致しているか
- security.md のトークン設計と db_schema.md のトークンテーブル定義が一致しているか
- files.md の添付操作フローと db_schema.md の RLS ポリシー設計が整合しているか
- authz.md と security.md の間で認可チェックの記述が重複していないか

### 3. 正本テーブル遵守

- 認可の詳細が security.md に書かれていないか（authz.md が正本）
- 障害対応・リリース・バックアップが monitoring.md に混入していないか（Step 7 が正本）
- エンドポイント定義が screens/*.md に重複して書かれていないか（openapi.yaml が正本）

### 4. トレーサビリティ

- openapi.yaml の全エンドポイントに要件 ID が記載されているか
- openapi.yaml の全エンドポイントに認可条件（x-authz または description）が記載されているか
- db_schema.md の主要テーブル・RLS ポリシー・インデックスに要件 ID コメントがあるか
- db_schema.md に domain_model.md との対応表が含まれているか
- screens/*.md の冒頭に UC-ID と要件 ID が記載されているか

### 5. 完全性

- 全 MVP 機能のエンドポイントが openapi.yaml に定義されているか
- 全業務テーブルに `tenant_id` が付与されているか（User は例外として明記されているか）
- RLS ポリシーが全対象テーブル・全操作（SELECT, INSERT, UPDATE, DELETE）に定義されているか
- 論理削除対象テーブルの全てに `deleted_at` があるか（子テーブルを含む）
- 一意制約が NULL を含むケースで正しく機能するか（部分ユニークインデックスの使用）
- 全画面の screens/*.md が存在するか

### 6. 画面詳細仕様

- 各画面仕様が screens.md の画面定義（画面 ID・URL・対応 UC）と整合しているか
- 入力項目・バリデーションルール・エラーメッセージが定義されているか
- ロール別の表示差異が定義されているか
- 対応するユースケースの全フロー（正常系・代替系・例外系）が画面仕様でカバーされているか
- 主要操作の処理シーケンス図（ボタン → API → 内部処理 → DB）が含まれているか
- 複雑な分岐（バリデーション・権限チェック）のフローチャートが含まれているか

### 7. セキュリティ・認可

- JWT 実装詳細（アルゴリズム・鍵管理・クレーム構造・有効期限）が security.md に定義されているか
- レート制限の具体値と実装方式が security.md に定義されているか
- CORS ポリシーが環境別に security.md に定義されているか
- パスワードハッシュパラメータが security.md に定義されているか
- 認可チェックの責務（ミドルウェア / サービス層 / リポジトリ層）が authz.md に定義されているか
- 所有者チェック・ロールチェック・テナントチェックの実行順序が authz.md に定義されているか

### 8. 添付ファイル

- 署名付き URL 発行フローのセキュリティ（認可チェック・有効期限）が files.md に定義されているか
- S3 バケット構成（キーフォーマット・暗号化・パブリックアクセスブロック）が定義されているか
- MIME バリデーション・サイズ制限が requirements.md の要件 ID と一致しているか

### 9. 監視・ログ

- 監視対象一覧・アラーム閾値・ログフィールド定義・アラート通知フローが monitoring.md にあるか
- monitoring.md に障害対応・リリース手順・バックアップ手順が混入していないか

### 10. ui_flow.md との整合性

- ui_flow.md の遷移先が screens/*.md の全画面をカバーしているか
- screens/*.md 内で定義された画面遷移（ボタン押下後の遷移先等）が ui_flow.md と矛盾しないか

### 11. 用語準拠

- 全成果物の用語が glossary.md に準拠しているか

### 12. スコープ準拠

- MVP スコープ外の機能が含まれていないか
