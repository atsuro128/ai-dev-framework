# 再レビュー手順

指摘対応後の再レビューを行う場合は、以下の手順に従う。

## Step 1: 再レビュー対象の確認

**`dev-journal/review-findings/pending-review/`** を確認し、レビュー待ちの指摘一覧を把握する。

## Step 2: 対応内容の確認

各指摘に対して、成果物の修正内容が指摘を解消しているかを確認する。

## Step 3: レビュー結果の処理

- **対応が妥当**: `dev-journal/review-findings/resolved/` へ移動
- **対応が不十分**: 追加コメントを記載し、`dev-journal/review-findings/open/` へ差し戻す

---

## `dev-journal/review-findings/` フォルダ運用ルール

```
dev-journal/review-findings/
├── open/             # 未対応の指摘
├── pending-review/   # 対応済み・レビュー待ち
└── resolved/         # 再レビュー完了・クローズ済み
```
