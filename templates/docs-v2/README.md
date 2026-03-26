# docs-v2 テンプレート利用ガイド

## 目的

`docs-v2/` は、設計成果物を再現性高く作成するためのテンプレート群を提供する。

## 使い分け

### 固定成果物テンプレート

- `00_goals.md`
- `01_glossary.md`
- `02_scope.md`
- `10_requirements/`
- `20_domain/`
- `30_arch/`
- `40_basic_design/`
- `50_detail_design/openapi.yaml`
- `50_detail_design/authz.md`
- `50_detail_design/db_schema.md`
- `50_detail_design/security.md`
- `50_detail_design/files.md`
- `50_detail_design/monitoring.md`
- `50_detail_design/ui-guidelines.md`
- `60_test/test_strategy.md`
- `60_test/traceability.md`
- `70_operations/`

これらは Step ごとに正本がほぼ固定されるため、ファイル単位のテンプレートをそのまま使用する。

### 可変成果物テンプレート

- `50_detail_design/screens/screen-detail-template.md`
- `60_test/test_cases/test-cases-template.md`

これらは成果物数がプロジェクトごとに変動するため、個別画面・個別機能ごとのテンプレートは増やさない。

運用ルール:

- 1 画面（1 機能）= 1 画面詳細ファイル
- 1 テストドメイン = 1 テストケースファイル
- ファイル名・対象機能・参照設計・ケース内容で差分を表現する
- テンプレート自体は共通の章立て・表形式を維持する

## 基本方針

- どのテンプレートも `work-breakdown` の完了条件・品質ゲート・レビュー観点を優先する
- テンプレートは章名だけでなく、下流工程が迷わない粒度の表や記入項目を含める
- 可変成果物は「具体例の複製」ではなく「共通型の流用」で作成する
