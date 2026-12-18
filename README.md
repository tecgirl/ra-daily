# Robin Daily v1.9.2

A self-hosted daily checklist with sections, priorities (High / Med / Low), drag-to-rank, one-off to-dos, task timers, vacation and away modes, and a History tab with trends.

It's styled after the darker 90s Ray Gun magazine spreads, like newsprint on black: hairline rules, newspaper-style columns, and contrast that comes from type size and weight rather than boxes and shadows. Sections are told apart by tone and print texture (ink, newsprint, grey, charcoal, halftone, hatch, outline), with faded rust as the only colour. It's set entirely in monospace fonts, with a light Day theme and a dark Night theme.

It's one small Node.js server with **no dependencies**, and it stores its data as JSON files.

## Getting started

Plain Node (18 or newer):

```bash
node server.js
# or: PORT=8080 DATA_DIR=/var/lib/rad-daily node server.js
```

Docker:

```bash
docker compose up -d --build
```

Open the site and create the Admin account on the first visit. Any host that runs a Node.js app works: the start command is `node server.js`. Put `DATA_DIR` somewhere that survives redeploys (see below).

Change `TZ` in `docker-compose.yml` to your own time zone. The device clock is what really counts, because the list rolls over at each device's local midnight.

## Who can do what

- **Admin:** the account created on the first visit. It's the only account that can check things off or change tasks, sections and settings.
- **Viewers:** see the checklist and history live, but can't change anything. Add them under **Admin → Viewers**. Where the app speaks to the Admin ("your strongest day", "My order"), viewers see it in the third person instead ("her strongest day", "Her order").

## One-offs and quick add

- **Quick add:** tap **+ Add** at the right end of the tabs to open it (it closes with the same tab, the ×, or Escape). Type and press Enter; it stays open so you can add several. Pick the **Section** and the **Type**:
  - *Daily* shows on the section's days.
  - *One-off* stays until checked and can have a due date.
  - *Optional* is a bonus that shows every day.
- **Type defaults:** One-off for To-do sections and Daily for others. Picking a due date switches it to One-off. A line under the form says exactly what will be added. If there's no To-do section yet, choose *+ New To-do section* and one is made for you.
- **One-off tasks** have no days. They stay on the list until checked, then they're done for good. They're struck through for the rest of that day, then moved to **Checklist → Done**, where you can Restore or Delete them.
- **Due dates:** cards show *Due Fri*, *Due today* or *Overdue*, and anything due today or overdue moves to the top of its section.
- **Sections** have a **List type** (Admin → Sections): *Daily checklist* or *To-do list*. New tasks added to a To-do list section are one-offs. Any single task can also be made a one-off with the Type menu in Admin → Tasks.
- **Counts:** section headers count every card shown, one-offs included (To-do sections show how many are open). One-offs in a daily section carry a small *one-off* tag. They don't change the big daily "x of y done" count; the Today block shows them separately, e.g. "4 open to-dos · 1 due today".

## Task timers

Turn on **Timer** for a task under **Admin → Tasks** (it's under Type). That task then gets:

- **Start / Stop** on its card. A running timer is saved on the server, so it keeps going through reloads and shows live on other devices (and to viewers). Running timers also appear in the Today block at the top.
- **On Stop**, choose **Log time** (edit the minutes first if needed, and tick *Check it off for today*), **Keep timing**, or **Discard**.
- **+ Time** logs minutes by hand, for today or an earlier day.

Logged time shows in several places:

- the Today block ("Logged today", with each task's minutes)
- the card (today's total)
- **History → Day by day** (each entry, with Delete)
- **History → Trends** (total, by task, by section, per week)

Deleting a task stops its timer and drops its time from the Today block. Its past entries stay in History, marked (deleted), until you delete them.

## Modes

- **Vacation mode:** pauses the sections you pick until an end date. Set it up in **Admin → Settings → Vacation mode**.
- **Away mode:** like vacation mode, but with no end date, for time away from home that isn't a holiday. Tick which sections it pauses in **Admin → Settings → Away mode**, then flip it on and off with the **Away** button in the header.

Paused sections leave the checklist and the day's count, and History remembers which days a mode was on. Switching a mode off makes today a normal day again.

## Layout and themes

- **Collapsible sections:** tap a section's header to fold its cards away; tap again to open it. Each device remembers which sections are folded.
- **Day / Night:** the button in the header cycles **Auto → Day → Night**. Day is a light newsprint page with dark ink (warm grey, not bright white); Night is near-black with everything a step dimmer. Each device remembers its own choice.
- **Auto theme:** switches to Day at sunrise and to Night at sunset. Set the location in **Admin → Settings → Auto theme** by typing a latitude and longitude, or tap *Use this device's location*. Until a location is set, Auto uses 7 AM–7 PM. Sunrise and sunset are worked out in the browser, so no weather service is needed.
- **Issue line:** the header reads like a newspaper's: *Vol.* is the week of the year (ISO, weeks start Monday) and *No.* is the day of the year.

## Customising

- **Title and subtitle:** Admin → Settings → Masthead.
  - Title words alternate a heavy headline face (Chivo Mono) and a typewriter italic (Courier Prime), in exactly the case you type. Apostrophes and full stops print in rust.
  - Both faces are monospace, with no built-in kerning, so the masthead tightens narrow letters like i, l, t, r and punctuation by their measured extra side-space. That keeps words reading evenly.
  - The saved masthead is printed into the page by the server, so the loading screen already shows it.
- **Icons:** `public/favicon.svg`, `favicon.ico`, `apple-touch-icon.png` and `icon-512.png`. Replace them at the same names to rebrand.
- **Home-screen name:** set in `public/site.webmanifest` and the `apple-mobile-web-app-title` line of `public/index.html`.
- **Bundled assets:** the fonts and the drag library are bundled (`public/fonts/`, `public/vendor/`).
  - The app makes no outside requests, so it works offline. Safari privacy settings, content blockers, Private Relay and Brave Shields can't strip the typography.
  - Font licences are in `public/fonts/LICENSE.txt`.
- **Scripts blocked:** if a browser blocks scripts for the site (e.g. Brave Shields → *Block scripts*), the page shows a message explaining how to allow them.

## Settings (environment variables)

| Variable | Default | |
|---|---|---|
| `PORT` | `3000` | Port to listen on |
| `HOST` | `0.0.0.0` | Interface to bind |
| `DATA_DIR` | `/private` if it exists, else `./data` | Where `db.json`, `users.json`, the session key and backups live |
| `SESSION_DAYS` | `60` | How long a login lasts |
| `COOKIE_SECURE` | — | Set to `1` to always mark cookies Secure |
| `RESET_PASSWORD` | — | Locked out? Set this, restart, log in with it, then **remove it** and restart again. Resets the Admin unless `RESET_USER` names another account. |

## Data and backups

- `db.json`: tasks, sections and checklist history.
- `users.json`: accounts (passwords hashed with scrypt).
- `backups/`: a daily copy of `db.json`, keeping the last 30.
- **Admin → Settings → Download backup** saves a JSON export.

If your host redeploys from scratch, make sure `DATA_DIR` points at storage that persists, and check that `db.json` and `users.json` are still there before each redeploy.

To start over, stop the server and delete `db.json`. It re-seeds the starter sections on the next start. Accounts are kept unless you delete `users.json`.

## License

MIT. See [`LICENSE`](LICENSE). The bundled fonts (SIL Open Font License) and SortableJS (MIT) keep their own licences, noted in the same file.
