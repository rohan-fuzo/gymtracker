# gymtracker

A personal, local-first PWA for tracking gym workouts, body metrics, and daily check-ins.

## Features

- **Workout logging** — log sets, reps, weight, and warmups per session
- **Daily check-in** — energy, sleep, and stress gate before each workout
- **Progress tracking** — body measurements, InBody scans, hydration, weight
- **AI coach** — Groq-powered set coaching and session feedback (key stored in localStorage only)
- **Offline-first** — IndexedDB primary store; works fully offline
- **Supabase sync** — background sync to Supabase when online; conflict-free upserts
- **Apple Health** — Shortcuts integration for importing health data

## Stack

- Vanilla JS (ES modules), no framework
- IndexedDB (`gymtracker_local`) for local storage
- Supabase (PostgreSQL + PostgREST) for cloud sync
- Service Worker with stale-while-revalidate caching
- Groq API for AI features

## Setup

1. Create a Supabase project and run `supabase-setup.sql` in the SQL editor
2. Add your Supabase URL and publishable key to `js/config.js`
3. Serve the directory (e.g. `npx serve .`) — no build step

## Keep-alive

A GitHub Actions workflow pings Supabase every 3 days to prevent free-tier project pausing. Add `SUPABASE_ANON_KEY` as a repository secret to activate it.
