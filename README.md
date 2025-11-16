# Virtual Bookshelf — MVP skeleton

A lightweight embeddable "virtual bookshelf" to display what you're currently listening to and reading. This MVP focuses on importing data from Spotify (currently playing / recently played) and Goodreads (currently-reading shelf), storing items in Postgres via Prisma, and exposing a simple embeddable UI that can be added to a personal site (iframe or component).

Tech stack (MVP)
- Next.js (Pages router, TypeScript)
- PostgreSQL + Prisma
- Vercel for hosting
- Spotify Web API (OAuth or access token)
- Goodreads API (API key / feed; see notes below)

Repository layout (key files)
- pages/api/media — CRUD for media items
- pages/api/import/spotify — import endpoint for Spotify "currently playing" (placeholder workflow)
- pages/api/import/goodreads — import endpoint for Goodreads "currently-reading" (placeholder)
- pages/embed — embeddable route that can be used in an iframe
- prisma/schema.prisma — DB schema
- components/MediaCard — simple presentational component
- lib/prisma.ts — Prisma client helper

Getting started (local)
1. Clone the repo
   git clone https://github.com/arielwernick/personal_bookshelf.git
   cd personal_bookshelf

2. Install dependencies
   npm install

3. Create a .env file based on .env.example and set:
   - DATABASE_URL (Postgres connection)
   - NEXT_PUBLIC_SITE_URL (e.g. http://localhost:3000)
   - SPOTIFY_CLIENT_ID / SPOTIFY_CLIENT_SECRET (for full OAuth flows)
   - GOODREADS_KEY (if using Goodreads API)

4. Prisma
   npx prisma generate
   npx prisma migrate dev --name init

5. Run dev server
   npm run dev
   Open http://localhost:3000

Spotify & Goodreads notes
- Spotify: "currently playing" and user playback endpoints require user OAuth. For MVP you can test by creating a short-lived access token on the user account and POST it to the import endpoint. Later we should add the OAuth redirect flow to obtain tokens automatically.
- Goodreads: their API is older and sometimes inconsistent. For many users the public "currently-reading" shelf can be fetched via the Goodreads API with a developer key or via a user's public profile RSS. For reliability, we provide a placeholder import endpoint that accepts a key/userId and maps items into the DB; we will refine this as we integrate.

Embedding
- Iframe approach: point an iframe to /embed?user=yourusername (or a public route like /u/:username/embed).
- Component approach: fetch from a public JSON endpoint (e.g. /api/media?user=yourusername) and render as part of a React site.

Security & rate limits
- Protect POST endpoints with an API token or require authentication before allowing imports to write to the DB.
- Spotify and Goodreads both have rate limits — cache results where useful.

What's next
- Wire up Spotify OAuth (authorization code flow) and persist refresh tokens.
- Implement Goodreads stable import strategy (API vs RSS).
- Add user accounts / simple auth to let users mint their own public profile and control what is shown.
- Build a tiny embed script / npm package for seamless embedding without iframes.

License
MIT