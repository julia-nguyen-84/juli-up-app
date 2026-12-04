# JuliUp

Personal study and career PWA. Live at https://julia-nguyen-84.github.io/juli-up-app/ (GitHub Pages, deploys from `main`).

## How to talk to me
- I write in casual Vietnamese. Reply in Vietnamese, short, plain words, no emoji.
- Explain technical things simply; I am a marketer learning to build, not a developer.

## Files
- `index.html` — the whole app (HTML + CSS + vanilla JS, ~400KB). No framework, no build step.
- `sw.js` — service worker: offline cache + push notification handlers.
- `manifest.webmanifest`, icons.
- Supabase code lives outside this repo (Edge Functions `notify` and `assistant`, SQL setup). If a change needs Supabase, give me the exact code/SQL and steps to paste it in the dashboard.

## Architecture
- State in localStorage `julia_study_v1` (object `S`), synced to Supabase table `app_state` via REST (`fetch`, no supabase-js). Practice data in `julia_study_v1_prac`.
- Cross-device merge: per-item timestamps (`MAPS`, `stampChanges`, `mergeState`). New synced lists must be added to MAPS.
- Lock in (study timer, 4.0): `S.sessions[id] = {sub, note, d, segs:[[start,end|0]], st:'run'|'pause'|'done', ps, rem, e}`, synced via MAPS key `ses`. Time = sum of segs. At most one non-done session. Pause reminder every 10 min (toast, vibrate, local notification while the page is alive; no server push when the app is closed). Stats "Study time" reads done sessions: KPIs, stacked minutes chart, comparison with earlier periods, month calendar / year grid, day detail list. Category colors (validated): 中文 #c2246a, Skills #6a55d8, Job search #11907a, Other #d9822b.
- Tabs: Today, 中文, Skills, Notebooks, Career, Stats, Settings. Menu shows Home, 中文, Skills, Career; Stats, Notebooks and Settings sit in the ☰ (three-line) dropdown (keys 1–7 still map to all seven).
- AI: client sends to Edge Function `assistant`; Claude returns `tool_use`; the client runs it in `TOOL_RUN`. Tool menu comes from the `ai_tools` table.
- Push: pg_cron → `notify` → Web Push → `sw.js` `push` handler.

## Rules
- Repo is PUBLIC: never put secrets, API keys, service_role keys, or my personal CV/vault data in any file.
- Only the Supabase publishable key (`sb_publishable_...`) may appear in code.
- Never use `prompt()`, `alert()`, `confirm()` — blocked in the iOS Home Screen app. Use `askText()` / in-app UI.
- iOS Home Screen app: no SpeechRecognition, banners hidden while app is open, separate storage from Safari.
- Design system: accent #D6248F (magenta-pink; kept away from coral-red #F5375E), fonts Outfit (headings) + DM Sans (text). Restrained shapes: cards 16px radius, buttons 10px (small 8px), tags 6px; no pill buttons. Primary button = flat pink, secondary = white with thin border and plum text, no glows. Segmented controls: grey track, selected item white. Pink is the accent, not the default: the top menu is a thin flat pink bar (#ffa9d6 → #fb86c4) on all screens, sentence-case DM Sans tabs, selected tab white, small round jelly Home button. Flat page background (no color washes); the disco ball decoration stays. Home button and selected HSK level use the wine gradient of the Skills goal card (#7a0150 → #4a0133). Secondary buttons: white tinted pink, thin pink border, plum text. Round checkboxes, sentence-case subtitles, not bold. Pearl (light) and Night (dark) modes.
- Enter submits single-line inputs; Cmd/Ctrl+Enter submits textareas (use `enterTo`).

## Workflow
- Batch fixes: collect everything I report, fix together, then ship one version. Don't push after every tiny change unless I ask.
- Every idea we discuss goes into Backlog right away (even if not decided). Ask me which items to include before starting a new build.
- Versioning: 3.x for fix batches, 4.0 for big features. On each release bump the label in Settings ("JuliUp 3.x") AND `CACHE` in `sw.js` (`juliup-3.x`) so devices update.
- Before committing: check the app loads with no console errors on desktop and phone sizes.
- Commit with a clear message, push to `main`, then tell me what changed in 2–3 lines.

## Status (updated 2026-12-04, live version 4.1)
Shipped since 3.2:
- 3.3 Demo mode: signed-out visitors see fake sample data held in memory (real localStorage untouched), editing locked, "Demo — view only" banner with Sign in. Signing in reloads into real data.
- 3.4–3.6 Practice crash fix after sync; lists fold to 3 items around the current one ("Show all"); in-app `askConfirm()` replaced all `confirm()`; Night/phone layout fixes; sw.js fetches with `cache: 'no-cache'`.
- 3.5–3.8 Visual pass: restrained shapes, accent #D6248F, flat background, thin flat pink top menu with jelly Home button.
- 3.7 Header card "Tomorrow" replaced by Backlog count (open tasks + overdue Skills items).
- 3.9 Menu: Home, 中文, Skills, Career + ☰ dropdown (Stats, Notebooks, Settings).
- 3.7–3.11 Speaking practice (中文 → Lesson practice → Speak): status line under the buttons, recording wave (real mic level on laptop, animated on iPhone, bumps on each partial result), live "Nghe được: …", scores from partial text if Safari never finalizes, permission wait up to 20s, aborts the recognizer after each try so the next try works in iPhone Safari. Listen uses the installed zh-CN voice (no forced premium voice on iOS).

- 4.0 Lock in: study timer card at the top of Today (pick subject, optional note, Clock in / Pause / Resume / Clock out / Discard), live chip in the top menu, pause reminder after 10 min. Stats gains Year mode and a Study time section (calendar like the Hevy app, spaced year grid, week/month/year comparison). Today heatmap cells spaced and rounded.

- 4.1 Career: Jobs tab first and most prominent (count badge), other sub-tabs with icons; job description box always visible, text pasted into the link field moves to it; "Re-check fit" button per job (re-scores the saved JD against the latest vault); job status colors (saved grey, applied purple, interview amber, offer green, rejected red) with a colored card edge; "Skills employers ask for that you don't show yet" card (keyword-grouped `gaps` across analyzed jobs, "Plan it" opens the chat). Stats: Job applications section (saved/applied this period, interview rate, offers, status bars). Loading: every `busy()` button shows a spinner with step labels, plus a thin progress bar at the top. Settings → Skill tracks: add / rename / recolor / hide tracks, add / edit / hide / delete lessons (`S.tracks`, `S.tech.over`, `S.tech.hide`, all in MAPS; `applyTracks` runs inside `buildPlan`). Chat: questions (detected by `isQuestion`) go to the new `ask` action (Sonnet, structured output with an optional roadmap); "Add to Skills as a new track" turns the roadmap into a track with dated lessons; note parts in the same message are still sorted. If the function has no `ask` yet the app says so and sorts instead.

Open items:
- Lock in reminder cannot fire when the iPhone app is closed; would need a Supabase reminders table + cron push. Offer if Julia asks.
- Waiting for Julia to confirm on a real iPhone (Safari) that Listen and repeated Speak tries work in 3.11. Only emulated so far.
- iPhone settings she may need (English UI): Settings → General → Keyboard → Enable Dictation; Settings → Apps → Safari → (Settings for Websites) Microphone, or in Safari aA → Website Settings → Microphone; Chinese voice: Settings → Accessibility → Read & Speak (older: Spoken Content) → Voices → Chinese (China mainland). Silent switch mutes the sample voice.
- Home Screen app cannot do speech recognition (Apple); the app says so and links to Safari.
- Unanswered: should the "Julia's study desk" title change in demo mode?
- Next big feature: 4.0 skill-demand forecast (see Backlog).

Testing notes: no real device here. Test with Playwright (Chromium preinstalled), serve with `python3 -m http.server`, check desktop + iPhone 13 + 320px widths, Pearl and Night. Mock `SpeechRecognition`/`webkitSpeechRecognition` (Chromium has the unprefixed one) to test speaking flows.

## Backlog
- HSK 4/5 content; split HSK data for faster load; remove unused Reading code
- Tone-level pronunciation scoring (e.g. Azure)
- Export tailored CV to Word
- Career: skill demand forecast (planned for 4.0, Julia wants all three parts):
  1. Count skills across saved job descriptions by month and show the trend.
  2. Compare with the career vault to flag gaps and suggest additions to the Skills roadmap.
  3. AI market scan beyond saved jobs via the `assistant` Edge Function (needs a new tool; give Supabase steps).
- Later: the skill-demand forecast (part 2) should feed the same "add to roadmap" flow as the chat roadmap (`newTrack`).
- Skills → Month overview track rows are meaningless (Julia, 2026-12-04): every bar spans the whole month. Agreed direction (preview approved in principle, not built): per-track timeline where each lesson is a rounded bar that ENDS on its due date and whose LENGTH = estimated time (1 day wide ≈ 1 hour, `modMin`), stacked into extra lanes when bars overlap; light = upcoming, solid track color = done, red outline = late; today line, week lines; row end shows done/total and total hours; a "Hours per week" row under the tracks (weeks with 8h+ highlighted); tap a bar for name, date and time. Dots were rejected as ugly; squares/ticks/date-chips previewed. Phone: track names get cut, fix before building. Same frame later carries NUS module deadlines.
- Lesson editor (Julia, 2026-12-04, not built): 4.1 can rename, re-date and hide lessons but not edit their link, note or estimated time. Add a ✎ button on each lesson row in the Skills tab and in Settings → Skill tracks that opens a small editor: title, study link, note, estimated time (15m / 30m / 1h / 2h / 3h / 4h, feeds `modMin` and the planned duration bars), due date. Built-in lessons store overrides in `S.tech.over[id] = {t, u, d, min}` (extend `buildPlan` to read u/d/min) with a "Reset to original" button; custom lessons edit `S.tech.custom[id]` directly. Synced via existing MAPS keys.
- Adding new learning tracks is hard to discover (Julia, 2026-12-04): the chat roadmap worked once, then not; likely `isQuestion` misses command-style messages ("thêm track Python", "tạo lộ trình học data") so they go to `dump` and get filed in a notebook. Confirmed case: "Chứng chỉ về CRM: HubSpot Academy có nhiều khóa liên quan như Inbound Marketing, Email Marketing, CRM..." (no question words) was filed as a task. Also route mentions of khóa / khóa học / chứng chỉ / certificate / course to `ask`, and add a "Make it a track" button under chat replies and sorted notes so a wrong guess can still become a track. Proposed: (1) route messages that mention học / track / lộ trình / plan / kế hoạch / roadmap / learn to `ask` too; (2) a "+ New track with AI" button in Settings → Skill tracks next to "+ New track": she types topic, weeks, minutes per day; AI drafts lessons; she reviews/edits, then adds (uses `ask` roadmap + `newTrack`).
- NUS Sem 2 courses (idea, discussed 2026-12-04, not decided): a Courses view with one card per module (code + name), linking its notebook, deadlines with grade weight (assignment 20%...), related Career projects, and Lock in time per module; modules selectable as a Lock in subject and as a task track. Today the advice is: notes in a Notebook per module, deadlines as Tasks with due dates, only portfolio-worthy work in Career → Projects. Deadlines must show on the Skills month calendar and timeline: one Gantt-style row per module in the existing span rows (start → deadline bar) and a deadline chip on the day cell, module color; dated Tasks should appear there too. Julia tracks this in a Notion Gantt today; when building, offer to import her Notion deadlines (only with her permission). Until then she keeps using Notion.
- Lock in reminder when the iPhone app is closed: a Supabase table for the pause time + pg_cron + `notify` push after 10 min. Needs SQL + function code for Julia.
- Lock in / Stats chart colors in app tones (pink 中文, purple Skills, plum Job search, grey-pink Other) instead of the validated green/orange. Offered, Julia has not answered.
- Demo mode: change the "Julia's study desk" title to "JuliUp" for visitors. Asked, no answer yet.

## Pending (done but not live / waiting on Julia)
- New `assistant` Edge Function code (Phase 3) was sent to Julia: structured outputs, max_tokens 16000, server-side fallbacks, no JD echo, and the new `ask` action. Until she deploys it, Analyze may still fail on long JDs and the chat cannot answer questions.
- Speaking practice 3.11 not yet confirmed on a real iPhone.

## Decided against (don't propose again)
- Clean white redesign that drops the pink background, title and decorations: Julia prefers the current look.
- Mint, yellow, orange or plum as accent colors next to the pink; purple-tinted secondary buttons.
- Candy/glossy thick menu bar on laptop (too heavy); now a thin flat pink bar on all screens.
