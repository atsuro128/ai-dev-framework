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

## 完了条件

- 全 13 画面のコンポーネントツリーが `55_ui_component/screens/*.md` に定義されている
- 全コンポーネントに Props 型定義（TypeScript interface）が記載されている
- 共通コンポーネント一覧が `common-components.md` に定義され、使用箇所マトリクスが完成している
- 状態管理方針が `state-management.md` に定義され、カスタム Hook 一覧が含まれている
- 各コンポーネント設計が `50_detail_design/screens/*.md` のセクション番号で追跡可能である
- Step 6 のテスト設計者が、コンポーネント単位の FE テスト対象を特定できる
- Step 10 の FE 実装者が、追加解釈なしでコンポーネント実装に着手できる

## 品質ゲート

- PASS 条件:
  - Step 9 が FE テストケースをコンポーネント単位・Props 単位で実装できる
  - Step 10 の FE 実装者がコンポーネントツリー・Props 定義を見て実装できる
  - 50_detail_design/screens/*.md の全 UI 領域がコンポーネントツリーでカバーされている
  - 共通コンポーネントの使用箇所に漏れがない
- FAIL 条件:
  - コンポーネントツリーが存在しない画面がある
  - Props 型定義が未定義のコンポーネントがある
  - 50_detail_design/screens/*.md とコンポーネント設計の対応が追跡できない
  - 共通コンポーネントの Props が画面ごとに矛盾する定義になっている
  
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

---
