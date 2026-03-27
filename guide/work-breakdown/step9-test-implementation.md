# Step 9: テストコード実装 — 作業分解

## 概要

Step 6 で設計したテストケース（test_cases/*.md）を実際のテストコードに変換する。全テストが「失敗する」状態で CI に組み込む。Step 8 で生成したスケルトン（interface + スタブ）があるためコンパイルは通る。

## 前提

### 上流成果物（入力）

| 成果物 | パス |
|--------|------|
| テスト戦略 | `deliverables/docs/60_test/test_strategy.md` |
| テストケース（認証） | `deliverables/docs/60_test/test_cases/auth.md` |
| テストケース（レポート） | `deliverables/docs/60_test/test_cases/reports.md` |
| テストケース（明細） | `deliverables/docs/60_test/test_cases/items.md` |
| テストケース（添付） | `deliverables/docs/60_test/test_cases/attachments.md` |
| テストケース（ワークフロー） | `deliverables/docs/60_test/test_cases/workflow.md` |
| テストケース（ダッシュボード） | `deliverables/docs/60_test/test_cases/dashboard.md` |
| テストケース（テナント管理） | `deliverables/docs/60_test/test_cases/tenant.md` |
| OpenAPI | `deliverables/docs/50_detail_design/openapi.yaml` |
| DB スキーマ | `deliverables/docs/50_detail_design/db_schema.md` |
| 認可設計 | `deliverables/docs/50_detail_design/authz.md` |
| 状態遷移設計 | `deliverables/docs/20_domain/state_machine.md` |
| 添付ファイル設計 | `deliverables/docs/50_detail_design/files.md` |
| セキュリティ設計 | `deliverables/docs/50_detail_design/security.md` |
| Step 8 のスケルトン | `expense-saas/apps/` |

## チケット起票手順

Step 着手時に、指揮役が以下の手順でチケットを起票し、progress.md に進捗一覧を記載する。

1. 本 work-breakdown の「タスク一覧」から起票対象の成果物を確認する
2. 各成果物について、チケットテンプレート（`templates/ticket-template.md`）に従いチケットファイルを作成する
   - 「責務」欄: 本 work-breakdown の「各成果物の責務」から該当成果物の内容を転記する
   - 「入力」欄: 本 work-breakdown の「上流入力」と各成果物の責務定義を参照し、上流成果物の具体的なセクション・IDを記載する
   - 「完了条件」欄: 本 work-breakdown の「完了条件」から該当成果物に関する条件を抽出する
   - 「テンプレート」欄: 出力フォーマットのテンプレートがあれば記載する
   - 「依存」欄: 本 work-breakdown の「タスク一覧」の依存列を参照する
3. `progress-management/progress.md` の該当 Step セクションにチケット一覧と状態を記載する

### 完了条件（Step 全体）

- test_cases/*.md の全テストケースが実際のテストコードとして実装されている
- 全テストがコンパイルされ、実行可能な状態（ただし全て失敗する）
- CI でテスト実行が組み込まれている（失敗は許容）

### 作業ルール（並列実装向け）

- 各タスクは `1 テストケースファイル = 1 担当` を原則とし、担当外ファイルの直接編集は避ける
- 認証テスト担当（9-A）は、他タスクが使う共通 fixture / helper の初版を作成する
- 他タスク担当は、共通 fixture / helper を重複作成せず、拡張が必要な場合は Lead 判断のうえ既存ファイルへ追加する
- 各テストケース ID は、対応するテスト関数名またはテストブロックから追跡可能にする
- レビュー依頼時には、追加した fixture / helper、他タスクへの影響、未解決の前提を明記する
- マージ順は依存グラフに従う。共通 fixture / helper の変更が入る場合、依存先タスクは取り込み後に再確認する

---

## レビュー観点

### テストコード品質

- test_cases/*.md の全テストケースがコードとして実装されているか
- テストケース ID とテストコードの対応が追跡可能か
- テストデータ・フィクスチャが適切に定義されているか
- テストの独立性が確保されているか（テスト間の順序依存がないか）
- 共通 fixture / helper の責務が集中管理され、担当ごとの重複実装が発生していないか
- テストコードがコンパイルされ、実行可能な状態になっているか
- 失敗するテストが、未実装を示す期待どおりの失敗であり、環境不備・初期化漏れ・テスト破損による失敗になっていないか
- fail / skip / TODO の扱いが明示され、意図不明のスキップや暫定回避が残っていないか
- Step 8 で固定した共通契約（エラー形式、認証/テナントコンテキスト、共通 helper 配置など）に従ってテストが記述されているか
- CI でテスト実行が組み込まれ、失敗が意図どおり検出・可視化される状態か

---

## 成果物ファイルの扱い

| 成果物 | 出力先 | 作成タスク |
|--------|--------|-----------|
| Go テストコード | `expense-saas/apps/api/` 内各所 | 9-A〜9-G |
| フロントエンドテストコード | `expense-saas/apps/web/` 内各所 | 9-A〜9-G |

---

## タスク一覧

各タスクはテストケースファイル単位。テストコードの実装のみ（機能実装は Step 10）。

| ID | タスク | テストケース | 依存 | 状態 |
|----|--------|-------------|------|------|
| 9-A | 認証テスト | auth.md（80件） | Step 8 完了 | 未着手 |
| 9-B | レポートテスト | reports.md（90件） | 9-A | 未着手 |
| 9-C | ダッシュボードテスト | dashboard.md（25件） | 9-A | 未着手 |
| 9-D | テナント管理テスト | tenant.md（11件） | 9-A | 未着手 |
| 9-E | 明細テスト | items.md（75件） | 9-B | 未着手 |
| 9-F | ワークフローテスト | workflow.md（62件） | 9-B | 未着手 |
| 9-G | 添付ファイルテスト | attachments.md（54件） | 9-E | 未着手 |

### 依存グラフ

（依存はテスト間の共通フィクスチャ・ヘルパーの関係に基づく）

```
Step 8 完了
  └→ 9-A (認証テスト) ─┬→ 9-B (レポートテスト) ─┬→ 9-E (明細テスト) → 9-G (添付テスト)
                        ├→ 9-C (ダッシュボードテスト) └→ 9-F (ワークフローテスト)
                        └→ 9-D (テナント管理テスト)
```

**最大並列数**: 認証テスト完了後に3並列、レポートテスト完了後に2並列

---

## タスク詳細

### 9-A: 認証テスト

- **テストケース**: test_cases/auth.md（80件）
- **入力**: auth.md, openapi.yaml §認証, security.md
- **出力**: Go テストコード（`apps/api/internal/` §認証）、フロントエンドテストコード
- **作業内容**:
  - 単体テスト: Argon2id ハッシュ/検証、JWT 生成/検証
  - 統合テスト: 各認証エンドポイント、無効トークンで 401
  - 共通テストヘルパー・フィクスチャの作成（他タスクでも使用）
- **完了条件**:
  - auth.md の全テストケースがテストコードとして実装されている
  - コンパイルが通る（テスト自体は失敗する）
  - 他タスクが再利用する共通 fixture / helper の配置先と利用方法が明示されている

### 9-B: レポートテスト

- **テストケース**: test_cases/reports.md（90件）
- **入力**: reports.md, openapi.yaml §レポート, state_machine.md, authz.md
- **出力**: Go テストコード、フロントエンドテストコード
- **作業内容**:
  - レポート CRUD テスト、状態遷移テスト（全パターン）、テナント分離テスト、RBAC テスト
- **完了条件**:
  - reports.md の全テストケースがテストコードとして実装されている

### 9-C: ダッシュボードテスト

- **テストケース**: test_cases/dashboard.md（25件）
- **入力**: dashboard.md, openapi.yaml §ダッシュボード
- **出力**: Go テストコード、フロントエンドテストコード
- **作業内容**:
  - 集計値テスト、ロール別表示テスト、テナント分離テスト
- **完了条件**:
  - dashboard.md の全テストケースがテストコードとして実装されている

### 9-D: テナント管理テスト

- **テストケース**: test_cases/tenant.md（11件）
- **入力**: tenant.md, openapi.yaml §テナント, authz.md
- **出力**: Go テストコード、フロントエンドテストコード
- **作業内容**:
  - メンバー一覧テスト、Admin 専用アクセステスト、テナント分離テスト
- **完了条件**:
  - tenant.md の全テストケースがテストコードとして実装されている

### 9-E: 明細テスト

- **テストケース**: test_cases/items.md（75件）
- **入力**: items.md, openapi.yaml §明細, db_schema.md
- **出力**: Go テストコード、フロントエンドテストコード
- **作業内容**:
  - 明細 CRUD テスト、カテゴリ選択テスト、金額バリデーションテスト、レポート連動削除テスト
- **完了条件**:
  - items.md の全テストケースがテストコードとして実装されている

### 9-F: ワークフローテスト

- **テストケース**: test_cases/workflow.md（62件）
- **入力**: workflow.md, openapi.yaml §ワークフロー, authz.md, state_machine.md
- **出力**: Go テストコード、フロントエンドテストコード
- **作業内容**:
  - 承認/却下/差戻し/支払完了テスト、自己承認禁止テスト、RBAC テスト
- **完了条件**:
  - workflow.md の全テストケースがテストコードとして実装されている

### 9-G: 添付ファイルテスト

- **テストケース**: test_cases/attachments.md（54件）
- **入力**: attachments.md, openapi.yaml §添付, files.md, authz.md
- **出力**: Go テストコード、フロントエンドテストコード
- **作業内容**:
  - MIME/サイズ制限テスト、署名付き URL テスト、認可テスト、テナント分離テスト
- **完了条件**:
  - attachments.md の全テストケースがテストコードとして実装されている

### タスク完了時の更新義務

各担当はレビュー依頼前に、少なくとも以下を更新または明記すること。

- 実装したテストケース ID とテストコードの対応
- 新規追加または変更した fixture / helper の一覧
- 依存タスクが取り込むべき変更点
