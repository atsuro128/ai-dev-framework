# codex レビュー依頼ルール

## 概要

Step 成果物の作成・コミット完了後、Claude Code が codex CLI を使って自動的にレビューを依頼する。

## トリガー条件

以下の **すべて** を満たした時に、codex レビューを実行する:

1. Step の成果物（`dev-journal/deliverables/docs/` 配下）を新規作成または更新した
2. 【root-project 整備】の対象ファイルも作成・更新した
3. 上記を全て該当リポジトリにコミットした

## 実行手順

### 1. コマンド

```bash
codex exec "Step N（ステップ名）の初回レビューを実施してください" --full-auto
```

- `N` は対象ステップ番号に置き換える
- 作業ディレクトリは `root-project/` であること（AGENTS.md を認識させるため）

### 2. Claude Code からの実行方法

```bash
codex exec "Step 2（ドメイン設計）の初回レビューを実施してください" --full-auto
```

- 作業ディレクトリが `root-project/` であることを前提とする
- Bash ツールの `run_in_background: true` で実行する（長時間かかるため）
- 完了通知を受け取ったら、`dev-journal/review-findings/open/` に指摘が起票されているか確認する

### 3. 再レビュー依頼

指摘対応後の再レビュー:

```bash
codex exec "Step N の再レビューを実施してください" --full-auto
```

## 実行後の対応

1. codex がレビュー完了したら、`dev-journal/review-findings/open/` の指摘を確認
2. 指摘がある場合: 成果物を修正し、指摘ファイルを `pending-review/` に移動してコミット
3. 再レビューを依頼（上記コマンド）
4. 指摘が全て `resolved/` になったら、`progress.md` のステータスを「完了」に更新

## progress.md ステータスとの対応

| タイミング | progress.md ステータス |
|-----------|---------------------|
| codex exec 実行前 | 進行中（成果物作成） |
| codex exec 実行後 | レビュー待ち |
| 指摘対応中 | 指摘対応中 |
| 全指摘 resolved | 完了 |
