# Khalid Academy — Student Enrolment Portal

A React (Vite) portal for a senior secondary school: a public marketing site, student accounts
that file an enrolment form, and a registrar dashboard to review and export the records.

Everything runs in the browser. There is no database — accounts and records live in the browser's
`localStorage`, which keeps the project self-contained and easy to run, but also means it is a
**demo**, not a production records system. The only server-side code is one small endpoint on the
hosting Worker that relays the password-reset email, so the email key never reaches the browser.
Read [Where the data lives](#where-the-data-lives) before showing it to real applicants.

---

## 1. Run it

You need [Node.js](https://nodejs.org) 18 or newer (or [Bun](https://bun.sh)).

```bash
cd khalid-academy
npm install        # or: bun install
npm run dev        # or: bun run dev
```

Open the address it prints — usually **http://localhost:5173**. If 5173 is taken, Vite picks the
next free port; the terminal tells you which.

Build a static copy and preview it:

```bash
npm run build      # writes dist/
npm run preview    # serves dist/ locally
```

The site loads two Google fonts (Shippori Mincho, Space Grotesk, Zen Kaku Gothic New). Offline,
it falls back to system fonts and still works.

---

## 2. Sign in

| Who | Where | Details |
| --- | --- | --- |
| Registrar (admin) | `#/admin` → **Administrator** tab | `admin@khalidacademy.edu` / `Khalid@2026` |
| Student | `#/portal` | Create one with **Create one** — any working-looking email |

The registrar account is created automatically the first time the app runs in a browser. Student
accounts are **not** seeded — press **Create one** on the student tab to make one, sign in, then
submit the form so the dashboard has something to show.

Change the registrar credentials in `src/lib/auth.js` (`ADMIN_EMAIL`, `ADMIN_PASSWORD`) before any
public use. After editing, clear the site's storage once so the account is re-seeded with the new
password.

---

## 3. How the pages fit together

| Address | Screen | Notes |
| --- | --- | --- |
| `#/` | Landing page | Public. Hero video, benefits, programmes, school life, admissions steps. |
| `#/portal` | Student sign in / sign up | Signed-in students see their submitted file here instead. |
| `#/admin` | Registrar sign in | Signed-in registrar sees the dashboard. |

Hash routing (`#/portal`) means the build works on any static host without server rewrites —
refreshing a deep link won't 404.

**Student flow:** create account → 3 steps (name, contact, class, passport photo) → review →
submit → reference number (`GWA-2026-####`) → return any time via **Update details**.

The passport upload is resized and compressed in the browser (canvas) before it is stored, so it
stays small.

**Registrar flow:** filter by class/gender, search by name, email, phone or reference → open a
record for the full file and passport download → delete → export.

Exports:
- **Save as image** — draws the filtered table to a PNG (`khalid-students-YYYY-MM-DD.png`),
  2× resolution, branded. Prints and shares as a picture, not a spreadsheet.
- **Export CSV** — the same rows as a comma-separated file, for Excel/Sheets.

---

## 4. Password reset (and how to switch on real email)

Students get **Forgot password?** next to the password field on the student sign-in screen:

1. Enter the account email → **Send code**.
2. A 6-digit code is issued (10-minute expiry, 5 attempts, 30-second resend lock).
3. Enter the code plus the new password twice → **Reset password** → sign in with the new one.

The code is stored only as a salted SHA-256 hash and is deleted once used.

### Why you sometimes see the code on screen

An email API key in a browser bundle is public, so the app never holds one. The page posts the code
to its own endpoint, `POST /api/send-reset-code` in `worker/index.js`, and that Worker — which does
hold the key, in its environment — forwards the message to Brevo. Until the key is set the endpoint
answers *not configured* and the card shows the code under **Demo mode — email delivery is off**,
so the whole flow stays testable. `npm run dev` has no Worker, so it always runs in demo mode.

### Turning delivery on (Brevo, free tier — 300 emails/day)

1. Create a free account at [brevo.com](https://www.brevo.com).
2. **Senders, Domains & Dedicated IPs → Senders → Add a sender** and verify an address you can
   read (the school's own mailbox, or a Gmail while testing). This is the `From` address. Brevo
   lets a verified single sender mail any recipient — no domain purchase needed.
3. **SMTP & API → API Keys → Generate a new API key** (v3). Copy it once; it is not shown again.
4. Put the key on the host, not in the repo: **Sites → Secrets → `BREVO_API_KEY`**. For local
   Worker runs, use a `.dev.vars` file with `BREVO_API_KEY=...` (never `.env`).
5. Send from the verified address. The default is `admissions@khalidacademy.edu`; if you verified a
   different one, add a second secret, `MAIL_FROM`, holding it.

Redeploy after adding secrets. A student then receives the branded email with the 6-digit code and
the on-screen demo box stops appearing. Delivery logic lives in `src/lib/resetMail.js` (client) and
`worker/index.js` (send, rate limits, same-origin check).

> Security: because the code is issued and checked in the same browser, a technically savvy
> student could reset *their own* local account with devtools. That is a property of the
> localStorage design. Real enforcement (codes issued and verified server-side) needs a backend.

---

## 5. Make it yours

**School details and copy** — the landing page data lives at the top of
`src/components/LandingPage.jsx`: `BENEFITS`, the programmes list, facilities, admissions steps,
stat strip, footer contact details. Headings and the hero sentence are in the JSX just below.

**Images** — replace the files, keeping the names:
- `public/images/campus.jpg` — hero poster and fallback (16:9, ~1400×750 or larger)
- `public/images/life.jpg` — school-life section (~4:3)

**Video** — replace `public/media/school-campus.mp4`. Any MP4/H.264 clip works. Aim for 10–20
seconds, 1280×720 and under ~5 MB; longer clips make the landing page feel heavy. The poster image
shows until the video is ready, and playback is muted and looping, with a Pause/Play control.
Reduced-motion users get the still image until they press Play.

**Colours and type** — `src/styles.css` starts with the design tokens: `--ink`, `--bone`,
`--blood`, `--hot`, plus the font stacks. Change them there and the whole site follows.

**Emails/phone in the footer** are placeholders (`+234 803 000 0000`,
`admissions@khalidacademy.edu`) — replace them with the school's real details.

---

## 6. Where the data lives

| `localStorage` key | Holds |
| --- | --- |
| `khalid.accounts.v1` | Accounts: id, role, name, email, salt, hashed password |
| `khalid.students.v1` | Enrolment records, including the passport data URL |
| `khalid.session.v1` | The signed-in session |
| `khalid.resets.v1` | Pending password-reset codes (hashed, with expiry) |

Consequences worth knowing:

- Records are **per browser, per device**. Two students on two laptops do not see each other's
  data, and the registrar sees nothing submitted on someone else's machine.
- Clearing site data / using a private window removes everything. Passwords are salted and hashed,
  but the rest is plain readable JSON to anyone who opens devtools.
- Nothing here is shared with a server, so there is nothing to back up centrally.

When you're ready for real use, the pieces to move server-side are exactly these two modules:
`src/lib/auth.js` (accounts, sessions, reset codes) and `src/lib/store.js` (records), plus the
passport upload in `src/lib/image.js`.

---

## 7. Put it online

It is already live at **https://khalid-academy-portal-6au9wb.freebuff.site**.

To publish from scratch, `npm run build` produces a static `dist/` folder that works on any host:
Netlify, Vercel, GitHub Pages, Cloudflare Pages, Freebuff Sites, or a plain web server. Upload the
contents of `dist/`.

The project also ships the config Freebuff Sites needs, in case you publish it again:

- `worker/index.js` — a one-line Worker that serves the built files (`env.ASSETS.fetch`).
- `deploy.json` — points at that Worker and at `./dist` as the asset folder.

Always run `npm run build` **before** deploying, so `dist/` matches the source.

- No server-side rewrites are needed (hash routing).
- If you host it in a subfolder (e.g. `example.com/portal/`), set `base` in `vite.config.js`
  to `"/portal/"` and rebuild, otherwise the asset URLs break.
- Set `BREVO_API_KEY` (and `MAIL_FROM` if the sender differs) in the host's secrets, not in the
  repo, or email delivery stays in demo mode in production.
- `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` are baked in at **build** time, not read at
  runtime. Put them in `.env`, run `npm run build`, then deploy the new `dist/` — setting them only
  in the host's dashboard does nothing for a prebuilt static bundle.

---

## 8. File map

```
index.html                  entry point, Google Fonts
package.json                scripts: dev, build, preview, electron:*
vite.config.js              React plugin
electron/
  main.cjs                  Electron main process
  preload.cjs               preload bridge
deploy.json                 Freebuff Sites deploy manifest (worker + dist)
worker/index.js             static-asset Worker used by Sites
public/
  images/campus.jpg         hero poster / fallback
  images/life.jpg           school-life image
  media/school-campus.mp4   hero video
src/
  main.jsx                  mounts the app
  App.jsx                   routing, header/nav, session gating, toasts
  styles.css                the whole design system and responsive rules
  components/
    LandingPage.jsx         marketing page + hero video component
    AuthScreen.jsx          student/registrar sign in, sign up, password reset
    StudentPortal.jsx       summary, 3-step form, success screen
    AdminPortal.jsx         dashboard, filters, drawer, exports
    Icons.jsx               inline SVG icons
  lib/
    auth.js                 accounts, hashing, sessions, reset codes
    resetMail.js            posts the code to the Worker (demo mode if unset)
    store.js                records, references, date formatting
    validate.js             field validation
    image.js                passport downscale/compress
    recordsImage.js         PNG export of the records table
```

---

## 9. Troubleshooting

| Symptom | Fix |
| --- | --- |
| Blank page | Open the browser console. Usually a stale build — stop the server, `npm run dev` again. |
| Port already in use | Vite moves to the next port automatically; use the URL it prints. |
| "No account matches that email" | Accounts are per browser. Create one on the student tab, or clear storage to re-seed the registrar. |
| Reset email never arrives | `BREVO_API_KEY` missing from the host's secrets (the code then shows on screen instead), the `From` address is not a verified Brevo sender, or the site was not redeployed after adding secrets. Check spam too. |
| Video shows a still image | Autoplay is blocked (tab not focused, or reduced motion is on). Press **Play**. |
| Video won't play at all | The file must be MP4/H.264. Re-encode with HandBrake if it's another codec. |
| Passport upload fails | Very large photos are downscaled automatically; if the browser blocks canvas for the image type, use a JPG/PNG under ~10 MB. |
| Everything empty after a demo | Site data was cleared — that is the storage. Create an account again. |

---

## 10. Desktop app (Electron)

The same portal also ships as a desktop application, built with Electron. The renderer is the
Vite/React build (`dist/`); the main process loads it from disk, so it works offline.

Run it in development (hot reload):

```bash
npm run electron:dev      # starts Vite, waits for it, then opens Electron
```

Run the already-built app:

```bash
npm run build
npm run electron:preview  # builds, then opens Electron against dist/
```

Package a Windows installer + portable executable (output in `release/`):

```bash
npm run electron:build    # NSIS installer + portable .exe
npm run electron:pack     # unpacked folder only (faster, for testing)
```

Files added for this:
- `electron/main.cjs` — main process: window, loads `dist/index.html` (or the Vite dev server
  when `ELECTRON_DEV_URL` is set), opens external links in the system browser.
- `electron/preload.cjs` — exposes a small `window.khalidDesktop` bridge.
- `vite.config.js` — `base` set to `./` so assets resolve under `file://`.

Caveats: the desktop build still uses `localStorage` (per-machine, not shared), the Worker email
endpoint is not available offline (reset codes show on screen in demo mode), and there is no
auto-update configured. macOS/Linux targets can be added to the `build` section of `package.json`.

---

## 11. Supabase (in progress)

The portal still stores everything in `localStorage`. Step one of the move — environment variables
and the client — is in place:

- `@supabase/supabase-js` is installed.
- `.env.example` lists the two values; copy it to `.env` and fill them in from
  **Project Settings → API** in the Supabase dashboard.
- `src/lib/supabase.js` creates the client and exports `supabase`, `supabaseConfigured` and
  `requireSupabase()`.

Until both values are present the app runs exactly as before in localStorage mode and `supabase` is
`null`, so nothing breaks. The two variables are public in the bundle by design — Row Level
Security, not secrecy, is what protects the data. A `service_role` key must never appear there.

Not migrated yet: accounts, sessions and reset codes (`src/lib/auth.js`) and records
(`src/lib/store.js`).

---

Built with React 18 + Vite, plain CSS, no UI framework. Stock campus clip: Pexels (free license).
