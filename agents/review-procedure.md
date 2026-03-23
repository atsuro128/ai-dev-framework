# 初回レビュー手順

## Step 1: 対象成果物と上流資料の確認

### 1.1 対象成果物

該当 Step の作業分解ファイル（`dev-journal/guide/work-breakdown/step*.md`）の「成果物」「完了条件」「レビュー観点」を確認する。

| Step | 内容 | 主な対象ディレクトリ |
|------|------|------------------|
| 0 | 事前準備 | `dev-journal/deliverables/docs/`（00_goals, 01_glossary, 02_scope） |
| 1 | 要件定義 | `dev-journal/deliverables/docs/10_requirements/` |
| 2 | ドメイン設計 | `dev-journal/deliverables/docs/20_domain/` |
| 3 | アーキテクチャ設計 | `dev-journal/deliverables/docs/30_arch/` |
| 4 | 基本設計 | `dev-journal/deliverables/docs/40_basic_design/` |
| 5 | 詳細設計 | `dev-journal/deliverables/docs/50_detail_design/` |
| 6 | テスト設計 | `dev-journal/deliverables/docs/60_test/` |
| 7 | 実装・運用 | `expense-saas/` |

### 1.2 上流資料の確認（必須）

レビュー対象の成果物を評価する前に、**上流ステップの成果物を読み込む**こと。
成果物が上流の定義を正しく反映しているか（トレーサビリティ）を確認するために必要。

| レビュー対象 Step | 読み込む上流資料 |
|-----------------|---------------|
| 0（事前準備） | なし（最上流） |
| 1（要件定義） | `docs/00_goals.md`, `docs/01_glossary.md`, `docs/02_scope.md` |
| 2（ドメイン設計） | `docs/10_requirements/`（requirements, workflow, rbac, business-rules） |
| 3（アーキテクチャ設計） | `docs/10_requirements/`（非機能要件）, `docs/20_domain/`（不変条件・集約設計） |
| 4（基本設計） | `docs/10_requirements/usecases.md`, `docs/20_domain/state_machine.md`, `docs/30_arch/architecture.md` |
| 5（詳細設計） | `docs/10_requirements/rbac.md`, `docs/20_domain/`, `docs/30_arch/`, `docs/40_basic_design/` |
| 6（テスト設計） | `docs/10_requirements/`（要件）, `docs/20_domain/`（不変条件）, `docs/50_detail_design/`（API・DB・認可） |
| 7（実装） | `docs/50_detail_design/`（API・DB・認可・セキュリティ）, `docs/60_test/`（テスト方針） |

---

## Step 2: レビュー観点

### 共通観点（全ステップ必須）

- [ ] ステップの**完了条件**をすべて満たしているか
- [ ] 用語が `dev-journal/references/glossary.md` に準拠しているか
- [ ] MVP スコープ（`dev-journal/deliverables/docs/02_scope.md`）の範囲内か
- [ ] **上流資料との整合性**（上流で定義された要件・ルール・制約が正しく反映されているか）
- [ ] 成果物**内部**の整合性（同一ステップの文書間で矛盾・重複がないか）
- [ ] 意思決定事項に未決のものが残っていないか

### ステップ別観点

該当 Step の work-breakdown ファイルにある「レビュー観点」セクションを参照すること。

| Step | work-breakdown |
|------|---------------|
| 0 | `dev-journal/guide/work-breakdown/step0-preparation.md` |
| 1 | `dev-journal/guide/work-breakdown/step1-requirements.md` |
| 2 | `dev-journal/guide/work-breakdown/step2-domain.md` |
| 3 | `dev-journal/guide/work-breakdown/step3-architecture.md` |
| 4 | `dev-journal/guide/work-breakdown/step4-basic-design.md` |
| 5 | `dev-journal/guide/work-breakdown/step5-detail-design.md` |
| 6 | `dev-journal/guide/work-breakdown/step6-testing.md` |
| 7 | `dev-journal/guide/work-breakdown/step7-foundation.md` |
| 8 | `dev-journal/guide/work-breakdown/step8-test-implementation.md` |
| 9 | `dev-journal/guide/work-breakdown/step9-feature-implementation.md` |
| 10 | `dev-journal/guide/work-breakdown/step10-system-test.md` |

---

## Step 3: 指摘の起票

レビュー指摘は `dev-journal/review-findings/` で管理する（issue とは別管理）。

- **1 指摘 = 1 ファイル**: `dev-journal/review-findings/open/NNN-kebab-case.md` を作成
- テンプレート: `ai-dev-framework/templates/review-finding-template.md` に従うこと
- 番号体系は `dev-journal/review-findings/` 内（`open/`・`pending-review/`・`resolved/` 横断）で一意の連番

> 指摘のうち、独立した設計判断が必要で対応が大きいものは issue に昇格させる。
昇格の判断はユーザーに確認すること。
