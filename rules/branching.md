# ブランチ戦略

## 適用範囲

Step 4+5 以降の並列タスク実行に適用する。

## ブランチモデル（3 階層）

```
main
  └── step4-5/wave-1          (Wave ブランチ)
        ├── task/4+5-A         (タスクブランチ)
        ├── task/4+5-B
        └── task/4+5-H
```

| 階層 | 命名規則 | 用途 | ライフサイクル |
|------|---------|------|--------------|
| main | `main` | 安定版。レビュー済み成果物のみ | 常時存在 |
| Wave ブランチ | `step{N}/wave-{M}` | Wave 内タスクの統合先 | Wave 開始時に作成 → main マージ後に削除 |
| タスクブランチ | `task/{タスクID}` | 個別タスクの作業場所 | タスク着手時に作成 → Wave ブランチマージ後に削除 |

## 運用手順

### タスク着手時

```bash
# Wave ブランチが未作成なら作成
git checkout main
git checkout -b step4-5/wave-1

# タスクブランチを作成
git checkout step4-5/wave-1
git checkout -b task/4+5-A
```

### タスク完了時

```bash
# Wave ブランチにマージ
git checkout step4-5/wave-1
git merge task/4+5-A
git branch -d task/4+5-A
```

### Wave 完了時（全タスクが Wave ブランチにマージ済み）

```bash
# main にマージ
git checkout main
git merge step4-5/wave-1
git branch -d step4-5/wave-1
```

## コンフリクト解決方針

### 同一 Wave 内のコンフリクト

同一 Wave 内の複数タスクが同じファイルを編集する場合（例: `openapi.yaml`）：

1. 先にマージしたタスクが優先
2. 後続タスクは Wave ブランチの最新を取り込んでからマージ

```bash
# 後続タスクのコンフリクト解決
git checkout task/4+5-B
git merge step4-5/wave-1    # 先にマージされた 4+5-A の変更を取り込む
# コンフリクトがあれば手動解決
git checkout step4-5/wave-1
git merge task/4+5-B
```

### Wave 間のコンフリクト

前 Wave の成果物が後 Wave の前提となるため、Wave は順次実行する。Wave ブランチが main にマージされてから次の Wave ブランチを作成する。

## 制約

- タスクブランチでの作業は、タスクファイル（`dev-journal/progress-management/tasks/`）に定義された出力ファイルのみ編集する
- Wave ブランチへの直接コミットは禁止（必ずタスクブランチ経由）
- main への直接コミットは運用基盤の変更（ルール・テンプレート等）のみ許可

---

## 残課題（ops-032 より）

以下は本ルールのスコープ外。対応時期が来たら別途定義する。

- **CI/CD パイプライン設計**: ステージ構成、トリガー条件、ブランチ保護ルール、マージ前チェック → Step 7 Phase 1 で対応
- **Dev Container 複数インスタンス対応**: ポート競合回避、DB 分離 → エージェントチーム設計時に対応
