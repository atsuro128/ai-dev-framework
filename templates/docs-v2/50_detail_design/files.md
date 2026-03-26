# 添付ファイル設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | ファイル保存・取得・削除・検証方式を定義する |
| 正本情報 | S3 構成、キー設計、署名付き URL 方針、MIME/サイズ検証 |
| 扱わない内容 | 他機能の画面仕様 |
| 主な参照元 | `10_requirements/requirements.md`, `50_detail_design/openapi.yaml`, `50_detail_design/authz.md` |
| 主な参照先 | `60_test/test_cases/attachments.md` |
| 主な移行元 | `50_detail_design/files.md` |

## 必須セクション

1. ストレージ構成
2. キー設計
3. アップロードフロー
4. ダウンロードフロー
5. バリデーション
6. 削除戦略
7. 要件ID対応

