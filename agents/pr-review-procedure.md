# PR レビュー手順（初回・再レビュー共通）

## Step 1: 対象 PR とチケットの確認

### 1.0 ブランチ操作の禁止（必須）

`git checkout` / `git switch` 等で main リポジトリのブランチを切り替えてはならない。理由:

- main が PR ブランチに残ると、後続の worktree 作成が誤ったベースから切られる
- 他セッションの作業に影響する

PR のコードを読むには checkout ではなく以下を使うこと:

- `gh pr diff <PR番号>` — 変更 diff
- `gh pr view <PR番号> --json files` — 変更ファイル一覧
- `git show origin/<PRブランチ>:<パス>` — 特定 ref のファイル内容
- `git diff origin/master...origin/<PRブランチ> -- <パス>` — ref 間の diff

レビュー中に一時的に checkout する必要が生じた場合でも、レビュー完了前に必ず master へ戻すこと。

### 1.1 対象 PR

対象 PR の番号・ブランチ名・変更ファイルを `gh pr view <PR番号>` および `gh pr diff <PR番号>` で確認する。

### 1.2 チケットの確認（必須）

対象 PR のブランチ名からチケット ID を特定し、チケットファイルを読む。
チケットの配置先: `dev-journal/progress-management/tickets/`

チケットから以下を把握し、レビューのスコープを確定する。

- **責務**: この PR で実装すべき範囲。「含めない」に記載された機能はレビュースコープ外
- **入力**: 参照すべき上流資料。ここに列挙された資料のみを読む
- **完了条件**: PASS/FAIL の判定基準

---

## Step 2: レビュー観点

### 共通観点（全ステップ必須）

- [ ] ステップの**完了条件**をすべて満たしているか
- [ ] 用語が `dev-journal/deliverables/docs/01_glossary.md` に準拠しているか
- [ ] MVP スコープ（`dev-journal/deliverables/docs/02_scope.md`）の範囲内か
- [ ] **上流資料との整合性**（上流で定義された要件・ルール・制約が正しく反映されているか）
- [ ] 実装**内部**の整合性（同一 PR の変更間で矛盾・重複がないか）
- [ ] 意思決定事項に未決のものが残っていないか
- [ ] 既存の issue と矛盾する変更になっていないか

### ステップ別観点

該当 Step の work-breakdown にあるレビュー観点を参照すること。
パス: `ai-dev-framework/guide/work-breakdown/step{N}-*/review.md` の「レビュー観点」セクション。

### 判定基準

- `APPROVE`: 下流が問題なく進められる
- `REQUEST CHANGES`: 修正すれば解消できる問題がある（blocker 相当）
- `COMMENT`: 改善余地はあるが、マージを止めるほどではない（warning 相当）

---

## Step 3: 指摘の投稿

指摘は `gh pr review` で PR に直接コメントとして投稿する（`review-findings/open/` には書かない）。

### コメントの投稿（個別指摘）

```bash
gh pr review <PR番号> --comment --body "..."
```

各指摘には以下を明記すること。

- 何が問題か
- どの上流定義・完了条件・レビュー観点に反しているか
- 修正方針（具体的であるほど良い）

### 最終判定の投稿

指摘がない場合（APPROVE）:

```bash
gh pr review <PR番号> --approve --body "..."
```

修正が必要な場合（REQUEST CHANGES）:

```bash
gh pr review <PR番号> --request-changes --body "..."
```

指摘はあるがマージを止めない場合（COMMENT）:

```bash
gh pr review <PR番号> --comment --body "..."
```

---

## 再レビュー（指摘対応後）

指摘対応後の再レビューでは、Step 1〜2 に加えて以下の手順に従う。

### 前回指摘の取得

前回の自分のレビューコメントを取得し、指摘一覧を把握する。

```bash
gh api repos/{owner}/{repo}/pulls/<PR番号>/reviews --jq '.[] | select(.state != "APPROVED") | {id, body}'
```

### PR コメントでの回答確認

指摘に対して PR コメントで「対応不要」と回答されている場合がある。前回指摘の取得と合わせて、全レビューコメントを時系列で確認すること。

```bash
gh api repos/{owner}/{repo}/pulls/<PR番号>/reviews --jq '.[] | {id, submitted_at, body}'
```

対応不要と回答された指摘については、回答の理由が妥当かを判断する。

- **妥当**: その指摘は解消済みとして扱い、再指摘しない
- **不十分**: 回答の不備を具体的に指摘し、再度 REQUEST CHANGES とする

### 対応確認

最新コミットのコードを確認し、前回の各指摘が解消されているかを判定する。

```bash
git -C <リポジトリ> fetch origin <ブランチ名>
git -C <リポジトリ> diff <前回レビュー時のコミット>..<最新コミット>
```

各指摘について以下を確認する。

- 指摘で問題とされた事象が解消されたか（コード修正 or PR コメントでの妥当な回答）
- 修正内容が上流の設計意図から逸脱していないか
- 修正により新たな問題が生じていないか

### 判定の投稿

- 全指摘が解消（修正 or 妥当な回答）: `APPROVE` を投稿
- 未解消の指摘あり: 未解消の指摘のみを記載した `REQUEST CHANGES` を投稿（解消済みの指摘を繰り返さない）
- 新たな問題を発見: 新規指摘として追記
