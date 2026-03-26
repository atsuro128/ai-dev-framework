# 画面詳細テンプレート

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 1 画面（1 機能）の詳細仕様を定義する |
| 正本情報 | 画面固有の表示項目、操作、入力制約、API 連携、例外 UI |
| 扱わない内容 | 全画面共通の UI ガイドライン、画面間遷移、API の正本定義 |
| 主な参照元 | `40_basic_design/screens.md`, `40_basic_design/ui_flow.md`, `50_detail_design/openapi.yaml`, `50_detail_design/authz.md` |
| 主な参照先 | `60_test/test_cases/*.md` |
| テンプレート用途 | 任意の画面詳細仕様に流用する共通テンプレート |

## 1. 基本情報

| 項目 | 内容 |
|---|---|
| 画面ID | `{SCR-XXX}` |
| 画面名 | `{画面名}` |
| URL パス | `{URL}` |
| 対応要件ID | `{要件ID一覧}` |
| 対応UC | `{UC-ID一覧}` |
| 対応ロール | `{ロール一覧}` |
| 使用API | `{エンドポイント一覧}` |
| 目的 | `{この画面で達成すること}` |

## 2. 参照ドキュメント

| ドキュメント | 役割 |
|---|---|
| `40_basic_design/screens.md` | 画面一覧・画面責務 |
| `40_basic_design/ui_flow.md` | 遷移と導線 |
| `10_requirements/usecases.md` | 対応ユースケース |
| `10_requirements/requirements.md` | 対応要件IDの正本 |
| `10_requirements/policies.md` | 権限・状態遷移・エラー方針 |
| `20_domain/*` | ドメイン制約・状態遷移 |
| `50_detail_design/openapi.yaml` | API 入出力の正本 |
| `50_detail_design/authz.md` | 認可条件の正本 |

## 3. レイアウト / 画面構成

- 主要領域:
  - `{ヘッダー / 一覧 / 詳細カード / アクションバー など}`
- 表示優先順位:
  - `{ユーザーが最初に確認する情報}`

```text
{画面のワイヤーまたはレイアウト図}
```

## 4. 表示項目

| 項目 | 表示内容 | データ型 | 表示条件 | 取得元 |
|---|---|---|---|---|
| `{項目名}` | `{何を表示するか}` | `{string/int/date/...}` | `{常時/条件付き}` | `{API フィールド}` |

## 5. 入力項目定義

| 項目 | 型 | 必須 | 制約 | 初期値 | 編集可否 | 備考 |
|---|---|---|---|---|---|---|
| `{フィールド名}` | `{type}` | `{Yes/No}` | `{文字数/範囲/形式}` | `{初期値}` | `{可/不可}` | `{補足}` |

## 6. バリデーション / エラーメッセージ

| 項目 | 条件 | 表示メッセージ | サーバー側チェック | 対応要件ID |
|---|---|---|---|---|
| `{項目}` | `{入力条件}` | `{メッセージ}` | `{要/不要}` | `{要件ID}` |

## 7. API 連携

| 操作 | エンドポイント | リクエスト | 成功時 | 失敗時 | 備考 |
|---|---|---|---|---|---|
| `{操作名}` | `{METHOD /api/...}` | `{主要パラメータ}` | `{UI 更新}` | `{エラー表示/遷移}` | `{補足}` |

## 8. ロール差分 / 状態差分

| 条件 | 表示差分 | 操作可否 | 理由 |
|---|---|---|---|
| `{Admin}` | `{表示差分}` | `{可/不可}` | `{認可・状態理由}` |

## 9. 例外時 UI

| ケース | 発生条件 | ユーザーへの表示 | 後続動作 |
|---|---|---|---|
| `{404}` | `{条件}` | `{メッセージ}` | `{一覧へ戻す等}` |

## 10. 主要操作シーケンス

```mermaid
sequenceDiagram
    participant U as User
    participant UI as Frontend
    participant API as API
    participant S as Service
    participant D as Domain
    participant R as Repository
    participant DB as DB

    U->>UI: {操作}
    UI->>API: {request}
    API->>S: {usecase}
    S->>D: {domain rule}
    S->>R: {query/command}
    R->>DB: {SQL}
    DB-->>R: {result}
    R-->>S: {result}
    S-->>API: {response}
    API-->>UI: {response}
```

## 11. 複雑条件フロー

```mermaid
flowchart TD
    A[{開始条件}] --> B{{判定}}
    B -->|Yes| C[{許可される動作}]
    B -->|No| D[{拒否時 UI}]
```

## 12. 実装・テストへの引き渡しメモ

- 実装時の注意:
  - `{例: ボタン活性条件は authz.md と state_machine.md を両方参照}`
- テスト観点:
  - `{例: 権限差分、エラー UI、状態ごとの表示制御}`
