# 🎮 Gaming Intel Dashboard

A tiny Next.js app that shows a live RSS news/PR feed and a live calendar of upcoming events (ICS).

## Quick start (local)
1) `npm install`
2) Copy `.env.example` to `.env.local` and edit the feed URLs.
3) `npm run dev` and open http://localhost:3000

## Deploy (Vercel)
1) Push this folder to a GitHub repo.
2) Go to https://vercel.com → "Add New..." → "Project" → import your repo.
3) In Project Settings → Environment Variables add:
   - `RSS_FEEDS` (comma-separated)
   - `ICS_FEEDS` (comma-separated)
   - `CORS_ORIGIN` (optional, `*` is fine)
4) Deploy. Open your URL!

## Edit feeds without redeploy (easy way)
Just change Environment Variables in Vercel and redeploy. Or store your feed list in a small JSON endpoint and modify the API routes to fetch it at runtime.