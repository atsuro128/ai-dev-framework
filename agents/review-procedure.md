# 初回レビュー手順

## Step 1: 対象成果物と上流資料の確認

### 1.1 対象成果物

まず、対象プロジェクトの作業分解ファイル（`ai-dev-framework/guide/work-breakdown/pre-step-discovery.md`, `ai-dev-framework/guide/work-breakdown/step*.md` など、当該プロジェクトで採用している work-breakdown）を確認する。

レビューでは、以下を **対象 Step の正本** として扱うこと。

- 成果物
- 完了条件
- レビュー観点
- 依存関係
- 並列着手条件や固定事項

`ai-dev-framework/agents/` にある本手順は**汎用のレビュー手順**であり、Step 名・成果物構成・完了条件の詳細は各プロジェクト側定義を優先する。
レビュー対象の上流資料は、対象 Step の work-breakdown（`ai-dev-framework/guide/work-breakdown/step*.md`）の「上流成果物（入力）」セクションを参照すること。実装コードのレビュー時は `.claude/rules/implementation-refs.md` も参照すること。最終判定の正本は常に work-breakdown とする。

| Step | 内容 | 主な対象ディレクトリ |
|------|------|------------------|
| Pre-Step | 構想整理・前提調査 | `dev-journal/deliverables/docs/pre_step/` |
| 0 | 事前準備 | `dev-journal/deliverables/docs/`（00_goals, 01_glossary, 02_scope） |
| 1 | 要件定義 | `dev-journal/deliverables/docs/10_requirements/` |
| 2 | ドメイン設計 | `dev-journal/deliverables/docs/20_domain/` |
| 3 | アーキテクチャ設計 | `dev-journal/deliverables/docs/30_arch/` |
| 4 | 基本設計 | `dev-journal/deliverables/docs/40_basic_design/` |
| 5 | 詳細設計 | `dev-journal/deliverables/docs/50_detail_design/` |
| 6 | テスト設計 | `dev-journal/deliverables/docs/60_test/` |
| 7 以降 | 実装系 Step | プロジェクトのアプリケーションコード、テストコード、CI/CD 設定、運用設定など |

> Step 数・名称・分割はプロジェクトごとに異なってよい。上表は典型例であり、実際の判定は対象プロジェクトの work-breakdown に従うこと。

### 1.2 上流資料の確認（必須）

レビュー対象の成果物を評価する前に、**上流ステップの成果物を読み込む**こと。
成果物が上流の定義を正しく反映しているか（トレーサビリティ）を確認するために必要。

| レビュー対象 Step | 読み込む上流資料 |
|-----------------|---------------|
| Pre-Step（構想整理・前提調査） | なし（最上流） |
| 0（事前準備） | なし（最上流） |
| 1（要件定義） | `docs/00_goals.md`, `docs/01_glossary.md`, `docs/02_scope.md` |
| 2（ドメイン設計） | `docs/10_requirements/`（requirements, usecases, policies） |
| 3（アーキテクチャ設計） | `docs/10_requirements/`（非機能要件）, `docs/20_domain/`（不変条件・集約設計） |
| 4（基本設計） | `docs/10_requirements/usecases.md`, `docs/20_domain/state_machine.md`, `docs/30_arch/architecture.md` |
| 5（詳細設計） | `docs/10_requirements/policies.md`, `docs/20_domain/`, `docs/30_arch/`, `docs/40_basic_design/` |
| 6（テスト設計） | `docs/10_requirements/`（要件）, `docs/20_domain/`（不変条件）, `docs/50_detail_design/`（API・DB・認可） |
| 7 以降（実装系） | 直近の設計成果物、テスト方針、対象 Step の直前 Step 成果物 |

実装系 Step では、少なくとも以下を確認する。

- 直近の設計成果物（API、DB、認可、セキュリティ、監視、画面仕様など）
- テスト方針・テストケース
- 対象 Step の work-breakdown に列挙された固定事項・共通契約
- その Step に関連する open issue / review findings

---

## Step 2: レビュー観点

### 共通観点（全ステップ必須）

- [ ] ステップの**完了条件**をすべて満たしているか
- [ ] 用語が `dev-journal/deliverables/docs/01_glossary.md` に準拠しているか
- [ ] MVP スコープ（`dev-journal/deliverables/docs/02_scope.md`）の範囲内か
- [ ] **上流資料との整合性**（上流で定義された要件・ルール・制約が正しく反映されているか）
- [ ] 成果物**内部**の整合性（同一ステップの文書間で矛盾・重複がないか）
- [ ] 意思決定事項に未決のものが残っていないか
- [ ] **下流作業可能性**: 後続担当が追加の解釈なしで作業できる状態か
- [ ] 固定すべき共通契約・責務境界・配置ルールが曖昧なまま残っていないか
- [ ] 既存の issue / review findings と矛盾する変更になっていないか

### ステップ別観点

該当 Step の work-breakdown ファイルにある「レビュー観点」セクションを参照すること。

対象プロジェクトの Step 一覧・ファイル名・分割方法をこの手順に複製しないこと。
レビュー時は、対象プロジェクトで現在有効な work-breakdown を直接参照し、その定義を正本として扱う。

### 判定基準

レビューの最終判定は、個々の指摘件数ではなく、**下流工程が曖昧さや矛盾なく進められるか**で判断する。

- `PASS`: 下流が問題なく進められる
- `FIX`: 修正すれば解消できる問題がある
- `ESCALATE`: 上流修正や方針判断が必要で、その場で閉じられない
- `PASS with NOTE`: 改善余地はあるが、下流には影響しない

重大な未確定事項、責務境界の曖昧さ、共通契約の未固定がある場合は `FIX` または `ESCALATE` とする。

---

## Step 3: 指摘の起票

レビュー指摘は `dev-journal/review-findings/` で管理する（issue とは別管理）。

- **1 指摘 = 1 ファイル**: `dev-journal/review-findings/open/NNN-kebab-case.md` を作成
- テンプレート: `ai-dev-framework/templates/review-finding-template.md` に従うこと
- 番号体系は `dev-journal/review-findings/` 内（`open/`・`pending-review/`・`resolved/` 横断）で一意の連番

> 指摘のうち、独立した設計判断が必要で対応が大きいものは issue に昇格させる。
昇格の判断はユーザーに確認すること。

各指摘には少なくとも以下を明記すること。

- 何が問題か
- どの上流定義・完了条件・レビュー観点に反しているか
- 下流にどんな支障が出るか
- 修正で閉じるべきか、issue 化すべきか
