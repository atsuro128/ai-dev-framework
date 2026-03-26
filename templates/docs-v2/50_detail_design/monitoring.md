# 監視・ログ設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 何を計測し、どう検知し、どんなログを残すかを定義する |
| 正本情報 | 監視対象、閾値、ログフィールド、通知フロー |
| 扱わない内容 | 障害対応手順、リリース手順、復旧 Runbook |
| 主な参照元 | `30_arch/adr/0005-monitoring-logging.md`, `30_arch/architecture.md`, `10_requirements/requirements.md` |
| 主な参照先 | `70_operations/runbook.md`, `70_operations/release.md` |
| 主な移行元 | `50_detail_design/monitoring.md` |

## 必須セクション

1. 監視対象一覧
2. メトリクス設計
3. アラーム閾値
4. ログ構造
5. 通知フロー
6. 要件ID対応

