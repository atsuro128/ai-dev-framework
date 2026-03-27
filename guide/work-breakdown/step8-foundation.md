# Step 8: 基盤構築 — 作業分解

## 概要

各機能タスクが並列開発できる土台を整える。Go バックエンド・React フロントエンドの初期化、DB マイグレーション、共通ミドルウェア、CI/CD パイプラインを構築する。

## 前提

### 上流成果物（入力）

| 成果物 | パス |
|--------|------|
| アーキテクチャ設計 | `deliverables/docs/30_arch/architecture.md` |
| API 契約 | `deliverables/docs/50_detail_design/openapi.yaml` |
| DB スキーマ | `deliverables/docs/50_detail_design/db_schema.md` |
| 認可設計 | `deliverables/docs/50_detail_design/authz.md` |
| セキュリティ設計 | `deliverables/docs/50_detail_design/security.md` |
| 監視・ログ設計 | `deliverables/docs/50_detail_design/monitoring.md` |

## チケット起票手順

Step 着手時に、指揮役が以下の手順でチケットを起票し、progress.md に進捗一覧を記載する。

1. 本 work-breakdown の「タスク一覧」から起票対象の成果物を確認する
2. 各成果物について、チケットテンプレート（`templates/ticket-template.md`）に従いチケットファイルを作成する
   - 「責務」欄: 本 work-breakdown の「各成果物の責務」から該当成果物の内容を転記する
   - 「入力」欄: 本 work-breakdown の「上流入力」と各成果物の責務定義を参照し、上流成果物の具体的なセクション・IDを記載する
   - 「完了条件」欄: 本 work-breakdown の「完了条件」から該当成果物に関する条件を抽出する
   - 「テンプレート」欄: 出力フォーマットのテンプレートがあれば記載する
   - 「依存」欄: 本 work-breakdown の「タスク一覧」の依存列を参照する
3. `progress-management/progress.md` の該当 Step セクションにチケット一覧と状態を記載する

### 完了条件（Step 全体）

- `docker compose up` で全サービスが起動する
- マイグレーションが正常終了し RLS が設定されている
- `go build ./...` と `npm run build` が通る
- フロントエンドから `GET /health` を呼び出してバックエンドと疎通できる
- CI パイプラインが動作する（PR 時に lint / test / build が自動実行される）
- hooks により、Claude Code 実行中の format と軽量 lint が自動実行される
- テストコードがコンパイル可能なスケルトン（interface + スタブ）が存在する
- テストコード実装（Step 9）が即座に開始できる状態になっている

### 並列実装開始条件

Step 9 / Step 10 の担当を並列着手させる前に、以下を Step 8 で固定すること。

- API エラーレスポンス形式（HTTP ステータス、アプリケーションコード、メッセージ、フィールドエラーの構造）
- 認証コンテキストとテナントコンテキストの受け渡し方式（ミドルウェア → Handler → Service）
- RBAC チェックの入口と責務分担
- Repository 層での `tenant_id` 強制ルール
- OpenAPI 生成物の配置先と、手書きコードとの責務境界
- 共通テストヘルパー・フィクスチャの配置先
- フロントエンド API クライアントの責務（認証トークン管理、共通エラーハンドリング、リトライ有無）

上記が未確定の状態で、機能別のテスト実装・機能実装に着手してはならない。

---

## レビュー観点

成果物内の「品質チェック」は作成者のセルフチェック。以下は reviewer が検証する観点。

### 基盤構築固有

#### 1. プロジェクト初期化（8-1, 8-2, 8-3, 8-10）
- `docker compose up` で全サービス（PostgreSQL + Go API + React dev server）が起動するか
- マイグレーションが正常終了し RLS が設定されているか
- `go build ./...` と `npm run build` が通るか
- カテゴリシードデータが投入されているか
- expense_owner / expense_app ロールが作成されているか

#### 2. 共通基盤（8-4）
- 環境変数から DB 接続情報、JWT 鍵パス、CORS 許可オリジン、ログレベル等を読み込めるか
- ミドルウェアチェーンが architecture.md SS3.2 の順序（CORS → SecurityHeaders → RequestID → Logger → RateLimit → Auth → TenantContext → RBAC）で適用されているか
- 各ミドルウェアの検証:
  - CORS: 許可オリジンからのリクエストが通るか
  - SecurityHeaders: セキュリティヘッダー（X-Content-Type-Options, X-Frame-Options 等）が付与されるか
  - RequestID: X-Request-ID が生成され、レスポンスとログに含まれるか
  - Logger: 構造化ログ（JSON）に必須フィールド（request_id, tenant_id, user_id, method, path, status, duration_ms）が出力されるか（monitoring.md SS2 参照）
  - RateLimit: 閾値超過時に 429 + rate limit ヘッダーが返るか
  - Auth: 不正な JWT で 401 が返るか。認証不要ルート（/health, /api/auth/*）がスキップされるか
  - TenantContext: pool.Acquire による接続固定、BEGIN + SET LOCAL app.current_tenant、終了時の COMMIT/ROLLBACK が実装されているか（architecture.md SS3.2 参照）
  - RBAC: 不許可ロールで 403 が返るか（authz.md SS5.1 参照）
- ヘルスチェックエンドポイント（`GET /health`）が DB 接続ステータスを含むレスポンスを返すか
- 認証不要/認証必須のルートグループが authz.md SS5.1 のとおり定義されているか

#### 3. FE-BE 連携（8-5）
- Vite dev server が `/api/*` と `/health` を Go API にプロキシするか
- API クライアントが Authorization ヘッダーを自動付与するか
- 401 受信時にトークンリフレッシュ → リトライが動作するか
- フロントエンド（localhost:3000）から `GET /health` を呼び出してバックエンドと疎通できるか

#### 4. スケルトン・コード生成（8-6, 8-7）
- 全 operationId に対応する Handler メソッド（空実装）が存在するか（openapi.yaml 参照）
- Service interface と空実装 struct が存在するか
- ドメインモデル（Entity, ValueObject, Enum）が定義されているか
- sqlc で生成されたコードがコンパイルされるか
- 全テーブルの基本 CRUD クエリに `WHERE tenant_id = $1` が含まれるか
- openapi.yaml の全 schema が TypeScript 型として生成されているか
- テスト用 DB セットアップ/クリーンアップ関数が存在するか
- テナント/ユーザー/レポートの fixture factory が存在するか
- HTTP テストヘルパー（認証付きリクエスト発行）が存在するか

#### 5. CI/CD・hooks・整理（8-8, 8-9, 8-10）
- CI パイプラインが動作するか（PR 時に lint / test / build が自動実行される）
- main マージ後のワークフロー定義が存在するか（E2E/スモークは枠のみで可）
- hooks による format / lint が動作するか
- `packages/` ディレクトリが削除されているか
- `.gitignore` に `.env`, `node_modules/`, バイナリ等が含まれているか
- `.env.example` に必要な環境変数が列挙されているか

#### 6. 共通契約の固定（全 Phase 横断）
- Step 9 / Step 10 の担当が参照する以下の共通契約が固定されているか:
  - API エラーレスポンス形式（HTTP ステータス、アプリケーションコード、メッセージ、フィールドエラーの構造）
  - 認証コンテキストとテナントコンテキストの受け渡し方式（ミドルウェア → Handler → Service）
  - RBAC チェックの入口と責務分担
  - Repository 層での `tenant_id` 強制ルール
  - OpenAPI 生成物の配置先と、手書きコードとの責務境界
  - 共通テストヘルパー・フィクスチャの配置先
  - フロントエンド API クライアントの責務（認証トークン管理、共通エラーハンドリング、リトライ有無）

---

## 成果物ファイルの扱い

| 成果物 | 出力先 | 作成タスク |
|--------|--------|-----------|
| Docker Compose | `expense-saas/docker-compose.yml` | 8-1 |
| DB マイグレーション | `expense-saas/db/migrations/` | 8-1 |
| バックエンドコード（基盤） | `expense-saas/cmd/server/`, `expense-saas/internal/` | 8-2, 8-4, 8-6 |
| フロントエンドコード（基盤） | `expense-saas/frontend/` | 8-3, 8-5 |
| テスト基盤 | `expense-saas/internal/testutil/` | 8-7 |
| CI 設定 | `expense-saas/.github/workflows/` | 8-8 |
| hooks 設定 | `expense-saas/.claude/hooks/` | 8-9 |

---

## タスク一覧

| ID | タスク | 依存 | 並列可 |
|----|--------|------|--------|
| 8-1 | Docker Compose + DB（PostgreSQL, マイグレーション, RLS, ロール, シードデータ） | なし | — |
| 8-2 | Go バックエンド初期化（go.mod, cmd/server/, internal/ 構造, 環境変数・設定管理） | 8-1 | 8-3, 8-10 と |
| 8-3 | React フロントエンド初期化（Vite + TypeScript） | なし | 8-2, 8-10 と |
| 8-4 | 共通ミドルウェア + ヘルスチェック（CORS → SecurityHeaders → RequestID → Logger → RateLimit → Auth → TenantContext → RBAC、エラーレスポンス形式の確定） | 8-2 | — |
| 8-5 | FE-BE 連携（Vite プロキシ設定, API クライアント基盤, トークンリフレッシュ） | 8-3, 8-4 | 8-6 と |
| 8-6 | コード生成・スケルトン（OpenAPI → Go interface / TypeScript 型, ドメインモデル, sqlc, Handler/Service/Repository 空実装） | 8-4 | 8-5 と |
| 8-7 | テスト基盤（テスト用 DB セットアップ/クリーンアップ, フィクスチャファクトリ, HTTP テストヘルパー） | 8-6 | — |
| 8-8 | CI/CD パイプライン（GitHub Actions: lint → test → build, ブランチ保護） | 8-2, 8-3 | 8-9 と |
| 8-9 | hooks（Edit/Write 後の format, 危険変更前の軽量 lint） | 8-2, 8-3 | 8-8 と |
| 8-10 | 整理（packages/ 削除, .gitignore, .env.example） | なし | 8-2, 8-3 と |

### 依存グラフ

```
8-1 (Docker+DB)
 ├→ 8-2 (Go) ──→ 8-4 (ミドルウェア) ──→ 8-5 (FE-BE連携)
 │                                   └→ 8-6 (スケルトン) → 8-7 (テスト基盤)
 │               └→ 8-8 (CI/CD)
 │               └→ 8-9 (hooks)
 └→ 8-3 (React) ─→ 8-5, 8-8, 8-9 にも合流

8-10 (整理) → 依存なし、いつでも可

全タスク完了 → Step 9 (テストコード実装)
```

---

## タスク詳細

### 8-1: Docker Compose + DB

- **入力**: db_schema.md, architecture.md
- **出力**: `docker-compose.yml`, `db/migrations/`, シードデータ
- **作業内容**:
  - Docker Compose（PostgreSQL, Go API, React dev server）
  - db_schema.md に基づく全テーブルの DDL マイグレーション
  - RLS ポリシー設定
  - expense_owner / expense_app DB ロール作成
  - カテゴリシードデータ投入
- **判断ポイント（Dev Container 複数インスタンス対応）**:
  - ポート競合回避: 複数インスタンスが同時起動した場合の API / Web / DB ポートの分離方式
  - DB 分離: インスタンスごとに独立した PostgreSQL を使うか、同一 DB で別スキーマとするか
  - 環境変数: インスタンス固有の設定（ポート番号、DB 名等）をどう管理するか
- **完了条件**: `docker compose up` で全サービスが起動し、マイグレーションが正常終了し RLS が設定されている

### 8-2: Go バックエンド初期化

- **入力**: architecture.md
- **出力**: `cmd/server/main.go`, `internal/` ディレクトリ構造
- **作業内容**:
  - go.mod 作成
  - cmd/server/main.go（エントリポイント）
  - internal/ のレイヤー構造（handler/, service/, domain/, repository/）
  - 環境変数・設定管理（DB 接続情報, JWT 鍵パス, CORS 許可オリジン, ログレベル等）
- **完了条件**: `go build ./...` が通る

### 8-3: React フロントエンド初期化

- **入力**: architecture.md
- **出力**: `frontend/` ディレクトリ
- **作業内容**:
  - Vite + TypeScript プロジェクト作成
  - 基本ディレクトリ構造
- **完了条件**: `npm run build` が通る

### 8-4: 共通ミドルウェア + ヘルスチェック

- **入力**: architecture.md §3.2, authz.md §5.1, security.md, monitoring.md §2
- **出力**: `internal/middleware/`, `internal/handler/health.go`
- **作業内容**:
  - ミドルウェアチェーン: CORS → SecurityHeaders → RequestID → Logger → RateLimit → Auth → TenantContext → RBAC
  - TenantContext: pool.Acquire → BEGIN + SET LOCAL app.current_tenant → COMMIT/ROLLBACK
  - API エラーレスポンス形式の確定（HTTP ステータス、アプリケーションコード、メッセージ、フィールドエラー）
  - ヘルスチェックエンドポイント（`GET /health`、DB 接続ステータス含む）
  - 認証不要/認証必須のルートグループ定義
- **完了条件**: ミドルウェアチェーンが architecture.md §3.2 の順序で適用され、ヘルスチェックが DB ステータスを返す

### 8-5: FE-BE 連携

- **入力**: architecture.md, security.md
- **出力**: Vite プロキシ設定, `frontend/src/api/`
- **作業内容**:
  - Vite dev server → Go API へのプロキシ設定（`/api/*`, `/health`）
  - API クライアント基盤（fetch ラッパー、Authorization ヘッダー自動付与）
  - 401 受信時のトークンリフレッシュ → リトライ
  - 共通エラーハンドリング
- **完了条件**: フロントエンド（localhost:3000）から `GET /health` を呼び出してバックエンドと疎通できる

### 8-6: コード生成・スケルトン

- **入力**: openapi.yaml, domain_model.md, db_schema.md
- **出力**: Go interface / TypeScript 型 / スケルトン実装
- **作業内容**:
  - openapi.yaml から Handler メソッド（空実装）を全 operationId 分生成
  - Service interface と空実装 struct
  - ドメインモデル（Entity, ValueObject, Enum）定義
  - sqlc によるクエリコード生成（全テーブルの基本 CRUD、WHERE tenant_id = $1 必須）
  - openapi.yaml の全 schema → TypeScript 型生成
- **完了条件**: `go build ./...` と `npm run build` が通り、全 operationId に対応する Handler が存在する

### 8-7: テスト基盤

- **入力**: architecture.md, db_schema.md
- **出力**: `internal/testutil/`, テストヘルパー
- **作業内容**:
  - テスト用 DB セットアップ/クリーンアップ関数
  - フィクスチャファクトリ（テナント、ユーザー、レポート）
  - HTTP テストヘルパー（認証付きリクエスト発行）
- **完了条件**: テストコードがコンパイル可能なスケルトンが存在し、Step 9 が即座に開始できる

### 8-8: CI/CD パイプライン

- **入力**: architecture.md
- **出力**: `.github/workflows/`
- **作業内容**:
  - GitHub Actions パイプライン（PR 時: lint → test → build）
  - main マージ後のワークフロー定義（E2E/スモークは枠のみで可）
  - ブランチ保護ルール
- **判断ポイント**:
  - ステージ構成: lint → test → build の各ステージで何を実行するか
  - トリガー条件: PR 作成時・main マージ時・手動実行のどれで何を走らせるか
  - ブランチ保護ルール: main への直接プッシュ禁止、CI 通過必須とするか
  - マージ前チェック: テスト通過・ビルド成功・lint エラーゼロを必須とするか
  - デプロイ: main マージ時に自動デプロイするか、手動承認を挟むか
- **完了条件**: CI パイプラインが動作する（PR 時に lint / test / build が自動実行される）

### 8-9: hooks

- **入力**: なし（Claude Code の hooks 仕様に従う）
- **出力**: `.claude/hooks/` 設定
- **作業内容**:
  - Edit/Write 後の自動 format
  - 危険変更前の軽量 lint
- **判断ポイント**:
  - Edit / Write 後にどの format を自動実行するか
  - 危険変更前にどの軽量 lint を走らせるか
  - hooks 失敗時の挙動（警告のみ / ブロック）
  - GitHub Actions と重複するチェックをどこまで許容するか
- **完了条件**: hooks により、Claude Code 実行中の format と軽量 lint が自動実行される

### 8-10: 整理

- **入力**: なし
- **出力**: クリーンアップされたリポジトリ
- **作業内容**:
  - `packages/` ディレクトリ削除
  - `.gitignore` に `.env`, `node_modules/`, バイナリ等を追加
  - `.env.example` に必要な環境変数を列挙
- **完了条件**: 不要ディレクトリが削除され、.gitignore と .env.example が整備されている
