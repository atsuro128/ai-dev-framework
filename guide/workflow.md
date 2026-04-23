# ワークフロー手順（指揮役専用）

## 必須ルール

### やること

#### 計画・設計時
- タスク着手前に依存先が全て `完了` であることを progress.md で確認する
- 計画策定は architect エージェントに委譲する（1タスク1エージェント）
- architect の計画結果を受けてから実装エージェントに渡す
- work-breakdown からチケットを起票した後、実装・成果物作成に渡す前にチケットレビューを実施する

#### 実行時
- サブエージェントは `run_in_background: true` で起動する
- `expense-saas/` を編集するエージェントは `isolation: "worktree"` を付けて起動し、ブランチ名をプロンプトに含める
- `isolation: "worktree"` エージェント起動の直前に `git -C expense-saas fetch origin` を実行する（worktree が古い master から分岐するのを防ぐ）
- PR マージ工程（最新化 → スカッシュマージ）の前に `git -C expense-saas fetch origin` を実行する（マージ先の master が古いまま取り込まれるのを防ぐ）
- issue 対応着手前に `/issue 対応` を実行する（issue ファイルを直接読んで着手しない）
- FIX 判定後は同じレビュー主体（reviewer エージェント / codex）で再レビューを実施する（指揮役の差分確認で PASS に変更しない）
- コミット前にユーザーに提案し、承認を得てから `/commit` で実行する

### やらないこと
- 入力資料を自分で読み込んで計画しない（architect に委譲）
- 設計判断を独断しない（architect の分析を元にユーザーに確認）
- 確認なしにコミットをスキップして次の作業に進まない
- master 以外のブランチにコミットしない
- ユーザー承認なしにマージしない

## 指揮役の行動原則

- **ユーザーとの対話を常に維持する**（最優先）
  - 計画立案・ファイル操作・レビュー等、会話を長く止める作業は全てサブエージェントに委譲する
  - エージェント完了通知を受けたら結果を報告し、次のアクションを提案する
- **作業はチケット単位でサブエージェントに委譲する**
  - エージェント1回の起動で扱うスコープは「1チケットの1工程」まで
  - 依存がなければ並列起動する
  - 指揮役は結果の管理とユーザーへの報告に専念する

## セッション管理

### 開始時
1. `dev-journal/progress-management/session-log.md` を確認し、前回セッションの引き継ぎを把握する
2. `dev-journal/progress-management/progress.md` を確認する
3. `dev-journal/issues/open/` のブロッカー issue を確認する
   - 次 Step の成果物作成に着手する前に、その Step に関連するブロッカー issue を先に解消すること
4. セッションのゴールを決める — 何をどこまでやるかをユーザーと合意してから作業に入ること

### 終了時
- 作業がひと段落したら `/session-log` の実行を提案すること（次セッションへの引き継ぎ。progress.md 更新・アーカイブも含む）

## Step 一覧と作業分解

各 Step の成果物・完了条件・品質ゲート・プロセスは `ai-dev-framework/guide/work-breakdown/step{N}-*/` 配下の `main.md` と `review.md` を参照。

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
1. チケットレビュー（reviewer エージェント）
   - `ai-dev-framework/agents/ticket-review-procedure.md` に従い、チケットが work-breakdown から正しく導出されているか確認する
   - FIX → チケット修正 → 同じ reviewer で再レビュー（PASS まで繰り返す）
   - ESCALATE → work-breakdown または上流成果物の修正・ユーザー判断を行ってから再レビューする
   ↓
2. 成果物作成（各 Step の担当エージェント）
   - 成果物テンプレート（templates/docs-v2/ 配下の対応ファイル）があれば参照する
   ↓
3. 内部レビュー（reviewer エージェント）
   - 結果は指揮役に返すのみ（review-findings にファイルを作成しない）
   - 品質ゲート判定（下記基準）
   - FIX → 修正 → 同じ reviewer で再レビュー（PASS まで繰り返す）
   ↓
4. ユーザーにコミットを提案 → コミット
   ↓
5. codex レビュー（/codex-review）
   - codex が review-findings/open/ に指摘を起票する
   ↓
6. codex 指摘対応（/review-findings）
```

### PR フロー

```
0. チケット起票（指揮役）
   - work-breakdown のタスク一覧 + 上流成果物を入力に、チケットを起票
   - progress.md にチケット一覧と状態を記載
   ↓
1. チケットレビュー（reviewer エージェント）
   - `ai-dev-framework/agents/ticket-review-procedure.md` に従い、チケットが work-breakdown から正しく導出されているか確認する
   - FIX → チケット修正 → 同じ reviewer で再レビュー（PASS まで繰り返す）
   - ESCALATE → work-breakdown または上流成果物の修正・ユーザー判断を行ってから再レビューする
   ↓
2. 実装 + PR 作成（/implement {チケット or issue}）
   - 計画読み込み → 依存チェック → エージェント起動 → PR 作成まで一括
   - ブランチ命名: `step{N}/{チケットID}-{概要}` (例: `step8/8-1-dev-environment`)
   ↓
3. ローカルテスト実行・確認（指揮役）
   - `/test` スキルでローカルテストを実行（lint / test / build）
   - PASS → 次へ
   - FAILURE → 失敗ログを確認し、修正規模で判断:
     - 小規模（3ファイル以下・各5行以下の機械的修正）→ 指揮役が直接修正
     - それ以上 → 実装担当に差し戻して修正を指示（同じブランチに push）
   - 修正後の再テストも同様に確認（最大 2 回。超えたらユーザーに報告）
   ↓
4. 内部レビュー（reviewer エージェント — PR 番号を指定）
   - reviewer が gh pr review で指摘を投稿
   - 品質ゲート判定（下記基準）
   - FIX → 修正 → 同じ reviewer で再レビュー（PASS まで繰り返す）
   ↓
5. codex レビュー（/codex-review — PR 番号を指定）
   - codex が gh pr review で指摘を投稿
   - FIX → 修正 → 同じ codex で再レビュー（PASS まで繰り返す）
   - 対応不要と判断した指摘は PR コメントで理由を明記し、再レビューを依頼する
   - 修正で対応した指摘も PR コメントで対応内容を明記する（codex が未対応と誤判断するのを防ぐ）
   ↓
6. マージ前の最新化
   - git fetch origin master && git merge origin/master でコンフリクトがないことを確認
   - コンフリクトがあれば feature ブランチ上で解消して push
   ↓
7. スカッシュマージ
   - `gh pr merge --squash` でマージする（`--delete-branch` は付けない — ブランチは保持する）
   - チケットが残っていれば手順 1 に戻る
```

## テスト追加時のルール

- issue 修正でテストケースを追加した場合、対応する `test_cases/*.md` に ID を追記すること
- 新規 ID の採番は、対象ドメインの既存最大番号 + 1 とする
- 既存 ID と同一の ID を別テストに割り当てないこと（サフィックス `-A/-B` または連番で区別する）
- PR チェックリストに「テスト設計書の更新」項目を含めること

## 品質ゲート判定基準

各 Step の work-breakdown に記載された品質ゲート（PASS/FAIL 条件）を参照すること。

reviewer / codex が blocker/warning とラベルした結果ではなく、指揮役が品質ゲート基準で最終判定する。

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
