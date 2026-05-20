# 🏏 Weekend Cricket Hub

A simple website where cricket teams register, mark their **Friday & Saturday** availability,
and get connected automatically. When **two teams are free on the same day**, their contact
numbers are shared so they can arrange a match.

## Features

- **Register teams** — name, captain, contact number, optional home ground
- **Weekend availability** — tap to mark / unmark upcoming Fridays & Saturdays
- **Auto matchmaking** — any two teams free on the same date are paired
- **Contacts shared only on a match** — phone numbers appear in the Matches tab
- **All Teams** directory

## Tech

- Frontend: single `index.html` (no build step), vanilla JS
- Database: **Supabase** (Postgres + REST + Row Level Security)
- Hosting: **GitHub Pages** (auto-deploy via GitHub Actions)

-----

## How to host on GitHub Pages

1. Create a new repository on GitHub (e.g. `weekend-cricket-hub`).
1. Upload these files (keep the folder structure):
   
   ```
   index.html
   README.md
   .github/workflows/deploy.yml
   ```
   
   Or via git:
   
   ```bash
   git init
   git add .
   git commit -m "Weekend Cricket Hub"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo>.git
   git push -u origin main
   ```
1. In the repo: **Settings → Pages → Build and deployment → Source = GitHub Actions**.
1. The included workflow publishes the site on every push to `main`.
   Your site will be live at `https://<your-username>.github.io/<repo>/`.

> No build tools needed — it’s a static page that talks directly to Supabase.

-----

## Database (already set up)

Two tables in your Supabase project:

**teams**

|column        |type       |notes      |
|--------------|-----------|-----------|
|id            |uuid       |primary key|
|name          |text       |unique     |
|captain_name  |text       |           |
|contact_number|text       |           |
|home_ground   |text       |nullable   |
|created_at    |timestamptz|           |

**availability**

|column    |type       |notes                      |
|----------|-----------|---------------------------|
|id        |uuid       |primary key                |
|team_id   |uuid       |→ teams.id (cascade delete)|
|match_date|date       |                           |
|day_type  |text       |‘Friday’ or ‘Saturday’     |
|created_at|timestamptz|                           |

Unique constraint on `(team_id, match_date)` prevents duplicate entries.
Row Level Security is on; public policies allow registering teams and toggling availability
without a login.

## Configuration

The Supabase URL and **publishable** key are set near the top of the `<script>` block in
`index.html`. The publishable key is safe to ship in client-side code — it only grants the
access defined by your RLS policies.

```js
const SUPABASE_URL = "https://<your-project>.supabase.co";
const SUPABASE_KEY = "sb_publishable_...";
```

## Notes / ideas to extend

- Add a per-team edit code if you want only the owner to remove availability.
- Show only the *next* weekend in matches, or add a “weeks ahead” selector.
- Email/WhatsApp notification when a match is formed.