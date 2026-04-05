# Step 5.5: UI コンポーネント設計 — 作業分解

## 目的

Step 5 の screens/*.md と ui-guidelines.md を元に、フロントエンドのコンポーネント構造・Props 定義・状態管理方針を確定する。FE テスト設計（Step 6 補強）と FE テスト実装（Step 9）の根拠を補完し、FE 機能実装（Step 10）の実装者が追加解釈なしで着手できる状態にする。

MUI（Material UI）を基盤とし、スコープはコンポーネントの構造設計（どのコンポーネントをどう組み合わせるか）である。ピクセル単位のビジュアル調整やビジュアルモック作成は含まない。

## この Step で決めること

- 各画面のコンポーネントツリー（親子関係・MUI コンポーネントの配置）
- 各コンポーネントの Props 型定義（TypeScript interface）
- 画面ごとの状態管理方針（ローカル state / カスタム Hook / グローバル store の使い分け）
- 共通コンポーネント一覧と API 仕様（Props・振る舞い・使用箇所）
- コンポーネントと screens/*.md の対応関係（トレーサビリティ）

## 上流成果物（入力）

| 成果物 | パス | 用途 |
|--------|------|------|
| 画面一覧 | `deliverables/docs/40_basic_design/screens.md` | 画面 ID・URL・共通 UI パターン |
| 画面遷移図 | `deliverables/docs/40_basic_design/ui_flow.md` | 遷移・認証状態制御 |
| UI デザインガイドライン | `deliverables/docs/50_detail_design/ui-guidelines.md` | MUI テーマ・コンポーネント使用方針・カスタムコンポーネント一覧 |
| 画面詳細仕様 | `deliverables/docs/50_detail_design/screens/*.md` | 入力項目・バリデーション・ロール別差異・レイアウト |
| アーキテクチャ設計 | `deliverables/docs/30_arch/architecture.md` | フロントエンド構成・ディレクトリ |
| OpenAPI 定義 | `deliverables/docs/50_detail_design/openapi.yaml` | API レスポンス型（コンポーネント Props の導出元） |
| 認可設計 | `deliverables/docs/50_detail_design/authz.md` | ロール別表示制御の根拠 |
| 既存 FE スケルトン | `expense-saas/frontend/src/` | Step 8 で構築済みのディレクトリ構成・既存コンポーネント |

## 成果物（出力）

| 成果物 | パス | 内容 |
|--------|------|------|
| 共通コンポーネント設計 | `deliverables/docs/55_ui_component/common-components.md` | 共通コンポーネント一覧・Props 定義・使用箇所マトリクス |
| 画面別コンポーネント設計 | `deliverables/docs/55_ui_component/screens/*.md` | 画面ごとのコンポーネントツリー・Props 定義・状態管理 |
| 状態管理方針 | `deliverables/docs/55_ui_component/state-management.md` | グローバル/ローカル状態の使い分け・カスタム Hook 一覧 |
| FE テストケース補強 | `deliverables/docs/60_test/test_cases/*.md`（既存ファイル更新） | コンポーネント単位の FE テストケース追加 |

### 配置ディレクトリの根拠

`50_detail_design/` の補完成果物として `55_ui_component/` に配置する。`50_detail_design/screens/*.md` と同階層に混在させない理由は、screens/*.md が「画面仕様」（What: 何を表示するか）の正本であり、コンポーネント設計は「UI 実装構造」（How: どう分割するか）であり、抽象度が異なるためである。

## 各成果物の責務

### common-components.md

- 目的:
  - 複数画面で共有するコンポーネントの一覧・Props 定義・使用箇所を定義する
  - ui-guidelines.md の「カスタム必要」コンポーネント（AppDataGrid, AppTextField, AppSelect, AppDatePicker, AppHeader, AppSidebar）の具体的な Props 型を確定する
  - 業務固有の共通コンポーネント（StatusChip, ConfirmDialog, EmptyState 等）を洗い出し、Props 型を定義する
- 含めるべき内容:
  - コンポーネント名・配置パス・Props 型定義（TypeScript interface）
  - 使用箇所マトリクス（どの画面で使われるか）
  - MUI コンポーネントとの対応関係
  - レイアウトコンポーネント（AppLayout, AuthLayout）の責務・Props
- 含めない内容:
  - コンポーネントの実装コード（Step 10 に委譲）
  - ピクセル単位のスタイル詳細（ui-guidelines.md が正本）

### screens/*.md（画面別コンポーネント設計）

- 目的:
  - 画面単位のコンポーネントツリーと各コンポーネントの Props 型を定義する
  - 50_detail_design/screens/*.md の各 UI 領域（レイアウトセクション）とコンポーネントの対応関係を明示する
- 含めるべき内容:
  - コンポーネントツリー（親子関係を図示）
  - 各コンポーネントの Props 型定義（TypeScript interface）
  - 画面固有のコンポーネントの責務
  - 50_detail_design/screens/*.md のセクション番号との対応
  - 各コンポーネントのデータフロー（どの API / store からデータを取得し、どの Props で子に渡すか）
- 含めない内容:
  - 入力項目・バリデーションルール・API 入出力の詳細（50_detail_design/screens/*.md が正本）
  - 全画面共通のコンポーネント詳細（common-components.md が正本）

### state-management.md

- 目的:
  - 状態管理の設計方針を定義し、全画面で一貫した状態管理パターンを確立する
- 含めるべき内容:
  - 状態カテゴリと管理方針（サーバー状態 / クライアント状態 / UI 状態の区分）
  - カスタム Hook 一覧（名前・責務・入出力の型）
  - グローバル store の構成（Zustand store のスライス定義）
  - フォーム状態管理の方針
  - 非同期処理パターン（データフェッチ・ミューテーション・楽観的更新の方針）
- 含めない内容:
  - 状態管理ライブラリの実装コード（Step 10 に委譲）
  - バックエンドの状態管理（state_machine.md が正本）

## 正本テーブル

| 情報カテゴリ | 正本文書 | 参照・要約を許可する文書 |
|-------------|---------|------------------------|
| 共通コンポーネント Props | `55_ui_component/common-components.md` | `55_ui_component/screens/*.md` |
| 画面別コンポーネントツリー | `55_ui_component/screens/*.md` | テスト文書 |
| 状態管理方針 | `55_ui_component/state-management.md` | `55_ui_component/screens/*.md` |
| 画面入力項目・バリデーション | `50_detail_design/screens/*.md`（Step 5 正本） | `55_ui_component/screens/*.md` は参照のみ |
| MUI テーマ・使用方針 | `50_detail_design/ui-guidelines.md`（Step 5 正本） | `55_ui_component/common-components.md` は参照のみ |

## トレーサビリティ要件

- 各画面別コンポーネント設計に、対応する `50_detail_design/screens/*.md` の画面 ID とセクション番号を記載する
- 各共通コンポーネントに、使用箇所の画面 ID を記載する
- 各カスタム Hook に、対応する API エンドポイント（openapi.yaml の参照）を記載する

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

- 全 13 画面のコンポーネントツリーが `55_ui_component/screens/*.md` に定義されている
- 全コンポーネントに Props 型定義（TypeScript interface）が記載されている
- 共通コンポーネント一覧が `common-components.md` に定義され、使用箇所マトリクスが完成している
- 状態管理方針が `state-management.md` に定義され、カスタム Hook 一覧が含まれている
- 各コンポーネント設計が `50_detail_design/screens/*.md` のセクション番号で追跡可能である
- FE テストケース（`60_test/test_cases/*.md`）にコンポーネント単位のテストケースが追加されている
- Step 9 の FE テスト実装者が、コンポーネント単位のテスト対象を特定できる
- Step 10 の FE 実装者が、追加解釈なしでコンポーネント実装に着手できる

## 品質ゲート

- PASS 条件:
  - Step 9 が FE テストケースをコンポーネント単位・Props 単位で実装できる
  - Step 10 の FE 実装者がコンポーネントツリー・Props 定義を見て実装できる
  - 50_detail_design/screens/*.md の全 UI 領域がコンポーネントツリーでカバーされている
  - 共通コンポーネントの使用箇所に漏れがない
  - FE テストケースがコンポーネント設計に基づいて補強されている
- FAIL 条件:
  - コンポーネントツリーが存在しない画面がある
  - Props 型定義が未定義のコンポーネントがある
  - 50_detail_design/screens/*.md とコンポーネント設計の対応が追跡できない
  - 共通コンポーネントの Props が画面ごとに矛盾する定義になっている
  - FE テストケースが補強されていない

## レビュー観点

### 1. 上流整合性

- コンポーネントツリーが `50_detail_design/screens/*.md` のレイアウト構成と一致しているか
- Props 型が `openapi.yaml` のレスポンス型と整合しているか
- ロール別表示制御が `authz.md` の認可ルールと一致しているか
- コンポーネント使用方針が `ui-guidelines.md` に準拠しているか

### 2. 内部整合性（Step 5.5 成果物間）

- `common-components.md` の共通コンポーネントが `screens/*.md` で正しく参照されているか
- `state-management.md` のカスタム Hook が `screens/*.md` のデータフローと一致しているか
- 同一コンポーネントの Props 定義が画面間で矛盾していないか

### 3. 実装可能性

- コンポーネント分割粒度が実装に適しているか（過度な分割・不十分な分割がないか）
- Props の型定義が TypeScript として妥当か（any の濫用がないか）
- 状態管理パターンが既存のスケルトン（Step 8）と整合しているか

### 4. テスト容易性

- 各コンポーネントが単体テスト可能な粒度に分割されているか
- Props 経由でデータを受け取る設計になっているか（テスト時にモックしやすい）
- 副作用（API 呼び出し等）がカスタム Hook に集約され、コンポーネントから分離されているか

### 5. 用語準拠

- 全成果物の用語が `glossary.md` に準拠しているか

### 6. スコープ準拠

- MVP スコープ外のコンポーネントが含まれていないか

## 次 Step への受け渡し契約

- Step 6（テスト設計 — FE テストケース補強）へ渡すもの:
  - コンポーネント一覧と Props 型定義（FE テストケースのテスト対象・入力・期待結果の根拠）
  - カスタム Hook 一覧（Hook の単体テスト設計の入力）
  - 共通コンポーネントの使用箇所マトリクス（テストカバレッジ計画の入力）
- Step 9（テストコード実装）へ渡すもの:
  - コンポーネント Props 型定義（テストの入力値設計の根拠）
  - 状態管理方針（モック戦略の根拠）
  - 補強済み FE テストケース（FE テストコードの実装根拠）
- Step 10（機能実装）へ渡すもの:
  - 画面別コンポーネントツリー（FE 実装の設計図）
  - 共通コンポーネント Props 定義（共通 UI 基盤実装の入力）
  - 状態管理方針・カスタム Hook 一覧（状態管理実装の入力）

---

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 5.5-A | 共通コンポーネント設計 | ui-guidelines.md, screens.md §4, screens/*.md（全画面横断で共通要素を洗い出し） | `common-components.md` | - | 5.5-B と並列可 | 未着手 |
| 5.5-B | 状態管理方針策定 | architecture.md §FE, openapi.yaml, 既存スケルトン（hooks/, stores/） | `state-management.md` | - | 5.5-A と並列可 | 未着手 |
| 5.5-C-1 | 画面別コンポーネント設計（認証系） | screens/auth-*.md（4画面）, common-components.md, state-management.md | `screens/auth-*.md`（4ファイル） | 5.5-A, 5.5-B | 他 5.5-C-* と並列可 | 未着手 |
| 5.5-C-2 | 画面別コンポーネント設計（ダッシュボード） | screens/dashboard.md, common-components.md, state-management.md | `screens/dashboard.md` | 5.5-A, 5.5-B | 他 5.5-C-* と並列可 | 未着手 |
| 5.5-C-3 | 画面別コンポーネント設計（レポート系） | screens/report-*.md（4画面）, common-components.md, state-management.md | `screens/report-*.md`（4ファイル） | 5.5-A, 5.5-B | 他 5.5-C-* と並列可 | 未着手 |
| 5.5-C-4 | 画面別コンポーネント設計（ワークフロー系） | screens/workflow-*.md（2画面）, common-components.md, state-management.md | `screens/workflow-*.md`（2ファイル） | 5.5-A, 5.5-B | 他 5.5-C-* と並列可 | 未着手 |
| 5.5-C-5 | 画面別コンポーネント設計（管理系） | screens/admin-*.md（2画面）, common-components.md, state-management.md | `screens/admin-*.md`（2ファイル） | 5.5-A, 5.5-B | 他 5.5-C-* と並列可 | 未着手 |
| 5.5-D | Step 5.5 横断レビュー | Step 5.5 成果物全体 | レビュー完了状態 | 5.5-C-1〜5 | - | 未着手 |
| 5.5-E | FE テストケース補強 | Step 5.5 成果物, 既存 test_cases/*.md | `test_cases/*.md`（既存ファイル更新） | 5.5-D | - | 未着手 |

### 依存グラフ

```
Step 5 完了
  ├→ 5.5-A (共通コンポーネント設計)    ─┐
  └→ 5.5-B (状態管理方針策定)          ─┤
                                        ├→ 5.5-C-1 (認証系 4画面)        ─┐
                                        ├→ 5.5-C-2 (ダッシュボード 1画面)  ─┤
                                        ├→ 5.5-C-3 (レポート系 4画面)     ─┤→ 5.5-D (横断レビュー) → 5.5-E (FE テストケース補強)
                                        ├→ 5.5-C-4 (ワークフロー系 2画面) ─┤
                                        └→ 5.5-C-5 (管理系 2画面)        ─┘
```

**最大並列数**: 5.5-A と 5.5-B は並列。完了後に 5.5-C-1〜5 が5並列。

---

## タスク詳細

### 5.5-A: 共通コンポーネント設計

- **入力**: ui-guidelines.md, screens.md §4（共通UIパターン）, screens/*.md（全13画面を横断して共通要素を抽出）
- **出力**: `deliverables/docs/55_ui_component/common-components.md`
- **作業内容**:
  - ui-guidelines.md §4「カスタム必要」の6コンポーネント（AppDataGrid, AppTextField, AppSelect, AppDatePicker, AppHeader, AppSidebar）の Props 型を TypeScript interface として定義する
  - 全画面を横断して抽出する業務共通コンポーネントの洗い出しと Props 定義:
    - レイアウト系: AppLayout（認証済み共通レイアウト）、AuthLayout（未認証レイアウト）
    - フィードバック系: ConfirmDialog（screens.md §4.6 の確認ダイアログ）、AppToast（§8 トースト通知）
    - 表示系: StatusChip（§5 ステータスバッジ）、EmptyState（§4.7 空状態メッセージ）、PageSkeleton（§4.5 ローディング）
    - ナビゲーション系: AppBreadcrumbs（パンくず）
  - 使用箇所マトリクス（コンポーネント x 画面 ID）
  - 各コンポーネントの配置先ディレクトリ（components/layout/, components/ui/ 等）
- **完了条件**:
  - 全共通コンポーネントに Props 型定義がある
  - 使用箇所マトリクスが全13画面をカバーしている
  - ui-guidelines.md の「カスタム必要」コンポーネントが全て含まれている

### 5.5-B: 状態管理方針策定

- **入力**: architecture.md §FE, openapi.yaml, 既存スケルトン（hooks/useAuth.ts, hooks/useReports.ts, stores/auth.ts）
- **出力**: `deliverables/docs/55_ui_component/state-management.md`
- **作業内容**:
  - 状態カテゴリの定義:
    - サーバー状態（API レスポンスデータ）: データフェッチ・キャッシュ・再検証の方針
    - クライアント状態（認証トークン・ユーザー情報）: Zustand store の設計
    - UI 状態（モーダル開閉・ローディング・フォーム入力値）: ローカル state の方針
  - カスタム Hook 一覧（各 Hook の入出力型を含む）
  - フォーム状態管理の方針（ライブラリ選定と理由）
  - エラーハンドリングの状態管理パターン
  - 既存スケルトン（stores/auth.ts, hooks/useAuth.ts）との整合性確認
- **完了条件**:
  - 状態カテゴリの使い分け方針が明文化されている
  - 全 API エンドポイントに対応するカスタム Hook が列挙されている
  - 各 Hook の入出力型が定義されている

### 5.5-C-1〜5: 画面別コンポーネント設計

各タスクで共通する作業内容を以下に示す。画面グループごとに対象画面が異なる。

- **入力**: 対象画面の `50_detail_design/screens/*.md`, `common-components.md`（5.5-A）, `state-management.md`（5.5-B）
- **出力**: `deliverables/docs/55_ui_component/screens/{画面名}.md`
- **作業内容（各画面について）**:
  1. `50_detail_design/screens/*.md` のレイアウトセクションからコンポーネントツリーを導出する
  2. 各コンポーネントの Props 型を TypeScript interface で定義する
  3. データフロー図を記載する（API → Hook → 親コンポーネント → 子コンポーネントへの Props 伝播）
  4. `50_detail_design/screens/*.md` のセクション番号との対応表を記載する
  5. 共通コンポーネント（common-components.md）の使用箇所を明示する
- **ファイル命名規則**: `50_detail_design/screens/*.md` と同名（例: `report-detail.md`）

#### 5.5-C-1: 認証系（4画面）

対象: auth-signup.md, auth-login.md, auth-password-reset-request.md, auth-password-reset.md

#### 5.5-C-2: ダッシュボード（1画面）

対象: dashboard.md

#### 5.5-C-3: レポート系（4画面）

対象: report-list.md, report-create.md, report-edit.md, report-detail.md

#### 5.5-C-4: ワークフロー系（2画面）

対象: workflow-pending.md, workflow-payable.md

#### 5.5-C-5: 管理系（2画面）

対象: admin-all-reports.md, admin-tenant.md

### 5.5-D: Step 5.5 横断レビュー

- **入力**: Step 5.5 成果物全体（common-components.md, state-management.md, screens/*.md）
- **作業内容**:
  - 共通コンポーネントの Props 定義が画面間で一貫しているか検証
  - カスタム Hook の使用箇所が state-management.md と screens/*.md で整合しているか検証
  - 50_detail_design/screens/*.md の全 UI 領域がコンポーネントツリーでカバーされているか検証
  - ui-guidelines.md との準拠性確認
- **完了条件**: 品質ゲートの全条件を満たしている

### 5.5-E: FE テストケース補強

- **入力**: Step 5.5 成果物全体, 既存 `test_cases/*.md`
- **出力**: `test_cases/*.md`（既存ファイル更新）
- **作業内容**:
  - 各テストケースファイルに FE コンポーネントテストのセクションを追加する
  - テスト対象: コンポーネント Props → 表示結果、カスタム Hook → 状態変化
  - テストケース ID の命名: 既存 ID 体系を拡張する（例: `AUTH-FE-001`）
  - 各テストケースに対応するコンポーネント名と Props 型への参照を含める
- **完了条件**:
  - 全画面の主要コンポーネントに対する FE テストケースが追加されている
  - テストケースからコンポーネント設計への追跡が可能である
  - 既存 BE テストケースとの整合性が保たれている

### タスク完了時の更新義務

各担当はレビュー依頼前に、少なくとも以下を更新または明記すること。

- 定義したコンポーネント・Props・Hook の一覧
- 共通コンポーネントへの変更・追加がある場合、その内容
- 依存タスクが取り込むべき変更点
