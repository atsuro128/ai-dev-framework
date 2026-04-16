## 上流成果物（入力）

| 成果物 | パス | 用途 |
|--------|------|------|
| 機能要求・非機能要求 | `deliverables/docs/10_requirements/requirements.md` | 要件ID の正本、テストカバレッジの基準 |
| ユースケース | `deliverables/docs/10_requirements/usecases.md` | テストシナリオの正常系・代替系・例外系 |
| ポリシー定義 | `deliverables/docs/10_requirements/policies.md` | RBAC・状態遷移・業務ルールID |
| ドメインモデル | `deliverables/docs/20_domain/domain_model.md` | エンティティ・不変条件 |
| 状態遷移 | `deliverables/docs/20_domain/state_machine.md` | 許可/禁止遷移の正本 |
| OpenAPI | `deliverables/docs/50_detail_design/openapi.yaml` | エンドポイント・認可条件 |
| DB スキーマ | `deliverables/docs/50_detail_design/db_schema.md` | RLS・インデックス |
| 認可設計 | `deliverables/docs/50_detail_design/authz.md` | RBAC・所有権・テナント分離認可 |
| セキュリティ設計 | `deliverables/docs/50_detail_design/security.md` | 認証・JWT・レート制限 |
| ファイル設計 | `deliverables/docs/50_detail_design/files.md` | S3・MIME・サイズ制限 |
| 画面一覧 | `deliverables/docs/40_basic_design/screens.md` | 画面責務・UC 対応 |
| 画面仕様（機能別） | `deliverables/docs/50_detail_design/screens/*.md` | 入力・バリデーション・例外 UI |
| UI コンポーネント設計 | `deliverables/docs/55_ui_component/` | FE テストケースのコンポーネント単位・Props 単位の導出根拠 |

## 完了条件

- `test_strategy.md` にテストレベル別の方針・ツール・カバレッジ基準が定義されている
- 重要領域（テナント分離・RBAC・状態遷移・認可）のテストケースが網羅されている
- 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている
- ローカルで自動テスト（単体・統合）を実行する設計になっている
- E2E テストの Playwright 設定方針が整っている
- `traceability.md` が作成され、要件 → 設計 → テストの追跡が可能な状態になっている
- Step 9（テストコード実装）の作業者が、各テストケースを追加ヒアリングなしでコードに落とし込める
- `manual_checklists/smoke_check.md` が作成され、Step 11-A の確認者が確認漏れなく作業できる粒度になっている
- `manual_checklists/uat_check.md` が作成され、Step 11-F のユーザー受け入れ確認項目が網羅されている

## 品質ゲート

- PASS 条件:
  - Step 9 が各テストケースを追加解釈なしにコードへ落とし込める
  - テスト実装者が「この要件をどのテストケースが保証しているか」を traceability.md から一意に追跡できる
  - 要件 → 設計 → テストの追跡が traceability.md を通じて可能であること
  - Step 11-A / 11-F の実施者が `manual_checklists/*.md` を見るだけで、前提データ・利用アカウント・開始状態・操作手順・期待結果が揃っており、迷わず実施できる
- FAIL 条件:
  - テストケースに保証種別・要件ID・設計ID の記載がない
  - traceability.md が存在しない、または未カバー要件の記載がない
  - 重要領域（テナント分離・RBAC・状態遷移・認可）のカバレッジに抜けがある
  - 入力・操作・期待結果が不明確でテスト実装者が解釈に迷う
  - `manual_checklists/smoke_check.md` または `uat_check.md` が存在しない
  - 手動チェックリストの各項目に前提条件（前提データ・利用アカウント・開始状態）または操作手順が不足しており、Step 11 実施者が迷う可能性がある
  - `uat_check.md` の項目に対応ユースケースID／要件ID が記載されていない
  - smoke_check.md が業務フロー成立性の検証（E2E 自動テストの領域）を含んでいる、または自動テストと重複した項目が多い

## レビュー観点

成果物内の「品質チェック」は作成者のセルフチェック。以下は reviewer が検証する観点。

### 1. 上流整合性

- テスト対象が Step 5 の全成果物（openapi.yaml, db_schema.md, authz.md, security.md, files.md, screens/*.md）を網羅しているか
- テストケースの期待値が `state_machine.md` の遷移ルール・`policies.md` の権限マトリクスと一致しているか
- 非機能要件（レスポンスタイム、レート制限）に対応するテスト方針が含まれているか
- FE テストケースが Step 5.5 の成果物（`55_ui_component/screens/*.md` のコンポーネントツリー・Props 型定義）を入力として導出されているか
- FE テストケースの「対応設計ID」欄に `55_ui_component/screens/{screen-name}.md §{ComponentName}` 形式の参照が記載されているか

### 2. 重要領域の網羅性

- テナント分離テスト: Tenant A から Tenant B のデータアクセス不可が全リソースで検証されているか
- RBAC テスト: 各ロールが許可されていない操作で 403 を返すことが全エンドポイントで検証されているか
- 状態遷移テスト: 不正な遷移が 422 で拒否されることが全パターンで検証されているか
- 自己承認禁止・自己処理禁止のテストケースが含まれているか
- テナント境界越え=404 のテストケースが含まれているか

### 3. テストレベルの適切性

- 各テストケースにテストレベル（単体/統合/E2E）が割り当てられているか
- ドメインロジック（状態遷移・バリデーション）は単体テストに分類されているか
- API エンドポイント・認証認可・DB 操作は統合テストに分類されているか
- 業務フロー（申請→承認→支払完了）は E2E テストに分類されているか

### 4. 記載粒度の充足性

- 各テストケースに保証種別（正常系・異常系・境界値・セキュリティ・性能・認可・状態遷移・テナント分離。`test_strategy.md` §8 準拠）が明示されているか
- 各テストケースに対応要件ID が記載されているか
- 各テストケースに対応設計ID（参照する設計成果物のセクション）が記載されているか
- `traceability.md` で全要件ID のカバレッジが確認できるか
- 未カバーの要件が備考欄に明記されているか

### 5. テスト設計の実現可能性

- テストデータ戦略（テナント分離を考慮したシード設計）が定義されているか
- テスト実行方針（ローカルで単体+統合を実行、E2E はローカルで手動実行）が Step 3 のテスト実行方針と整合しているか
- Playwright の設定方針が定義されているか

### 6. 用語準拠

- テストケース名・期待値の記述が `01_glossary.md` に準拠しているか

### 7. 下流作業可能性

- Step 9（テストコード実装）の作業者が、各テストケースを迷わずコードに落とし込める粒度で書かれているか
- テストケースごとに「入力」「操作」「期待結果」が明確に定義されているか
- 各ファイル（`test_cases/*.md`）が対応するハンドラのテスト実装に必要な情報を単独で提供しているか
- Step 11-A（ローカル動作確認）の確認者が `smoke_check.md` だけで作業できる粒度か
- Step 11-F（UAT）のユーザーが `uat_check.md` だけで受け入れ判定ができる粒度か

### 8. 手動チェックリストの妥当性

- smoke_check.md が開発者視点の確認項目（動作・崩れ・疎通）に焦点を絞っているか
- uat_check.md がユーザー視点の受け入れ確認項目（業務要件・UX）に焦点を絞っているか
- 自動テストで既にカバーされている観点が重複記載されていないか（補完するものに限定されているか）
- 各チェック項目に確認観点・対象画面・操作手順・期待結果・確認者が記載されているか

---
