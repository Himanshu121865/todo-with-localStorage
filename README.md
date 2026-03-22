# To-Do List (React)

A small to-do app built with React. Tasks are saved in the browser with **local storage**, so your list survives refreshes and new visits on the same origin.

## Features

- **Add tasks** — type in the field and press **ADD** (empty input is ignored).
- **Mark complete** — click a row to toggle done / not done (strikethrough when done).
- **Delete** — use the trash icon on a task to remove it.
- **Persistence** — the list is stored under the `todos` key in `localStorage` as JSON (`id`, `text`, `isComplete`).

## Tech stack

- [React](https://react.dev/) 19  
- [Vite](https://vite.dev/) 8  
- [Tailwind CSS](https://tailwindcss.com/) 4 (via `@tailwindcss/vite`)

## Getting started

**Requirements:** Node.js (current LTS is a good choice).

```bash
npm install
npm run dev
```

Then open the URL Vite prints (usually `http://localhost:5173`).

### Other scripts

| Command        | Description              |
| --------------- | ------------------------ |
| `npm run dev`   | Start dev server with HMR |
| `npm run build` | Production build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint`  | Run ESLint               |

## Project layout

- `src/App.jsx` — root layout and background.
- `src/components/Todo.jsx` — list state, `localStorage` sync, add / toggle / delete.
- `src/components/TodoItem.jsx` — single row UI and interactions.
- `src/main.jsx` — app entry.
- `src/assets/` — icons used in the UI (if present in your clone).

## Clearing saved data

To reset the list, remove the `todos` entry from your browser’s storage for this site (DevTools → Application → Local Storage), or run `localStorage.removeItem('todos')` in the console on the app’s origin.
