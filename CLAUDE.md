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
- Tabs: Today, 中文, Skills, Notebooks, Career, Stats, Settings. Menu shows Home, 中文, Skills, Career and a Stats chart icon; Notebooks and Settings sit in the "⋯" dropdown (keys 1–7 still map to all seven).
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
- Versioning: 3.x for fix batches, 4.0 for big features. On each release bump the label in Settings ("JuliUp 3.x") AND `CACHE` in `sw.js` (`juliup-3.x`) so devices update.
- Before committing: check the app loads with no console errors on desktop and phone sizes.
- Commit with a clear message, push to `main`, then tell me what changed in 2–3 lines.

## Backlog
- HSK 4/5 content; split HSK data for faster load; remove unused Reading code
- Tone-level pronunciation scoring (e.g. Azure)
- Export tailored CV to Word
- Career: skill demand forecast (planned for 4.0, Julia wants all three parts):
  1. Count skills across saved job descriptions by month and show the trend.
  2. Compare with the career vault to flag gaps and suggest additions to the Skills roadmap.
  3. AI market scan beyond saved jobs via the `assistant` Edge Function (needs a new tool; give Supabase steps).
