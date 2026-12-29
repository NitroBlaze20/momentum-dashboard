# Momentum

**A personal dashboard for goals, habits, food, training, calendar and focus.** It runs in the browser, installs like an app on your phone, and syncs across your devices.

**[Open Momentum →](https://nitroblaze20.github.io/momentum-dashboard/)**

The whole app is one HTML file: no framework, no build step, and no server of your own to maintain. Supabase handles login and sync.

---

## Contents

- [What's inside](#whats-inside)
- [Install it on your phone](#install-it-on-your-phone)
- [Website blocker](#website-blocker)
- [Backup and undo](#backup-and-undo)
- [Host your own copy](#host-your-own-copy)
- [How it works](#how-it-works)
- [Known limitations](#known-limitations)

---

## What's inside

Seven pages. **Customise sidebar** hides any you don't use (except Today) without deleting their data. Everything measured by the week runs **Sunday to Saturday**.

### ◎ Today
- Your **starred goals**, each with its next unchecked step
- Daily habits, the nearest deadlines, and an optional countdown
- A daily quote from your own collection
- **Quick capture**: park a thought in your inbox to deal with later

### ◍ Habits
- Daily check-offs with streaks and a consistency heatmap
- A "Calorie Deficit" habit that ticks itself from your Fuel log

### ◆ Fuel
- **Meals**: type what you ate and a built-in food list, including Singapore hawker dishes, estimates calories and macros. Every number can be edited
- **Usuals**: foods you eat often become one-tap buttons that reuse your last numbers
- **Honest days**: a day can be tracked, a rough estimate, a planned day off, or untracked
- **Exercise**: log lifts, cardio, sports and steps. Calories come from a fixed formula, so the same input always gives the same result
- **Exercise library**: add your own exercises and weekly split. One-arm and single-leg moves count both sides
- **Body stats**: BMI, body fat (US Navy method) and daily calorie balance (Mifflin–St Jeor)

### ⬡ Goals
- **List** or **Board** view, with categories, checklists and drag-and-drop
- **Star** what you're working on now, and it appears on Today
- **Link habits** to a goal or checklist item, then tick them off right there and see how many days you did this week
- Write checklist items like `Learn: Topic (1 Jan – 14 Feb)` to show the label and dates as tags
- Tag goals as short term, long term or fixed, and give them a start date and deadline
- Select several goals on the board to complete, star, move or delete them together
- **Roadmap sprints**: dated blocks of work with a checklist and daily time budget. They renumber themselves when one is deleted

### ◷ Calendar
- **List**, **Timeline** and **Calendar** views of deadlines and sprints
- The calendar has **week** and **month** layouts. Drag events to move them, or drag an edge to change their length
- Add your own events, including multi-day and repeating ones

### ◔ Focus
- A Pomodoro timer with adjustable focus and break lengths
- Label each block with what you're working on
- Keeps correct time through reloads, with a notification, chime and confetti at the end
- An optional [website blocker](#website-blocker)

### ◢ Progress
- **This week**: a weekly review of focus, training, food and habits against the week before, with highlights and notes. Finish by starring next week's goals
- **Trends**: weight, calorie balance, training volume and focus over 4 weeks, 12 weeks or 6 months, plus personal bests

---

## Install it on your phone

| Device | Steps |
|---|---|
| **iPhone / iPad** | Open the site in Safari → **Share** → **Add to Home Screen** |
| **Android** | Open it in Chrome → **⋮** menu → **Add to Home screen** or **Install app** |
| **Computer** | Open it in Chrome or Edge → install icon in the address bar |

It then opens full screen with its own icon. Once it has loaded online, it can also open offline.

---

## Website blocker

A web page can't block other sites, so Momentum builds a small browser extension for you. It works in Chrome, Edge, Brave and Arc.

1. In **Focus**, click **⤓ Download blocker extension** and unzip it.
2. Move the `momentum-blocker` folder somewhere permanent, such as Documents. **The browser runs the extension from that folder, so deleting it breaks the blocker.**
3. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the folder.
4. Reload Momentum. The blocker card should say **Connected**.

Sites on your list are blocked while a focus block runs, and unblocked when it ends or you pause. You can also start a block from the extension's icon without opening Momentum.

The extension only connects to the address you downloaded it from. If you move your site, download it again.

---

## Backup and undo

Open **Backup & sync** in the sidebar.

- **Back up**: copy your data or download it as a JSON file
- **Restore**: paste or load a file. A **full backup** replaces everything; a **patch** changes only the parts it names
- **Reset**: the roadmap only, or everything
- **Undo last change**: a copy is saved on that device before every restore, patch or reset

Undo keeps only the latest copy, so download a backup now and then.

---

## Host your own copy

You need a free GitHub account and a free Supabase account.

### 1. Create the database

1. Create a project at [supabase.com](https://supabase.com).
2. Open the **SQL Editor** and run:

   ```sql
   create table momentum_state (
     user_id    uuid primary key references auth.users (id) on delete cascade,
     data       text,
     updated_at timestamptz default now()
   );

   -- Each person can only read and change their own row
   alter table momentum_state enable row level security;

   create policy "Users manage their own data"
   on momentum_state for all to authenticated
   using (auth.uid() = user_id)
   with check (auth.uid() = user_id);

   -- Send changes to your other open devices
   alter publication supabase_realtime add table momentum_state;
   ```

3. In your project's API settings, copy the **Project URL** and the **anon public** key.

### 2. Publish the site

1. Fork this repo.
2. In `index.html`, replace the values of `SUPABASE_URL` and `SUPABASE_ANON_KEY` with yours.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`.
4. Open your site, **sign up** once, and log in with the same details on your other devices.

> The anon key is meant to be public, but it's only safe while **Row Level Security** is on. Never put the `service_role` key in this file.

---

## How it works

All your data is one object, `S`. Each change redraws the page and is saved shortly afterwards:

```
Change something → S → saved on this device
                     → saved to your Supabase row → your other open devices update
```

| Synced to your account | Kept on this device only |
|---|---|
| Goals, habits, food, training, events, quotes, notes, focus history and settings | The running timer and the undo copy |

### Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: styles, markup and code |
| `sw.js` | Service worker, which lets the app open offline |
| `manifest.webmanifest` and icons | Make it installable |
| `momentum-grind-patch.json` | An example patch file |

### Built with

- Plain HTML, CSS and JavaScript
- [Supabase](https://supabase.com) for login, storage and live sync
- [SortableJS](https://sortablejs.github.io/Sortable/) for drag-and-drop
- [JSZip](https://stuk.github.io/jszip/) to package the blocker
- Geist and Geist Mono fonts

### Changing the code

- Colours and fonts are CSS variables in `:root`.
- Changes to the shape of saved data run once per account, behind a flag such as `S.weekSunV1`.
- When you change an icon or other static file, raise `VERSION` in `sw.js` so devices drop the old copy.

---

## Known limitations

- **Offline edits can be lost.** If two devices change things while out of sync, the last save wins. After editing offline, keep the app open until it reconnects and says **Saved**.
- **Deleted goals and sprints aren't kept.** At most you get a few seconds to undo, and the ✕ in the goals list removes a goal with no undo.
- **Calendar reminders don't send notifications.** Only the focus timer does.
- **The timer alert can be late** when Momentum is in the background, especially on a phone.
- **There's no password reset** in the app yet.
- **Calorie and body fat figures are estimates**, not medical advice.
- **The website blocker** doesn't work in Safari, Firefox or phone browsers.
