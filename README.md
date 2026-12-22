# React Todo App

A compact task manager built with Next.js 15, React 19, TypeScript, Tailwind CSS, and shadcn/ui. Add tasks, mark them complete, and track your progress in a single interface.

## Features

- Add tasks with blank-title protection.
- Mark tasks complete or active.
- Filter by All, Active, or Completed.
- Delete tasks individually or clear completed items.
- Completion percentage and remaining-task count.
- Browser-local storage for tasks and the selected filter.

## Run locally

Use Node.js 22 LTS and pnpm:

```bash
git clone https://github.com/NumairAITokens404/react-todo-app.git
cd react-todo-app
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000). The task interface is available at `/` and `/todo`.

## Production build

```bash
pnpm build
pnpm start
```

Deploy as a Next.js application from the repository root. The task feature requires no database, authentication service, or environment variables.

## Structure and storage

| Path | Purpose |
| --- | --- |
| `app/page.tsx` | Home page |
| `app/todo/page.tsx` | Alternate task page |
| `components/todo-app.tsx` | Task state, storage hooks, filters, and progress |
| `components/ui/` | Reusable interface components |

Tasks use `v0.basic-todo.items` and the selected filter uses `v0.basic-todo.filter` in `localStorage`. Data belongs to the browser and site origin, does not sync across devices, and can be removed by clearing site data. Persistence depends on the browser allowing local storage.

## Original project tools

Originally created with [v0](https://v0.app/chat/projects/OR4nBEmveVg). The existing [Vercel project](https://vercel.com/numairkhan0805-1189s-projects/v0-react-todo-app) manages its deployment.
