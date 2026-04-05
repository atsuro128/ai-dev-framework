# {画面名} — コンポーネント設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 1 画面のコンポーネントツリー・Props 型定義・データフローを定義する |
| 正本情報 | コンポーネント分割・Props 型・データフロー・状態管理 |
| 扱わない内容 | 入力項目・バリデーション詳細（50_detail_design/screens/*.md）、共通コンポーネント詳細（common-components.md） |
| 主な参照元 | `50_detail_design/screens/{screen-name}.md`, `55_ui_component/common-components.md`, `55_ui_component/state-management.md` |
| 主な参照先 | `60_test/test_cases/*.md` |

---

## 1. 基本情報

| 項目 | 内容 |
|---|---|
| 画面 ID | `{SCR-XXX}` |
| 画面名 | `{画面名}` |
| URL パス | `{/path}` |
| 画面詳細仕様 | `50_detail_design/screens/{screen-name}.md` |

---

## 2. コンポーネントツリー

```
{PageComponent}
├── {共通レイアウト}（← common-components.md）
│   ├── {Header}
│   └── {Sidebar}
├── {SectionA}
│   ├── {ChildComponent1}
│   └── {ChildComponent2}
└── {SectionB}
    └── {ChildComponent3}
```

---

## 3. コンポーネント定義

### {ComponentName}

- 配置: `pages/{path}/{ComponentName}.tsx` or `components/{domain}/{ComponentName}.tsx`
- 責務: {このコンポーネントが担う役割}
- 対応セクション: `50_detail_design/screens/{screen-name}.md` §{N}

```typescript
interface {ComponentName}Props {
  // {プロパティ説明}
}
```

| Props | 型 | 必須 | 説明 | データソース |
|-------|---|------|------|------------|
| `{propName}` | `{type}` | `{Yes/No}` | `{説明}` | `{API フィールド / Hook / 親 Props}` |

---

## 4. データフロー

```
{API エンドポイント}
  → {useHookName}()（← state-management.md）
    → {PageComponent}
      → {ChildA} (props: {渡す Props})
      → {ChildB} (props: {渡す Props})
```

### 使用する Hook

| Hook | 用途 | 定義元 |
|------|------|-------|
| `{useHookName}` | `{データフェッチ/ミューテーション}` | `state-management.md §{N}` |

---

## 5. 状態管理

| 状態 | カテゴリ | 管理方法 | スコープ |
|------|---------|---------|---------|
| `{stateName}` | `{サーバー/クライアント/UI/フォーム}` | `{Hook/useState/store}` | `{このコンポーネント内/画面全体}` |

---

## 6. 共通コンポーネント使用箇所

| 共通コンポーネント | 使用箇所 | カスタマイズ |
|------------------|---------|------------|
| `{ComponentName}`（← common-components.md） | `{このコンポーネントツリー内での使用箇所}` | `{Props のカスタマイズ内容}` |

---

## 7. 表示条件・認可

| コンポーネント | 表示条件 | 操作可否条件 | 根拠 |
|--------------|---------|-------------|------|
| `{ComponentName}` | `{ロール / 状態 / 権限による表示条件}` | `{操作可否の条件}` | `authz.md §{N}` / `screens/{name}.md §8` |

---

## 8. 画面詳細仕様との対応

| 50_detail_design セクション | 対応コンポーネント | 備考 |
|---------------------------|------------------|------|
| §{N} {セクション名} | `{ComponentName}` | {補足} |
