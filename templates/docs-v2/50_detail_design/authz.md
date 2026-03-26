# 認可設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | ロール・所有権・テナント境界を踏まえた認可方式を定義する |
| 正本情報 | 認可ルール、認可責務、認可実行順序、Authorizer 設計 |
| 扱わない内容 | JWT 詳細、パスワードハッシュ、レート制限 |
| 主な参照元 | `10_requirements/policies.md`, `50_detail_design/openapi.yaml`, `50_detail_design/db_schema.md` |
| 主な参照先 | `60_test/test_cases/*.md` |
| 主な移行元 | `50_detail_design/authz.md`, `50_detail_design/security.md` の認可関連節 |

## 必須セクション

1. 認可モデル
2. ロールチェック
3. 所有権チェック
4. テナント境界
5. 実行順序
6. インターフェース設計
7. 要件ID対応

