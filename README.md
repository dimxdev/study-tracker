**English** | [Bahasa Indonesia](README.id.md)

# Study Tracker

Study Tracker (the app calls itself "Crawl" in its interface) is a personal web tracker for recording and following what you want to learn. You save topics or tasks, move each one from To Learn to In Progress to Done, and see your progress on one dashboard.

It is built for one user on one browser. There is no backend, database, or login: all data is kept in `localStorage`, and all CRUD and statistics are computed on the client.

## Screenshots

<p align="center">
  <img src="docs/screenshots/study-tracker-1.webp" width="100%" alt="Study Tracker" />
</p>
<p align="center">
  <img src="docs/screenshots/study-tracker-2.webp" width="49%" alt="Study Tracker" />
  <img src="docs/screenshots/study-tracker-3.webp" width="49%" alt="Study Tracker" />
</p>

## Features

- Create, edit, and delete items, each with a status: To Learn, In Progress, or Done.
- Each item has a title, description, category, priority (low, medium, high), and any number of resource links with a short label.
- Search, filter by status, category, and priority, and sort by newest, priority, or alphabetically.
- Four views: Home (Beranda), Categories (Kategori), Analytics (Analitik), and History (Riwayat).
- Custom categories (default: Frontend, Backend, Mobile, System Design, DevOps), which can be renamed or deleted. When a category is deleted, its items can be moved to another category.
- Statistics: a summary per status, an overall progress bar, a per-category chart, and completed items per month.
- A streak of consecutive active days and a random motivational quote.
- A confetti animation when an item is marked done.
- Data from an older format (a single `resourceLink` string) is migrated automatically when loaded.

## Tech stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS v4
- [Motion](https://motion.dev) for animation
- Browser `localStorage` for persistence (key `crawl-tracker-data`)

The per-category chart is a lightweight CSS component, so no chart library is used.

## Project structure

```
app/            # layout, global styles, and the single page
components/     # cards, forms, modals, toolbar, charts, confetti, side navigation
components/views/   # Home, Categories, Analytics, and History views
hooks/          # useTracker: state, localStorage sync, and actions
lib/            # constants, filtering, formatting, quotes, and storage helpers
types/          # TypeScript types
```

## Getting started

Prerequisite: Node.js and npm.

```bash
git clone https://github.com/dimxdev/study-tracker.git
cd study-tracker
npm install
npm run dev
```

Open http://localhost:3000. Other scripts:

```bash
npm run build   # production build
npm run start   # run the production build
npm run lint    # run ESLint
```

## Context

Personal project, built to log and monitor study progress in one place.
