# Step 6: テスト設計（何をどのレベルで保証するかを確定する） — 作業分解

## 目的

Step 1〜5 の成果物から、テスト戦略・テストケース・トレーサビリティを定義し、実装フェーズが迷わず検証できる状態にする。

この Step で決めるのは、次の 3 点である。

- 何をどのテストレベル（単体/統合/E2E）で保証するか
- 重要領域（テナント分離・RBAC・状態遷移・認可）をどのテストケースで網羅するか
- 要件 → 設計 → テストの追跡線を正式成果物として確立する

## この Step で決めること

- テストレベル別の方針・ツール・カバレッジ基準
- テストID 命名規則と各テストケースの標準記述形式
- 各テストケースと要件ID・設計ID の対応関係
- CI 組み込み方針
- テストデータ（フィクスチャ）設計
- 要件 → 設計 → テストのトレーサビリティ

## 上流入力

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

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| テスト戦略 | `deliverables/docs/60_test/test_strategy.md` |
| 認証テストケース | `deliverables/docs/60_test/test_cases/auth.md` |
| レポートテストケース | `deliverables/docs/60_test/test_cases/reports.md` |
| 明細テストケース | `deliverables/docs/60_test/test_cases/items.md` |
| 添付テストケース | `deliverables/docs/60_test/test_cases/attachments.md` |
| ワークフローテストケース | `deliverables/docs/60_test/test_cases/workflow.md` |
| ダッシュボード・カテゴリテストケース | `deliverables/docs/60_test/test_cases/dashboard.md` |
| テナント管理テストケース | `deliverables/docs/60_test/test_cases/tenant.md` |
| 横断テストケース | `deliverables/docs/60_test/test_cases/cross-cutting.md` |
| トレーサビリティ | `deliverables/docs/60_test/traceability.md` |

## 各成果物の責務

### test_strategy.md

- 目的:
  - テストレベル別の方針・ツール・カバレッジ基準を定義する
  - CI 組み込み方針とテストデータ設計を確定する
  - テストID 命名規則と標準記述列を定義する
- 含めるべき内容:
  - テストレベル（単体/統合/E2E）と対象ツール
  - カバレッジ基準（重要領域は高カバレッジ、UI は E2E で主要パスのみ）
  - テストデータ定義（テスト用テナント・ユーザー・ロール構成のフィクスチャ）
  - CI 組み込み方針（PR 時に単体+統合、マージ時に E2E）
  - テストID 命名規則（AUTH-, RPT-, ITM-, ATT-, WFL-, DSH-, TNT-）
  - 機能別ファイルと cross-cutting.md の責務境界ルール
  - 各テストケースファイルに含める標準列の定義
- 含めない内容:
  - 個別のテストケース定義（test_cases/*.md に委譲）
  - トレーサビリティ表（traceability.md に委譲）

### test_cases/*.md

- 目的:
  - 機能ドメイン単位のテストケースを定義する
- 含めるべき内容:
  - テストID（プレフィックス + 連番）
  - テストレベル（単体/統合/E2E）
  - レイヤー（domain/repository/handler）
  - 保証種別: 正常系・異常系・テナント分離・認可・状態遷移のどれを保証するケースかを明示
  - 対応要件ID: テストケースが保証する要件の ID（requirements.md または policies.md の ID）
  - 対応設計ID: テストケースが対象とする設計成果物の参照（例: openapi.yaml §/api/reports、state_machine.md §T1-T5）
  - テスト関数名候補
  - 入力（前提条件含む）
  - 期待結果
  - FE テストケースの場合: 対象コンポーネント（`55_ui_component/screens/*.md` のコンポーネント名）および対象 Props / Hook（Props 型または Hook 名の参照）を追加で記載する
- 含めない内容:
  - テスト実装コード（Step 9 の実装者が担当）
  - テナント分離テスト（cross-cutting.md に集約。各機能別ファイルには書かない）
  - RBAC マトリクス全体の整合性検証（cross-cutting.md に集約）

### FE テストケースの導出ルール

Step 5.5 成果物（`55_ui_component/`）を入力として、以下のルールで FE テストケースを導出する。

- コンポーネント単位の導出: `55_ui_component/screens/*.md` のコンポーネントツリーに定義された各コンポーネントを単体テスト対象として列挙する
- Props 単位の導出: 各コンポーネントの Props 型定義（TypeScript interface）から、正常系・異常系・境界値のテストケースを導出する
- Hook 単位の導出: `55_ui_component/state-management.md` に定義されたカスタム Hook を単体テスト対象として列挙する
- 対応設計ID の記法: FE テストケースの「対応設計ID」欄には `55_ui_component/screens/{screen-name}.md §{ComponentName}` の形式で記載する

### traceability.md

- 目的:
  - 要件 → 設計 → テストの追跡線を正式成果物として管理する
- 含めるべき内容:
  - 要件ID（requirements.md または policies.md の ID）
  - 設計反映先（openapi.yaml §XXX、authz.md §XXX 等の具体的なセクション参照）
  - テスト反映先（テストケースファイル名と ID 例: reports.md RPT-001〜005）
  - 備考（未カバーの要件・将来対応の注記等）
- 含めない内容:
  - テストケースの詳細定義（test_cases/*.md に委譲）
  - 設計の詳細説明（各設計成果物に委譲）

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| テスト戦略・方針 | `test_strategy.md` | `test_cases/*.md`, `traceability.md` |
| テストケース（機能別） | `test_cases/{機能名}.md` | `traceability.md` |
| テストケース（横断・テナント分離・E2E） | `test_cases/cross-cutting.md` | `traceability.md` |
| 要件→設計→テスト追跡 | `traceability.md` | なし |
| 要件ID | `requirements.md`（Step 1 正本） | test_cases/*.md, traceability.md |
| 状態遷移テスト定義 | `test_cases/reports.md` | `traceability.md`, `cross-cutting.md` |
| E2E シナリオ | `test_cases/cross-cutting.md` | `traceability.md` |

## トレーサビリティ要件

- 各テストケースに対応要件ID を記載する（requirements.md または policies.md の ID）
- 各テストケースに対応設計ID を記載する（参照する設計成果物のセクション）
- 各テストケースに保証種別を明示する（正常系・異常系・テナント分離・認可・状態遷移のいずれか）
- `traceability.md` で全要件ID の設計反映先とテスト反映先を横断管理する
- 未カバーの要件がある場合は `traceability.md` の備考欄に明記する

## テンプレート運用ルール

- `test_cases/` 配下のテンプレートは機能別に複製せず、共通テンプレートを流用する
- 機能ごとの違いはファイル名・対象設計・フィクスチャ参照・ケース内容で表現し、テンプレート自体は共通の列定義を維持する

## チケット起票手順

Step 着手時に、指揮役が以下の手順でチケットを起票し、progress.md に進捗一覧を記載する。

1. 本 work-breakdown の「タスク一覧」から起票対象の成果物を確認する
2. 各成果物について、チケットテンプレート（`templates/ticket-template.md`）に従いチケットファイルを作成する
   - 「責務」欄: 本 work-breakdown の「各成果物の責務」から該当成果物の内容を転記する
   - 「入力」欄: 本 work-breakdown の「タスク詳細」セクションにある該当タスクの「入力」を転記する
   - 「完了条件」欄: 本 work-breakdown の「完了条件」から該当成果物に関する条件を抽出する
   - 「テンプレート」欄: 出力フォーマットのテンプレートがあれば記載する
   - 「依存」欄: 本 work-breakdown の「タスク一覧」の依存列を参照する
3. `progress-management/progress.md` の該当 Step セクションにチケット一覧と状態を記載する

## 完了条件

- `test_strategy.md` にテストレベル別の方針・ツール・カバレッジ基準が定義されている
- 重要領域（テナント分離・RBAC・状態遷移・認可）のテストケースが網羅されている
- 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている
- CI で自動テスト（単体・統合）が走る設計になっている
- E2E テストの Playwright 設定方針が整っている
- `traceability.md` が作成され、要件 → 設計 → テストの追跡が可能な状態になっている
- Step 9（テストコード実装）の作業者が、各テストケースを追加ヒアリングなしでコードに落とし込める

## 品質ゲート

- PASS 条件:
  - Step 9 が各テストケースを追加解釈なしにコードへ落とし込める
  - テスト実装者が「この要件をどのテストケースが保証しているか」を traceability.md から一意に追跡できる
  - 要件 → 設計 → テストの追跡が traceability.md を通じて可能であること
- FAIL 条件:
  - テストケースに保証種別・要件ID・設計ID の記載がない
  - traceability.md が存在しない、または未カバー要件の記載がない
  - 重要領域（テナント分離・RBAC・状態遷移・認可）のカバレッジに抜けがある
  - 入力・操作・期待結果が不明確でテスト実装者が解釈に迷う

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

- 各テストケースに保証種別（正常系・異常系・テナント分離・認可・状態遷移）が明示されているか
- 各テストケースに対応要件ID が記載されているか
- 各テストケースに対応設計ID（参照する設計成果物のセクション）が記載されているか
- `traceability.md` で全要件ID のカバレッジが確認できるか
- 未カバーの要件が備考欄に明記されているか

### 5. テスト設計の実現可能性

- テストデータ戦略（テナント分離を考慮したシード設計）が定義されているか
- CI 組み込み方針（PR 時に単体+統合、マージ時に E2E）が Step 3 の CI パイプライン設計と整合しているか
- Playwright の設定方針が定義されているか

### 6. 用語準拠

- テストケース名・期待値の記述が `01_glossary.md` に準拠しているか

### 7. 下流作業可能性

- Step 9（テストコード実装）の作業者が、各テストケースを迷わずコードに落とし込める粒度で書かれているか
- テストケースごとに「入力」「操作」「期待結果」が明確に定義されているか
- 各ファイル（`test_cases/*.md`）が対応するハンドラのテスト実装に必要な情報を単独で提供しているか

## 次 Step への受け渡し契約

- Step 9 へ渡すもの:
  - テストID付きのテストケース一覧（保証種別・要件ID・設計ID・テスト関数名候補・入力・期待結果を含む）
  - テストレベル別のツール・フィクスチャ設計・CI 設定方針
  - `traceability.md`（要件/設計/テストの追跡表）

---

## 成果物ファイルの扱い

| 成果物 | パス | 作成タスク |
|--------|------|-----------|
| テスト戦略 | `deliverables/docs/60_test/test_strategy.md` | 6-A |
| 認証テストケース | `deliverables/docs/60_test/test_cases/auth.md` | 6-B-1 |
| レポートテストケース | `deliverables/docs/60_test/test_cases/reports.md` | 6-B-2 |
| 明細テストケース | `deliverables/docs/60_test/test_cases/items.md` | 6-B-3 |
| 添付テストケース | `deliverables/docs/60_test/test_cases/attachments.md` | 6-B-4 |
| ワークフローテストケース | `deliverables/docs/60_test/test_cases/workflow.md` | 6-B-5 |
| ダッシュボード・カテゴリテストケース | `deliverables/docs/60_test/test_cases/dashboard.md` | 6-B-6 |
| テナント管理テストケース | `deliverables/docs/60_test/test_cases/tenant.md` | 6-B-7 |
| 横断テストケース | `deliverables/docs/60_test/test_cases/cross-cutting.md` | 6-B-8 |
| トレーサビリティ | `deliverables/docs/60_test/traceability.md` | 6-C |

---

## タスク一覧

| ID | タスク | 種別 | 依存 | 状態 |
|----|--------|------|------|------|
| 6-A | テスト戦略策定 | 基盤 | Step 5 完了、Step 5.5 完了 | 未着手 |
| 6-B-1 | 認証テストケース定義 | 機能 | 6-A | 未着手 |
| 6-B-2 | レポートテストケース定義 | 機能 | 6-A | 未着手 |
| 6-B-3 | 明細テストケース定義 | 機能 | 6-A | 未着手 |
| 6-B-4 | 添付テストケース定義 | 機能 | 6-A | 未着手 |
| 6-B-5 | ワークフローテストケース定義 | 機能 | 6-A | 未着手 |
| 6-B-6 | ダッシュボード・カテゴリテストケース定義 | 機能 | 6-A | 未着手 |
| 6-B-7 | テナント管理テストケース定義 | 機能 | 6-A | 未着手 |
| 6-B-8 | 横断テストケース定義 | 横断 | 6-B-1〜7 | 未着手 |
| 6-C | トレーサビリティ定義 | 横断 | 6-B-1〜8 | 未着手 |

### 依存グラフ

```
Step 5 完了
Step 5.5 完了
  └→ 6-A (テスト戦略)
       ├→ 6-B-1 (認証TC)          ─┐
       ├→ 6-B-2 (レポートTC)      ─┤
       ├→ 6-B-3 (明細TC)          ─┤
       ├→ 6-B-4 (添付TC)          ─┤→ 6-B-8 (横断TC) → 6-C (トレーサビリティ)
       ├→ 6-B-5 (ワークフローTC)  ─┤
       ├→ 6-B-6 (ダッシュボードTC) ─┤
       └→ 6-B-7 (テナント管理TC)  ─┘
```

---

## タスク詳細

### 6-A: テスト戦略策定

- **入力**: 上流成果物全体（特に authz.md, db_schema.md, openapi.yaml, state_machine.md、55_ui_component/）
- **出力**: `deliverables/docs/60_test/test_strategy.md`
- **作業内容**:
  - テストレベルと対象ツールの定義
    - 単体テスト: Go 標準テスト（ドメインロジック・状態遷移・バリデーション）
    - 統合テスト: Go + テスト用 DB（API エンドポイント・認証認可・DB 操作）
    - E2E テスト: Playwright（申請〜承認〜支払いの一連フロー）
  - カバレッジ基準（重要領域は高カバレッジ、UI は E2E で主要パスのみ）
  - テストデータ定義（テスト用テナント・ユーザー・ロール構成のフィクスチャ定義）
  - CI 組み込み方針（PR 時に単体+統合、マージ時に E2E）
  - テストID 命名規則（リソース略称プレフィックス: AUTH-, RPT-, ITM-, ATT-, WFL-, DSH-, TNT-）
  - 機能別ファイルと cross-cutting.md の責務境界ルール:
    - テナント分離テスト → cross-cutting.md に集約（機能別ファイルには書かない）
    - RBAC テスト: 各エンドポイントの権限別レスポンス → 機能別ファイル、ロールマトリクス全体の整合性 → cross-cutting.md
    - 状態遷移テスト → 機能別ファイル（reports.md）で完結
    - E2E シナリオ → cross-cutting.md に集約
  - 各テストケースファイルに含める標準列の定義:
    - テストID（プレフィックス + 連番）
    - テストレベル（単体/統合/E2E）
    - レイヤー（domain/repository/handler）
    - 保証種別（正常系・異常系・テナント分離・認可・状態遷移）
    - 対応要件ID（requirements.md または policies.md の ID）
    - 対応設計ID（openapi.yaml §XXX、state_machine.md §XXX 等）
    - テスト関数名候補
    - 入力（前提条件含む）
    - 期待結果
- **完了条件**:
  - テストレベル別の方針・ツール・カバレッジ基準が定義されている
  - CI でのテスト実行方針が決まっている
  - 標準列に保証種別・対応要件ID・対応設計ID が含まれている

### 6-B-1: 認証テストケース定義

- **入力**: test_strategy.md（6-A）、openapi.yaml §/api/auth/*, security.md、authz.md §認証
- **出力**: `deliverables/docs/60_test/test_cases/auth.md`
- **対応ハンドラ**: auth_handler_test.go
- **作業内容**:
  - signup/login/refresh/logout/me/password-reset の各エンドポイントテスト（エンドポイント数: 7）
  - ドメイン層テスト（Argon2id ハッシュ検証、JWT 生成・検証）
  - 標準列（テストID: AUTH-XXX、テストレベル、レイヤー、保証種別、対応要件ID、対応設計ID、テスト関数名候補、入力、期待結果）に従って記述
- **完了条件**:
  - 7 エンドポイントの正常系・異常系テストケースが網羅されている
  - ドメイン層テストが単体テストとして分類されている
  - 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている

### 6-B-2: レポートテストケース定義

- **入力**: test_strategy.md（6-A）、openapi.yaml §/api/reports/*, state_machine.md、authz.md §レポート
- **出力**: `deliverables/docs/60_test/test_cases/reports.md`
- **対応ハンドラ**: report_handler_test.go、domain/report_test.go
- **作業内容**:
  - レポート CRUD + submit のエンドポイントテスト（GET/POST /reports、GET/PUT/DELETE /reports/{id}、POST /reports/{id}/submit、/reports/all も含む）（エンドポイント数: 4）
  - ドメイン層状態遷移テスト（許可遷移 T1〜T5、禁止遷移 X1〜X10）
  - 標準列（テストID: RPT-XXX、保証種別、対応要件ID、対応設計ID）に従って記述
- **完了条件**:
  - 全エンドポイントの正常系・異常系テストケースが網羅されている
  - 許可遷移 T1〜T5 と禁止遷移 X1〜X10 が単体テストとして網羅されている
  - 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている

### 6-B-3: 明細テストケース定義

- **入力**: test_strategy.md（6-A）、openapi.yaml §/api/reports/{id}/items/*, authz.md §明細
- **出力**: `deliverables/docs/60_test/test_cases/items.md`
- **対応ハンドラ**: item_handler_test.go
- **作業内容**:
  - 明細 CRUD のエンドポイントテスト（GET/POST /items、GET/PUT/DELETE /items/{itemId}）（エンドポイント数: 3）
  - レポートが submitted 以降の状態では PUT/DELETE items は拒否される前提条件テスト
  - 標準列（テストID: ITM-XXX、保証種別、対応要件ID、対応設計ID）に従って記述
- **完了条件**:
  - 3 エンドポイントの正常系・異常系テストケースが網羅されている
  - レポート状態による操作制限テストが含まれている
  - 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている

### 6-B-4: 添付テストケース定義

- **入力**: test_strategy.md（6-A）、openapi.yaml §attachments、files.md、authz.md §添付
- **出力**: `deliverables/docs/60_test/test_cases/attachments.md`
- **対応ハンドラ**: attachment_handler_test.go
- **作業内容**:
  - uploadAttachment/listAttachments/getAttachmentDownload/deleteAttachment のエンドポイントテスト（エンドポイント数: 4）
  - MIME タイプ制限・ファイルサイズ制限のバリデーションテスト
  - 標準列（テストID: ATT-XXX、保証種別、対応要件ID、対応設計ID）に従って記述
- **完了条件**:
  - 4 エンドポイントの正常系・異常系テストケースが網羅されている
  - MIME/サイズ制限テストが含まれている
  - 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている

### 6-B-5: ワークフローテストケース定義

- **入力**: test_strategy.md（6-A）、openapi.yaml §/api/workflow/*, state_machine.md、authz.md §承認
- **出力**: `deliverables/docs/60_test/test_cases/workflow.md`
- **対応ハンドラ**: workflow_handler_test.go
- **作業内容**:
  - pending 一覧・approve/reject/pay アクション・payable 一覧のエンドポイントテスト（エンドポイント数: 5）
  - 自己承認禁止テスト
  - 標準列（テストID: WFL-XXX、保証種別、対応要件ID、対応設計ID）に従って記述
- **完了条件**:
  - 5 エンドポイントの正常系・異常系テストケースが網羅されている
  - 自己承認禁止テストが含まれている
  - 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている

### 6-B-6: ダッシュボード・カテゴリテストケース定義

- **入力**: test_strategy.md（6-A）、openapi.yaml §/api/dashboard、§/api/categories
- **出力**: `deliverables/docs/60_test/test_cases/dashboard.md`
- **対応ハンドラ**: dashboard_handler_test.go、category_handler_test.go
- **作業内容**:
  - ダッシュボード集計のロール別表示差異テスト、カテゴリ一覧取得テスト（エンドポイント数: 2）
  - 標準列（テストID: DSH-XXX、保証種別、対応要件ID、対応設計ID）に従って記述
- **完了条件**:
  - 2 エンドポイントの正常系・異常系テストケースが網羅されている
  - ロール別の集計結果差異が検証されている
  - 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている

### 6-B-7: テナント管理テストケース定義

- **入力**: test_strategy.md（6-A）、openapi.yaml §/api/tenant/*, authz.md §テナント管理
- **出力**: `deliverables/docs/60_test/test_cases/tenant.md`
- **対応ハンドラ**: tenant_handler_test.go
- **作業内容**:
  - テナント情報取得・メンバー一覧のエンドポイントテスト（エンドポイント数: 2）
  - Admin 専用認可テスト（Admin 以外のロールで 403 を返すことを検証）
  - 標準列（テストID: TNT-XXX、保証種別、対応要件ID、対応設計ID）に従って記述
- **完了条件**:
  - 2 エンドポイントの正常系・異常系テストケースが網羅されている
  - Admin 専用認可テストが含まれている
  - 全テストケースに保証種別・対応要件ID・対応設計ID が記載されている

### 6-B-8: 横断テストケース定義

- **入力**: 6-B-1〜7 の全テストケースファイル、authz.md、policies.md
- **出力**: `deliverables/docs/60_test/test_cases/cross-cutting.md`
- **作業内容**:
  - §テナント分離マトリクス: 全リソース × テナント境界越え = 404 の検証一覧
  - §RBAC マトリクス: 全エンドポイント × 全ロールの許可/拒否マトリクス
  - §E2E シナリオ: 申請→承認→支払完了の正常フロー、却下→再申請フロー等
- **完了条件**:
  - テナント分離マトリクスが全リソースを網羅している
  - RBAC マトリクスが全エンドポイント × 全ロールをカバーしている
  - 主要業務フローの E2E シナリオが定義されている

### 6-C: トレーサビリティ定義

- **入力**: 6-B-1〜8 の全テストケースファイル、requirements.md、policies.md、openapi.yaml、authz.md、state_machine.md
- **出力**: `deliverables/docs/60_test/traceability.md`
- **作業内容**:
  - requirements.md の全要件ID について、設計反映先・テスト反映先を表形式で記載
  - policies.md の全ルールID について、設計反映先・テスト反映先を記載
  - 未カバーの要件（テストケースが存在しない要件ID）を備考欄に明記
  - 将来対応（MVP 対象外）の要件についても行を設け、テスト未作成であることを明示
- **完了条件**:
  - 全要件ID の設計反映先とテスト反映先が記載されている
  - 未カバーの要件が備考欄に明記されている
  - Step 9 の実装者が「どの要件がどのテストで保証されているか」を一覧から確認できる
