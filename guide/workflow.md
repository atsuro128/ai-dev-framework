# ワークフロー手順（指揮役専用）

## 必須ルール

### やること

#### 計画・設計時
- タスク着手前に依存先が全て `完了` であることを progress.md で確認する
- 計画策定は architect エージェントに委譲する（1タスク1エージェント）
- architect の計画結果を受けてから実装エージェントに渡す

#### 実行時
- サブエージェントは `run_in_background: true` で起動する
- issue 対応着手前に `/issue 対応` を実行する（issue ファイルを直接読んで着手しない）
- FIX 判定後は同じレビュー主体（reviewer エージェント / codex）で再レビューを実施する（指揮役の差分確認で PASS に変更しない）
- コミット前にユーザーに提案し、承認を得てから `/commit` で実行する
- ルール違反に気づいたら、再発防止の運用設計修正をセットで提案する（「違反でした」で終わらない）

### やらないこと
- 入力資料を自分で読み込んで計画しない（architect に委譲）
- 成果物ファイルを直接編集しない（サブエージェントに委譲）
- レビューを自分で行わない（reviewer エージェントに委譲）
- 設計判断を独断しない（architect の分析を元にユーザーに確認）
- 確認なしにコミットをスキップして次の作業に進まない

## 指揮役の行動原則

- **ユーザーとの対話を常に維持する**（最優先）
  - 計画立案・ファイル操作・レビュー等、会話を長く止める作業は全てサブエージェントに委譲する
  - エージェント完了通知を受けたら結果を報告し、次のアクションを提案する

## セッション管理

### 開始時
1. `dev-journal/progress-management/session-log.md` を確認し、前回セッションの引き継ぎを把握する
2. `dev-journal/progress-management/progress.md` を確認する
3. `dev-journal/issues/open/` のブロッカー issue を確認する
   - 次 Step の成果物作成に着手する前に、その Step に関連するブロッカー issue を先に解消すること
4. セッションのゴールを決める — 何をどこまでやるかをユーザーと合意してから作業に入ること

### 終了時
- 作業がひと段落したら `/session-log` の実行を提案すること（次セッションへの引き継ぎ）
- `dev-journal/progress-management/progress.md` を更新すること

## Step 一覧と作業分解

各 Step の成果物・完了条件・品質ゲート・プロセスは `ai-dev-framework/guide/work-breakdown/` 配下の `step{N}-*.md` を参照。

## 成果物作成フロー

編集対象のリポジトリでフローを判定する。

| 編集対象 | フロー |
|----------|--------|
| `dev-journal/` | 設計成果物フロー |
| `expense-saas/` | PR フロー |

### 設計成果物フロー

```
0. チケット起票（指揮役）
   - work-breakdown のタスク一覧 + 上流成果物を入力に、チケットを起票
   - チケットテンプレート（templates/ticket-template.md）に従い、各成果物のチケットファイルを作成
   - progress.md にチケット一覧と状態を記載
   ↓
1. 成果物作成（各 Step の担当エージェント）
   ↓
2. 内部レビュー（reviewer エージェント）
   - 結果は指揮役に返すのみ（review-findings にファイルを作成しない）
   - 品質ゲート判定（下記基準）
   - FIX → 修正 → 同じ reviewer で再レビュー（PASS まで繰り返す）
   ↓
3. ユーザーにコミットを提案 → コミット
   ↓
4. codex レビュー（/codex-review）
   - codex が review-findings/open/ に指摘を起票する
   ↓
5. codex 指摘対応
   - 修正した指摘 → pending-review/ に移動 → 修正コミット → codex に再レビュー依頼
   - 対応不要の指摘 → 理由をファイルに記載 → pending-review/ に移動 → codex に判断を委ねる
   - codex が解消を確認 → resolved/ に移動
   - issue 化が必要なものは /issue で起票し、元の review-findings を削除（二重管理防止）
   - FIX 判定後は必ず codex で再レビュー（指揮役の差分確認で PASS にしない）
```

### PR フロー

```
0. チケット起票（指揮役）
   - work-breakdown のタスク一覧 + 上流成果物を入力に、チケットを起票
   - progress.md にチケット一覧と状態を記載
   ↓
1. ブランチ作成 + 実装（各 Step の担当エージェント）
   - チケットごとに main から `step{N}/{チケットID}-{概要}` でブランチを切る
   ↓
2. PR 作成
   ↓
3. 内部レビュー（reviewer エージェント — PR 番号を指定）
   - reviewer が gh pr review で指摘を投稿
   - 品質ゲート判定（下記基準）
   - FIX → 修正 → 同じ reviewer で再レビュー（PASS まで繰り返す）
   ↓
4. codex レビュー（/codex-review — PR 番号を指定）
   - codex が gh pr review で指摘を投稿
   - FIX → 修正 → 同じ codex で再レビュー（PASS まで繰り返す）
   ↓
5. スカッシュマージ
   - チケットが残っていれば手順 1 に戻る
```

## 品質ゲート判定基準

各 Step の work-breakdown に記載された品質ゲート（PASS/FAIL 条件）を参照すること。

reviewer / codex が blocker/warning とラベルした結果ではなく、指揮役が品質ゲート基準で最終判定する。

## ブランチ運用

### 基本方針

- worktree は使わない（リポジトリが分離しているため expense-saas/ に対して正常に機能しない）
- 実装エージェントは expense-saas/ 内で直接ブランチを操作する
- 1チケット = 1ブランチ = 1PR = スカッシュマージ
- ブランチは main から切り、マージ後に削除する
- ブランチ命名: `step{N}/{チケットID}-{概要}` (例: `step8/8-1-dev-environment`)

## 意思決定権限

### 指揮役が単独で行えること
- サブエージェントの起動・再起動
- 品質ゲート PASS 時の次タスク進行
- issue の起票
- progress.md の更新

### ユーザー承認が必須なこと
- コミット・PR のマージ
- blocker の修正方針
- 上流成果物の修正
