# RA.d Daily v1.4.0 (self-hosted)

A personal daily checklist with colour-coded sections, priorities (High / Med / Low), drag-to-rank, vacation mode and a History tab. It's styled after the darker 90s Ray Gun spreads, like newsprint on black: hairline rules, newspaper-style columns, and contrast that comes from type size and weight rather than boxes and shadows. Sections are told apart by tone and print texture (ink, newsprint, grey, charcoal, halftone, hatch, outline), with faded rust as the only colour. It's set entirely in monospace fonts and is always dark, with a Day and a Night version.

It's based on Daily Checklist v2.4.5 and works the same way: one small Node.js server, **no dependencies**, data stored as JSON files.

## Who can do what

- **Admin**: you. You create this account on the first visit. You're the only account that can check things off or change tasks, sections and settings.
- **Viewers**: see the checklist and history live, but can't change anything. Add them under **Admin → Viewers**.

## Deploying on GoDaddy Airo (same as the Race app)

1. Upload/deploy the folder as a Node.js app. The start command is `node server.js`.
2. Data goes into Airo's **Private Storage** (`/private`) automatically, so it survives redeploys.
3. On first visit, create your Admin account.
4. **Before every later redeploy:** check that File Manager → Private Storage shows `db.json` and `users.json`.

This is a separate app with its own data. Deploy it as its own Airo site on your own domain, not over the top of Race's.

## Other ways to run it

Docker:

```bash
docker compose up -d --build
```

Plain Node (18 or newer):

```bash
node server.js
# or: PORT=8080 DATA_DIR=/var/lib/rad-daily node server.js
```

Change `TZ` in `docker-compose.yml` if you're not in Pacific time. The device clock is what really counts, because the list rolls over at *your* local midnight.

## Settings (environment variables)

| Variable | Default | |
|---|---|---|
| `PORT` | `3000` | Port to listen on |
| `HOST` | `0.0.0.0` | Interface to bind |
| `DATA_DIR` | `/private` if it exists, else `./data` | Where `db.json`, `users.json`, the session key and backups live |
| `SESSION_DAYS` | `60` | How long a login lasts |
| `COOKIE_SECURE` | — | Set to `1` to always mark cookies Secure |
| `RESET_PASSWORD` | — | Locked out? Set this, redeploy, log in with it, then **remove it** and redeploy again. Resets the Admin unless `RESET_USER` names another account. |

## Data & backups

- `db.json`: tasks, sections and checklist history.
- `users.json`: accounts (passwords hashed with scrypt).
- `backups/`: a daily copy of `db.json`, keeping the last 30.
- **Admin → Settings → Download backup** saves a JSON export.

To start over, stop the server and delete `db.json`. It re-seeds the starter sections on the next start. Accounts are kept unless you delete `users.json`.

## Changing the look

- **Title and subtitle:** Admin → Settings → Masthead. Each word of the title gets a different typeface.
- **Day / Night:** the button in the header cycles **Auto → Day → Night**. Both stay dark: Day is a warm charcoal, and Night is near-black with everything a step dimmer. Auto switches at 7am and 7pm on the device's own clock. Each device remembers its own choice.
- **Icons:** `public/favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-512.png`. Replace them at the same names to rebrand. The home-screen name is in `public/site.webmanifest`.
- Fonts (Martian Mono and DM Mono) load from Google Fonts, and drag-to-rank loads from cdnjs. Without internet access, the page falls back to system monospace fonts and drag-to-rank is turned off.
