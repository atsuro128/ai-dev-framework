# ポリシー定義

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 業務ルール、RBAC、状態遷移ルール、エラー使い分け方針を集約する |
| 正本情報 | ルールID体系、RBAC ルール、状態遷移ルール、業務制約、エラー方針 |
| 扱わない内容 | ドメインモデルの構造、API 実装、認可ミドルウェア設計 |
| 主な参照元 | `requirements.md`, `02_scope.md`, `01_glossary.md` |
| 主な参照先 | `20_domain/domain_model.md`, `20_domain/state_machine.md`, `50_detail_design/authz.md`, `60_test/traceability.md` |
| 主な移行元 | `10_requirements/preliminary/rbac.md`, `10_requirements/preliminary/workflow.md`, `10_requirements/preliminary/04_business-rules.md` |

## 必須セクション

1. 文書の範囲
2. ルールID体系
3. RBAC
4. 状態遷移ルール
5. 業務ルール
6. エラーコード / ステータス使い分け方針
7. ルールID一覧

## 作成ルール

- ルールIDの正本は本書に置く
- 下流文書は本書の ID を参照する
- 実装方式は `20_domain` 以降へ委譲する

