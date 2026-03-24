# Issue 解決レビュー手順

Issue の解決内容が妥当かを検証するレビュー手順。

対象: `dev-journal/progress-management/issues/pending-review/` にある issue

---

## Step 1: レビュー対象の確認

**`dev-journal/progress-management/issues/pending-review/`** を確認し、レビュー待ちの issue 一覧を把握する。

対象 issue ごとに、以下を特定すること。

- issue が扱う問題の種類（仕様不整合、運用欠落、設計不足、実装不足など）
- 関連 Step
- 修正対象となった成果物
- 下流への影響範囲

## Step 2: 各 Issue の検証

各 issue に対して、以下の観点で検証する。

### 2.1 問題の理解

- issue ファイルの「問題」「影響」セクションを読み、何が問題だったかを理解する
- 「関連ステップ」に記載された成果物を特定する
- その issue が、局所修正で閉じるべきものか、上流判断の修正を伴うものかを確認する

### 2.2 解決内容の妥当性確認

- 「解決内容」セクションに記載された対応が、問題を実際に解消しているか確認する
- 関連する成果物（`dev-journal/deliverables/docs/` 配下、コード、設定ファイルなど）を読み、修正が反映されているか確認する
- 修正が新たな矛盾・不整合を生んでいないか確認する
- issue の原因となった未決事項や責務不明確さが残っていないか確認する

### 2.3 上流・下流への波及確認

- 修正が上流資料との整合性を維持しているか確認する（上流資料マッピングは `review-procedure.md` の 1.2 を参照）
- 同一ステップ内の他の成果物と矛盾が生じていないか確認する
- 下流工程の担当者が、追加の解釈なしで作業を進められる状態になったか確認する
- 関連する review findings がある場合、解決内容と整合しているか確認する

## Step 3: レビュー結果の処理

- **解決が妥当**: `dev-journal/progress-management/issues/resolved/` へ移動
- **解決が不十分**: issue ファイルに追加コメントを記載し、`dev-journal/progress-management/issues/open/` へ差し戻す

差し戻し時は、少なくとも以下を記載すること。

- まだ解消されていない問題
- 追加で修正すべき成果物
- 上流修正が必要かどうか
- そのまま進めた場合にどの工程が困るか

---

## `dev-journal/progress-management/issues/` フォルダ運用ルール

```
dev-journal/progress-management/issues/
├── open/             # 未対応・対応中の issue
├── pending-review/   # 解決済み・レビュー待ち
└── resolved/         # レビュー完了・クローズ済み
```
