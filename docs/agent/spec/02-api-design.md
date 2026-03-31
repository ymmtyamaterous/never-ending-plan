# API 設計書

> Never Ending Plan (Web) — ver. 1.0.0  
> 作成日: 2026-03-31  
> API層: oRPC over Hono (Bun)

---

## 1. 基本方針

- API は **oRPC** を使用し、`packages/api/src/routers/` 以下にドメインごとにルーターを定義する
- 認証は **better-auth** で管理し、保護されたエンドポイントは `protectedProcedure` を使用する
- 入力バリデーションは **Zod** スキーマで定義する
- エラーレスポンスは oRPC の標準エラー型で統一する
- AI 機能は **さくらのAI Engine** を使用する（さくらインターネットが提供する国産 AI API サービス）

---

## 2. 認証

### better-auth エンドポイント（Hono マウント）

better-auth が自動的に以下のエンドポイントを提供する。  
パスプレフィックス: `/api/auth`

| メソッド | パス | 概要 |
|----------|------|------|
| POST | `/api/auth/sign-up/email` | アカウント登録（メール・パスワード） |
| POST | `/api/auth/sign-in/email` | ログイン |
| POST | `/api/auth/sign-out` | ログアウト |
| GET | `/api/auth/session` | 現在のセッション情報取得 |

### セッション管理

- Cookie ベースのセッション管理
- `session` テーブルにセッションを保存
- `protectedProcedure` 内で `context.session` からユーザー情報を取得

---

## 3. oRPC ルーター設計

### 3.1 共通

#### `healthCheck`

```typescript
publicProcedure
  .handler(() => "OK")
```

| 属性 | 値 |
|------|-----|
| 認証 | 不要 |
| レスポンス | `"OK"` |

---

### 3.2 計画（Plan）ルーター — `plan`

#### `plan.list` — 計画一覧取得

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | なし |
| レスポンス | `Plan[]` |

**レスポンス型:**

```typescript
type Plan = {
  id: string;
  title: string;
  description: string | null;
  color: string;           // カラーコード (#RRGGBB)
  status: "active" | "completed" | "archived";
  startDate: Date | null;
  endDate: Date | null;
  progressRate: number;    // 0.0 ~ 1.0 (算出値)
  milestoneCount: number;  // 総マイルストーン数
  completedMilestoneCount: number;
  createdAt: Date;
  updatedAt: Date;
};
```

---

#### `plan.get` — 計画詳細取得

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string }` |
| レスポンス | `PlanDetail` |

**レスポンス型:**

```typescript
type PlanDetail = Plan & {
  milestones: MilestoneWithTasks[];
  stats: {
    progressRate: number;
    completedTaskCount: number;
    totalTaskCount: number;
    nextDueDaysLeft: number | null;
    streakDays: number;
  };
};
```

---

#### `plan.create` — 計画作成

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `PlanCreateInput` |
| レスポンス | `Plan` |

**入力型:**

```typescript
type PlanCreateInput = {
  title: string;           // 1〜100文字
  description?: string;   // 最大500文字
  color: string;           // #RRGGBB
  startDate?: Date;
  endDate?: Date;
};
```

---

#### `plan.update` — 計画更新

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string } & Partial<PlanCreateInput> & { status?: "active" | "completed" | "archived" }` |
| レスポンス | `Plan` |

---

#### `plan.delete` — 計画削除

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string }` |
| レスポンス | `{ success: true }` |

---

### 3.3 マイルストーン（Milestone）ルーター — `milestone`

#### `milestone.list` — マイルストーン一覧取得

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ planId: string }` |
| レスポンス | `MilestoneWithTasks[]` |

**レスポンス型:**

```typescript
type Milestone = {
  id: string;
  planId: string;
  title: string;
  description: string | null;
  dueDate: Date | null;
  completedAt: Date | null;
  status: "pending" | "active" | "completed";
  order: number;
  createdAt: Date;
  updatedAt: Date;
};

type MilestoneWithTasks = Milestone & {
  tasks: Task[];
  progressRate: number;   // タスクベースで算出
};
```

---

#### `milestone.create` — マイルストーン作成

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `MilestoneCreateInput` |
| レスポンス | `Milestone` |

```typescript
type MilestoneCreateInput = {
  planId: string;
  title: string;          // 1〜100文字
  description?: string;  // 最大500文字
  dueDate?: Date;
  order?: number;
};
```

---

#### `milestone.update` — マイルストーン更新

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string } & Partial<MilestoneCreateInput> & { status?: Milestone["status"] }` |
| レスポンス | `Milestone` |

---

#### `milestone.complete` — マイルストーン完了

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string }` |
| レスポンス | `Milestone` |

---

#### `milestone.delete` — マイルストーン削除

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string }` |
| レスポンス | `{ success: true }` |

---

#### `milestone.reorder` — 並べ替え

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ planId: string; orderedIds: string[] }` |
| レスポンス | `{ success: true }` |

---

### 3.4 タスク（Task）ルーター — `task`

#### `task.create` — タスク作成

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `TaskCreateInput` |
| レスポンス | `Task` |

```typescript
type Task = {
  id: string;
  milestoneId: string;
  title: string;
  completedAt: Date | null;
  status: "pending" | "completed";
  order: number;
  isAiSuggested: boolean;
  createdAt: Date;
  updatedAt: Date;
};

type TaskCreateInput = {
  milestoneId: string;
  title: string;          // 1〜200文字
  order?: number;
  isAiSuggested?: boolean;
};
```

---

#### `task.toggle` — タスク完了/未完了トグル

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string }` |
| レスポンス | `Task` |

---

#### `task.update` — タスク更新

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string; title?: string; order?: number }` |
| レスポンス | `Task` |

---

#### `task.delete` — タスク削除

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ id: string }` |
| レスポンス | `{ success: true }` |

---

### 3.5 AI チャット（AiChat）ルーター — `ai`

> **利用 AI サービス:** [さくらのAI Engine](https://www.sakura.ad.jp/services/ai-engine/)  
> サーバーサイド（`apps/server`）から API キーを使用してリクエストする。API キーは環境変数 `SAKURA_AI_ENGINE_API_KEY` で管理する。

#### `ai.chat` — AI に送信してストリーミング応答

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `AiChatInput` |
| レスポンス | `AiChatResponse`（ストリーミング） |

```typescript
type AiChatInput = {
  planId: string;
  message: string;        // ユーザーの入力メッセージ
};

type AiChatResponse = {
  id: string;
  role: "assistant";
  content: string;
  actions?: AiAction[];   // ワンクリックアクション
  createdAt: Date;
};

type AiAction = {
  type: "addTask" | "completeTask" | "completeMilestone" | "updatePlan";
  label: string;          // ボタンラベル
  payload: Record<string, unknown>;
};
```

---

#### `ai.history` — チャット履歴取得

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ planId: string; limit?: number }` |
| レスポンス | `AiMessage[]` |

```typescript
type AiMessage = {
  id: string;
  planId: string;
  role: "user" | "assistant";
  content: string;
  createdAt: Date;
};
```

---

#### `ai.executeAction` — AIアクションの実行

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ action: AiAction }` |
| レスポンス | `{ success: true; result: unknown }` |

---

#### `ai.generatePlan` — AI による計画骨子生成

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ goal: string; durationMonths?: number }` |
| レスポンス | `AiGeneratedPlan` |

```typescript
type AiGeneratedPlan = {
  title: string;
  description: string;
  milestones: Array<{
    title: string;
    description: string;
    suggestedDueDateOffset: number;  // 開始日からの日数
    tasks: Array<{ title: string }>;
  }>;
};
```

---

### 3.6 進捗・インサイト（Insight）ルーター — `insight`

#### `insight.summary` — インサイトサマリー取得

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | なし |
| レスポンス | `InsightSummary` |

```typescript
type InsightSummary = {
  totalPlans: number;
  activePlans: number;
  completedPlans: number;
  overallProgressRate: number;
  currentStreak: number;
  longestStreak: number;
  weeklyActivity: boolean[];           // 今週7日分(月〜日)の活動有無
  aiAnalysis: string;                  // AI による総合フィードバック
};
```

---

#### `insight.planHistory` — 計画ごとの履歴取得

| 属性 | 値 |
|------|-----|
| 認証 | 必要 |
| 入力 | `{ planId: string }` |
| レスポンス | `PlanHistory` |

```typescript
type PlanHistory = {
  planId: string;
  progressSnapshots: Array<{
    date: Date;
    progressRate: number;
  }>;
};
```

---

## 4. エラーコード一覧

| コード | HTTPステータス | 説明 |
|--------|---------------|------|
| `UNAUTHORIZED` | 401 | 未認証 |
| `FORBIDDEN` | 403 | 権限なし（他ユーザーのリソース操作） |
| `NOT_FOUND` | 404 | リソースが存在しない |
| `VALIDATION_ERROR` | 400 | 入力バリデーションエラー |
| `INTERNAL_SERVER_ERROR` | 500 | サーバーエラー |

---

## 5. ルーターファイル構成

```
packages/api/src/
├── index.ts              # publicProcedure / protectedProcedure 定義
├── context.ts            # Context 型定義（session, db）
└── routers/
    ├── index.ts          # appRouter（全ルーターの統合）
    ├── plan.ts           # 計画ルーター
    ├── milestone.ts      # マイルストーンルーター
    ├── task.ts           # タスクルーター
    ├── ai.ts             # AIチャットルーター
    └── insight.ts        # インサイトルーター
```
