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
- テスト実行方針（ローカルテストをメインとし、ci.yml は参考用デモとして定義）
- デプロイ方式（自動 / 手動承認）とバックアップ方針
- 非機能要求（Step 1）が各 ADR・アーキテクチャセクションにどう反映されたか

## 上流成果物（入力）

[`review.md`](review.md) を参照。

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| ADR: 技術スタック | `deliverables/docs/30_arch/adr/0001-tech-stack.md` |
| ADR: マルチテナント方式 | `deliverables/docs/30_arch/adr/0002-multi-tenant.md` |
| ADR: RLS テナント分離 | `deliverables/docs/30_arch/adr/0003-rls-tenant-isolation.md` |
| ADR: インフラ選定 | `deliverables/docs/30_arch/adr/0004-infra.md` |
| ADR: 監視・ログ戦略 | `deliverables/docs/30_arch/adr/0005-monitoring-logging.md` |
| ADR: JWT 署名アルゴリズム | `deliverables/docs/30_arch/adr/0006-jwt-signing-algorithm.md` |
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
  - デプロイパイプライン概要（ローカルテスト → ステージング → 本番の流れ、ブランチ戦略の方針）
  - バックアップ方針の概要（対象・保持期間・復旧方針）
  - 非機能要求マッピング（requirements.md の各非機能要求と対応 ADR・セクションの対応表）
  - 各セクション冒頭に関連 ADR 参照（例: 「関連 ADR: 0001, 0002」）
  - 各セクションの図への参照（例: 「詳細は diagrams.md §2 を参照」）
- 含めない内容:
  - 図表現全般のインライン埋め込み（Mermaid、ASCII、ブロック図。図は diagrams.md に集約する）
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
- ADR テンプレート: `ai-dev-framework/templates/docs-v2/30_arch/adr/adr-template.md` を使用する

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| 技術選定根拠 | `adr/0001-tech-stack.md` | `architecture.md` |
| マルチテナント方式の判断根拠 | `adr/0002-multi-tenant.md` | `architecture.md`, `adr/0003-rls-tenant-isolation.md` |
| RLS テナント分離の判断根拠 | `adr/0003-rls-tenant-isolation.md` | `architecture.md`, Step 5 の `db_schema.md` |
| インフラ構成の判断根拠 | `adr/0004-infra.md` | `architecture.md` |
| 監視・ログ戦略の判断根拠 | `adr/0005-monitoring-logging.md` | `architecture.md`, Step 5 の `monitoring.md` |
| JWT 署名アルゴリズムの判断根拠 | `adr/0006-jwt-signing-algorithm.md` | `architecture.md`, Step 5 の `security.md` |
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

- デプロイパイプライン概要（ローカルテスト → ステージング → 本番の流れの概要）
- バックアップ方針の概要（対象・保持期間の方針）

詳細手順（ランブック・リリース手順・バックアップ/リストア手順・シークレット管理）は Step 7（運用設計）に委譲する。

## トレーサビリティ要件

- 各 ADR は関連する非機能要求の要件ID（requirements.md）を参照する
- architecture.md の非機能要求マッピングセクションは全ての主要非機能要求を網羅する
- Step 5 の下流文書（db_schema.md, security.md 等）が ADR を参照する際は、ADR 番号を明示する

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 3-1 | ADR: 技術スタック選定 | requirements.md §パフォーマンス, §セキュリティ | `adr/0001-tech-stack.md` | - | Yes | 未着手 |
| 3-2 | ADR: マルチテナント方式 | domain_model.md §エンティティ, §集約 | `adr/0002-multi-tenant.md` | - | Yes | 未着手 |
| 3-3 | ADR: RLS テナント分離 | domain_model.md §不変条件, requirements.md §セキュリティ, ADR 0002 | `adr/0003-rls-tenant-isolation.md` | 3-2 | No | 未着手 |
| 3-4 | ADR: インフラ選定 | requirements.md §パフォーマンス, §可用性, §データ | `adr/0004-infra.md` | - | Yes | 未着手 |
| 3-7 | ADR: 監視・ログ戦略 | requirements.md §可用性, §可観測性, ADR 0004 | `adr/0005-monitoring-logging.md` | 3-4 | No | 未着手 |
| 3-8 | ADR: JWT 署名アルゴリズム | requirements.md §セキュリティ, ADR 0001 | `adr/0006-jwt-signing-algorithm.md` | 3-1 | No | 未着手 |
| 3-5 | アーキテクチャ設計 | 全 ADR（3-1〜3-8） | `architecture.md` | 3-1,3-2,3-3,3-4,3-7,3-8 | No | 未着手 |
| 3-6 | 構成図・データフロー図 | `architecture.md` | `diagrams.md` | 3-5 | No | 未着手 |

### 依存グラフ

```
3-1 (tech-stack) ─────────────────┐
3-2 (multi-tenant) ─→ 3-3 (RLS) ─→ 3-5 (architecture) → 3-6 (diagrams)
3-4 (infra) ─→ 3-7 (monitoring) ─┤
3-1 (tech-stack) ─→ 3-8 (jwt) ───┘
```

**並列実行パターン**: 3-1, 3-2, 3-4 を同時実行 → 3-3, 3-7, 3-8 を同時実行 → 3-5 → 3-6

## タスク詳細

### 3-1: ADR — 技術スタック選定

- **判断対象**: Go / React (TypeScript, Vite) / PostgreSQL / その他ライブラリ
- **書くべきこと**: 候補の比較、選定理由、トレードオフ
- **参照先**:
  - CLAUDE.md §技術スタック（既に決定済みだが、「なぜ」を記録する）
  - requirements.md §パフォーマンス目標（技術選定の制約）
  - requirements.md §セキュリティ要件（JWT RS256、Argon2id 等）
- **完了条件**: 各技術について「なぜ選んだか」「何を不採用にしたか」が ADR として読める。末尾に「反映先: architecture.md §X」を記載する

### 3-2: ADR — マルチテナント方式

- **判断対象**: shared DB + tenant_id vs DB per tenant vs schema per tenant
- **書くべきこと**: 3方式の比較、shared DB を選んだ理由、リスクと緩和策
- **参照先**:
  - domain_model.md §エンティティ定義（Tenant の関係構造）
  - domain_model.md §集約設計（テナント境界の扱い）
- **完了条件**: テナント分離方式の判断根拠が明確。末尾に「反映先: architecture.md §X」を記載する

### 3-3: ADR — RLS テナント分離

- **判断対象**: RLS の適用範囲、SET app.current_tenant の方式、アプリ層との二重保証
- **書くべきこと**: RLS で何を保証するか、アプリ層の WHERE tenant_id との棲み分け
- **依存**: 3-2 のマルチテナント方式が確定していること
- **参照先**:
  - domain_model.md §不変条件（テナント分離に関するドメインルール）
  - requirements.md §セキュリティ要件（TNT-001〜005 等）
  - ADR 0002（3-2 の結論）
- **完了条件**: RLS ポリシーの方針（どのテーブルに適用するか）が決まっている。末尾に「反映先: architecture.md §X」を記載する

### 3-4: ADR — インフラ選定

- **判断対象**: AWS ECS Fargate / RDS / S3 / IaC (Terraform or CDK)
- **書くべきこと**: 選定理由、コスト考慮、環境構成方針、デプロイパイプライン方針概要
- **参照先**:
  - requirements.md §パフォーマンス（同時接続100ユーザー等の規模感）
  - requirements.md §可用性（99.5%、ヘルスチェック、DB バックアップ）
  - requirements.md §データ（バックアップ・タイムゾーン等）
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
- **完了条件**: 「何を監視し、どう記録するか」の方針が ADR として読める。末尾に「反映先: architecture.md §X」を記載する

### 3-8: ADR — JWT 署名アルゴリズム

- **判断対象**: JWT 署名アルゴリズムの選定（RS256 / EdDSA / ML-DSA）
- **書くべきこと**:
  - 候補アルゴリズムの比較（鍵長、性能、ライブラリ成熟度）
  - NIST ガイドラインに対する立場（PQC 移行推奨への対応方針）
  - RS256 維持の判断根拠（MVP スコープでの妥当性）
- **依存**: 3-1 の技術スタック選定が確定していること
- **参照先**: requirements.md §セキュリティ, ADR 0001
- **完了条件**: 「なぜ RS256 を維持するか」の判断根拠が ADR として読める。末尾に「反映先: architecture.md §X」を記載する

### 3-5: アーキテクチャ設計

- **作業内容**: ADR の結論を統合し、システム全体のレイヤー構成・通信フロー・責務分担をテキストでまとめる
- **含めるべき内容**:
  - バックエンドのレイヤー構成（Handler → Service → Domain → Repository）
  - フロントエンドの構成（ページ / コンポーネント / API クライアント）
  - 認証フロー（JWT 発行 → 検証 → RLS 設定の流れ）
  - テナント分離の実行フロー
  - 監視・ログの全体方針（ADR 0005 の結論を反映）
  - デプロイパイプライン概要・バックアップ方針の概要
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
