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

## 上流入力

| 成果物 | パス | 用途 |
|--------|------|------|
| ユースケース | `deliverables/docs/10_requirements/usecases.md` | 画面に割り当てる UC-ID |
| 要件定義 | `deliverables/docs/10_requirements/requirements.md` | 機能要求・非機能要求 |
| ポリシー定義 | `deliverables/docs/10_requirements/policies.md` | RBAC・状態遷移ルール |
| アーキテクチャ | `deliverables/docs/30_arch/architecture.md` | フロントエンド構成、ページ対応表 |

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

## Step 5 への受け渡し契約

Step 5 は screens.md の画面一覧をもとに、画面単位の詳細仕様を `screens/<画面ID>.md` として分割定義する。

- Step 5 へ渡すもの:
  - 全画面の画面ID一覧（Step 5 が詳細仕様ファイルを1画面1ファイルで作成する単位）
  - 各画面に対応する UC-ID（Step 5 が詳細仕様の範囲を確定する根拠）
  - 画面遷移の全体像（Step 5 が各画面の「前後の遷移」を記述する根拠）
  - 認証・ロール制御の概要（Step 5 が各画面のアクセス制御を記述する根拠）

## プロセス

```
Lead
 1. basic-designer を起動: screens.md + ui_flow.md を作成
    入力: usecases.md, requirements.md, policies.md, architecture.md
    出力: 40_basic_design/screens.md, 40_basic_design/ui_flow.md
    粒度: 画面一覧レベルの俯瞰。入力項目・バリデーション等の詳細は Step 5
 2. design-unit-reviewer を起動: 成果物レビュー
    チェック: 上流成果物との整合性、全 UC-ID の画面カバー率、ロール別遷移パスの網羅性
 3. 品質ゲート判定（.claude/rules/workflow.md 基準）
 4. ユーザーにコミット確認を依頼
```

## 完了条件

- 主要画面（申請、承認キュー、管理画面）が揃っている
- 全 MVP ユースケース（UC-ID）に対応する画面が screens.md に定義されている
- 権限で操作可否が変わる点が明記されている
- 画面遷移図がある
- Step 5 の担当者が、画面IDをもとに迷わず詳細仕様ファイルを作成できる状態になっている

## 品質ゲート

- PASS 条件:
  - Step 5 が screens.md の画面ID一覧をもとに、詳細仕様ファイル（`screens/*.md`）の作成単位を一意に決定できる
  - Step 5 が ui_flow.md の遷移図をもとに、各画面の前後遷移を一意に記述できる
  - Step 6 で UC-ID → 画面ID → 詳細仕様の追跡線を引ける
- FAIL 条件:
  - usecases.md の MVP ユースケースに対応する画面が screens.md に存在しない
  - ui_flow.md の遷移先が screens.md に定義されていない（孤立遷移）
  - 画面IDが未付与のまま残っている

## レビュー観点

成果物内の「品質チェック」は作成者のセルフチェック。以下は reviewer が検証する観点。

### 1. 上流整合性（Step 1・Step 3 との整合）

- `usecases.md` の全 MVP ユースケース（UC-ID）に対応する画面が `screens.md` に定義されているか（カバー率 100%）
- `policies.md` の RBAC が画面アクセス制御・操作ボタン表示に反映されているか
- `policies.md` の全状態遷移が画面遷移図に表現されているか（提出・承認・却下・再申請・支払完了）
- `requirements.md` のロール定義と、サイドナビ・画面のロール別表示制御が一致しているか
- `architecture.md` のフロントエンド構成・ページ対応表と `screens.md` の画面一覧が整合しているか

### 2. 内部整合性（Step 4 成果物間）

- `screens.md` の全画面IDが `ui_flow.md` の遷移図に登場しているか
- `ui_flow.md` の遷移先画面が `screens.md` に定義されているか（孤立画面・未定義画面がないか）
- ログアウト遷移が定義されているか

### 3. 完全性

- 共通 UI パターン（ヘッダー、ナビゲーション、エラー表示、ローディング、確認ダイアログ）が定義されているか
- 画面IDの命名規則が定義されており、全画面に適用されているか
- ロール別の遷移パスが全ロール分定義されているか
- 未認証/認証済みの遷移制御が定義されているか
- screens.md の各画面に UC-ID の対応が記載されているか

### 4. 用語準拠

- 画面名・ボタン名・ラベルが `glossary.md` の操作用語に従っているか

### 5. スコープ準拠

- Phase 3 固有の画面（メンバー管理・招待・通知一覧等）が MVP 画面一覧に混入していないか

### 6. 下流作業可能性

- Step 5 の作業者が、各画面IDをもとに「どの画面の詳細仕様を書けばよいか」を迷わず判断できるか
- 画面一覧の粒度が「1画面 = 1機能別詳細仕様ファイル（`screens/<画面ID>.md`）」の原則に合致しているか
- Step 6 の作業者が、UC-ID → 画面ID の対応をもとにテストケースを導出できるか

## 次 Step への受け渡し契約

- Step 5 へ渡すもの:
  - 全画面の画面ID一覧（`screens.md`）
  - 画面と UC-ID の対応表（`screens.md`）
  - 画面遷移の全体像（`ui_flow.md`）
  - 認証状態・ロール別の遷移制御（`ui_flow.md`）

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 4-1 | 画面一覧の定義 | usecases.md, requirements.md, policies.md, architecture.md | `screens.md` | - | Yes | 未着手 |
| 4-2 | 画面遷移図の作成 | usecases.md, policies.md, 4-1 | `ui_flow.md` | 4-1 | Yes | 未着手 |
| 4-3 | Step 4 横断レビュー | `screens.md`, `ui_flow.md` | レビュー完了状態 | 4-1, 4-2 | No | 未着手 |
