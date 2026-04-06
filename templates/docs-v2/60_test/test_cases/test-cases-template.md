# テストケーステンプレート

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 1 機能ドメインのテストケースを定義する |
| 正本情報 | 機能単位のテストケース一覧 |
| 扱わない内容 | テスト実装コード、他機能ドメインの詳細ケース |
| 主な参照元 | `50_detail_design/*`, `20_domain/*`, `10_requirements/*`, `60_test/test_strategy.md` |
| 主な参照先 | `60_test/traceability.md`, Step 9 のテスト実装 |
| テンプレート用途 | 任意の機能別テストケース文書に流用する共通テンプレート |

## 1. 対応対象

- 対応機能領域: `{認証 / レポート / 添付 / 横断関心 など}`
- 対応ハンドラ / モジュール: `{handler/service/domain/repository}`
- 主な対象成果物:
  - `{openapi.yaml の対象 section}`
  - `{authz.md / security.md / state_machine.md など}`
  - FE テストの場合: `{55_ui_component/screens/{screen-name}.md}`

## 2. 参照設計書

- `50_detail_design/{対象ファイル}`
- `20_domain/{対象ファイル}`
- `10_requirements/{requirements.md or policies.md}`
- FE テストの場合: `55_ui_component/screens/{screen-name}.md`、`55_ui_component/state-management.md`

## 3. フィクスチャ参照

`test_strategy.md` のフィクスチャ定義を参照し、この文書で追加前提があれば記載する。

| 参照名 | 値 | 用途 |
|---|---|---|
| `{Fixture 名}` | `{値}` | `{用途}` |

## 4. テストケース

### BE テストケース

| テストID | テストレベル | レイヤー | 保証種別 | 対応要件ID | 対応設計ID | テスト関数名候補 | 入力（前提条件含む） | 期待結果 |
|---|---|---|---|---|---|---|---|---|
| `{ID}` | `{単体/統合/E2E}` | `{domain/repository/handler}` | `{正常系/異常系/テナント分離/認可/状態遷移}` | `{要件ID}` | `{設計参照}` | `{関数名}` | `{入力・前提}` | `{期待結果}` |

### FE テストケース

FE テストケースは `55_ui_component/screens/*.md` のコンポーネント単位・Props 単位で導出する。

**設計識別子の規約**: 「対応設計ID」欄には `55_ui_component/screens/{screen-name}.md §{ComponentName}` の形式で記載する。Hook のテストの場合は `55_ui_component/state-management.md §{useHookName}` の形式で記載する。

| テストID | テストレベル | 対象コンポーネント | 対象 Props / Hook | 保証種別 | 対応要件ID | 対応設計ID | テスト関数名候補 | 入力（前提条件含む） | 期待結果 |
|---|---|---|---|---|---|---|---|---|---|
| `{ID}` | `{単体/E2E}` | `{ComponentName}` | `{PropName: type / useHookName}` | `{正常系/異常系/認可}` | `{要件ID}` | `55_ui_component/screens/{screen-name}.md §{ComponentName}` | `{関数名}` | `{入力・前提}` | `{期待結果}` |

## 5. 補足メモ

- 横断ケースへ寄せるもの:
  - `{例: 全 API 共通の RBAC は cross-cutting.md に集約}`
- 実装時の注意:
  - `{例: DB 初期化順、トークン生成補助関数、時刻固定}`
- FE テストの追跡注意:
  - 「対象コンポーネント」は `55_ui_component/screens/*.md` に定義されたコンポーネント名を使用すること
  - 「対応設計ID」は `55_ui_component/screens/{screen-name}.md §{ComponentName}` 形式で記載し、テストから設計への追跡を可能にすること
  - Props 型定義が変更された場合は、対応するテストケースの「対象 Props / Hook」欄を更新すること
