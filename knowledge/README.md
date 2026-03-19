# Knowledge Base

セッション振り返り（`/retrospective`）で蓄積される学びの記録。
自己改善（`/self-review`）でルール化の入力として使用する。

## ファイル命名規則

```
YYYY-MM-DD.md       — 1セッション1ファイル（日付単位）
```

## ディレクトリ構成

```
knowledge/
├── README.md
├── archived/       — ルール化対応済みのエントリ
└── YYYY-MM-DD.md   — 未対応エントリ（トップレベル）
```

## ライフサイクル

1. `/retrospective` がトップレベルにエントリを作成
2. `/self-review` が未対応エントリを分析しルール化
3. 全項目が対応済みになったエントリは `archived/` に移動
