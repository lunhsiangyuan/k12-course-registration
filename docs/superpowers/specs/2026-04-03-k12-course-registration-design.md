# K-12 學生選課管理系統 — 設計規格書

> 日期：2026-04-03
> 狀態：Draft → Approved

## 1. Context

建立一個通用 K-12 學生選課排課 Demo 系統，類似 FACTS SIS 但專注於選課功能。系統包含學生端（志願排序選課）和管理端（課程管理 + 排課結果）。

**核心價值**：志願排序分配 + 衝堂偵測 + 美觀的課表呈現

## 2. 技術棧

| 類別 | 選擇 |
|------|------|
| Framework | Next.js (App Router) + TypeScript |
| UI | shadcn/ui + Tailwind CSS + Geist font |
| 拖拽 | @dnd-kit/core + @dnd-kit/sortable |
| Icons | lucide-react |
| Package Manager | bun |
| 部署 | Vercel |

## 3. 架構：Repository Pattern + Next.js API Routes

```
Client (React)              Server (Next.js)
┌──────────┐              ┌──────────────────┐
│  Pages   │──fetch──────►│  API Routes      │
│  (RSC +  │              │  /api/courses    │
│  Client) │◄─────JSON────│  /api/enrollment │
└──────────┘              └────────┬─────────┘
                                   │
                          ┌────────▼─────────┐
                          │  Repository      │
                          │  Interface       │
                          └────────┬─────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    ▼              ▼              ▼
             InMemory        Supabase        Prisma
             (Demo)          (未來)          (未來)
```

**為什麼選 Repository Pattern？**

- 資料層完全解耦：換 DB 只需實作新的 Repository class，零行 UI/API 修改
- API Routes 提供清晰的 contract，未來可直接接 mobile app
- 衝堂偵測、志願分配都在 server 端，邏輯集中

## 4. 資料模型

### 核心 Entity

```typescript
type Grade = 6 | 7 | 8 | 9 | 10 | 11 | 12;
type Day = 'Mon' | 'Tue' | 'Wed' | 'Thu' | 'Fri';
type Period = 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8;
type CourseType = 'required' | 'elective';
type EnrollmentStatus = 'pending' | 'enrolled' | 'waitlisted' | 'rejected';
type UserRole = 'student' | 'teacher' | 'admin';

interface Student {
  id: string;
  name: string;
  grade: Grade;
  email?: string;
}

interface Teacher {
  id: string;
  name: string;
  department: string;
}

interface TimeSlot {
  id: string;
  day: Day;
  period: Period;
  startTime: string;
  endTime: string;
}

interface Room {
  id: string;
  name: string;
  building?: string;
  capacity: number;
}

interface Course {
  id: string;
  name: string;
  type: CourseType;
  teacherId: string;
  capacity: number;
  grades: Grade[];
  description?: string;
  schedules: CourseScheduleEntry[];
}

interface CourseScheduleEntry {
  timeSlotId: string;
  roomId: string;
}

interface Enrollment {
  id: string;
  studentId: string;
  courseId: string;
  preference: number;  // 1 = 第一志願
  status: EnrollmentStatus;
  enrolledAt?: string;
}
```

### Entity 關聯圖

```
Student ──┐
          ├── Enrollment ──► Course ──► Teacher
          │    preference      │
          │    status           ├── CourseScheduleEntry
          │                    │     timeSlotId
          │                    │     roomId
          │                    │
          │              TimeSlot    Room
          └──────────────────────────────
```

## 5. 頁面結構

### 學生端

| 路由 | 功能 |
|------|------|
| `/` | 角色選擇（學生 / 老師 / 行政） |
| `/student` | Dashboard（課表預覽 + 選課狀態） |
| `/student/courses` | 課程瀏覽（篩選年級/類型 + 加入志願） |
| `/student/enrollment` | 志願排序（拖拽）+ 送出 |
| `/student/schedule` | 個人課表（週曆） |

### 管理端

| 路由 | 功能 |
|------|------|
| `/admin` | Dashboard（統計卡片） |
| `/admin/courses` | 課程 CRUD |
| `/admin/courses/[id]` | 課程詳情 + 編輯 |
| `/admin/enrollments` | 選課結果 + 一鍵分配 |
| `/admin/students` | 學生列表 |
| `/admin/schedule` | 全校課表 |

### API Routes

| Method | Path | 功能 |
|--------|------|------|
| GET | `/api/courses` | 課程列表（?grade=&type=） |
| POST | `/api/courses` | 新增課程 |
| GET/PUT/DELETE | `/api/courses/[id]` | 單課程 CRUD |
| GET | `/api/students` | 學生列表 |
| GET | `/api/students/[id]/schedule` | 個人課表 |
| GET/POST | `/api/enrollments` | 選課記錄 / 提交志願 |
| POST | `/api/enrollments/allocate` | 執行志願分配 |
| POST | `/api/conflicts` | 衝堂偵測 |
| GET | `/api/timeslots` | 時段列表 |

## 6. 核心演算法

### 6.1 衝堂偵測

比對學生已選課程的 TimeSlot 與候選課程的 TimeSlot，有交集即衝堂。

- 時間複雜度：O(n x m)，n = 已選課程的時段數，m = 候選課程的時段數
- K-12 場景下 n, m 都 < 10，不需要優化

### 6.2 志願分配（Round-Robin by Preference）

```
┌─────────────────────────────┐
│  收集所有 pending Enrollment │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  按 preference 排序         │
│  （1 → 2 → 3 → ...）       │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Round 1: 處理所有第一志願   │◄──┐
│  ├─ 課程有名額？            │    │
│  │  ├─ Yes + 不衝堂 → enrolled   │
│  │  ├─ Yes + 衝堂 → rejected    │
│  │  └─ No  → 進入下一輪     │    │
│  └─ 同 preference 隨機排序  │    │
│     （確保公平性）          │    │
└──────────────┬──────────────┘    │
               ▼                   │
┌─────────────────────────────┐    │
│  Round 2: 處理所有第二志願   │────┘
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  重複直到所有志願處理完畢    │
│  剩餘 → waitlisted          │
└─────────────────────────────┘
```

## 7. 元件架構

| 元件 | 類型 | 職責 |
|------|------|------|
| `role-switcher.tsx` | Client | Cookie-based 角色切換 |
| `preference-list.tsx` | Client | 拖拽排序志願（@dnd-kit） |
| `week-calendar.tsx` | Client | 5x8 週曆課表（雙端共用） |
| `course-form.tsx` | Client | 新增/編輯課程 Dialog |
| `conflict-alert.tsx` | Client | 即時衝堂警告 Toast |
| `capacity-badge.tsx` | Shared | 名額狀態 `12/30`（滿額變紅） |

## 8. 資料層抽象（Repository Interface）

```typescript
interface DataStore {
  courses: CourseRepository;
  students: StudentRepository;
  enrollments: EnrollmentRepository;
  timeSlots: TimeSlotRepository;
  rooms: RoomRepository;
}
```

換 DB 時只需：
1. 新增 `lib/repositories/supabase.ts` implements 所有 interface
2. 在 factory 中加入環境變數判斷
3. 完成。零行 UI / API / Service 修改。

## 9. 角色管理

- Cookie-based（`k12-role`）：讓 Server Components 也能讀到
- 進入時選角色 + 選擇扮演的學生/老師
- 路由保護：`student/layout.tsx` 和 `admin/layout.tsx` 檢查 cookie

## 10. Mock Data 規模

| Entity | 數量 | 說明 |
|--------|------|------|
| TimeSlot | 40 | 5 天 x 8 節 |
| Teacher | 6 | 分散各科 |
| Room | 10 | Room 101-110 |
| Course | 8+ | 4 必修 + 4 選修 |
| Student | 20 | 分散 Grade 6-12 |

## 11. Vercel 部署注意

In-Memory Store 在 serverless 上每個 lambda 實例獨立。
- 開發用 `next dev`（單一 process，完美運作）
- Demo 可接受「資料會在一段時間後重置」的限制
- 未來可加 Vercel KV 或接 Supabase 徹底解決
