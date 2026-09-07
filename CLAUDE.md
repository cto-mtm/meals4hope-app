# Meals4Hope — Donation Campaign Tracker

Internal webapp for the Meals4Hope non-profit. Tracks **Iniciativas**: third-party
solidarity actions that raise money for M4H (a restaurant donates €1/arepa, benefit
concerts…). UI is Spanish; domain fields in code are Spanish.

**LIVE IN PRODUCTION** with real data: https://meals4hope-app.web.app — Firebase project
`meals4hope-app` (Blaze, Firestore/Storage in **us-east1**). ~65 iniciativas (€13.5k
tracked), 3 real admin accounts (Alexandra, Nuria, Carolina). The app is the source of
truth — the origin Excel is retired.

## Stack

`app/` Vue 3 + TS + Vite + Tailwind 4 (Capacitor-ready) · `firebase/` Firestore + Auth +
Storage rules, one Cloud Function `api` (member provisioning via Admin SDK) · typed
vue-i18n (es source of truth, en = `typeof es`, tsc enforces parity) · View Transitions.
Design system from a Claude Design handoff: Schibsted Grotesk, navy sidebar, tokens in
`app/src/assets/css/main.css`.

## Run locally (Windows + WSL split — Windows lacks Java, WSL node is via nvm)

- **Terminal 1 (WSL)**: `cd firebase && FUNCTIONS_DISCOVERY_TIMEOUT=120 npm run emulators`
  (the timeout var is REQUIRED — /mnt/c is slow, functions discovery times out at the
  default 10s). Then `npm run seed:demo`. Emulator data does NOT persist across restarts.
- **Terminal 2 (Windows)**: `cd app && npm run dev` → http://localhost:5173, login
  `admin@meals4hope.org` / `meals4hope`.
- First time: `npm ci` in `app/` and `firebase/functions/` (Windows), `npm run build` in
  functions; WSL needs Java + nvm Node 20 + `npm i -g firebase-tools` + `firebase login`
  and `gcloud auth login --update-adc` (for the data scripts).

## Deploy

`scripts/deploy.sh` does NOT work in this cross-OS setup (Windows node_modules vs WSL).
Instead: `npm run build` in `app/` (Windows; needs `app/.env.production` — copy from
`app/.env.production.example`), copy `app/dist` → `firebase/app/`, then from WSL:
`firebase deploy --only hosting[,functions,firestore:rules,storage] --project meals4hope-app`.
WSL gotcha: `wsl -e` occasionally dies with "CreateProcess EventFd" and kills WSL
background processes — just retry.

## Key decisions (and why)

- UI/routes say **iniciativas** but the Firestore collection is still `entradas` (rename
  happened after launch; data compat). **Salidas** module is hidden, not deleted — routes
  commented out in `app/src/router/index.ts`; code, locales and rules intact.
- **Every mutation goes through `app/src/lib/db.ts`** (writes field-diff AuditLog
  automatically). Never call setDoc/updateDoc from pages/stores. Soft deletes only.
- Three people-levels per iniciativa: `contactoExternoId` (Contact of the aliado),
  `contactoM4hId` (**teamMembers** = data-only gestoras, deliberately decoupled from
  accounts), `adminId` (**users** = login account responsible in-app).
- No public signup. Members are created from the app's Admin page (Cloud Function);
  password optional — people set it via reset email (Ajustes → Contraseña, or login's
  "¿Olvidaste?"), or sign in with Google (same email → same uid). Team convention: every
  account is role `admin`.
- **Rules assume a valid Firebase token ≠ member** (anyone can mint a token with the
  public web config): everything requires an ACTIVE member; `users/{uid}` readable only
  by owner or active members; Storage rules cross-service-check Firestore; auditLogs
  must carry the author's own uid.
- Money = integer minor units + `moneda` (USD/EUR/GBP/VES), never summed across
  currencies. Nearly every field nullable by design; `estado` signals progress, not
  required fields. Áreas/Líneas catalogs + Facturas exist in code/data but are hidden
  from the UI (product decision).
- Data scripts in `firebase/functions/scripts/` (run from that dir in WSL, ADC auth):
  `import-iniciativas.mjs` (idempotent Excel import), `wipe-import.mjs` (deletes only
  `createdBy == 'import-excel'`), `check-preimport.mjs` (detects human edits — ALWAYS
  run before any wipe; humans edit in prod daily now).

## Non-negotiables

- i18n: no hardcoded user-facing strings; add every key to BOTH es and en in the same
  change (`docs/i18n.md`). Animations: only transform/opacity, 200–350ms, View
  Transitions wrapper lives ONLY in the router (`docs/animations.md`).
- Don't run builds unprompted; don't `npm update` or delete lockfiles (deps pinned;
  Aug-2026 npm supply-chain wave — reinstall with `npm ci` only). Commits: plain
  messages, NO Co-Authored-By trailers.

## Pending / next steps

- Custom domain `admin.meals4hope.org`: Cloudflare CNAME must stay **DNS-only** (orange
  proxy breaks Firebase SSL); after verify, add the domain in Authentication →
  Authorized domains. Console toggle still pending: disable public sign-up
  (Authentication → Settings → User actions).
- Someday: Capacitor iOS/Android builds (needs `@capacitor-firebase/authentication` for
  native Google login), Salidas restoration, splitting multi-person contacts from import.
