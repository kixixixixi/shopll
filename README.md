# Shopll

🛒 Shared Shopping List PWA 仕様書

## 1. 概要

複数の買い物リストを作成でき、
リストごとに異なるメンバーとURL共有できるPWAアプリ。

### 主な特徴

- 複数リスト管理
- URL招待型共有
- 追加・購入ユーザー管理
- グローバルTag
- PWA対応
- Supabase + RLSでアクセス制御

---

# 2. 技術構成

## フロントエンド

- Next.js（App Router）
- TypeScript
- Tailwind CSS
- Supabase JS SDK
- PWA（Service Worker + manifest）

## バックエンド

- Supabase
  - Auth（匿名ログイン対応）
  - Postgres
  - Row Level Security（RLS）

## ローカルキャッシュ

- IndexedDB（表示高速化用）
- データの正はSupabase

---

# 3. データモデル（TypeScript）

## 3.1 User

```ts
export type User = {
  id: string
  display_name: string
  created_at: number
}
```

## 3.2 List

```ts
export type List = {
  id: string
  name: string
  created_at: number
  owner_id: string
}
```

## 3.3 ListMember

```ts
export type ListMember = {
  list_id: string
  user_id: string
  role: "owner" | "editor"
  joined_at: number
}
```

## 3.4 ListInvite

```ts
export type ListInvite = {
  id: string
  list_id: string
  token: string
  expires_at: number | null
  created_at: number
}
```

## 3.5 Item

```ts
export type Item = {
  id: string
  list_id: string
  name: string
  created_at: number
  created_by: string
  completed_at: number | null
  completed_by: string | null
}
```

## 3.6 Tag（グローバル）

```ts
export type Tag = {
  id: string
  name: string
  created_at: number
}
```

## 3.7 ItemTag（多対多）

```ts
export type ItemTag = {
  item_id: string
  tag_id: string
}
```

---

# 4. アクセス制御（RLS方針）

基本ルール：

> list_members に存在するユーザーのみ、その list_id
> に紐づくデータへアクセス可能

---

# 5. 主要画面仕様

## 5.1 リスト一覧画面

- 自分が所属するリスト一覧
- リスト作成ボタン

## 5.2 リスト詳細画面

- 未完了アイテム（上）
- 完了アイテム（下）
- メンバー一覧
- 招待リンク発行ボタン

---

# 6. UX設計原則

- 起動後すぐ入力可能
- 入力欄は上部固定
- 追加後フォーカス維持
- リアルタイム更新
- 追加・購入ユーザー表示

---

# 7. PWA仕様

- manifest.json
- Service Worker
- ホーム画面追加対応
- オフライン時はローカルキャッシュ表示
- 復帰時に同期

---

# 8. 開発フェーズ

## Phase 1（MVP）

- Auth
- List作成
- ListMember
- Item CRUD
- RLS設定

## Phase 2

- 招待機能
- Realtime同期
- タグ機能

## Phase 3

- オフライン対応強化
- UI改善
- QR招待

---

# 9. 設計思想

- シンプル
- 拡張可能
- リスト単位の厳密なアクセス制御
- ローカル高速表示 + クラウド同期
