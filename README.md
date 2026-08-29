# Chore

A clean, lightweight Kanban board web application built with React, TanStack Router, TanStack Query, and Supabase.

Chore is a simple task management app designed to help you organize tasks into custom stages across boards. It focuses on a straightforward, distraction-free workflow with smooth drag-and-drop interactions, optimistic updates, and dark mode support.

![Chore Preview](artifacts/app-preview.png)

---

## Features

- **Boards & Stages**: Create project boards (up to 10 per account) and set up custom stages (columns) like *Todo*, *In Progress*, or *Done*.
- **Task Management**: Add tasks with titles, detailed descriptions, and due dates. Edit existing tasks in a modal dialog.
- **Drag and Drop**: Move task cards between stages using HTML5 drag-and-drop (`react-dnd`), with smooth transitions powered by `@formkit/auto-animate`.
- **Optimistic Updates**: Moving tasks updates the UI instantly in the React Query cache while saving the change to Supabase in the background.
- **Inline Editing**: Rename boards directly by clicking on the board title.
- **Completion Styling**: Stages marked as "final" automatically strike through completed tasks.
- **Authentication**: Sign up, log in, or try the app immediately using the one-click **Login as Guest** option.
- **Dark Mode**: Built-in light/dark theme toggle with persistent preference.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend Framework** | [React 18](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) |
| **Build Tool** | [Vite](https://vitejs.dev/) with SWC (`@vitejs/plugin-react-swc`) |
| **Routing** | [TanStack Router](https://tanstack.com/router) (file-based routing & loaders) |
| **Server State** | [TanStack Query](https://tanstack.com/query) (caching & optimistic updates) |
| **Backend & Auth** | [Supabase](https://supabase.com/) (PostgreSQL & Supabase Auth) |
| **Drag & Drop** | [React DnD](https://react-dnd.github.io/react-dnd/) (`react-dnd-html5-backend`) |
| **Animations** | [@formkit/auto-animate](https://auto-animate.formkit.com/) |
| **Styling & UI** | [Tailwind CSS](https://tailwindcss.com/) + [Radix UI](https://www.radix-ui.com/) primitives |
| **Forms & Validation** | [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/) |
| **Notifications** | [Sonner](https://sonner.emilkowal.ski/) |

---

## Architecture & How It Works

Chore is a client-side Single Page Application (SPA) backed by Supabase for authentication and PostgreSQL data storage.

```mermaid
flowchart TD
    subgraph Frontend["React 18 SPA (Vite)"]
        Router["TanStack Router\n(File-based routes & auth guards)"]
        State["TanStack Query\n(Cache & optimistic mutations)"]
        DnD["React DnD + AutoAnimate\n(Board & Task interactions)"]
        UI["UI (Tailwind CSS + Radix UI)"]
    end

    subgraph Backend["Supabase"]
        Auth["Supabase Auth"]
        DB[("PostgreSQL Database\n(Boards, Stages, Tasks)")]
    end

    UI --> Router
    UI --> DnD
    DnD --> State
    Router --> State
    State <--> Auth
    State <--> DB
```

### Key Implementation Details

1. **Optimistic Task Moves**: When dragging a task from one stage to another, `useMutation` in `board-lane.tsx` updates the local query cache immediately (`onMutate`). If the network request fails, the cache rolls back on `onSettled`.
2. **File-Based Routing**: TanStack Router handles route generation (`routeTree.gen.ts`), session checks in `beforeLoad`, and route loaders for pre-fetching board data.
3. **Route Masking for Task Dialogs**: Clicking a task opens the task edit modal at `/dashboard/boards/$slug/task/$taskId` while masking the browser URL to `/dashboard/boards/$slug` for cleaner history navigation.
4. **Auto-Animation**: Column lists wrap their DOM elements with `@formkit/auto-animate` so cards smoothly slide into position when tasks are added or moved.

---

## Database Schema

Chore uses three relational tables in Supabase:

```mermaid
erDiagram
    BOARDS ||--o{ STAGES : "has many"
    STAGES ||--o{ TASKS : "has many"

    BOARDS {
        uuid id PK
        uuid user_id FK
        text name
        text slug UK
        boolean is_archived
        boolean is_deleted
        timestamptz created_at
    }

    STAGES {
        uuid id PK
        uuid board_id FK
        text name
        text color
        int order
        boolean is_final
        timestamptz created_at
    }

    TASKS {
        uuid id PK
        uuid stage_id FK
        text title
        text slug
        text description
        date due_date
        timestamptz created_at
        timestamptz updated_at
    }
```

- **`boards`**: Stores project boards tied to a Supabase user (`user_id`). Each board has a unique URL `slug`.
- **`stages`**: Represents columns within a board. Supports an `is_final` flag to indicate completed status.
- **`tasks`**: Individual task cards belonging to a stage, with optional `due_date` and `description`.

---

## Project Structure

```
chore/
├── public/
│   ├── fonts/                   # Inter variable font
│   └── images/                  # App icons and logos
├── src/
│   ├── api/
│   │   ├── client/              # Supabase client & generated database types
│   │   ├── queries/             # TanStack Query query factories
│   │   └── services/            # Supabase API services (auth, boards, stages, tasks)
│   ├── assets/                  # Images and static assets
│   ├── components/
│   │   ├── dashboard/           # Board lanes, task cards, modal forms, nav
│   │   ├── shared/              # Theme switcher, not-found component
│   │   └── ui/                  # Radix UI primitives (Button, Dialog, Input, Select, etc.)
│   ├── constants/               # App config, guest credentials, DnD types
│   ├── hooks/                   # Custom hooks (e.g. useLogout)
│   ├── lib/                     # Utilities (cn, slug generator)
│   ├── routes/                  # TanStack Router file routes
│   │   ├── __root.tsx           # Root route with session provider
│   │   ├── _auth.tsx            # Auth layout & redirect logic
│   │   ├── dashboard/           # Dashboard shell & route guards
│   │   ├── dashboard.boards/    # Board listing & board detail views
│   │   └── index.lazy.tsx       # Landing page
│   ├── app.tsx                  # App providers setup
│   └── main.tsx                 # Entry point
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── vite.config.ts
```

---

## Getting Started

### Prerequisites

- **Node.js**: v18+
- **pnpm**: v8+
- A [Supabase](https://supabase.com/) project (with the tables outlined above)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Shubhajit01/chore.git
   cd chore
   ```

2. Install dependencies:
   ```bash
   pnpm install
   ```

3. Supabase Configuration:
   Update the Supabase client URL and Anon key in [`src/api/client/index.ts`](file:///Users/shubhajitchatterjee/Developer/chore/src/api/client/index.ts):
   ```typescript
   const API_URL = "YOUR_SUPABASE_URL";
   const API_ANON = "YOUR_SUPABASE_ANON_KEY";
   ```

4. (Optional) Generate TypeScript types from your Supabase schema:
   ```bash
   pnpm gen:db
   ```

5. Start the development server:
   ```bash
   pnpm dev
   ```

   Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## Available Scripts

| Script | Description |
| :--- | :--- |
| `pnpm dev` | Starts Vite dev server with HMR |
| `pnpm build` | Type-checks with `tsc` and builds for production |
| `pnpm preview` | Previews the production build locally |
| `pnpm lint` | Runs ESLint |
| `pnpm gen:db` | Generates TypeScript database types from Supabase |

---

## License

This project is open source and available under the [MIT License](LICENSE).

