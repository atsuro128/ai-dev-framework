## 上流成果物（入力）

| 成果物 | パス | 用途 |
|--------|------|------|
| アーキテクチャ設計 | `deliverables/docs/30_arch/architecture.md` | レイヤー構成・テナント分離方式の確認 |
| 画面一覧 | `deliverables/docs/40_basic_design/screens.md` | 実装対象画面の確認 |
| 画面遷移図 | `deliverables/docs/40_basic_design/ui_flow.md` | 画面間遷移の実装根拠 |
| 画面仕様（機能別） | `deliverables/docs/50_detail_design/screens/*.md` | フロントエンド実装の仕様 |
| DB スキーマ | `deliverables/docs/50_detail_design/db_schema.md` | クエリ・マイグレーションの根拠 |
| API 契約 | `deliverables/docs/50_detail_design/openapi.yaml` | バックエンド API 実装の仕様 |
| 認可設計 | `deliverables/docs/50_detail_design/authz.md` | 権限チェック実装の根拠 |
| 状態遷移設計 | `deliverables/docs/20_domain/state_machine.md` | ワークフロー・状態遷移ロジックの根拠 |
| 添付ファイル設計 | `deliverables/docs/50_detail_design/files.md` | ファイルアップロード実装の仕様 |
| セキュリティ設計 | `deliverables/docs/50_detail_design/security.md` | 認証・セキュリティ要件の根拠 |
| テスト戦略 | `deliverables/docs/60_test/test_strategy.md` | テスト方針・品質基準の確認 |
| テストケース（認証） | `deliverables/docs/60_test/test_cases/auth.md` | 10-A の実装完了判定基準 |
| テストケース（レポート） | `deliverables/docs/60_test/test_cases/reports.md` | 10-B の実装完了判定基準 |
| テストケース（明細） | `deliverables/docs/60_test/test_cases/items.md` | 10-E の実装完了判定基準 |
| テストケース（添付） | `deliverables/docs/60_test/test_cases/attachments.md` | 10-G の実装完了判定基準 |
| テストケース（ワークフロー） | `deliverables/docs/60_test/test_cases/workflow.md` | 10-F の実装完了判定基準 |
| テストケース（ダッシュボード） | `deliverables/docs/60_test/test_cases/dashboard.md` | 10-C の実装完了判定基準 |
| テストケース（テナント管理） | `deliverables/docs/60_test/test_cases/tenant.md` | 10-D の実装完了判定基準 |
| Step 9 のテストコード | バックエンド / フロントエンドディレクトリ | 各機能実装の完了判定（テスト通過） |
| UI コンポーネント設計 | `deliverables/docs/55_ui_component/` | FE 実装のコンポーネント分割・Props 型・データフローの設計図 |

## 完了条件

- 10-A〜10-G の全テストケースが通過している
- 申請 → 承認 → 支払の一連フローが API + UI で通る

## 品質ゲート

- PASS 条件:
  - 全機能（10-A〜10-G）のテストケースが通過している
  - Step 11（システムテスト・UAT）の担当が、横断テストを即座に開始できる状態になっている（デプロイ可能な状態のコードが存在する）
  - 共通基盤の利用方式が全機能で統一されている
- FAIL 条件:
  - 未通過のテストケースが残っている
  - 申請 → 承認 → 支払の一連フローが通らない
  - 機能間で共通基盤の使用方式が統一されていない

## レビュー観点

成果物内の「品質チェック」は作成者のセルフチェック。以下は reviewer が検証する観点。

> Step 10 は未着手のため、以下は現時点で定義できる観点。着手時に実装スコープを踏まえて精緻化すること。具体的なコードレビュー基準（コーディング規約、エラーハンドリング方針等）は着手時に定義する。

### 全タスク共通

#### 1. 設計準拠性
- 実装が上流設計（openapi.yaml, db_schema.md, authz.md, security.md, files.md, screens/*.md）の仕様どおりであるか
- テナント分離の二重保証（アプリ層条件 + データベース強制分離）が全クエリで実装されているか
- レイヤー構成（ハンドラ層 → サービス層 → ドメイン層 → リポジトリ層）が `architecture.md` に従っているか
- Step 8（基盤構築）で固定した共通契約（エラー形式、認証/テナントコンテキスト、認可入口、API 定義生成物の責務境界、共通 UI/API 基盤）から逸脱していないか

#### 2. セキュリティ
- SQL インジェクション対策（プレースホルダの使用）
- 認証検証がミドルウェアで全保護エンドポイントに適用されているか
- パスワードが設計文書どおりの方式でハッシュされているか
- セキュリティヘッダーが `security.md` どおりに設定されているか
- テナントコンテキスト設定が同一コネクション・同一トランザクション内で実行されているか
- 監査ログ・運用ログ・メトリクス等、上流で要求された観測性が欠落していないか

#### 3. テスト品質
- `test_cases/*.md` の全テストケースが通過しているか
- テスト結果がローカルで検証されているか
- 実装コードと Step 9 のテストコードの対応が追跡可能か
- 修正に伴い追加・更新すべきテストが取りこぼされていないか

### 段階別レビュー

#### 4. バックエンドレビュー
- API 入出力、HTTP ステータス、エラーコード形式が openapi.yaml と一致しているか
- ドメインルール・認可・状態遷移・テナント分離がバックエンド単体で成立しているか
- 共通基盤への変更が必要な場合、その影響範囲が明示され独断変更になっていないか

#### 5. フロントエンドレビュー
- 画面仕様（`screens/*.md`）どおりの UI が実装されているか
- API クライアント、認証トークン管理、共通エラーハンドリングの利用方式が Step 8（基盤構築）の基盤と一致しているか
- 権限不足・入力エラー・状態遷移エラーなどの表示が仕様どおりユーザーに伝わるか
- コンポーネント分割が `55_ui_component/screens/*.md` のコンポーネントツリーに従っているか
- Props 型定義が `55_ui_component/screens/*.md` の Props 型定義と一致しているか
- カスタム Hook の利用方式が `55_ui_component/state-management.md` の設計に従っているか
- onError / catch で `err.message` を使用しているか（ハードコード文言で `err.message` を上書きしていないか）（`state-management.md` §6.5.3 / `.claude/rules/implementation-workflow.md` 「FE エラーハンドリング」参照）
- onError ハンドラが `err` 引数を受け取っているか（`onError: () => setError(...)` のような引数なしで `err` を握り潰すパターンがないか）
- `error-messages.ts` の `SERVER_ERROR_MESSAGES` に定義済みの文言と同一のハードコードがコンポーネント内に重複していないか

#### 6. 統合確認
- バックエンド / フロントエンドを通した主要フローが成立しているか
- 不正な状態遷移で 422 を返すか
- 権限外ロールで 403 を返すか
- テナント境界越えで 404 を返すか
- API 契約・UI・テスト・ログ出力の間に食い違いがないか
- 共通基盤の利用方式が他機能と一致しているか
