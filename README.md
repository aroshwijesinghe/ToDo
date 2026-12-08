# Priority ToDo

A local-first priority matrix that scores work by **priority × estimated time**, with five visual themes and GitHub-backed sync.

[![Live demo](https://img.shields.io/badge/demo-totodo--iota.vercel.app-000000?logo=vercel&logoColor=white)](https://totodo-iota.vercel.app)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

Priority ToDo is a single-page task manager for ranking goals. Each task has a priority score (0–100), an estimated duration, a category, and a status. The progress card weights every task by priority times its average estimated hours, and an in-progress task earns half of that weight. Completed tasks sink to the bottom of the list.

Built by [Arosh Wijesinghe](https://github.com/aroshwijesinghe), an AI undergraduate at the University of Moratuwa.

![Priority ToDo in the Emerald Matrix Oasis theme](public/screenshot.png)

## Live demo

**[totodo-iota.vercel.app](https://totodo-iota.vercel.app)** — open it in any modern browser. No install required.

## Key features

- **Priority matrix.** Create, edit, delete, and reorder tasks. Filter by search text, status, category, and priority tier: Critical (≥ 85), High (70–84), Medium (50–69), Low (< 50). Sort by rank, priority, title, time, or status.
- **Weighted progress.** The banner shows a priority-hour percentage, completed and in-progress counts, and estimated hours. Marking a task completed fires a short confetti burst.
- **Status cycle.** To Do → In Progress → Completed, then back to To Do. Completion time is stored on the task.
- **Five themes.** Deep Space Void, Ceramic Snow Peak, Neon Cyber Nebula, Emerald Matrix Oasis, and Solar Flare Sunset. Each theme swaps background, cards, accent, and a short story line. The choice is saved in `localStorage`.
- **Three layouts.** A sortable table on desktop, touch cards with a floating add button on small screens, and a macOS-style terminal view that copies the list as an ASCII table.
- **Backup.** Export the list as CSV or JSON, or import a JSON array of tasks.
- **Local-first storage.** Tasks, categories, and theme persist in the browser before anything is sent elsewhere.
- **Same-browser sync.** Other tabs pick up changes through the BroadcastChannel API and `storage` events.
- **GitHub as the shared copy.** On the Vercel deployment, edits are committed to [`data/tasks.json`](data/tasks.json) through the [`/api/tasks`](api/tasks.ts) serverless function (GitHub Contents API). The client reloads that file on window focus and every 15 seconds. Reads also fall back to the raw GitHub URL. Writes require a `GITHUB_TOKEN` (or `GH_TOKEN`) environment variable on Vercel.

## How a task is scored

```ts
interface TodoTask {
  id: string;
  rank: number;
  task: string;
  pri: number;        // 0–100
  time: string;       // e.g. "3-4h", "30-60m"
  description: string;
  status: 'todo' | 'in-progress' | 'completed';
  category?: string;
  createdAt: string;
  completedAt?: string;
}
```

Duration strings are parsed to an average number of hours (`3-4h` → 3.5, `30-60m` → 0.75). Weight is `priority × hours`. In-progress tasks contribute 50% of their weight to the progress percentage.

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 19, TypeScript, Vite 6 |
| Styling | Tailwind CSS v4, Lucide icons, Plus Jakarta Sans and JetBrains Mono |
| Motion | canvas-confetti on task completion |
| Persistence | `localStorage`, plus `data/tasks.json` via the GitHub Contents API |
| Hosting | Vercel (`vercel.json` SPA rewrite, `/api/tasks` left as a function) |

## Getting started

**Prerequisites:** [Node.js](https://nodejs.org/) 18 or later (npm is included).

```bash
git clone https://github.com/aroshwijesinghe/ToDo.git
cd ToDo
npm install
npm run dev
```

Open `http://localhost:5173`.

`npm run dev` is the Vite dev server. Edits stay in `localStorage`. An empty browser loads [`data/tasks.json`](data/tasks.json) from GitHub when that fetch succeeds, and otherwise starts from the seed list in `src/data/initialTasks.ts`. Committing edits back to the repository runs on Vercel: set `GITHUB_TOKEN` (or `GH_TOKEN`) in the project environment so `/api/tasks` can call the GitHub Contents API.

Production build:

```bash
npm run build    # tsc -b && vite build
npm run preview
```

To run from a ZIP: download the repository from GitHub, extract it, then run `npm install` and `npm run dev` in that folder.

### Deploy

The repo is set up for Vercel. Import `aroshwijesinghe/ToDo`, then add `GITHUB_TOKEN` under Project → Settings → Environment Variables if you want task edits to commit back to `data/tasks.json`. `vercel.json` sends non-API routes to `index.html` and caches `/assets/*`.

## Project structure

```
ToDo/
├── api/tasks.ts              # Vercel function: read and commit data/tasks.json
├── data/tasks.json           # Shared task list
├── public/screenshot.png
├── src/
│   ├── App.tsx               # State, filters, local save, GitHub poll, tab sync
│   ├── components/           # Navbar, table, mobile cards, terminal, modals
│   ├── data/initialTasks.ts  # Seed list when nothing is stored yet
│   ├── types/                # TodoTask and theme types
│   └── utils/                # Weighted progress, GitHub sync, theme palettes
├── index.html
├── package.json
├── vercel.json
└── vite.config.ts
```

## Themes

| Theme | Name | Accent |
| --- | --- | --- |
| Dark | Deep Space Void | `#10b981` |
| White | Ceramic Snow Peak | `#0284c7` |
| Purple | Neon Cyber Nebula | `#a855f7` |
| Green | Emerald Matrix Oasis | `#22c55e` |
| Warm | Solar Flare Sunset | `#f97316` |

## License

[MIT](LICENSE) © 2026 Arosh Wijesinghe
