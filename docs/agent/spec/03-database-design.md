# データベース設計書

> Never Ending Plan (Web) — ver. 1.0.0  
> 作成日: 2026-03-31  
> ORM: Drizzle ORM / DB: SQLite

---

## 1. 基本方針

- ORM は **Drizzle ORM** を使用し、`packages/db/src/schema/` 以下にテーブルを定義する
- データベースは **SQLite** を使用する
- 主キーはすべて `text` 型の UUID（`nanoid` 等で生成）
- タイムスタンプは `integer` (`mode: "timestamp_ms"`) で Unix ミリ秒として保存する
- 認証関連テーブル（`user`, `session`, `account`, `verification`）は **better-auth** が管理し、既存の `packages/db/src/schema/auth.ts` に定義済み

---

## 2. ER 図（概要）

```
user (better-auth)
 │
 ├──< plan              (1:N)  ユーザーが複数の計画を持つ
 │     │
 │     ├──< milestone   (1:N)  計画が複数のマイルストーンを持つ
 │     │     │
 │     │     └──< task  (1:N)  マイルストーンが複数のタスクを持つ
 │     │
 │     └──< ai_message  (1:N)  計画ごとにAIチャット履歴を持つ
 │
 └──< user_activity     (1:N)  ユーザーの日次アクティビティ記録
```

---

## 3. テーブル定義

### 3.1 `user` テーブル（better-auth 管理 / 既存）

`packages/db/src/schema/auth.ts` に定義済み。

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| `id` | text | PK | ユーザーID |
| `name` | text | NOT NULL | 表示名 |
| `email` | text | NOT NULL, UNIQUE | メールアドレス |
| `email_verified` | integer (boolean) | NOT NULL | メール確認済みフラグ |
| `image` | text | nullable | アバター画像URL |
| `created_at` | integer (timestamp_ms) | NOT NULL | 作成日時 |
| `updated_at` | integer (timestamp_ms) | NOT NULL | 更新日時 |

---

### 3.2 `plan` テーブル

`packages/db/src/schema/plan.ts` に定義する。

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| `id` | text | PK | 計画ID |
| `user_id` | text | NOT NULL, FK → user.id (cascade) | 所有ユーザー |
| `title` | text | NOT NULL | 計画タイトル（最大100文字） |
| `description` | text | nullable | 計画説明（最大500文字） |
| `color` | text | NOT NULL, DEFAULT '#E8541A' | カラーコード |
| `status` | text | NOT NULL, DEFAULT 'active' | `active` / `completed` / `archived` |
| `start_date` | integer (timestamp_ms) | nullable | 開始日 |
| `end_date` | integer (timestamp_ms) | nullable | 終了予定日 |
| `created_at` | integer (timestamp_ms) | NOT NULL | 作成日時 |
| `updated_at` | integer (timestamp_ms) | NOT NULL | 更新日時 |

**インデックス:**
- `plan_userId_idx` on `user_id`
- `plan_status_idx` on `status`

**Drizzle スキーマ例:**

```typescript
export const plan = sqliteTable(
  "plan",
  {
    id: text("id").primaryKey(),
    userId: text("user_id")
      .notNull()
      .references(() => user.id, { onDelete: "cascade" }),
    title: text("title").notNull(),
    description: text("description"),
    color: text("color").notNull().default("#E8541A"),
    status: text("status", { enum: ["active", "completed", "archived"] })
      .notNull()
      .default("active"),
    startDate: integer("start_date", { mode: "timestamp_ms" }),
    endDate: integer("end_date", { mode: "timestamp_ms" }),
    createdAt: integer("created_at", { mode: "timestamp_ms" })
      .default(sql`(cast(unixepoch('subsecond') * 1000 as integer))`)
      .notNull(),
    updatedAt: integer("updated_at", { mode: "timestamp_ms" })
      .default(sql`(cast(unixepoch('subsecond') * 1000 as integer))`)
      .$onUpdate(() => new Date())
      .notNull(),
  },
  (table) => [
    index("plan_userId_idx").on(table.userId),
    index("plan_status_idx").on(table.status),
  ],
);
```

---

### 3.3 `milestone` テーブル

`packages/db/src/schema/milestone.ts` に定義する。

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| `id` | text | PK | マイルストーンID |
| `plan_id` | text | NOT NULL, FK → plan.id (cascade) | 所属計画 |
| `title` | text | NOT NULL | タイトル（最大100文字） |
| `description` | text | nullable | 説明（最大500文字） |
| `due_date` | integer (timestamp_ms) | nullable | 期日 |
| `completed_at` | integer (timestamp_ms) | nullable | 完了日時（NULL = 未完了） |
| `status` | text | NOT NULL, DEFAULT 'pending' | `pending` / `active` / `completed` |
| `order` | integer | NOT NULL, DEFAULT 0 | 表示順序 |
| `created_at` | integer (timestamp_ms) | NOT NULL | 作成日時 |
| `updated_at` | integer (timestamp_ms) | NOT NULL | 更新日時 |

**インデックス:**
- `milestone_planId_idx` on `plan_id`
- `milestone_planId_order_idx` on (`plan_id`, `order`)

---

### 3.4 `task` テーブル

`packages/db/src/schema/task.ts` に定義する。

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| `id` | text | PK | タスクID |
| `milestone_id` | text | NOT NULL, FK → milestone.id (cascade) | 所属マイルストーン |
| `title` | text | NOT NULL | タスクタイトル（最大200文字） |
| `completed_at` | integer (timestamp_ms) | nullable | 完了日時（NULL = 未完了） |
| `status` | text | NOT NULL, DEFAULT 'pending' | `pending` / `completed` |
| `order` | integer | NOT NULL, DEFAULT 0 | 表示順序 |
| `is_ai_suggested` | integer (boolean) | NOT NULL, DEFAULT false | AI による提案タスクフラグ |
| `created_at` | integer (timestamp_ms) | NOT NULL | 作成日時 |
| `updated_at` | integer (timestamp_ms) | NOT NULL | 更新日時 |

**インデックス:**
- `task_milestoneId_idx` on `milestone_id`
- `task_milestoneId_order_idx` on (`milestone_id`, `order`)

---

### 3.5 `ai_message` テーブル

`packages/db/src/schema/aiMessage.ts` に定義する。

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| `id` | text | PK | メッセージID |
| `plan_id` | text | NOT NULL, FK → plan.id (cascade) | 対象計画 |
| `user_id` | text | NOT NULL, FK → user.id (cascade) | 送信ユーザー |
| `role` | text | NOT NULL | `user` / `assistant` |
| `content` | text | NOT NULL | メッセージ本文 |
| `actions_json` | text | nullable | AIアクション（JSON文字列） |
| `created_at` | integer (timestamp_ms) | NOT NULL | 作成日時 |

**インデックス:**
- `ai_message_planId_idx` on `plan_id`
- `ai_message_createdAt_idx` on `created_at`

---

### 3.6 `user_activity` テーブル

`packages/db/src/schema/userActivity.ts` に定義する。  
ユーザーのアクション（タスク完了・ログイン等）を日単位で記録する。

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| `id` | text | PK | アクティビティID |
| `user_id` | text | NOT NULL, FK → user.id (cascade) | ユーザー |
| `activity_date` | text | NOT NULL | 活動日（YYYY-MM-DD 形式） |
| `action_count` | integer | NOT NULL, DEFAULT 1 | その日のアクション数 |
| `created_at` | integer (timestamp_ms) | NOT NULL | 作成日時 |
| `updated_at` | integer (timestamp_ms) | NOT NULL | 更新日時 |

**インデックス:**
- `user_activity_userId_date_idx` on (`user_id`, `activity_date`) — UNIQUE

---

## 4. リレーション定義（Drizzle relations）

```typescript
// plan.ts
export const planRelations = relations(plan, ({ one, many }) => ({
  user: one(user, { fields: [plan.userId], references: [user.id] }),
  milestones: many(milestone),
  aiMessages: many(aiMessage),
}));

// milestone.ts
export const milestoneRelations = relations(milestone, ({ one, many }) => ({
  plan: one(plan, { fields: [milestone.planId], references: [plan.id] }),
  tasks: many(task),
}));

// task.ts
export const taskRelations = relations(task, ({ one }) => ({
  milestone: one(milestone, { fields: [task.milestoneId], references: [milestone.id] }),
}));

// aiMessage.ts
export const aiMessageRelations = relations(aiMessage, ({ one }) => ({
  plan: one(plan, { fields: [aiMessage.planId], references: [plan.id] }),
  user: one(user, { fields: [aiMessage.userId], references: [user.id] }),
}));
```

---

## 5. スキーマファイル構成

```
packages/db/src/schema/
├── auth.ts          # better-auth 管理（既存）: user, session, account, verification
├── plan.ts          # 計画テーブル
├── milestone.ts     # マイルストーンテーブル
├── task.ts          # タスクテーブル
├── aiMessage.ts     # AIチャット履歴テーブル
├── userActivity.ts  # ユーザーアクティビティテーブル
└── index.ts         # 全スキーマのre-export
```

---

## 6. 進捗率の計算ロジック

### タスクベース進捗率

```
タスク進捗率 = completedAt IS NOT NULL なタスク数 / 全タスク数
```

- タスクが 0 件の場合は 0 とする

### マイルストーンベース計画進捗率

```
計画進捗率 = completed_at IS NOT NULL なマイルストーン数 / 全マイルストーン数
```

- マイルストーンが 0 件の場合は 0 とする
- 進捗率は API 側で算出してレスポンスに付与する（DB には保存しない）

---

## 7. マイグレーション

- `packages/db/drizzle.config.ts` の設定に従い `bun drizzle-kit` コマンドでマイグレーションを管理する
- マイグレーションファイルは `packages/db/migrations/` に出力する
