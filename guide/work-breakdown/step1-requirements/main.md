# Step 1: 要件定義（作るものと守る制約を固定する） — 作業分解

## 目的

業務理解を、下流工程が追加解釈なしで使える要件・ユースケース・ポリシーに変換する。

この Step で決めるのは、次の 3 点である。

- 何を作るか
- 誰がどう使うか
- 何が許可され、何が禁止され、何を満たすべきか

## この Step で決めること

- 機能要求と非機能要求
- アクターごとのユースケース
- 業務ルール、RBAC、状態遷移ルール、エラー使い分け方針
- MVP / 将来対応 / 対象外の切り分け
- 要件ID とルールID の運用方針

## 上流成果物（入力）

[`review.md`](review.md) を参照。

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| 機能要求・非機能要求 | `deliverables/docs/10_requirements/requirements.md` |
| ユースケース | `deliverables/docs/10_requirements/usecases.md` |
| ポリシー定義 | `deliverables/docs/10_requirements/policies.md` |

## 各成果物の責務

### requirements.md

- 目的:
  - システムが満たすべき機能要求・非機能要求を定義する
- 含めるべき内容:
  - 要件 ID
  - 機能要求
  - 非機能要求
  - 主要入力/出力要求
  - MVP 対象と将来対応の切り分け
- 含めない内容:
  - 業務ルールの詳細
  - 状態遷移の詳細
  - 認可・認証の実装方式

### usecases.md

- 目的:
  - アクターごとの操作シナリオを定義する
- 含めるべき内容:
  - UC-ID
  - アクター一覧
  - 正常系・代替系・例外系
  - 事前条件・事後条件
  - 関連要件ID
- 含めない内容:
  - API 詳細
  - DB 設計
  - 認可実装方式

### policies.md

- 目的:
  - 業務ルール、RBAC、状態遷移ルール、エラー使い分け方針を集約する
- 含めるべき内容:
  - ルールID体系
  - RBAC
  - 状態遷移ルール
  - 業務ルール
  - 403/404 等の使い分け方針
- 含めない内容:
  - ドメインモデルの構造
  - API 実装
  - 認可ミドルウェア設計

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| 機能要求 | `requirements.md` | `usecases.md`, `policies.md` |
| 非機能要求 | `requirements.md` | Step 3 以降の下流文書 |
| ユースケース | `usecases.md` | `screens.md`, `ui_flow.md`, テスト文書 |
| 業務ルール | `policies.md` | `requirements.md`, Step 2 以降の下流文書 |
| RBAC | `policies.md` | `requirements.md`, `authz.md`, テスト文書 |
| 状態遷移ルール | `policies.md` | `requirements.md`, `state_machine.md`, テスト文書 |
| エラー使い分け方針 | `policies.md` | `requirements.md`, `openapi.yaml`, `security.md` |
| 要件ID | `requirements.md` | 全下流成果物 |
| ルールID | `policies.md` | 全下流成果物 |

## 非機能要求の配置ルール

- 非機能要求の正本は `requirements.md` とする
- 下流文書は、自領域で必要な実現方式・実装仕様・検証方法のみを記載する
- 下流文書が非機能を記載する場合は、対応する要件IDを必ず参照する
- 数値目標や判定基準は Step 1 で固定し、Step 3 以降で再定義しない

## トレーサビリティ要件

- `requirements.md` の全要求に要件IDを付与する
- `policies.md` の全ルールにルールIDを付与する
- `usecases.md` の全ユースケースに UC-ID を付与する
- Step 2 以降の成果物は、必要に応じて要件ID・ルールID・UC-ID を参照する
- reviewer は「ID があるか」だけでなく「参照先が正しいか」を確認する

## Pre-Step 成果物の扱い

- `deliverables/docs/pre_step/` は探索・分析の成果物置き場とする
- 継続利用する判断・ID・ルールは、Step 1 の正式成果物へ昇格させる
- `pre_step/04_business-rules.md` を最終正本として残さない

## Phase 3 / 将来対応の記載ルール

- Phase 3 機能は `02_scope.md` の判断に基づいて記載する
- `requirements.md` には、MVP と将来対応の区別を明記する
- `usecases.md` と `policies.md` では、MVP に必要なものを本文に置き、将来対応は本文と混同しない

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 1-1 | 機能要求・非機能要求の定義 | Step 0 成果物 | `requirements.md` | - | Yes | 未着手 |
| 1-2 | ユースケース定義 | Step 0 成果物, 1-1 | `usecases.md` | 1-1 | Yes | 未着手 |
| 1-3 | ルール・RBAC・状態遷移ポリシー定義 | Step 0 成果物, 1-1 | `policies.md` | 1-1 | Yes | 未着手 |
| 1-4 | ID 体系と正本関係の整理 | 1-1, 1-2, 1-3 | Step 1 成果物全体 | 1-1,1-2,1-3 | No | 未着手 |
| 1-5 | Step 1 横断レビュー | Step 1 成果物全体 | レビュー完了状態 | 1-4 | No | 未着手 |
