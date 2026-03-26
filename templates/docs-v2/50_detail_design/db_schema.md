# DB スキーマ設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | テーブル、制約、RLS、インデックスを定義する |
| 正本情報 | DDL、RLS ポリシー、主要インデックス、エンティティ対応 |
| 扱わない内容 | API 入出力、画面仕様 |
| 主な参照元 | `20_domain/domain_model.md`, `20_domain/state_machine.md`, `30_arch/adr/0003-rls-tenant-isolation.md` |
| 主な参照先 | `50_detail_design/authz.md`, `60_test/test_cases/*.md` |
| 主な移行元 | `50_detail_design/db_schema.md` |

## 必須セクション

1. テーブル一覧
2. テーブル詳細
3. 制約
4. RLS ポリシー
5. インデックス
6. ドメイン対応表
7. 要件ID対応

