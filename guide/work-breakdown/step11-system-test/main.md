# Step 11: システムテスト・UAT — 作業分解

## 目的

全機能実装完了後に横断的な品質検証を行い、ユーザーによる受け入れ確認（UAT）を実施する。ローカル動作確認 → テスト実装・実行 → 横断レビュー → デプロイ → UAT の順に進める。

## ブランチ戦略

機能ブランチを使用。命名規則は workflow.md のブランチ運用を参照。

## この Step で決めること

- システムテストおよび UAT の範囲（横断テストケースの網羅対象、UAT で確認する画面・フロー）
- テスト合格基準（全テストケース通過、ブロッカーゼロ）
- UAT 実施者・確認フロー・問題分類基準（ブロッカー / 非ブロッカー）
- リリース可否を判断する最終基準

## 上流成果物（入力）

[`review.md`](review.md) を参照。

## 成果物（出力）

| 成果物 | パス |
|--------|------|
| ローカル動作確認結果 | issue コメントまたは進捗管理ディレクトリ内 |
| 横断テストコード（Go） | `expense-saas/internal/handler/cross_cutting_test.go`, `rate_limit_test.go` |
| E2E テストコード（Playwright） | `expense-saas/e2e/` |
| E2E 基盤設定 | `expense-saas/e2e/playwright.config.ts`, `expense-saas/package.json`（依存追加） |
| レビューレポート | 進捗管理ディレクトリ内 |
| デプロイ済み環境 | AWS（ADR-0004 準拠） |

## タスク一覧

| ID | タスク | 入力 | 出力 | 依存 | 並列可 | 状態 |
|----|--------|------|------|------|--------|------|
| 11-A | ローカル動作確認 | docker-compose.yml, screens/*.md, manual_checklists/smoke_check.md | 粗出し issue リスト | Step 10 全完了（10-A〜10-G） | — | 未着手 |
| 11-B | 横断テスト（Go） | test_strategy.md, test_cases/cross-cutting.md §1§2§4, 全機能の実装コード | cross_cutting_test.go, rate_limit_test.go | 11-A | 11-C と並列可 | 未着手 |
| 11-C | E2E テスト（Playwright） | test_strategy.md §10, test_cases/cross-cutting.md §3, 全機能の実装コード | e2e/ 配下のテストコード・設定 | 11-A | 11-B と並列可 | 未着手 |
| 11-D | 横断レビュー | 全機能の実装コード・テストコード, 設計成果物全体 | レビューレポート | 11-B, 11-C | — | 未着手 |
| 11-E | デプロイ・スモークテスト | 運用設計, deploy.yml, architecture.md, ADR-0004 | デプロイ済み環境, スモークテスト結果 | 11-D | — | 未着手 |
| 11-F | UAT | デプロイ済み環境, screens/*.md, manual_checklists/uat_check.md, usecases.md | UAT 確認結果（ブロッカー issue の有無） | 11-E | — | 未着手 |

### 依存グラフ

```
Step 10 全完了（10-A〜10-G）
  └→ 11-A (ローカル動作確認)
       ├→ 11-B (横断テスト: Go) ──────┐
       └→ 11-C (E2E テスト: Playwright) ┤
                                        └→ 11-D (横断レビュー)
                                              └→ 11-E (デプロイ・スモークテスト)
                                                    └→ 11-F (UAT)
```

---

## 成果物ファイルの扱い

| 成果物カテゴリ | 配置先 | 作成タスク |
|----------------|--------|-----------|
| ローカル動作確認結果 | issue コメントまたは進捗管理ディレクトリ内 | 11-A |
| 横断テストコード（Go） | `expense-saas/internal/handler/` | 11-B |
| E2E テストコード（Playwright） | `expense-saas/e2e/` | 11-C |
| E2E 基盤設定 | `expense-saas/e2e/playwright.config.ts`, `expense-saas/package.json` | 11-C |
| レビューレポート | 進捗管理ディレクトリ内 | 11-D |
| デプロイ済み環境 | AWS（ADR-0004 のインフラ構成に準拠） | 11-E |

---

## タスク詳細

### 11-A: ローカル動作確認

- **入力**:
  - `docker-compose.yml`
  - 画面仕様（`deliverables/docs/50_detail_design/screens/*.md`）
  - **スモークチェックリスト（`deliverables/docs/60_test/manual_checklists/smoke_check.md`）** — Step 6-D 成果物、確認項目の正本
- **出力**: 粗出し issue リスト（画面の崩れ、操作不能、明らかなバグ）
- **作業内容**:
  - `docker compose up` でフロントエンド・API・DB・（必要に応じて MinIO）をローカル起動
  - **smoke_check.md の全項目**をブラウザで実施（ロール別導線、通信中の挙動、エラー表示、添付、レスポンシブ、日本語 UI、タイムスタンプ、ページネーション、キャッシュ整合性）
  - 発見した問題を issue として起票（ブロッカー / 非ブロッカーを分類）
  - ブロッカーがあれば修正してから次のタスクに進む
- **完了条件**:
  - docker compose でフロントエンド・API・DB が起動し、ブラウザからアクセスできる
  - `smoke_check.md` の全項目が実施され、結果が記録されている
  - ブロッカーとなる問題がない（または修正済み）

### 11-B: 横断テスト（Go）

- **テストケース**: test_cases/cross-cutting.md §1（テナント分離: CRS-001〜CRS-016）、§2（RBAC: CRS-021〜CRS-054）、§4（非機能: CRS-076〜CRS-088）
- **入力**: test_strategy.md, test_cases/cross-cutting.md §1§2§4, authz.md, security.md, 全機能の実装コード
- **出力**: `cross_cutting_test.go`（CRS-001〜CRS-054）、`rate_limit_test.go`（CRS-076〜CRS-088）
- **作業内容**:
  - テナント分離テスト（CRS-001〜CRS-016）: 全リソース x テナント越境 = 404 の検証
  - RBAC マトリクステスト（CRS-021〜CRS-054）: 全エンドポイント x 全ロールの認可検証。機能別テストと重複するケースはクロス参照のみ（cross-cutting.md 実装ガイド参照）
  - 非機能テスト（CRS-076〜CRS-088）: レート制限・レスポンスタイムの検証
  - テナントBフィクスチャの投入（test_strategy.md §4.5 参照）
- **完了条件**:
  - CRS-001〜CRS-016（テナント分離）の全テストケースが実装され CI で通過している
  - CRS-021〜CRS-054（RBAC）のうち、機能別テストでカバーされないケースが実装され CI で通過している
  - CRS-076〜CRS-088（非機能）の全テストケースが実装され CI で通過している

### 11-C: E2E テスト（Playwright）

- **テストケース**: test_cases/cross-cutting.md §3（E2E シナリオ: CRS-055〜CRS-075）
- **入力**: test_strategy.md §10（Playwright E2E 方針: ブラウザ選定・ファイル配置・テストアカウント）、test_cases/cross-cutting.md §3, 全機能の実装コード
- **出力**: `expense-saas/e2e/` 配下のテストコード・設定ファイル
- **作業内容**:
  - **基盤セットアップ**:
    - Playwright 依存の追加（`package.json` に `@playwright/test` を追加）
    - `expense-saas/e2e/` ディレクトリ作成
    - `playwright.config.ts` 作成（Chromium のみ、test_strategy.md §10.1 準拠）
    - E2E 用フィクスチャ投入の仕組み構築（`e2e/setup.ts`）
    - docker-compose.yml に E2E 実行用の設定追加が必要であれば対応
  - **テスト実装**:
    - フロー1: 申請 → 承認 → 支払完了（CRS-055〜CRS-065）: `e2e/flow1_test.ts`
    - フロー2: 却下 → 再申請（CRS-066〜CRS-072）: `e2e/flow2_test.ts`
    - フロー3（オプション）: Admin テナント管理（CRS-073〜CRS-075）: `e2e/flow3_admin_test.ts` — 低優先度、ベストエフォート
  - CI ワークフローに Playwright テストステップを追加
- **完了条件**:
  - Playwright の基盤（依存・設定ファイル・ディレクトリ）がセットアップされている
  - CRS-055（フロー1）と CRS-066（フロー2）の E2E テストが実装され、ローカルまたは CI で通過している
  - 申請 → 承認 → 支払の一連フローが UI 操作で通ることが E2E テストで検証されている

### 11-D: 横断レビュー

- **入力**: 全機能の実装コード・テストコード、設計成果物全体
- **出力**: レビューレポート
- **作業内容**:
  - テスト品質・網羅性チェック（test_cases/*.md との対応）
  - 全機能横断レビュー（セキュリティ・設計整合性・共通基盤の正しい使用）
  - Step 8（基盤構築）で固定した共通契約が最終実装で崩れていないか確認
  - ブロッカーがあれば修正してから次のタスクに進む
- **完了条件**:
  - テスト網羅性が確認されている（横断テスト・E2E テストの全必須ケースが通過）
  - 機能間の整合性が確認されている
  - ブロッカーとなる問題がない（または解消済み）

### 11-E: デプロイ・スモークテスト

- **入力**: 運用設計（release.md, env_config.md）、deploy.yml、architecture.md、ADR-0004（環境構成・ポートフォリオ対応方針）
- **出力**: デプロイ済み環境、スモークテスト結果
- **作業内容**:
  - AWS リソース構築（ADR-0004 のポートフォリオ対応方針に基づき、EC2 t3.micro / RDS / S3）
  - deploy.yml のデプロイステップ有効化（Docker ビルド → ECR プッシュ → デプロイ）
  - ヘルスチェック疎通確認
  - スモークテスト: 主要フロー1本（申請 → 承認 → 支払）をデプロイ済み環境で手動実行
- **完了条件**:
  - デプロイ済み環境で第三者がアクセスできる状態になっている
  - ヘルスチェックエンドポイントが応答する
  - 主要フロー1本（申請 → 承認 → 支払完了）がデプロイ済み環境で通る

### 11-F: UAT

- **入力**:
  - デプロイ済み環境
  - 画面仕様（`deliverables/docs/50_detail_design/screens/*.md`）
  - **UAT チェックリスト（`deliverables/docs/60_test/manual_checklists/uat_check.md`）** — Step 6-D 成果物、受け入れ確認項目の正本
  - ユースケース（`deliverables/docs/10_requirements/usecases.md`）
- **出力**: UAT 確認結果（ブロッカー issue の有無）
- **作業内容**:
  - **uat_check.md の全項目**をユーザー視点で実施
  - 各ロール（Member / Approver / Accounting / Admin）の主要業務フローを確認
  - 業務要件（ユースケース）の妥当性確認
  - UX の妥当性確認（操作感・用語・画面の分かりやすさ）
- **完了条件**:
  - `uat_check.md` の全項目が実施され、結果が記録されている
  - 各項目の対応ユースケースID／要件ID が確認されている
  - ブロッカーとなる問題がないこと
