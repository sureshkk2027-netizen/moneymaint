# MoneyMaint

A private, offline-first **income & expense monitoring app** that runs entirely in the browser.
No build step, no framework, no server required — just open `index.html` or host it for free.

## What it does

**Track**
- Transactions: income, expenses and savings/investments (kept separate so investing is not counted as spending)
- Accounts (bank, cash, wallet) with running balances
- Recurring bills checklist per month (EMI, school fee, utilities, SIP)
- CSV import/export and full JSON backup/restore

**Plan**
- Monthly budget per category, with inline edits and budget-vs-actual progress
- 50 / 30 / 20 (needs / wants / savings) check
- Income sources with expected vs received, 6-month trend and diversification score
- Goals (school fee, family outing, emergency fund…) with required monthly saving and on-track status

**Analyse**
- 12-month cash-flow chart, category donut, yearly table, income statement
- Home & car loan amortisation, payoff dates, interest paid/remaining
- Prepayment simulator: months saved and interest saved for extra monthly or one-time payments
- Investment portfolio, unrealised gains and SIP future-value table
- **Money health score** (savings rate, debt load, emergency fund, budget discipline, income mix)

**Improve**
- Personalised, numbers-driven recommendations to cut spending and grow income
- "What-if" planner: income growth, spending cut, extra EMI, horizon and return → projected savings pot
- One-click 20% caps on flexible spending categories

## Run it

```bash
# simplest: double-click index.html
# or serve locally (recommended, enables offline caching)
python -m http.server 8080
# open http://localhost:8080
```

Works in Chrome, Edge, Firefox and Safari (modern versions). On phones, use your browser's
"Add to Home screen" to install it as an app.

On first launch you choose **sample data** (explore every screen) or **empty books**
(add your own numbers). Both can be changed later in Settings.

## Free hosting

| Option | Cost | Steps |
|---|---|---|
| **GitHub Pages** | Free | Push this folder to a GitHub repo → Settings → Pages → Source: *GitHub Actions* (workflow included) or *Deploy from branch / root* |
| **Netlify Drop** | Free | Drag the folder onto <https://app.netlify.com/drop> — `netlify.toml` is included |
| **Cloudflare Pages** | Free | Create project → upload/drag folder → no build command, output `/` |
| **Vercel** | Free | `vercel --prod` or import the repo (framework preset: *Other*) |

Everything is static, so any free static host works. See **[DEPLOY.md](DEPLOY.md)** for a
step-by-step walkthrough including a custom domain.

## Data & privacy

- Default mode stores everything in **your browser's localStorage**. Nothing is uploaded.
- Export a JSON backup from **Settings → Backup & data** before clearing browser data.
- Optional **cloud sync** uses *your own* free Supabase project (see below). Turn it on in
  Settings → Storage & sync; otherwise cloud code never runs.
- Imported CSV amounts are read in your **display currency** and converted to base currency.

## Optional cloud sync (multi-device)

1. Create a free project at <https://supabase.com>.

Manual enter : sureshkk2027-netizen's Project

2. Open **SQL Editor**, paste [`supabase/schema.sql`](supabase/schema.sql) and run it.
3. In **Project Settings → API**, copy the **Project URL** and **anon public key**.

Project URL Manual enter : https://yemdfxgfvlxqtbunafhe.supabase.co
anon public key : sb_publishable_Oq5MSkKnJyBnfflz-4kGyA_C9EX4S2X

4. In MoneyMaint: Settings → Storage & sync → paste both → **Save connection** → **Test connection**.
5. **Sign in / create account** with email + password.
6. Choose *Use cloud data here* or *Upload this device* when asked.
7. On another device: sign in, then use **Restore from cloud** in Settings to fetch your data.
   **Back up to cloud** uploads this device's copy. MoneyMaint never merges automatically.

Row-level security means only your signed-in user can read or write your row.
Supabase's free tier is enough for personal use.

## Currency

- All amounts are stored in a **base currency**.
- A **display currency** can differ; amounts are converted with an editable FX table
  (Settings → Profile & currency).
- 30+ currencies are preloaded; rates are approximate, not live market rates.

## Project layout

```
index.html                 app shell + inline SVG icon sprite
manifest.webmanifest       PWA manifest
sw.js                      offline service worker
netlify.toml               free hosting config (Netlify / redirects / headers)
assets/css/app.css         design system + responsive layout
assets/js/util.js          formatting, dates, CSV, files
assets/js/store.js         state, persistence, demo seed, CRUD
assets/js/finance.js       EMI/amortisation, budgets, health score, insights, projection
assets/js/charts.js        dependency-free SVG charts
assets/js/forms.js         modal forms
assets/js/views.js         all screens
assets/js/cloud.js         optional Supabase REST sync
assets/js/app.js           router, actions, modals, imports/exports
supabase/schema.sql        cloud table + RLS policies
```

## CSV format

Export uses: `Date, Type, Category, Amount, Account, Note`.
Import accepts the same headers (case-insensitive) and also common variants:
- `Type` / `Kind`: `income`, `expense`, `savings`
- Dates: `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY`
- Missing categories are created automatically.

## Notes & limits

- Loans use the standard reducing-balance EMI formula. Floating-rate changes are not modelled;
  set the current rate and re-save.
- Budgets are per month; "Copy last month" seeds a new month.
- No bank integrations and no transaction syncing — data is entered manually or imported.
- Not financial advice; projections are estimates.

MIT licensed — use it, fork it, share it.
