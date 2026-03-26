# ドメインモデル

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | エンティティ、値オブジェクト、集約、不変条件を定義する |
| 正本情報 | エンティティ構造、不変条件、集約境界、ドメイン責務 |
| 扱わない内容 | 状態遷移の詳細、DB 物理設計、インフラ方式 |
| 主な参照元 | `10_requirements/requirements.md`, `10_requirements/policies.md` |
| 主な参照先 | `20_domain/state_machine.md`, `50_detail_design/db_schema.md` |
| 主な移行元 | `20_domain/domain_model.md` |

## 必須セクション

1. 概要
2. 主要概念
3. エンティティ一覧
4. 値オブジェクト
5. 集約設計
6. 不変条件
7. ドメインエラー
8. ルールID対応

