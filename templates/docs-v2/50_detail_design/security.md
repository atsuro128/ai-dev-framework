# セキュリティ設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 認証とセキュリティ基盤の実装仕様を定義する |
| 正本情報 | JWT、パスワードハッシュ、レート制限、CORS、エラーコード |
| 扱わない内容 | 認可責務の詳細、業務ルールの正本 |
| 主な参照元 | `10_requirements/requirements.md`, `10_requirements/policies.md`, `30_arch/architecture.md` |
| 主な参照先 | `50_detail_design/authz.md`, `60_test/test_cases/auth.md`, `60_test/test_cases/cross-cutting.md` |
| 主な移行元 | `50_detail_design/security.md` |

## 必須セクション

1. 認証方式
2. トークン設計
3. パスワード/資格情報
4. レート制限
5. CORS / ヘッダ方針
6. エラーコード
7. 要件ID対応

