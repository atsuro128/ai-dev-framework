# 共通コンポーネント設計

## この文書の役割

| 項目 | 内容 |
|---|---|
| 目的 | 複数画面で共有するコンポーネントの一覧・Props 定義・使用箇所を定義する |
| 正本情報 | 共通コンポーネント名・Props 型定義・配置パス・使用箇所マトリクス |
| 扱わない内容 | 画面固有のコンポーネント（screens/*.md）、実装コード（Step 10）、ピクセル単位のスタイル（ui-guidelines.md） |
| 主な参照元 | `50_detail_design/ui-guidelines.md`, `40_basic_design/screens.md`, `50_detail_design/screens/*.md` |
| 主な参照先 | `55_ui_component/screens/*.md`, `60_test/test_cases/*.md` |

---

## 1. レイアウトコンポーネント

### {ComponentName}

- 配置: `components/layout/{file-name}.tsx`
- 責務: {このコンポーネントが担う役割}
- 使用箇所: {画面 ID 一覧}

```typescript
interface {ComponentName}Props {
  // {プロパティ説明}
}
```

---

## 2. UI ガイドラインのカスタムコンポーネント

ui-guidelines.md §4 で「カスタム必要」と定義されたコンポーネント。

### {AppComponentName}

- 配置: `components/ui/{file-name}.tsx`
- ベース MUI コンポーネント: `{MUI コンポーネント名}`
- 責務: {カスタマイズの目的}

```typescript
interface {AppComponentName}Props {
  // {プロパティ説明}
}
```

---

## 3. 業務共通コンポーネント

複数画面で共有する業務固有のコンポーネント。

### {BusinessComponentName}

- 配置: `components/ui/{file-name}.tsx`
- 責務: {このコンポーネントが担う役割}
- 使用箇所: {画面 ID 一覧}

```typescript
interface {BusinessComponentName}Props {
  // {プロパティ説明}
}
```

---

## 4. 使用箇所マトリクス

| コンポーネント | {SCR-AUTH-001} | {SCR-DASH-001} | {SCR-RPT-001} | ... |
|---|---|---|---|---|
| {ComponentA} | {○/—} | {○/—} | {○/—} | ... |
| {ComponentB} | {○/—} | {○/—} | {○/—} | ... |

---

## 5. ディレクトリ配置

```
frontend/src/components/
├── layout/          # レイアウトコンポーネント
│   ├── {AppLayout.tsx}
│   └── {AuthLayout.tsx}
└── ui/              # 共通 UI コンポーネント
    ├── {AppDataGrid.tsx}
    └── {StatusChip.tsx}
```
