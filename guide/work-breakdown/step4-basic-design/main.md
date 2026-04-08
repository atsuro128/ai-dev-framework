# Step 4: 基本設計（画面・画面遷移・UX） — 作業分解

## 目的

画面一覧と画面遷移を確定する。「何の画面が必要か」を全体俯瞰レベルで決め、Step 5 の機能別詳細設計の土台を作る。

この Step で決めるのは、次の 2 点である。

- どの画面が必要か（画面ID・画面責務・対応ユースケース）
- 画面間をどう遷移するか（認証状態・ロール別の遷移制御）

## この Step で決めること

- 全画面の一覧（画面ID・画面名・目的・対応ロール・対応ユースケース）
- 画面IDの命名規則
- 共通 UI パターン（ヘッダー、ナビゲーション、エラー表示、ローディング、確認ダイアログ）
- 画面遷移図（Mermaid）
- ロール別の遷移パス
- 未認証/認証済みの遷移制御

## 上流成果物（入力）

[`review.md`](review.md) を参照。

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| 画面一覧 | `deliverables/docs/40_basic_design/screens.md` |
| 画面遷移図 | `deliverables/docs/40_basic_design/ui_flow.md` |

## 各成果物の責務

### screens.md

- 目的:
  - 全画面の一覧・画面責務・対応ユースケースの正本とする
- 含めるべき内容:
  - 全画面の一覧（画面ID・画面名・目的・主要表示項目・対応ロール）
  - 画面IDの命名規則
  - 共通 UI パターン（ヘッダー、ナビゲーション、エラー表示、ローディング、確認ダイアログ）
  - 画面と UC-ID の対応表
- 含めない内容:
  - 入力項目詳細、バリデーション詳細 — Step 5 の `screens/*.md` に委譲
  - API 入出力 — Step 5 の `openapi.yaml` に委譲
  - 例外時の細かな UI 挙動 — Step 5 の `screens/*.md` に委譲
  - MUI テーマや UI コンポーネント利用方針 — Step 5 の `ui-guidelines.md` に委譲

粒度は粗めでよい。各画面の詳細仕様は Step 5 で画面単位に `screens/*.md` として分割定義する。

### ui_flow.md

- 目的:
  - 画面遷移・認証状態による遷移制御の正本とする
- 含めるべき内容:
  - 画面遷移図（Mermaid）
  - ロール別の遷移パス
  - 未認証/認証済みの遷移制御
  - ログアウト遷移
- 含めない内容:
  - 画面内の操作フロー（フォームの送信手順等）— Step 5 の `screens/*.md` に委譲
  - API 呼び出し順序 — Step 5 の `openapi.yaml` に委譲

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| 画面ID・画面責務 | `screens.md` | `ui_flow.md`, Step 5 の `screens/*.md` |
| UC-ID との画面対応 | `screens.md` | Step 5 の `screens/*.md`, テスト文書 |
| 画面遷移 | `ui_flow.md` | Step 5 の `screens/*.md`, テスト文書 |
| 認証状態による遷移制御 | `ui_flow.md` | Step 5 の `security.md`, テスト文書 |

## トレーサビリティ要件

- `screens.md` の全画面に画面IDを付与する
- `screens.md` の各画面に対応する UC-ID を記載する
- `ui_flow.md` の遷移図は `screens.md` の画面IDを使用する
- Step 5 の `screens/*.md` は、対応する画面IDと UC-ID を冒頭に記載する

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 4-1 | 画面一覧の定義 | usecases.md, requirements.md, policies.md, architecture.md | `screens.md` | - | Yes | 未着手 |
| 4-2 | 画面遷移図の作成 | usecases.md, policies.md, 4-1 | `ui_flow.md` | 4-1 | Yes | 未着手 |
| 4-3 | Step 4 横断レビュー | `screens.md`, `ui_flow.md` | レビュー完了状態 | 4-1, 4-2 | No | 未着手 |
