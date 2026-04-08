## 上流成果物（入力）

| 成果物 | パス | 用途 |
|--------|------|------|
| 機能要求・非機能要求 | `deliverables/docs/10_requirements/requirements.md` | 非機能要求の正本（パフォーマンス・可用性・セキュリティ等） |
| ポリシー定義 | `deliverables/docs/10_requirements/policies.md` | RBAC・テナント分離のルール上流 |
| ドメインモデル | `deliverables/docs/20_domain/domain_model.md` | エンティティ構造・集約・不変条件 |
| 状態遷移 | `deliverables/docs/20_domain/state_machine.md` | 状態遷移の詳細・禁止操作 |
| スコープ定義 | `deliverables/docs/02_scope.md` | MVP / 将来対応の境界 |

## 完了条件

- 各 ADR に「判断対象」「選択肢」「決定理由」「トレードオフ」「反映先」が記載されている
- architecture.md に非機能要求マッピングセクションがあり、requirements.md の主要非機能要求が網羅されている
- architecture.md の各セクションに関連 ADR 参照が付いている
- architecture.md から diagrams.md への参照が付いている
- diagrams.md にシステム構成図とリクエスト処理フロー図が 1 枚以上ある
- テナント分離の二重保証（アプリ層 WHERE + RLS）の方針が決まっている
- デプロイパイプライン概要・バックアップ方針の概要が architecture.md に記載されている
- インフラ選定 ADR に環境構成が記載されている
- Step 4（基本設計）の作業者が、フロントエンド配信方式・ルーティング方針を迷わず判断できる
- Step 5（詳細設計）の作業者が、API URL 設計・RLS 方式・接続管理方式を一意に読み取れる
- 成果物内に未確定の変数・プレースホルダー（N, TBD, 未定, 要検討 等）が残っていない。下流 Step への委譲が必要な場合は委譲先と理由が明記されている

## 品質ゲート

- PASS 条件:
  - Step 4 が画面配信方式・SPA ルーティング方針を一意に決められる
  - Step 5 が API URL 設計・RLS 設定方式・接続管理方式を一意に読み取れる
  - 全ての主要非機能要求が ADR またはアーキテクチャセクションに反映されている
- FAIL 条件:
  - ADR と architecture.md の記述が矛盾している
  - 非機能要求マッピングに未反映の要求がある
  - インライン Mermaid 図が architecture.md に含まれている（diagrams.md への分離ができていない）
  - デプロイパイプライン・環境構成・バックアップ方針の概要が欠けている

## レビュー観点

成果物内の「品質チェック」は作成者のセルフチェック。以下は reviewer が検証する観点。

### 1. 上流整合性（Step 1・2 との整合）

- requirements.md の主要非機能要求（パフォーマンス目標、可用性、レート制限等）が ADR またはアーキテクチャ設計に反映されているか
- 非機能要求マッピングテーブルに要件ID が正しく紐付いているか
- テナント分離の二重保証（アプリ層 WHERE + RLS）が domain_model.md の不変条件と整合しているか
- 認証方式（JWT RS256, Argon2id 等）が requirements.md のセキュリティ要件と一致しているか

### 2. 内部整合性（Step 3 成果物間）

- architecture.md の設計方針と各 ADR の結論が整合しているか（ADR で決めた方針が architecture.md に正しく反映されているか）
- 各 ADR の forward reference（反映先）が architecture.md の実際のセクションと一致しているか
- architecture.md の各セクションに関連 ADR 参照が付いているか
- diagrams.md の図と architecture.md の本文が同じ構成・同じフローを描いているか
- architecture.md に Mermaid 図のインライン埋め込みがないか（diagrams.md への参照形式になっているか）
- RLS の SET app.current_tenant と接続固定方式が全文書で統一されているか
- API URL プレフィックス（/api/*）が SPA ルーティング方針と全文書で統一されているか

### 3. 設計の成立性

- TenantContext 初期化フローに循環依存がないか
- SPA 配信経路が本番構成に定義されているか
- 可用性要件と Single-AZ/Multi-AZ の選択にリスク受容の説明があるか
- 監視アラートのメトリクス生成方式が定義されているか

### 4. 完全性

- 全 ADR に「判断対象」「選択肢」「決定理由」「トレードオフ」「反映先」が記載されているか
- システム構成図が diagrams.md に 1 枚以上あるか
- リクエスト処理フロー（認証 → 認可 → RLS → ビジネスロジック）が diagrams.md に図で表現されているか
- デプロイパイプライン概要・バックアップ方針の概要が architecture.md にあるか
- インフラ選定 ADR に環境構成が記載されている
- 非機能要求マッピングセクションが architecture.md に存在するか

### 5. 用語準拠

- レイヤー名（Handler, Service, Domain, Repository）が全文書で統一されているか
- 用語が `deliverables/docs/01_glossary.md` に準拠しているか

### 6. スコープ準拠

- ADR の決定内容が MVP で必要な範囲に限定されており、Phase 3 固有の構成を含んでいないか

### 7. 下流作業可能性

- Step 4（基本設計）の作業者が、フロントエンドの配信方式・ルーティング方針を迷わず判断できるか
- Step 5（詳細設計）の作業者が、API URL 設計・RLS 設定方式・接続管理方式を一意に読み取れるか
- Step 7（運用設計）の作業者が、architecture.md の運用概要を出発点にして詳細手順を作成できるか

### 8. 未確定値チェック

- 成果物内に N, TBD, 未定, 要検討, 未確定 等のプレースホルダーが残っていないか
- 下流 Step への値の委譲がある場合、委譲先 Step と理由が明記されているか
- 数値パラメータ（件数、期間、サイズ等）が具体値で確定しているか
