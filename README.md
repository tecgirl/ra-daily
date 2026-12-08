# RA.d Daily v1.8.5 (self-hosted)

A personal daily checklist with colour-coded sections, priorities (High / Med / Low), drag-to-rank, vacation mode and a History tab. It's styled after the darker 90s Ray Gun spreads, like newsprint on black: hairline rules, newspaper-style columns, and contrast that comes from type size and weight rather than boxes and shadows. Sections are told apart by tone and print texture (ink, newsprint, grey, charcoal, halftone, hatch, outline), with faded rust as the only colour. It's set entirely in monospace fonts, with a light Day version and a dark Night version.

It's based on Daily Checklist v2.4.5 and works the same way: one small Node.js server, **no dependencies**, data stored as JSON files.

## One-offs and quick add

- **Quick add:** tap **+ Add** at the right end of the tabs to open it (it closes with the same tab, the ×, or Escape). Type and press Enter; it stays open so you can add several. Pick the **Section** and the **Type**: *Daily* (on the section's days), *One-off* (stays until checked; can have a due date) or *Optional* (a bonus that shows every day). Type defaults to One-off for To-do sections and Daily for others; picking a due date switches it to One-off. A line under the form says exactly what will be added. Pick the section and an optional due date beside it. If you don't have a To-do section yet, choose *+ New To-do section* and one is made for you.
- **One-off tasks** have no days. They stay on the list until you check them, then they're done for good (struck through for the rest of that day, then moved to **Checklist → Done**, where you can Restore or Delete them).
- **Due dates:** cards show *Due Fri*, *Due today* or *Overdue*, and anything due today or overdue moves to the top of its section.
- **Sections** have a **List type** (Admin → Sections): *Daily checklist* or *To-do list*. New tasks added to a To-do list section are one-offs. You can also make any single task a one-off with the Type menu in Admin → Tasks.
- Section headers count every card shown, one-offs included (To-do sections show how many are open). One-offs in a daily section carry a small *one-off* tag. They don't change the big daily "x of y done" count; The Today block shows them separately, e.g. "4 open to-dos · 1 due today".

## Task timers

Turn on **Timer** for a task under **Admin → Tasks** (it's under Type). That task then gets:

- **Start / Stop** on its card. A running timer is saved on the server, so it keeps going through reloads and shows live on your other devices (and to viewers). Running timers also appear in the Today block at the top.
- On **Stop** you choose: **Log time** (you can edit the minutes first, and tick *Check it off for today*), **Keep timing**, or **Discard**.
- **+ Time** to log minutes by hand, for today or an earlier day.

Logged time shows in the Today block ("Logged today" with each task's minutes), on the card (today's total), in **History → Day by day** (each entry, with Delete), and in **History → Trends** (total, by task, by section, per week). Deleting a task stops its timer and drops its time from the Today block; its past entries stay in History, marked (deleted), until you delete them.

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

- **Title and subtitle:** Admin → Settings → Masthead. Title words alternate a heavy headline face (Chivo Mono) and a typewriter italic (Courier Prime), in exactly the case you type. Apostrophes and full stops print in rust. Because both faces are monospace (no built-in kerning), the masthead tightens narrow letters like i, l, t, r and punctuation by their measured extra side-space so words read evenly.
- **Collapsible sections:** tap a section's header to fold its cards away; tap again to open it. Each device remembers which sections you've folded.
- **Away mode:** like vacation mode, but with no end date. Tick which sections it pauses in **Admin › Settings › Away mode**, then flip it on and off with the **Away** button in the header. Paused sections leave the checklist and the day's count; History remembers which days it was on.
- **Day / Night:** the button in the header cycles **Auto → Day → Night**. Day is a light newsprint page with dark ink (warm grey, not bright white); Night is near-black with everything a step dimmer. Auto switches to Day at sunrise and to Night at sunset for the location in **Admin › Settings › Auto theme** (type a latitude/longitude or tap *Use this device's location*; it defaults to Larkspur, CA). Times are worked out in the browser, no weather service needed. Each device remembers its own choice.
- **Icons:** `public/favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-512.png`. Replace them at the same names to rebrand. The home-screen name (“Robin’s Daily”) is in `public/site.webmanifest` and the `apple-mobile-web-app-title` line of `public/index.html`.
- **Fonts and the drag library are bundled** (`public/fonts/`, `public/vendor/`). The app makes no outside requests, so Safari privacy settings, content blockers, Private Relay or Brave Shields can't strip the typography, and it works offline. Font licences are in `public/fonts/LICENSE.txt`.
- If a browser blocks scripts for the site (e.g. Brave Shields → *Block scripts*), the page shows a message explaining how to allow them.
