# PUSH-README — how therealmoetaylor goes live

**Status: PUSH-READY, not yet published.** The complete site is in this folder
(`index.html` + `README.md` + the `audio/` folder). Cosmo tried to create the GitHub repo through the
Muse GitHub connection on Dec 29, 2026 — GitHub refused it
(`403 Resource not accessible by integration`): the Muse GitHub App cannot
create repositories, and the local `gh` CLI is not signed in. So the one step
only Monzarllo can do is create the empty repo — exactly like he created
`moetaylor2020.github.io` himself for the book site. After that, Cosmo can push
the files for him.

## What Monzarllo does (about 2 minutes, on github.com, signed in as moetaylor2020)

1. **Create the repo:** GitHub → **+** → **New repository**
   - Repository name: `therealmoetaylor` (exactly, all lowercase)
   - **Public** (required for a free GitHub Pages project site)
   - Do **NOT** check "Add a README" — leave it completely empty
   - **Create repository**
2. **Give the Muse app access (only if asked / if the push later fails):**
   GitHub → Settings → Applications → **Muse** → Repository access →
   make sure `therealmoetaylor` is included (or "All repositories").
3. **Tell Cosmo: "the repo is ready."** Cosmo then pushes `index.html`,
   `README.md` and the `audio/` folder to the repo's `main` branch through
   the GitHub connection and verifies the result.
4. **Turn on Pages (one toggle, after the files are in):**
   Repo → **Settings** → **Pages** → Build and deployment →
   Source: **Deploy from a branch** → Branch: **main**, folder **/ (root)** → Save.
   Within a few minutes the site is live at:
   **https://moetaylor2020.github.io/therealmoetaylor/**

## Do-it-all-himself alternative

On the empty repo page, use **uploading an existing file** and upload
`index.html` and `README.md` from this folder, commit to `main`; then create
an `audio` folder in the repo and upload the files from this folder's
`audio/` with their names unchanged. Then do step 4 above.

## Audio note (The Station)

- The Station plays **Starving Marvin** from `audio/starving-marvin.mp3` —
  his live performance audio — plus the 60-second performance video card.
  Those files are in the `audio/` folder and go up with the site.
- Five masters are still missing: `motherland.mp3`, `my-side.mp3`,
  `i-daydream.mp3`, `sad-shit.mp3`, `im-lebron.mp3`. Until they are dropped
  into `audio/` with exactly those names, those rows read "Audio coming
  soon" and point to UnitedMasters, where all six singles are out.
  Full details: `audio/README-AUDIO.md` (safe to upload too — it is just
  documentation).

## Notes

- Repo name is his naming decision (Dec 29, 2026): **therealmoetaylor**.
  The artist name on the site stays **Moe Taylor**.
- Nothing else changes: the book site (`moetaylor2020.github.io`) is a
  separate repo and is untouched.
- Do not upload `PUSH-README.md` to the repo — it is a local instruction file.
