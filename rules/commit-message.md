# コミット規約

## Git 運用
リポジトリは4つ存在する。
- `root-project/` : メタリポジトリ（CLAUDE.md・.claude/による統括）
- `ai-dev-framework/` : AI駆動開発フレームワーク（ルール・テンプレート・ADR）
- `expense-saas/` : プロダクトコード（public）
- `dev-journal/` : 開発プロセス記録（進捗・日報・ログ）

- ソースコード関連: `expense-saas/` でコミット
- AI運用・ルール関連: `ai-dev-framework/` でコミット
- 進捗・日報・ログ関連: `dev-journal/` でコミット
- メタ設定: `root-project/` でコミット
- コミット対象のリポジトリディレクトリに移動してから git 操作を行うこと
  （マルチリポジトリ構成のため、作業ディレクトリを誤ると別リポジトリにコミットされる可能性がある）

## コミット手順（必ずこの順序で実行）
1. **セッションログ追記**: 今回の作業内容を `dev-journal/logs/YYYY-MM-DD/session-log.md` に追記する（`rules/session-log.md` 参照）
2. **git add**: 変更ファイルとセッションログをステージする
3. **ステージ確認**: `git diff --cached --name-only` で意図したファイルがすべて含まれていることを確認する
4. **git commit**: コミットを実行する
5. **コミット検証**: `git show --stat` でコミット内容を確認する

## 注意事項
- ファイル作成・操作時は絶対パスを使うか、`pwd` で作業ディレクトリを確認してから実行すること（マルチリポジトリ構成での入れ子パス誤りを防ぐ）

## メッセージ形式
- 言語: 日本語
- 形式: Conventional Commits（`feat:`, `fix:`, `chore:` 等）

## 必須フッター
全コミットの末尾に必ず付与する:
`Co-Authored-By: Claude <noreply@anthropic.com>`

## 禁止事項
- `.env` ファイルのコミット
- ユーザー指示なしの `git commit` / `git push`
