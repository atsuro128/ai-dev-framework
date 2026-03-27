# Step 3: アーキテクチャ設計（全体構造・共通方式・技術判断を確定する） — 作業分解

## 目的

Step 1 の非機能要求と Step 2 のドメイン設計を入力に、システム全体の構造・共通方式・技術選定を確定する。

この Step で決めるのは、次の 3 点である。

- どの技術を、なぜ選ぶか（ADR）
- システム全体をどう構成するか（architecture.md）
- 構成図・フロー図をどこに集約するか（diagrams.md）

## この Step で決めること

- 技術スタック選定と選定根拠
- マルチテナント方式（shared DB / schema / DB per tenant）
- RLS によるテナント分離の適用方針
- インフラ構成（ECS Fargate / RDS / S3 等）と環境構成
- 監視・ログ戦略（何を計測し、どう記録するか）
- バックエンドのレイヤー構成と通信フロー
- フロントエンドの配信方式とルーティング方針
- CI/CD パイプライン構成（ステージ構成、トリガー条件、ブランチ保護ルール、テスト実行環境）
- デプロイ方式（自動 / 手動承認）とバックアップ方針
- 非機能要求（Step 1）が各 ADR・アーキテクチャセクションにどう反映されたか

## 上流入力

| 成果物 | パス | 用途 |
|--------|------|------|
| 機能要求・非機能要求 | `deliverables/docs/10_requirements/requirements.md` | 非機能要求の正本（パフォーマンス・可用性・セキュリティ等） |
| ポリシー定義 | `deliverables/docs/10_requirements/policies.md` | RBAC・テナント分離のルール上流 |
| ドメインモデル | `deliverables/docs/20_domain/domain_model.md` | エンティティ構造・集約・不変条件 |
| 状態遷移 | `deliverables/docs/20_domain/state_machine.md` | 状態遷移の詳細・禁止操作 |
| スコープ定義 | `deliverables/docs/02_scope.md` | MVP / 将来対応の境界 |

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| ADR: 技術スタック | `deliverables/docs/30_arch/adr/0001-tech-stack.md` |
| ADR: マルチテナント方式 | `deliverables/docs/30_arch/adr/0002-multi-tenant.md` |
| ADR: RLS テナント分離 | `deliverables/docs/30_arch/adr/0003-rls-tenant-isolation.md` |
| ADR: インフラ選定 | `deliverables/docs/30_arch/adr/0004-infra.md` |
| ADR: 監視・ログ戦略 | `deliverables/docs/30_arch/adr/0005-monitoring-logging.md` |
| アーキテクチャ設計 | `deliverables/docs/30_arch/architecture.md` |
| 構成図・フロー図 | `deliverables/docs/30_arch/diagrams.md` |

## 各成果物の責務

### architecture.md

- 目的:
  - ADR の決定を統合し、システム全体のレイヤー構成・通信フロー・責務分担をテキストで説明する
- 含めるべき内容:
  - バックエンドのレイヤー構成（Handler → Service → Domain → Repository）
  - フロントエンドの構成（ページ / コンポーネント / API クライアント）
  - 認証フロー（JWT 発行 → 検証 → RLS 設定の流れ）
  - テナント分離の実行フロー
  - 監視・ログの全体方針（ADR 0005 の結論を反映）
  - デプロイパイプライン概要（CI/CD の流れ、ブランチ戦略の方針）
  - 環境構成の概要（dev / stg / prod の差分方針）
  - バックアップ方針の概要（対象・保持期間・復旧方針）
  - 非機能要求マッピング（requirements.md の各非機能要求と対応 ADR・セクションの対応表）
  - 各セクション冒頭に関連 ADR 参照（例: 「関連 ADR: 0001, 0002」）
  - 各セクションの図への参照（例: 「詳細は diagrams.md §2 を参照」）
- 含めない内容:
  - Mermaid 図のインライン埋め込み（図は diagrams.md に集約する）
  - 運用手順の詳細（ランブック・リリース手順・バックアップ/リストア手順は Step 7 に委譲）
  - API 詳細・DB スキーマ詳細（Step 5 に委譲）
  - 画面設計（Step 4 に委譲）

### diagrams.md

- 目的:
  - architecture.md の各セクションに対応する図を集約し、図の正本とする
- 含めるべき内容:
  - システム構成図（フロント → API → DB / S3 の関係）
  - リクエスト処理フロー（認証 → 認可 → RLS → ビジネスロジック）
  - テナント分離フロー
  - デプロイパイプライン図（任意）
  - 各図の冒頭に「対応: architecture.md §X」の参照を付ける
- 含めない内容:
  - 図の解説テキスト（architecture.md で説明する）
  - ADR の内容の再掲

### adr/*.md

- 目的:
  - 技術・方式の意思決定を記録する（なぜその選択をしたか）
- 含めるべき内容（各 ADR 共通）:
  - 判断対象
  - 検討した選択肢
  - 決定内容
  - 決定理由
  - トレードオフ・リスク
  - 反映先（例: 「反映先: architecture.md §X」のように forward reference を付ける）
- 含めない内容:
  - 設計仕様の詳細（architecture.md に委譲）
  - 図（diagrams.md に委譲）
- ADR テンプレート: `ai-dev-framework/templates/ADR-template.md` を使用する

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| 技術選定根拠 | `adr/0001-tech-stack.md` | `architecture.md` |
| マルチテナント方式の判断根拠 | `adr/0002-multi-tenant.md` | `architecture.md`, `adr/0003-rls-tenant-isolation.md` |
| RLS テナント分離の判断根拠 | `adr/0003-rls-tenant-isolation.md` | `architecture.md`, Step 5 の `db_schema.md` |
| インフラ構成の判断根拠 | `adr/0004-infra.md` | `architecture.md` |
| 監視・ログ戦略の判断根拠 | `adr/0005-monitoring-logging.md` | `architecture.md`, Step 5 の `monitoring.md` |
| システム全体の設計仕様 | `architecture.md` | Step 4, Step 5 の下流文書 |
| 構成図・フロー図 | `diagrams.md` | `architecture.md`（参照のみ） |
| 非機能要求（要件レベル） | Step 1 の `requirements.md` | `architecture.md`（マッピングテーブルで参照） |
| 運用手順詳細 | Step 7 の `70_operations/` 配下 | `architecture.md`（概要のみ記載） |

## 非機能要求マッピングの指示

architecture.md に「非機能要求マッピング」セクションを設け、以下の形式で表を作成する。

| 要件ID | 非機能要求の概要 | 反映先 ADR | 反映先セクション |
|--------|----------------|-----------|----------------|
| NFR-xxx | 例: p95 レスポンス 500ms 以内 | ADR 0001 | §X.X レイヤー構成 |
| NFR-xxx | 例: 可用性 99.5% | ADR 0004 | §X.X インフラ構成 |

目的は、requirements.md で定義した非機能要求が architecture の中でどこに反映されたかを1箇所で確認できるようにすることである。

## ADR と architecture.md の参照ルール

- architecture.md の各セクション冒頭に「関連 ADR: 0001, 0002」のような参照を付ける
- 各 ADR の末尾に「反映先: architecture.md §X」の forward reference を付ける
- ADR は「なぜ決めたか」、architecture.md は「どう構成するか」という役割分担を保つ

## 運用観点の委譲ルール

architecture.md には以下の運用観点の概要を含める。

- デプロイパイプライン概要（CI → ステージング → 本番の流れの概要）
- 環境構成の概要（dev / stg / prod の差分方針）
- バックアップ方針の概要（対象・保持期間の方針）

詳細手順（ランブック・リリース手順・バックアップ/リストア手順・シークレット管理）は Step 7（運用設計）に委譲する。

## トレーサビリティ要件

- 各 ADR は関連する非機能要求の要件ID（requirements.md）を参照する
- architecture.md の非機能要求マッピングセクションは全ての主要非機能要求を網羅する
- Step 5 の下流文書（db_schema.md, security.md 等）が ADR を参照する際は、ADR 番号を明示する

## 完了条件

- 各 ADR に「判断対象」「選択肢」「決定理由」「トレードオフ」「反映先」が記載されている
- architecture.md に非機能要求マッピングセクションがあり、requirements.md の主要非機能要求が網羅されている
- architecture.md の各セクションに関連 ADR 参照が付いている
- architecture.md から diagrams.md への参照が付いている
- diagrams.md にシステム構成図とリクエスト処理フロー図が 1 枚以上ある
- テナント分離の二重保証（アプリ層 WHERE + RLS）の方針が決まっている
- デプロイパイプライン概要・環境構成・バックアップ方針の概要が architecture.md に記載されている
- Step 4（基本設計）の作業者が、フロントエンド配信方式・ルーティング方針を迷わず判断できる
- Step 5（詳細設計）の作業者が、API URL 設計・RLS 方式・接続管理方式を一意に読み取れる
- 成果物内に未確定の変数・プレースホルダー（N, TBD, 未定, 要検討 等）が残っていない。下流 Step への委譲が必要な場合は委譲先と理由が明記されている

## 品質ゲート

- PASS 条件:
  - Step 4 が画面配信方式・SPA ルーティング方針を一意に決められる
  - Step 5 が API URL 設計・RLS 設定方式・接続管理方式を一意に読み取れる
  - 全ての主要非機能要求が ADR またはアーキテクチャセクションに反映されている
- FAIL 条件:
  - ADR と architecture.md の記述が矛盾している
  - 非機能要求マッピングに未反映の要求がある
  - インライン Mermaid 図が architecture.md に含まれている（diagrams.md への分離ができていない）
  - デプロイパイプライン・環境構成・バックアップ方針の概要が欠けている

## レビュー観点

成果物内の「品質チェック」は作成者のセルフチェック。以下は reviewer が検証する観点。

### 1. 上流整合性（Step 1・2 との整合）

- requirements.md の主要非機能要求（パフォーマンス目標、可用性、レート制限等）が ADR またはアーキテクチャ設計に反映されているか
- 非機能要求マッピングテーブルに要件ID が正しく紐付いているか
- テナント分離の二重保証（アプリ層 WHERE + RLS）が domain_model.md の不変条件と整合しているか
- 認証方式（JWT RS256, Argon2id 等）が requirements.md のセキュリティ要件と一致しているか

### 2. 内部整合性（Step 3 成果物間）

- architecture.md の設計方針と各 ADR の結論が整合しているか（ADR で決めた方針が architecture.md に正しく反映されているか）
- 各 ADR の forward reference（反映先）が architecture.md の実際のセクションと一致しているか
- architecture.md の各セクションに関連 ADR 参照が付いているか
- diagrams.md の図と architecture.md の本文が同じ構成・同じフローを描いているか
- architecture.md に Mermaid 図のインライン埋め込みがないか（diagrams.md への参照形式になっているか）
- RLS の SET app.current_tenant と接続固定方式が全文書で統一されているか
- API URL プレフィックス（/api/*）が SPA ルーティング方針と全文書で統一されているか

### 3. 設計の成立性

- TenantContext 初期化フローに循環依存がないか
- SPA 配信経路が本番構成に定義されているか
- 可用性要件と Single-AZ/Multi-AZ の選択にリスク受容の説明があるか
- 監視アラートのメトリクス生成方式が定義されているか

### 4. 完全性

- 全 ADR に「判断対象」「選択肢」「決定理由」「トレードオフ」「反映先」が記載されているか
- システム構成図が diagrams.md に 1 枚以上あるか
- リクエスト処理フロー（認証 → 認可 → RLS → ビジネスロジック）が diagrams.md に図で表現されているか
- デプロイパイプライン概要・環境構成・バックアップ方針の概要が architecture.md にあるか
- 非機能要求マッピングセクションが architecture.md に存在するか

### 5. 用語準拠

- レイヤー名（Handler, Service, Domain, Repository）が全文書で統一されているか
- 用語が `deliverables/docs/01_glossary.md` に準拠しているか

### 6. スコープ準拠

- ADR の決定内容が MVP で必要な範囲に限定されており、Phase 3 固有の構成を含んでいないか

### 7. 下流作業可能性

- Step 4（基本設計）の作業者が、フロントエンドの配信方式・ルーティング方針を迷わず判断できるか
- Step 5（詳細設計）の作業者が、API URL 設計・RLS 設定方式・接続管理方式を一意に読み取れるか
- Step 7（運用設計）の作業者が、architecture.md の運用概要を出発点にして詳細手順を作成できるか

### 8. 未確定値チェック

- 成果物内に N, TBD, 未定, 要検討, 未確定 等のプレースホルダーが残っていないか
- 下流 Step への値の委譲がある場合、委譲先 Step と理由が明記されているか
- 数値パラメータ（件数、期間、サイズ等）が具体値で確定しているか

## 次 Step への受け渡し契約

- Step 4 へ渡すもの:
  - フロントエンド配信方式（SPA / SSR 等）
  - SPA ルーティング方針（/api/* プレフィックス等）
  - 認証フロー概要
- Step 5 へ渡すもの:
  - API URL 設計の共通方針
  - RLS 設定方式（SET app.current_tenant の方式）
  - 接続管理方式（Acquire conn + BEGIN + SET LOCAL 等）
  - 監視・ログの全体方針（ADR 0005）
- Step 7 へ渡すもの:
  - デプロイパイプライン概要
  - 環境構成概要
  - バックアップ方針概要

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 3-1 | ADR: 技術スタック選定 | requirements.md §パフォーマンス, §セキュリティ | `adr/0001-tech-stack.md` | - | Yes | 未着手 |
| 3-2 | ADR: マルチテナント方式 | domain_model.md §エンティティ, §集約 | `adr/0002-multi-tenant.md` | - | Yes | 未着手 |
| 3-3 | ADR: RLS テナント分離 | domain_model.md §不変条件, requirements.md §セキュリティ, ADR 0002 | `adr/0003-rls-tenant-isolation.md` | 3-2 | No | 未着手 |
| 3-4 | ADR: インフラ選定 | requirements.md §パフォーマンス, §可用性, §データ | `adr/0004-infra.md` | - | Yes | 未着手 |
| 3-7 | ADR: 監視・ログ戦略 | requirements.md §可用性, §可観測性, ADR 0004 | `adr/0005-monitoring-logging.md` | 3-4 | No | 未着手 |
| 3-5 | アーキテクチャ設計 | 全 ADR（3-1〜3-7） | `architecture.md` | 3-1,3-2,3-3,3-4,3-7 | No | 未着手 |
| 3-6 | 構成図・データフロー図 | `architecture.md` | `diagrams.md` | 3-5 | No | 未着手 |

### 依存グラフ

```
3-1 (tech-stack) ─────────────────┐
3-2 (multi-tenant) ─→ 3-3 (RLS) ─→ 3-5 (architecture) → 3-6 (diagrams)
3-4 (infra) ─→ 3-7 (monitoring) ─┘
```

**並列実行パターン**: 3-1, 3-2, 3-4 を同時実行 → 3-3, 3-7 を同時実行 → 3-5 → 3-6

## タスク詳細

### 3-1: ADR — 技術スタック選定

- **判断対象**: Go / React (TypeScript, Vite) / PostgreSQL / その他ライブラリ
- **書くべきこと**: 候補の比較、選定理由、トレードオフ
- **参照先**:
  - CLAUDE.md §技術スタック（既に決定済みだが、「なぜ」を記録する）
  - requirements.md §パフォーマンス目標（技術選定の制約）
  - requirements.md §セキュリティ要件（JWT RS256、Argon2id 等）
- **ADR テンプレート**: `ai-dev-framework/templates/ADR-template.md`
- **完了条件**: 各技術について「なぜ選んだか」「何を不採用にしたか」が ADR として読める。末尾に「反映先: architecture.md §X」を記載する

### 3-2: ADR — マルチテナント方式

- **判断対象**: shared DB + tenant_id vs DB per tenant vs schema per tenant
- **書くべきこと**: 3方式の比較、shared DB を選んだ理由、リスクと緩和策
- **参照先**:
  - domain_model.md §エンティティ定義（Tenant の関係構造）
  - domain_model.md §集約設計（テナント境界の扱い）
- **ADR テンプレート**: `ai-dev-framework/templates/ADR-template.md`
- **完了条件**: テナント分離方式の判断根拠が明確。末尾に「反映先: architecture.md §X」を記載する

### 3-3: ADR — RLS テナント分離

- **判断対象**: RLS の適用範囲、SET app.current_tenant の方式、アプリ層との二重保証
- **書くべきこと**: RLS で何を保証するか、アプリ層の WHERE tenant_id との棲み分け
- **依存**: 3-2 のマルチテナント方式が確定していること
- **参照先**:
  - domain_model.md §不変条件（テナント分離に関するドメインルール）
  - requirements.md §セキュリティ要件（TNT-001〜005 等）
  - ADR 0002（3-2 の結論）
- **ADR テンプレート**: `ai-dev-framework/templates/ADR-template.md`
- **完了条件**: RLS ポリシーの方針（どのテーブルに適用するか）が決まっている。末尾に「反映先: architecture.md §X」を記載する

### 3-4: ADR — インフラ選定

- **判断対象**: AWS ECS Fargate / RDS / S3 / IaC (Terraform or CDK)
- **書くべきこと**: 選定理由、コスト考慮、環境構成方針、デプロイパイプライン方針概要
- **参照先**:
  - requirements.md §パフォーマンス（同時接続100ユーザー等の規模感）
  - requirements.md §可用性（99.5%、ヘルスチェック、DB バックアップ）
  - requirements.md §データ（バックアップ・タイムゾーン等）
- **ADR テンプレート**: `ai-dev-framework/templates/ADR-template.md`
- **完了条件**: インフラ構成の全体像が決まっている。末尾に「反映先: architecture.md §X」を記載する

### 3-7: ADR — 監視・ログ戦略

- **判断対象**: ログフレームワーク、構造化ログ方針、ヘルスチェック、メトリクス収集、アラート戦略
- **書くべきこと**:
  - ログ: 構造化ログライブラリの選定（slog / zerolog 等）、ログレベル方針、出力先
  - ヘルスチェック: `/health` エンドポイントの設計（DB接続確認を含むか等）
  - メトリクス: 収集方式の選定（CloudWatch / Prometheus 等）、MVP で計測すべき指標
  - アラート: 閾値の方針（p95 レスポンスタイム、エラーレート等）
- **依存**: 3-4 のインフラ選定が確定していること
- **参照先**: requirements.md §パフォーマンス目標, §可用性・ヘルスチェック
- **ADR テンプレート**: `ai-dev-framework/templates/ADR-template.md`
- **完了条件**: 「何を監視し、どう記録するか」の方針が ADR として読める。末尾に「反映先: architecture.md §X」を記載する

### 3-5: アーキテクチャ設計

- **作業内容**: ADR の結論を統合し、システム全体のレイヤー構成・通信フロー・責務分担をテキストでまとめる
- **含めるべき内容**:
  - バックエンドのレイヤー構成（Handler → Service → Domain → Repository）
  - フロントエンドの構成（ページ / コンポーネント / API クライアント）
  - 認証フロー（JWT 発行 → 検証 → RLS 設定の流れ）
  - テナント分離の実行フロー
  - 監視・ログの全体方針（ADR 0005 の結論を反映）
  - デプロイパイプライン概要・環境構成の概要・バックアップ方針の概要
  - 非機能要求マッピングセクション（requirements.md の要件ID と反映先 ADR・セクションの対応表）
- **各セクションの書き方**:
  - セクション冒頭に「関連 ADR: 0001, 0002」のような参照を付ける
  - 図への参照は「詳細は diagrams.md §X を参照」の形式で示す（図のインライン埋め込みは行わない）
- **完了条件**: システム全体の責務分担が1つの文書で把握でき、非機能要求マッピングが完成している

### 3-6: 構成図・データフロー図

- **作業内容**: architecture.md の内容を Mermaid で図にし、diagrams.md に集約する
- **最低限の図**:
  - システム構成図（フロント → API → DB / S3 の関係）
  - リクエスト処理フロー（認証 → 認可 → RLS → ビジネスロジック）
- **各図の書き方**: 図の冒頭に「対応: architecture.md §X」の参照を付ける
- **完了条件**: 図が 1 枚以上あり、architecture.md と整合している
