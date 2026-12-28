# BorrowBoard

A lightweight lending tracker for shared spaces — campuses, hostels, offices — where items get borrowed and nobody remembers who has what, or when it's due back.

🔗 Live Demo: https://borrowboardbybytebenders.netlify.app

💻 GitHub Repository: https://github.com/Waariha-Asim/BorrowBoard

## What It Does

BorrowBoard replaces the mental tracking ("didn't I lend that charger to someone?") with a shared board. Anyone can list an item, request one, and owners approve or decline. Every loan is visible to everyone, and overdue items are flagged without anyone having to check manually.

No sign-up — an "Acting as" switcher lets you try the app as different people in the same session. All data lives in the browser (`localStorage`) and survives a refresh.

## Features

| Area | What it supports |
|---|---|
| Listings | Add, edit, delete items with category, description and condition |
| Discovery | Search, category filters, and an "available now" toggle |
| Requests | Borrowers pick a due date; owners approve or decline from an Inbox |
| Lending | Owners can also lend directly, skipping the request step |
| Tracking | A "My Stuff" view split into lent out / borrowed / overdue / history |
| Status | Computed live from each request — never stored, so it can't drift out of sync |
| Reminders | Due-soon banner with a one-tap WhatsApp nudge to the owner |
| Appearance | Light/dark theme, subtle motion, responsive layout down to small screens |

## Why Status Is Computed, Not Stored

Rather than a `status` field that can go stale, every item's state (available / requested / lent out / overdue / returned) is derived on each render from its request history:

```ts
isOverdue = request.status === 'approved' && request.dueDate < todayLocalISO()
```

This also drives all the guard rules — you can't request an item that's already lent out, approve a request twice, or let an owner request their own item — the UI and the store share the same checks, so they can never disagree.

## Getting Started

```bash
npm install
npm run dev      # http://localhost:5173
npm run test     # unit tests (Vitest)
npm run build    # type-check + production build
```

Requires Node.js 18+. The app ships with demo data; reset it from Settings at any time.

## Stack

React + TypeScript, Vite, Tailwind CSS, Zustand for state (with persistence), React Router, date-fns for date math, Vitest for tests. Deployed as a static site with Netlify SPA redirects.

## Project Layout

```
src/domain/      pure business rules + their tests
src/store/       Zustand store, selectors, demo seed data
src/components/  UI primitives and feature components
src/pages/       Board, My Stuff, Inbox, Item Detail, Campus
```

Business logic lives in `src/domain` as plain, tested functions — independent of React and the store — so the rules stay predictable as the UI evolves.

## Roadmap

- Real accounts backed by a shared database (Supabase)
- Email/push reminders ahead of due dates
- Item photos and QR-code based request/return

---
Originally built for TeknoFest Pakistan 4.0 · TechXAI 2026 (Vibe Coding track).
