# Step 2: ドメイン設計（概念構造・不変条件・状態遷移を固定する） — 作業分解

## 目的

Step 1 で確定したビジネスルール・状態遷移ルール・RBAC を、下流工程（API / DB / 認可設計）が追加解釈なしで使えるドメイン設計に変換する。

この Step で決めるのは、次の 4 点である。

- 主要エンティティの構造・関係・集約境界
- システムが守るべき不変条件
- 経費申請の状態遷移の全詳細（事前・事後条件、禁止遷移、競合制御）
- ドメインルールの実装責務の層別マッピング（どの層がどのルールを検証するか）

なお、非機能要求の正本は Step 1 の `requirements.md` に置く。この Step では Step 1 の非機能要求を実現するドメイン設計（不変条件・テナント分離制約等）を記述し、対応する要件ID を参照する。

## この Step で決めること

- エンティティ定義・値オブジェクト・集約設計
- テナント分離・状態制御・監査ログ等の不変条件
- `ReportStatus` の列挙値定義（遷移ルールの詳細は state_machine.md に委譲）
- 状態遷移の許可・禁止・競合制御
- ドメインエラー定義と HTTP ステータスへの変換方針
- 実装責務の層別マッピング（ハンドラ / ドメイン / リポジトリ / DB）

## 上流成果物（入力）

[`review.md`](review.md) を参照。

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| ドメインモデル | `deliverables/docs/20_domain/domain_model.md` |
| 状態機械 | `deliverables/docs/20_domain/state_machine.md` |

## 各成果物の責務

### domain_model.md

- 目的:
  - 主要エンティティの構造・関係・不変条件を定義する
- 含めるべき内容:
  - エンティティ定義（ER図・属性一覧・制約）
  - 値オブジェクト定義
  - 集約設計（集約ルートと境界）
  - 不変条件（ルールIDを紐付けること）
  - 層別実装責務マッピング（ハンドラ / ドメイン / リポジトリ / DB）
  - ドメインエラー定義と HTTP ステータスへの変換方針
  - `ReportStatus` の列挙値定義（`draft`, `submitted`, `approved` 等）
- 含めない内容:
  - 状態遷移の事前・事後条件（state_machine.md が正本）
  - 禁止遷移の詳細（state_machine.md が正本）
  - 競合制御・楽観ロックの詳細（state_machine.md が正本）
  - API 設計・DB DDL（Step 5 に委譲）
  - 認可ミドルウェア設計（Step 5 の authz.md に委譲）

### state_machine.md

- 目的:
  - 経費申請の状態遷移の全詳細を定義する
- 含めるべき内容:
  - 状態一覧と各状態の意味
  - 許可遷移の事前条件・事後条件
  - 禁止遷移の一覧と拒否理由
  - 遷移マトリクス（状態 × 操作 × 結果）
  - 競合制御方針（楽観ロック等）
  - ルールIDの参照（policies.md との紐付け）
- 含めない内容:
  - エンティティの属性定義（domain_model.md が正本）
  - `ReportStatus` の列挙値定義（domain_model.md が正本）
  - API エンドポイント定義（Step 5 に委譲）
  - DB ロック実装の詳細（Step 5 に委譲）

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| エンティティ定義・属性 | `domain_model.md` | `state_machine.md`, Step 5 成果物 |
| 値オブジェクト定義 | `domain_model.md` | Step 5 成果物 |
| 集約設計・境界 | `domain_model.md` | Step 5 成果物 |
| 不変条件 | `domain_model.md` | `state_machine.md`, Step 5 成果物 |
| ドメインエラー定義 | `domain_model.md` | `state_machine.md`, `openapi.yaml`, テスト文書 |
| 層別実装責務マッピング | `domain_model.md` | Step 5 成果物, Step 6 成果物 |
| `ReportStatus` 列挙値 | `domain_model.md` | `state_machine.md`, Step 5 成果物 |
| 状態遷移ルール詳細 | `state_machine.md` | Step 5 成果物, テスト文書 |
| 禁止遷移 | `state_machine.md` | `openapi.yaml`, テスト文書 |
| 競合制御方針 | `state_machine.md` | `db_schema.md`, `openapi.yaml` |

状態遷移に関する情報は `state_machine.md` が正本である。`domain_model.md` では `ReportStatus` の列挙値のみを定義し、遷移ルールの詳細は `state_machine.md` を参照すること。

## トレーサビリティ要件

- `domain_model.md` の全不変条件に、対応するルールID（policies.md）または要件ID（requirements.md）を紐付ける
- `state_machine.md` の全遷移条件・禁止遷移に、対応するルールID を紐付ける
- 層別実装責務マッピングは、全不変条件について記載すること（漏れ不可）
- ドメインエラー定義には、対応するユースケースID（UC-ID）を記載する
- Step 3 以降の成果物は、必要に応じてこの Step の定義を参照する

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 2-1 | エンティティ定義・集約設計 | Step 1 全成果物 | `domain_model.md`（エンティティ・集約・値オブジェクト） | - | Yes | 未着手 |
| 2-2 | 不変条件定義と層別実装責務マッピング | Step 1 全成果物, 2-1 | `domain_model.md`（不変条件・層別マッピング） | 2-1 | No | 未着手 |
| 2-3 | ドメインエラー定義 | 2-1, 2-2, usecases.md | `domain_model.md`（ドメインエラー・HTTP変換方針） | 2-2 | No | 未着手 |
| 2-4 | 状態遷移・禁止遷移・競合制御定義 | policies.md, 2-1 | `state_machine.md` | 2-1 | Yes | 未着手 |
| 2-5 | Step 2 横断レビュー | Step 2 成果物全体 | レビュー完了状態 | 2-3,2-4 | No | 未着手 |
