# bio-site

A guns.lol-style customizable bio/portfolio link site. Users register, log in,
connect Discord, and fully customize a public page at `/u/username`.

## Features
- Username + password auth (bcrypt, sessions in SQLite — no extra services needed)
- Discord OAuth2 login — pulls avatar/username, optional live status via Lanyard
- Dashboard with live preview iframe
- Background: solid color, gradient, uploaded image, or uploaded video, with blur + overlay controls
- Accent color, font, layout (centered card / banner) options
- Effects: glow, floating particles, typewriter bio, custom cursor trail
- Background audio track upload with autoplay-on-click
- Social links list (any platform, add/remove)
- Portfolio items grid (title, description, image, link)
- Per-profile view counter
- Local file uploads for avatar/banner/background/audio (no S3/cloud needed)

## Setup

```bash
npm install
cp .env.example .env
```

Edit `.env`:
- `SESSION_SECRET` — any long random string
- `BASE_URL` — e.g. `http://localhost:3000` for local testing, or your real domain in production
- `DISCORD_CLIENT_ID` / `DISCORD_CLIENT_SECRET` — only needed if you want Discord login to work (see below)

### Discord OAuth setup (optional but recommended)
1. Go to https://discord.com/developers/applications → New Application
2. Go to **OAuth2** → General
3. Add a redirect: `{BASE_URL}/auth/discord/callback` (e.g. `http://localhost:3000/auth/discord/callback`)
4. Copy the **Client ID** and **Client Secret** into `.env`

If you skip this, everything else still works — users just won't be able to connect Discord.

### Live Discord status (optional)
The "live status" dot on profiles uses the free [Lanyard](https://github.com/Phineas/lanyard) API.
It only works for Discord users who have joined Lanyard's Discord server once
(https://discord.gg/lanyard) — that's a limitation of Lanyard itself, not this app.
If a user hasn't joined, the widget still shows their avatar/username, just no live status.

## Run

```bash
npm start
```

Visit `http://localhost:3000`. Register an account, you'll land on `/dashboard`.
Your public page is at `/u/yourusername`.

## Project structure

```
server.js            entry point
db.js                SQLite schema + connection
routes/auth.js        register/login/logout
routes/discord.js     Discord OAuth
routes/dashboard.js   profile editing + uploads
routes/profile.js     public /u/:username page
views/                EJS templates
public/               CSS, JS, uploaded files
data/app.db           SQLite database (auto-created on first run)
```

## Deploying
This runs anywhere Node.js runs (a VPS, Railway, Render, Fly.io, etc). Since
uploads and the SQLite DB are stored on local disk, use a host with a
persistent disk/volume (not a purely ephemeral serverless platform), or swap
in S3-style storage later if you outgrow local disk.

## Notes / things you may want to extend
- No email/password reset flow — add one if this goes public
- No rate limiting on login/register — consider adding `express-rate-limit`
- Uploaded background videos aren't transcoded/compressed — large files will
  slow down profile page loads. Consider a size limit or ffmpeg compression step.
