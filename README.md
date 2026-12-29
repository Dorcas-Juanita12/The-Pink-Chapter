# The Pink Chapter 🎀
Every chapter of your life, beautifully organized.

## Architecture
| Part | Choice | Why |
|---|---|---|
| App | React + TypeScript, bundled by esbuild, plain CSS themes | One small bundle, few dependencies |
| Device storage | IndexedDB | Works offline, holds files |
| Accounts, database, files | Supabase free plan over HTTPS (no SDK) | Email and Google sign-in, per-user security rules |
| AI | Supabase Edge Function calling Gemini | The key stays on the server |
| Exchange rates | open.er-api.com (no key, daily, includes GHS) | Attribution shown in the app |
| Install | Service worker + manifest; Capacitor for Android | Same code for both |

**Database.** One table, `records(user_id, id, collection, data, deleted, version, seq)`, plus a private `vault` file bucket. Each module is a `collection`; its fields are in `src/schema.ts`. Row-level security limits every row and file to its owner.

**Sync.** Changes save on the device first. The app pulls changes, then pushes each edit with the version it was based on. If the cloud copy moved on, the cloud copy is shown and your edit is kept under Settings → Sync for you to choose. Settings themselves are not conflict-checked: the cloud copy wins.

**Security notes.** Data is encrypted in transit but is not end-to-end encrypted, and is not encrypted by the app on your device or in backup files. Lock your phone. "Private" means other users can't read it; you, as the Supabase project owner, can.

## Free-tier limits (checked December 2026; they can change)
- Supabase: about 500 MB database, 1 GB files, 5 GB transfer a month. **A project with little activity for a week is paused**; restore it from the Supabase dashboard. The app keeps working offline meanwhile. No automatic database backups on Free, so download a backup regularly.
- Gemini: per-minute and daily limits shown in AI Studio. When reached, Mila pauses and says when she resumes.
- Netlify and GitHub Actions have their own monthly allowances.

## What works
Tested in a desktop and phone-sized Chromium browser: first launch, tasks with recurrence, events and drag to reschedule, GPA, currency totals, business stock and margins, file upload, backup download, theme switching, offline use, every screen opening, phone width, and (against a **stand-in** server) sign-in, sync between two devices, conflicts, Mila's approve-before-save and quota pause.

Built but **not yet tested against the real service**: Supabase schema and sign-up, Google sign-in, password recovery, file sync, the Mila server function and real Gemini replies, live exchange rates, device notifications, voice input and speech, restoring a backup, account deletion.

**Not built yet:** the APK file itself (a build workflow is included; also untested).

## Where this differs from your brief
| Asked | What you have | Why |
|---|---|---|
| AI extraction from uploaded timetables | Paste timetable text, review, approve. No PDF or photo reading, no AI. | Keeps documents off the AI service |
| Mila tailors applications | She can use your tracker entries and what you type. She can't read uploaded CVs. | Same reason |
| Soft youthful voice | Uses your device's voices; pick one in Settings. | Free natural voices vary by device |
| Voice in the Android app | Voice input, and often speech, work in Chrome but not in the APK. | Android WebView limitation |
| Reminders and briefing alerts | Browser: only while open. APK: reminders fire when closed. The briefing is a screen, not a push. Exams and deadlines appear in the calendar and briefing; add a reminder to be alerted. | No free push server set up |
| Resize widgets | Three widths, not height | |
| Custom fonts | Four font styles | |
| Drag and drop | Mouse; on touch screens edit the date | Browser support varies |
| Exchange-rate tracking | Saved conversions keep their rate date; no rate history chart | |

See `SETUP.md` to switch on accounts, Mila and the APK.
