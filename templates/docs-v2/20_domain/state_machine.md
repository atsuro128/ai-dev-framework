# 状態遷移設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 状態遷移の事前条件・事後条件・禁止遷移を定義する |
| 正本情報 | 状態一覧、遷移一覧、遷移条件、禁止遷移、競合制御 |
| 扱わない内容 | 業務背景、画面遷移、DB 制約の詳細 |
| 主な参照元 | `10_requirements/policies.md`, `20_domain/domain_model.md` |
| 主な参照先 | `50_detail_design/openapi.yaml`, `50_detail_design/db_schema.md`, `60_test/test_cases/workflow.md` |
| 主な移行元 | `20_domain/state_machine.md` |

## 必須セクション

1. 状態一覧
2. 遷移図
3. 許可遷移
4. 禁止遷移
5. 遷移マトリクス
6. 競合制御
7. ルールID対応

