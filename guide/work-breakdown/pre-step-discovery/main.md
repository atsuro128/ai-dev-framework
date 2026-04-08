# Pre-Step: 構想整理・前提調査（Step 0 に入る前の材料を揃える） — 作業分解

## 目的

白紙の状態から、Step 0 で固定すべき前提を取り出せるだけの草案と調査結果を整理する。

この Pre-Step で扱うのは、次の 4 点である。

- どんな業務・課題を対象にするか
- 主要アクターと基本フローが何か
- どの論点が既知で、どの論点が未確定か
- Step 0 で固定してよい前提がどこまで揃っているか

## この Pre-Step で決めること

- プロジェクト草案の整理
- 業務概要、主要アクター、基本フローの把握
- 主要業務ルール候補の洗い出し
- Step 0 に渡すべき用語候補・スコープ候補・成功条件候補の抽出

## 上流成果物（入力）

[`review.md`](review.md) を参照。

## 成果物（出力）

Pre-Step の出力は、Step 0 / Step 1 の入力材料となる探索・分析成果物である。
ただし、Step 0 / Step 1 の reviewer の最終判定における正本にはしない。

| 成果物 | 例 |
|--------|----|
| プロジェクト草案 | `deliverables/docs/pre_step/project_summary.md` |
| 事前調査メモ | `deliverables/docs/pre_step/01_business-overview.md` |
| アクター分析 | `deliverables/docs/pre_step/02_actor-analysis.md` |
| 業務フロー整理 | `deliverables/docs/pre_step/03_business-flow.md` |
| 業務ルール候補 | `deliverables/docs/pre_step/04_business-rules.md` |

## 各成果物の責務

### project_summary.md

- 目的:
  - プロジェクトの構想、狙い、主要機能候補を草案として整理する
- 含めるべき内容:
  - プロジェクトの目的
  - サービス概要
  - 想定アクター
  - コア機能候補
  - 技術的に検証したいこと
  - 未確定論点
- 含めない内容:
  - 正式な要件 ID
  - 正式なスコープ境界
  - 設計仕様の確定値

### 01_business-overview.md

- 目的:
  - 対象業務の背景、基本構造、主要な制約を把握する
- 含めるべき内容:
  - 業務の定義
  - 業務の背景
  - 基本フロー
  - 制約・前提
  - Step 0 / Step 1 に持ち上げる論点
- 含めない内容:
  - 正式要件
  - 設計判断
  - 実装仕様

### 02_actor-analysis.md

- 目的:
  - 主要アクター、期待、課題、代表操作を整理する
- 含めるべき内容:
  - アクター一覧
  - 各アクターの目的
  - ペインポイント
  - 主要操作
  - 要件化すべき論点
- 含めない内容:
  - 正式な RBAC 定義
  - 実装方式

### 03_business-flow.md

- 目的:
  - 対象業務の基本フロー、例外フロー、状態変化候補を整理する
- 含めるべき内容:
  - 全体フロー
  - 正常系
  - 例外系
  - 状態変化候補
  - 要件・ポリシーへ昇格すべき論点
- 含めない内容:
  - 正式な状態遷移正本
  - API 仕様
  - UI 遷移

### 04_business-rules.md

- 目的:
  - 業務ルール候補、制約候補、ID 化候補を整理する
- 含めるべき内容:
  - ルール候補一覧
  - カテゴリ分類
  - 根拠・背景
  - 未確定論点
  - Step 1 へ昇格する候補
- 含めない内容:
  - Step 1 で確定する正式なルール ID 正本
  - 実装方式

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| プロジェクト構想の草案 | `project_summary.md` | `00_goals.md`, `02_scope.md`, `requirements.md` |
| 業務背景の調査結果 | `01_business-overview.md` | `00_goals.md`, `requirements.md`, `usecases.md` |
| アクター理解の調査結果 | `02_actor-analysis.md` | `01_glossary.md`, `usecases.md`, `policies.md` |
| 業務フロー候補 | `03_business-flow.md` | `usecases.md`, `policies.md`, `state_machine.md` |
| 業務ルール候補 | `04_business-rules.md` | `policies.md`, `domain_model.md`, `traceability.md` |

## 出力物の位置づけ

- Pre-Step の出力は、Step 0 と Step 1 の入力材料である
- Pre-Step の出力は、reviewer の最終判定における正本ではない
- 継続利用する判断・用語・ルールは、Step 0 または Step 1 の正式成果物へ昇格させる
- Pre-Step の資料に残る未確定事項は、Step 0 以降で解消または明示的に保留判断する

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| P-1 | プロジェクト草案の整理 | ヒアリング結果 | `pre_step/project_summary.md` | - | Yes | 未着手 |
| P-2 | 業務概要の調査整理 | ヒアリング結果, P-1 | `pre_step/01_business-overview.md` | P-1 | Yes | 未着手 |
| P-3 | アクター分析 | ヒアリング結果, P-1 | `pre_step/02_actor-analysis.md` | P-1 | Yes | 未着手 |
| P-4 | 業務フロー整理 | P-1, P-2, P-3 | `pre_step/03_business-flow.md` | P-1,P-2,P-3 | Yes | 未着手 |
| P-5 | 業務ルール候補整理 | P-1, P-2, P-3, P-4 | `pre_step/04_business-rules.md` | P-1,P-2,P-3,P-4 | Yes | 未着手 |
| P-6 | Pre-Step 横断レビュー | P-1, P-2, P-3, P-4, P-5 | レビュー完了状態 | P-1,P-2,P-3,P-4,P-5 | No | 未着手 |
