# Setting up The Pink Chapter

Nothing here needs a payment card. If any screen asks you to enable billing or upgrade, stop and don't.
Menu names on these services change now and then, so look for the closest match.

## 1. Put the app online (needed for installing on your phone)
1. On a laptop, unzip `pink-chapter-site.zip`.
2. Go to https://app.netlify.com/drop, sign up free, and drag the unzipped folder onto the page.
3. Note the address it gives you (for example `https://your-name.netlify.app`). This is your **app address**.

On your Android phone, open the address in Chrome, tap ⋮, then **Install app** (or **Add to Home screen**).
The app now works offline and keeps data on that phone. Steps 2–4 add accounts, sync and Mila.

## 2. Accounts and sync (Supabase free plan)
1. Create a project at https://supabase.com (Free plan).
2. **SQL Editor → New query**: paste all of `supabase/schema.sql` and **Run**.
3. **Project Settings → API**: copy the **Project URL** and the **anon / publishable** key. Never copy the `service_role` or secret key into the app.
4. Open `config.js` in the unzipped site folder and fill in:
   ```js
   window.PINK_CONFIG = { supabaseUrl: 'https://xxxx.supabase.co', supabaseAnonKey: 'your-anon-key', redirectUrl: 'https://your-name.netlify.app/' };
   ```
5. Drag the folder onto your Netlify site's **Deploys** page again.
6. **Authentication → URL Configuration**: set **Site URL** to your app address, and add both of these to **Redirect URLs**:
   - `https://your-name.netlify.app/`
   - `app.pinkchapter.planner://auth` (for the Android app)

**Email limits:** Supabase's built-in email sender is for testing and is tightly limited. Confirmation and reset emails may only reach the address you used for Supabase. Register with that address, or add a free SMTP sender under Authentication.

## 3. Google sign-in (optional)
1. In https://console.cloud.google.com create a project, then set up the OAuth consent screen (External) and add yourself as a test user.
2. Create an **OAuth client ID** of type **Web application**. Under Authorised redirect URIs add `https://xxxx.supabase.co/auth/v1/callback`.
3. In Supabase: **Authentication → Providers → Google**, paste the client ID and secret, and enable it.

Only sign-in is requested. The app never connects to Gmail, Calendar or Drive.

## 4. Mila (Gemini free tier)
1. At https://aistudio.google.com create an API key in a project with **no billing account**. That is what guarantees you can't be charged.
2. In Supabase: **Edge Functions → Deploy a new function → Via Editor**. Name it exactly `mila`, paste `supabase/functions/mila/index.ts`, and deploy.
3. **Edge Functions → Secrets**, add:

| Secret | Value |
|---|---|
| `GEMINI_API_KEY` | your key |
| `ALLOWED_EMAILS` | your sign-in email (comma-separate to add more). Nobody else can use your quota. |
| `GEMINI_MODEL` | optional; defaults to `gemini-3.8-flash`. Only choose models that AI Studio shows on the free tier. |

4. Sign in to the app and send Mila a message.

Never paste your Gemini key into `config.js`, the app, or a code repository.

**Privacy:** on the free tier Google may use what you send to improve its products. Don't send anything you wouldn't want processed that way. Finance, wellness and faith are off for Mila until you turn them on, and the journal is only sent when you pick an entry.

## 5. Android APK (built free by GitHub)
The APK has not been built yet. To build it:
1. Create a private GitHub repository and upload the contents of `pink-chapter-source.zip`, including the `.github` folder (GitHub Desktop is the easiest way).
2. **Settings → Secrets and variables → Actions → Variables**: add `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `APP_URL`.
3. **Actions → Build Android APK → Run workflow**.
4. Download `pink-chapter-apk` from the finished run, unzip it, and open `app-debug.apk` on your phone (allow installing from that source).

This is a debug build for your own phone, not a Play Store release. Each build may be signed with a different key, so to install a newer one you may need to uninstall the old one first. **Sync or download a backup before uninstalling.** Private repositories get a monthly allowance of free build minutes; with no payment method, builds stop instead of charging.

## Environment variables (only when building yourself)
| Name | Meaning |
|---|---|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Public project values; override `config.js` |
| `AUTH_REDIRECT_URL` | Your app address, used in email links |
| `NATIVE=1` | Build for the Android app |

## Run it on your computer
Needs Node 22 or newer.
```
npm install
npm start        # http://localhost:4173
npm test         # calculation tests
npm run test:browser   # needs Python with: pip install playwright && playwright install chromium
```
Android locally (needs Android Studio): install the `@capacitor/*` packages listed in `.github/workflows/android.yml`, then `npm run android:init` once and `npm run android:sync` after changes.

## Updating later
1. Download a backup (Settings).
2. Change the code, run `npm test`, then `npm run build`.
3. Fill `dist/config.js` (or set the variables above) and drag `dist` onto Netlify. Phones pick up the new version after closing and reopening the app.

Most lists are defined in `src/schema.ts`: adding a field there adds it to the form, list and search. Custom screens are in `src/views/`.
