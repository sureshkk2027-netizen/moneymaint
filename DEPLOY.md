# Deploy MoneyMaint for free

The app is plain HTML/CSS/JS. There is **no build step**, no npm, no environment variables.
Any static host works. Pick one option below.

---

## Option 1 — GitHub Pages (recommended, free forever)

1. Create a GitHub account and a new **public** repository, e.g. `moneymaint`.
2. Upload this whole folder (keep the structure) or push it:

   ```bash
   git init
   git add .
   git commit -m "MoneyMaint initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/moneymaint.git
   git push -u origin main
   ```

3. In the repo: **Settings → Pages → Build and deployment**
   - **Source:** *GitHub Actions* (the included workflow deploys on every push)
   - or **Source:** *Deploy from a branch* → Branch `main` → folder `/ (root)` → **Save**
4. Wait ~1 minute. Your app is at:

   `https://<your-username>.github.io/moneymaint/`

> The included `.github/workflows/deploy.yml` deploys automatically with Actions.
> If Actions is disabled, use the branch option instead.
> `.nojekyll` is included so all asset folders are served.

**Custom domain (optional):** Settings → Pages → Custom domain, then add the CNAME record
your host shows you.

---

## Option 2 — Netlify Drop (fastest, free)

1. Go to <https://app.netlify.com/drop>.
2. Drag the **MoneyMaint folder** onto the page (not the zip).
3. You get a URL like `https://random-name.netlify.app` instantly.
4. Optional: *Site settings → Change site name* to get `https://moneymaint-yourname.netlify.app`.

`netlify.toml` already sets security headers and SPA-style redirects.

---

## Option 3 — Cloudflare Pages (free, fast global CDN)

1. Sign in at <https://dash.cloudflare.com> → **Workers & Pages → Create → Pages → Upload assets**.
2. Name the project, upload the folder contents (or connect a Git repo).
3. **Build command:** leave empty. **Output directory:** `/`.
4. Deploy. URL: `https://<project>.pages.dev`.

---

## Option 4 — Vercel

```bash
npx vercel --prod
```
Framework preset: **Other**. Output directory: `.` (no build command).

---

## Install on your phone (after hosting)

- **Android / Chrome:** menu → *Add to Home screen*.
- **iPhone / Safari:** Share → *Add to Home Screen*.

The service worker caches the app, so it opens offline after the first visit.

> Service workers require **HTTPS** (all options above provide it) or `localhost`.
> Opening `index.html` directly with `file://` still works, but without offline caching/PWA install.

---

## Backups are your responsibility

Hosting has nothing to do with your data:

- **Device mode:** data lives in the browser storage of each device/browser. Clearing site data
  deletes it. Use **Settings → Export** (JSON) weekly.
- **Cloud mode:** data also lives in *your* Supabase project. Export a JSON backup occasionally anyway.

---

## Cloud sync setup (optional, free tier)

1. Create a project at <https://supabase.com> (free).
2. **SQL Editor → New query** → paste `supabase/schema.sql` → **Run**.
3. **Project Settings → API** → copy **Project URL** and **anon public** key.
4. In the app: **Settings → Storage & sync** → paste both → **Save connection** → **Test connection**
   (expect “Connection OK — table found”).
5. **Sign in / create account**. If email confirmation is on, confirm the email, then sign in.
6. Pick *Use cloud data here* or *Upload this device* when prompted.
7. On another device, sign in and use **Restore from cloud** (or **Back up to cloud** to upload
   this device's copy). Nothing is merged automatically.

### Security notes

- Only the `anon` key is used; it is designed to be public. Row Level Security restricts
  access to the signed-in user's row.
- Keep **email confirmation** enabled in Supabase (Authentication → Providers → Email) so
  strangers cannot create accounts on your project (they'd only see their own empty data anyway).
- Never paste your **service_role** key into any client app.

---

## Updating the hosted app

Push your changes (or re-upload). Bump the cache name in `sw.js` (`CACHE = 'moneymaint-v1.0.1'`)
so installed devices pick up the new version on next load.
