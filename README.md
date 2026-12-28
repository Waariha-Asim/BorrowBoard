<div align="center">

# 📒 BorrowBoard

**A shared lending ledger for campuses, hostels and offices — know who borrowed what, and when it's due.**

🔗 **Live Demo:** [borrowboardbybytebenders.netlify.app](https://borrowboardbybytebenders.netlify.app)
💻 **GitHub Repository:** [github.com/Waariha-Asim/BorrowBoard](https://github.com/Waariha-Asim/BorrowBoard)

</div>

---

## 📌 Overview

Things get lent out and forgotten — a calculator, a charger, a lab coat — with nobody tracking who has it or when it's coming back. **BorrowBoard** turns that into a shared board: list an item, request it, get approved, and see at a glance what's out, who has it, and what's overdue.

No sign-up needed — an **"Acting as"** switcher lets you try the app as different people in one session. Everything is saved to the browser (`localStorage`) and survives a refresh.

## ✨ Features

| Area | Capability |
|---|---|
| 📋 **Listings** | Add, edit and delete items with category, description and condition |
| 🔍 **Discovery** | Live search, category filters and an "available now" toggle |
| 🤝 **Requests** | Borrowers pick a due date; owners approve or decline from an Inbox |
| ⚡ **Direct lending** | Owners can lend an item straight away, skipping the request step |
| 📊 **My Stuff** | A personal view split into lent out / borrowed / overdue / history |
| 🏷️ **Live status** | Computed from each request on every render — never stored, so it can't drift |
| ⏰ **Reminders** | A due-soon banner with a one-tap WhatsApp nudge to the owner |
| 🎨 **Appearance** | Light/dark theme, subtle motion, responsive down to small screens |

## 🧠 How Status Works

Instead of a `status` field that can go stale, every item's state — *available, requested, lent out, overdue, returned* — is derived live from its request history:

```ts
isOverdue = request.status === 'approved' && request.dueDate < todayLocalISO()
```

The same rule guards every action: you can't request an item that's already lent out, approve a request twice, or let an owner request their own item. The UI and the store both call the same function, so they can never disagree.

## 🚀 Getting Started

```bash
npm install
npm run dev      # http://localhost:5173
npm run test     # unit tests (Vitest)
npm run build    # type-check + production build
```

Requires **Node.js 18+**. The app ships with demo data — reset it anytime from Settings.

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Framework | React + TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS |
| State | Zustand (with persistence) |
| Routing | React Router |
| Dates | date-fns |
| Testing | Vitest |
| Hosting | Netlify |

## 🗂️ Project Layout

```
src/domain/      pure business rules + their tests
src/store/       Zustand store, selectors, demo seed data
src/components/  UI primitives and feature components
src/pages/       Board, My Stuff, Inbox, Item Detail, Campus
```

Business logic lives in `src/domain` as plain, tested functions, independent of React and the store, so the rules stay predictable as the UI evolves.

## 🔮 Roadmap

- Real accounts backed by a shared database (Supabase)
- Email/push reminders ahead of due dates
- Item photos and QR-code based request/return

---

<div align="center">

Originally built for **TeknoFest Pakistan 4.0 · TechXAI 2026** (Vibe Coding track)

</div>
