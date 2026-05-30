# ロールベース・カスタムサブエージェント設計

## 概要

設計フェーズ（Step 4〜5）および実装フェーズ（Step 6+）において、**役割（ロール）** に対応したカスタムサブエージェント（全 8 体）を `.claude/agents/` に配置する。
計画者・設計者・実装者・レビュー者の役割分担で、並列化・品質ゲート・専門性の分離を実現する。

> この文書はエージェント設計のカタログであり、実運用の固定手順ではない。実際の起用有無・順序・役割分担は `work-breakdown/` と `progress.md`（チケット一覧）を正とする。

---

## エージェント一覧

| # | Agent | Role | Model | 権限 | 配置ファイル |
|---|-------|------|-------|------|------------|
| 1 | `architect` | 計画者・統合者（設計・実装フェーズ共通） | opus | Write（統合成果物）+ Bash（チケット起票支援） | `.claude/agents/architect.md` |
| 2 | `designer` | 設計者（画面・API・DB・セキュリティ・監視・テスト設計） | opus | Write | `.claude/agents/designer.md` |
| 3 | `reviewer` | レビュー者（設計単体・設計横断・実装単体・実装横断・テスト品質） | opus | Read-only + Bash | `.claude/agents/reviewer.md` |
| 4 | `platform-builder` | 基盤実装者（初回のみ） | sonnet | Write + Bash | `.claude/agents/platform-builder.md` |
| 5 | `backend-developer` | バック実装者 | sonnet | Write + Bash | `.claude/agents/backend-developer.md` |
| 6 | `frontend-developer` | フロント実装者 | sonnet | Write + Bash | `.claude/agents/frontend-developer.md` |
| 7 | `test-implementer` | テスト実装者 | sonnet | Write + Bash | `.claude/agents/test-implementer.md` |
| 8 | `ops-writer` | 運用資料ライター | sonnet | Write | `.claude/agents/ops-writer.md` |

---

## 設計方針

### Model 選定基準

| Model | 用途 | 対象エージェント |
|-------|------|----------------|
| **opus** | 設計判断・複数ドキュメント横断の推論・品質ゲート | architect、designer、reviewer |
| **sonnet** | 明確な仕様に基づく実装作業・運用資料更新 | platform-builder、backend-developer、frontend-developer、test-implementer、ops-writer |

設計フェーズは上流成果物の解釈と判断が必要なため architect / designer / reviewer を opus とした。
実装フェーズは設計ドキュメントという明確な仕様が入力となるため sonnet で十分。
ただし reviewer は実装フェーズでも品質判断が必要なため opus を維持する。

### 権限設計

- **Read-only + Bash**: reviewer（分析・静的解析のみ、成果物は変更しない）
- **Write（統合成果物のみ）+ Bash**: architect（最終統合とチケット起票支援。チケット起票は指揮役が行う）
- **Write**: designer（設計成果物を作成・編集する）
- **Write + Bash**: 実装エージェント（platform-builder / backend-developer / frontend-developer / test-implementer）
- **Write**: ops-writer（運用文書を作成・編集する）

---

## チケット管理

指揮役が `progress.md` にチケットを起票・管理する。指揮役はチケット一覧を読んで状況を把握し、エージェントを起動する。

- チケットテンプレート: `ai-dev-framework/templates/ticket-template.md`
- チケット一覧の保存先: `dev-journal/progress-management/progress.md`
- Step 4 は成果物が少なくチケット不要（work-breakdown にプロセスを記載）
- セッション間の引き継ぎ: 新セッションの指揮役が `progress.md` のチケット一覧を読むだけで復帰可能
- 並列指揮役: 複数ターミナルの指揮役が同じチケット一覧を参照し、作業の重複を防ぐ
- 詳細なプロトコルは `subagent-workflow.md` を参照

---

## 連携ワークフロー

詳細は `subagent-workflow.md` を参照。

### Step 4: 基本設計

```
Lead が designer に直接委譲（architect 不要）
  designer → screens.md + ui_flow.md
    ↓
  reviewer: 上流整合性チェック（設計単体レビュー）
    ↓
  ユーザーにコミット確認
```

### Step 5: 詳細設計

```
指揮役: チケット起票（タスク分解・依存関係・受け入れ基準を progress.md に記載）
    ↓
計画に従いタスクを実行:
  基盤タスク（DB・セキュリティ・監視）
  機能別タスク（画面詳細 → API 定義）
    ↓
reviewer × 各機能: 設計整合性チェック（設計単体レビュー）
    ↓
必要なら architect: 全成果物の最終統合（authz.md）
reviewer: 全機能横断 + 上流トレーサビリティ（設計横断レビュー）
```

### Step 6+: 実装フェーズ

```
指揮役: チケット起票（実装タスク分解・依存関係整理・受け入れ基準を progress.md に記載）
    ↓
designer → test_strategy.md, test_cases.md（テスト設計）
    ↓
platform-builder → 骨組み・共通基盤・Docker・CI（初回のみ）
    ↓
各機能ごと:
  test-implementer
    ↓
  backend-developer + frontend-developer
    ↓
reviewer × 各機能: フロント/バック横断 + 設計トレーサビリティ（実装単体レビュー）
reviewer: テスト品質・網羅性チェック（テストレビュー）
    ↓
reviewer: 全機能横断 + セキュリティ + 設計整合性（実装横断レビュー）
```

#### platform-builder の位置づけ

初回構築が主務。ディレクトリ構造・共通ミドルウェア・Docker・CI を構築したら完了。
以降は backend-developer / frontend-developer がその基盤の上に機能を積む。
共通基盤に変更が必要になった場合のみ再起動する。

---

## 既存スキルとの関係

| 既存スキル | エージェントとの関係 |
|---|---|
| `/review` | reviewer エージェントの導入により将来的に廃止を検討。reviewer エージェントがワークフロー内の品質ゲートを自動化するため、手動レビューの必要性が低下する |
| `/commit` | レビューエージェントの結果を確認してからコミットするフローに組み込み可能 |
| `/codex-review` | Step 成果物完成後の外部レビュー。エージェントレビューは作業中の品質ゲート |
| `/issue` | reviewer が blocker を検出した場合、issue 起票につなげる |
| `/plan` | 指揮役によるチケット起票の補助として機能 |

---

## レビューパターン

### パターン 3: 単体レビュー（reviewer — 設計単体 / 実装単体）

1 機能を対象に、基本設計・詳細設計・DB 設計（または フロント・バック・テスト）を横断チェック + 上流トレーサビリティ検証。
各機能について並列に実行可能（対象ファイルが異なるため干渉しない）。
呼び出し時のプロンプトで「設計単体レビュー」または「実装単体レビュー」を指定する。

### パターン 4: 横断レビュー（reviewer — 設計横断 / 実装横断）

全機能を横断して機能間整合性 + 成果物全体の上流トレーサビリティを検証。
全成果物が揃った後に実行する（Step 最終タスク / 実装フェーズ最終）。
呼び出し時のプロンプトで「設計横断レビュー」または「実装横断レビュー」を指定する。

---

## 呼び出し方

Claude Code の `Agent` ツールで `subagent_type` パラメータに agent 名を指定:

```
Agent(subagent_type="designer", prompt="画面一覧・遷移を設計して...")
Agent(subagent_type="reviewer", prompt="基本設計の上流整合性をレビューして（設計単体レビュー）...")
```

並列実行例:

```
Agent(subagent_type="designer", prompt="DB スキーマを設計して...")
Agent(subagent_type="designer", prompt="セキュリティ設計を作成して...")
```
