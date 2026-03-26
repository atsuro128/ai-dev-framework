# アーキテクチャ設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | システム全体の構造と共通方式を定義する |
| 正本情報 | レイヤ責務、認証/認可の通し方、URL 方針、テナント分離方式、非機能実現方針 |
| 扱わない内容 | 判断理由の詳細、図の正本、機能別詳細設計 |
| 主な参照元 | `10_requirements/requirements.md`, `10_requirements/policies.md`, `20_domain/*`, `30_arch/adr/*.md` |
| 主な参照先 | `30_arch/diagrams.md`, `50_detail_design/*`, `70_operations/*` |
| 主な移行元 | `30_arch/architecture.md` |

## 必須セクション

1. 全体構成
2. レイヤ責務
3. 認証/認可フロー
4. テナント分離方針
5. API/ルーティング方針
6. 非機能要求マッピング
7. 関連ADR

