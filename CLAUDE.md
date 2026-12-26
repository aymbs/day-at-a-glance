# Dashboard: "POV: a vc baddie's life"

Personal daily dashboard. Single-file HTML/CSS/JS app, no build step.

## Project setup

- **Working file:** `day-at-a-glance/public/dashboard.html` (relative to the repo root)
- **Live URL:** https://day-at-a-glance-beta.vercel.app/dashboard.html
- **Repo:** github.com/aymbs/day-at-a-glance (public)
- **Host:** Vercel Hobby plan, auto-deploys on push to `main`
- **Storage:** browser localStorage only, key `day_at_a_glance_aymbre`, plus optional cross-device sync (see Architecture)
- **Git author MUST be:** `aymbs` / `aymbre@mendozaimpact.org`. Vercel Hobby refuses to build commits from any other author. Check with `git config user.name` and `git config user.email` before committing. If a commit goes out wrong: `git commit --amend --reset-author` then push.

## Deploying

Edit `day-at-a-glance/public/dashboard.html` directly, then:

```
git add . && git commit -m "short description" && git push
```

Force a redeploy without file changes: `git commit --allow-empty -m "redeploy" && git push`

After deploying, confirm the live version in the browser console (F12 > Console) by checking `typeof` on a function added in that change.

## Before every deploy

Extract the inline `<script>` block and run `node --check` on it. Two past outages came from quote-escaping bugs in generated `onclick` handlers inside template strings.

## Architecture

- All state lives in one global object `S`, persisted by `save()` to localStorage, which also writes a rotating daily snapshot (`STORE_KEY + '_backup_' + date`, 30-day retention) for local recovery. Settings has "Restore from local backup" to roll back to any of those days.
- **Cross-device sync (rebuilt 2026-09) is a three-way MERGE, never a whole-state overwrite.** This replaced an earlier "last write wins" sync (`migrateFromCloud()`, pulling one Supabase blob and replacing all of localStorage) that caused a real data-loss incident and was fully removed. The old lesson stands — **never reintroduce whole-document last-write-wins sync** — but per-item merging is safe and is what's implemented now:
  - `S._syncBase` holds the state as of the last successful sync (what both sides last agreed on). Sync computes `syncMergeState(base, local, remote)` per collection: id-keyed arrays (tasks, weeklyPriorities, goals, reminders, stickyNotes, books, workouts) merge by `id`, date-keyed maps (notes, workoutLogs, intention, pomSessions, and each habit's `history`) merge by date key. Only fields that actually changed since `base` move; unrelated data is untouched. A field genuinely changed differently on both sides falls back to preferring local — the only "wins" behavior left, and scoped to one field on one item, not the whole document.
  - `calEvents`/`calLastFetch` and `settings.gcalToken`/`gcalConnected` are excluded from sync (device-local, re-fetched independently per device).
  - Backend: Next.js API route `src/app/api/sync/route.ts` (this repo is a real Next.js app — Vercel builds it, `public/dashboard.html` is just a static file inside it). It holds the Supabase **service role** key server-side only (env vars `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, never `NEXT_PUBLIC_*`) and enforces optimistic concurrency (rejects a push with 409 if the row moved since the client's last read; client retries).
  - Client access to that route is gated by a shared `SYNC_TOKEN` embedded in `dashboard.html` (`x-sync-token` header). This is obscurity, not real auth — acceptable for a single-user personal app, but don't mistake it for access control if this ever stops being single-user.
  - Sync is manual-only by design (Settings → "Sync now" button, plus once automatically on page load): no background polling. Earlier abandoned attempts at auto-pull-every-N-seconds sync are why — see git history around the sync rebuild.
  - The `dashboard_sync` Supabase table has RLS enabled with **no policies**, so only the service-role key (server-side) can touch it — the client-embedded `SYNC_TOKEN` is the only gate on the API route itself.
- Backups: Settings has Export (JSON download), Import (restore from JSON), and the local rotating backups above. Sync is a second copy of the data once configured, but treat localStorage as the source of truth for a single device.
- **Never commit data exports** (`dashboard-data-*.json`) or any personal data. The repo is public. Keep `dashboard-data-*.json` in `.gitignore`.

## Features

Daily view (tasks with carryover, habits, workout log, intention, quote, calendar events, currently reading), weekly view (calendar grid, priorities, workouts, reading), monthly view (3 auto-tracking goals, reading progress, reflection), consistency heatmap, journal, Pomodoro with bell, settings, sticky notes panel.

- **Workout tab (Guides section)** shows an 8-week program: week pills (✓ when a week is complete), a hero card with session progress, collapsible day cards (today's opens), tappable set circles per exercise, and "weight used" / "reps-RPE done" logging. Everything is in `S.workoutProgramLog`, keyed `w{week}-d{day}-e{exercise}` → `{w, r, d}` where `d` is a bitmask of completed sets. Last week's numbers show as placeholders; finishing a session fires `burstConfetti()`. Set taps update completion states in place (`updateProgramProgress()`) rather than re-rendering, so open cards and scroll position stay put. The program guide is a collapsible section at the bottom.
  - **Program ↔ daily workout sync.** Finishing every set of a session stamps `S.workoutProgramLog['w{week}-d{day}'] = {date}` and mirrors it into `S.workouts` (the chips on the main page that feed the weekly goal, weekly grid and monthly goal): upper → "upper body", lower → "lower body", full body → both, a title containing HIIT also adds "hiit cardio" (`programSessionTypes`). Mirrored entries carry `ps: 'w{week}-d{day}'`; un-finishing a session removes only entries with that `ps`, and a chip the user tapped manually is never duplicated or removed. Their ids are deterministic (`programWorkoutId`: day number × 1000003 + a hash of the type name), NOT `uid()`, for the same reason as carried-over tasks: two devices finishing the same session must converge on one entry when merged. The main page's "Today's workout" card shows a program card (`programDailyCardHtml`: progress, logged weights, Start/Continue/View session → `openProgramSession`), and "Recent workouts" lists days where a session was finished. **The program itself is imported data, never part of this repo**: it contains personal health details and the repo is public. It lives in `S.guides.workout`, loaded once via Import (`workout-program.json`, gitignored) and carried to other devices by sync. `guides` is deliberately left out of the 30 daily local backups (size / localStorage quota) and `restoreBackup()` re-attaches the current guides, otherwise sync would read their absence as a deletion.
- **Cleaning tab (Guides section, "Home reset")** is built in (the `CLEANING` object in `dashboard.html`, transcribed from the user's "Fridge One-Pager"; no personal data, so no import). Today / Week / Month / Quarter views with tap-to-check items. Checks live in `S.cleaningChecks` (a synced key → `true` map) and reset on their own because the keys embed the date: `d|YYYY-MM-DD|i` daily reset, `w|YYYY-MM-DD|i` that weekday's block, `m|YYYY-MM|b|i` monthly block (block = day-of-month 1-7/8-14/15-21/22+), `q|YYYY-MM|g|i` quarterly group (group = month % 3, only the current month's group is checkable). Unchecking deletes the key so sync reads it as a deletion. To change the schedule, edit `CLEANING`.
- **Consistency page has three separate trackers** (tabs Habits / Workouts / Cleaning, `renderConsistency()` → `renderHabitConsistency` / `renderWorkoutConsistency` / `renderCleaningConsistency`, shared helpers `consDays`, `consHeatTable`, `consCardHtml`, `consSpark`). Workouts derive from `S.workouts` (so program sessions count automatically); the week streak counts Sunday-start weeks with `WO_GOAL`+ workout days. Cleaning derives entirely from `S.cleaningChecks`: a day counts toward the streak at 50%+ of (Daily Reset + that weekday's block), today in progress never breaks a streak, and tapping any heatmap day opens an editable day panel (`_consCleanDay`, same `toggleClean` checkboxes, so past days can be backfilled) plus a monthly/quarterly log. No new stored state; history is just the date-keyed checks that were already being saved.
- **Program "Session date"**: each program day card has a date input (`setProgramSessionDate`) so a workout done earlier can be logged on the day it happened. Pending date is stored in `S.workoutProgramLog['w{week}-d{day}-date']` (`{date}`); `syncProgramSession` stamps the session with stamp date || pending date || today. Changing the date of an already finished session un-finishes and re-finishes it so the mirrored `S.workouts` chips move too. Future dates are clamped to today.
- **Task lists.** Tabs above the daily tasks (All / Work / Personal / BLCK VC / HOA) filter the list and the Done/Left/Progress pills. A task's list is stored in its existing `tag` field (no new state; other tags and the default `'task'` mean unfiled). Lists are defined in `TASK_LISTS`; the add form's `#task-tag` options must match. Always change a task's list through `fileTask()`, which also updates the carried-over original, otherwise the next day's carry-over reverts it. `sameTask()` treats equal wording as one task unless both are filed in different lists. The selected tab is the device-local key `dashboard_task_list`.
- **Journal and sticky notes are rich text.** Both use `contenteditable` with toolbars (bold, italic, underline, strikethrough, heading, bullets, numbers, clear) driven by `document.execCommand`. Content is stored as HTML.
- `noteToHtml()` handles backward compatibility: older entries are plain text and get escaped and converted. `noteToText()` strips HTML for previews and empty checks. Use both helpers for anything that reads note content.
- **Sticky notes are resizable** via CSS `resize: both`. A `ResizeObserver` saves each note's size to `n.w` / `n.h`.
- Book search uses the Open Library API. Books with no page count return 0, so the add-book modal accepts both current and total pages.

- **Look (themes).** Four moods, picked in Settings → Look: **Lemon Coast** (default, `data-theme="lemon"`, light), **Neon Dusk** (`"dusk"`, dark), **Disco Hour** (`"disco"`, dark) and the original **Marble** (no attribute). Each photo theme re-maps the `:root` palette variables, so new UI should use the variables, never hardcoded colors, and must be checked in one light and one dark mood. The two dark moods share one rule block (`html:is([data-theme="disco"], [data-theme="dusk"])`); accents are bright there, so any new element with white text on `--sage`, `--sage-mid` or `--blush-deep` must be added to its "text on top of them goes dark" selector list. The background is `#look-bg`: `<theme>-poster.jpg` always, and `applyLook()` adds `<theme>-loop.mp4` on desktop only (never on phones, with reduced motion, or with data saver). `body` must stay transparent in photo themes or it covers the background. To add a mood: add its poster, loop and thumb files, a palette block, its name in `PHOTO_LOOKS`, and a button in `#mood-grid`. To change the default, edit `LOOK_DEFAULT`. Choices save to the device-local keys `dashboard_theme` and `dashboard_motion`, deliberately outside `S`, so sync never touches them. Sticky notes keep the original light palette in the dark moods on purpose.

## Hard-won lessons

- **Deleting a carried-over task copy is not enough.** The original on the past date must go too, or `carryOverTasks()` recreates it next load. `S._deletedLabels` tracks deleted labels to prevent this.
- **`carryOverTasks()` must generate deterministic ids, not `uid()`.** It used to (bug found 2026-09-24): two devices carrying the same overdue task forward on a day they hadn't synced with each other each generated a different device-local id for it, so the sync merge (which matches by id) kept both as "different" tasks — a visible duplicate that then kept getting carried forward every day after, compounding. Fixed by deriving the carried copy's id from `oldTask.id + daysSinceEpoch(todayKey_) * 1000000` (same original + same day always produces the same id, converges on merge) instead of `uid()`. `dedupeTasks()` (collapses by label+date) now also runs at the start of every `carryOverTasks()` call as a self-healing backstop. If duplicate rows ever reappear, check whether some other id-generating code path (not just carried tasks) is creating device-local ids for what should be the same synced item.
- **Edits made while a sync is in flight must survive it** (data-loss bug found 2026-11-03). `syncNow()` used to snapshot S, await the network, then assign the merged result straight into S, silently erasing anything the user changed in between (and `save()` made it permanent). The window is normally ~1s but there was no timeout, so on a weak signal it could be minutes: a whole workout logged at the gym vanished when the request finally finished. Now: (1) after the POST succeeds, in-flight edits are re-applied with `syncMergeState(localSlice, buildSyncSlice(S), merged)` (base = what we merged from, local = S now, remote = what we pushed) while `_syncBase` stays at `merged`, so the next sync pushes them; (2) both requests go through `syncFetch()` with a 20s abort (`SYNC_TIMEOUT_MS`) so a hung request fails and releases `_syncInFlight`. Never assign sync results into S without reconciling against current S. Same incident: workout inputs save on `input`, not `change` (change doesn't fire if the app is closed mid-edit), and `renderProgram()` preserves open cards, focus and caret across re-renders. Remember when testing locally: the browser pane caches `dashboard.html`, so reload with a `?nocache=N` query or you will be testing the old code.
- `DELETED_TASK_BLACKLIST` is a hardcoded list of zombie task labels from the old sync era, purged on init. `'email zero'` was removed from it on purpose: it's a real recurring task.
- **Missing null guards cascade.** One `document.getElementById(...)` returning null in `renderAll()` silently breaks every render after it. Guard DOM lookups.
- **Safari home-screen bookmarks get isolated localStorage.** Use Safari directly.

## Fixed preferences

- Name: **Aymbré**
- Title: **POV: a vc baddie's life**
- Both are hardcoded defaults and must never be overwritten with empty values.
- Match the existing palette and type (CSS variables in `:root`: sage, blush, cream, gold, re-mapped per theme; Cormorant Garamond display, Jost body, DM Mono).
