# AGENTS.md — Hütedienst Gabriel

Project memory and operating guidelines for AI agents and contributors working in `huetedienst/gabriel`.

## Mandatory Git & Release Workflow

**Never push directly to `main`. Everything ALWAYS goes to the preview page first for verification, and only later to `main` (production) via Pull Request merge.**

1. Start from an up-to-date `main` branch and create a descriptive feature/fix branch (e.g., `feat/month-calendar`, `fix/slot-times`, `docs/agents-md`).
2. Commit changes to the branch with a clear commit message.
3. Push the branch to `origin`:
   ```bash
   git push -u origin <branch-name>
   ```
4. Open a Pull Request targeting `main` using the GitHub CLI:
   ```bash
   gh pr create --base main --head <branch-name> --title "..." --body "..."
   ```
5. **Verify on the Preview Page FIRST:** Wait for `.github/workflows/pages.yml` to deploy the PR automatically to **`https://huetedienst-gabriel.ch/preview/`** (production at `https://huetedienst-gabriel.ch/` remains untouched on `main`). Verify the preview URL and share it with the user before merging.
6. **ALWAYS Check & Rebase Onto `origin/main` Before Merging (Mandatory Memory):** Before merging any PR (and before pushing final updates), always fetch `origin` and check whether new commits landed on `main` (`git fetch origin && git log HEAD..origin/main --oneline`). If `origin/main` has advanced, **always rebase onto `origin/main` first** (`git rebase origin/main`), preserve all upstream features without regression, push the rebased branch, and re-verify the preview build before merging.
7. **Promote to Main only after rebase check, verification & approval:** Merge the Pull Request into `main` (and delete the feature branch):
   ```bash
   gh pr merge <pr-number> --merge --delete-branch
   ```
8. After merging to `main`, verify that the `Deploy GitHub Pages (Production & PR Preview)` workflow completes cleanly and that the live production URL serves the change.
9. Sync local `main` back (`git checkout main && git pull --ff-only`).

---

## Project Overview

- **Product:** Hütedienst Gabriel — **HAUS • TIER • STALL** online booking app for Manuela Gabriel (Ferien- & Alltagshilfe in Obwalden & Nidwalden, Switzerland).
- **Live Production URL:** https://huetedienst-gabriel.ch/ (deployed from `main`)
- **PR Preview URL:** https://huetedienst-gabriel.ch/preview/ (automatically built for every open same-repo PR before merging to production)
- **Hosting:** GitHub Pages via GitHub Actions (`.github/workflows/pages.yml`, custom domain via `CNAME`, HTTPS enforced, `.nojekyll` enabled).
- **Tech Stack:** Single-file static HTML + precompiled inline Tailwind CSS (`#tw-compiled`, zero runtime JS compiler) + Google Fonts (`Vollkorn` display, `Source Sans 3` tabular UI/body) + vanilla JavaScript + `Schema.org` `LocalBusiness` JSON-LD.

## Repository Structure

```text
.
├── AGENTS.md                   # Project memory & agent guidelines (this file)
├── CNAME                       # Custom apex domain (huetedienst-gabriel.ch)
├── index.html                  # Complete 4-step multilingual booking UI, Swiss Buchungsblatt, range calendar, Web3Forms connector & Host Admin modal
├── availability.json           # Public availability rules (weekly blocked weekdays & blocked ISO vacation dates)
├── robots.txt                  # Allows / and disallows /preview/
├── sitemap.xml                 # Canonical sitemap for production
├── .nojekyll                   # Bypasses Jekyll processing on GitHub Pages
├── .github/workflows/pages.yml # Production (main) & PR Preview (/preview/) GitHub Pages workflow
├── readme.md                   # Repository README
└── assets/
    ├── favicon-v2.png          # 192x192 brand monogram favicon
    ├── apple-touch-icon-v2.png # 180x180 iOS touch icon
    ├── og-preview-v2.png       # 1200x630 Open Graph / WhatsApp / Twitter preview image
    ├── service-gruppe-a.webp   # Illustration for Gruppe A (light care & walks)
    ├── service-gruppe-b.webp   # Illustration for Gruppe B (stable work & large animals)
    ├── service-overnight.webp  # Illustration for overnight care
    ├── section-addons.webp     # Editorial vignette for Add-ons section
    └── section-zones.webp      # Editorial vignette for Location & Travel Zones section
```

## Key Domain & Implementation Conventions

### Multilingual Support (`DE` / `EN`) & Swiss Locale
- Maintain both **2 languages** in `index.html`'s `I18N` dictionary:
  - **`de` (`de-CH`, default):** Swiss Standard German — **use `ss`, never `ß`** (e.g., `giessen`, `Grüsse`, `Grosstiere`, `Strasse`, `ausschliesslich`).
  - **`en`:** Clear, friendly English.
- Whenever any user-facing text is added or edited, update both language entries together.
- Currency is always **CHF** (`CHF 50 / Std.`, `CHF 65 / Std.`, `Preis auf Anfrage`).
- Dates use Swiss format (`DD.MM.YYYY`) and the calendar follows Swiss week order (**Monday–Sunday**).

### Visual Design System
Defined in `index.html` (*Swiss Alpine Buchungsblatt*):
- Surfaces: `ground` (`#F2F3ED`), `sheet` (`#FAF9F5`), `tint` (`#E8EDE2`), `stoneRule` (`#CFD6C8`)
- Typography: `timber` (`#231E18`), `slateMoss` (`#4D564B`), `font-display` (`Vollkorn`), `font-sans` (`Source Sans 3` with `.tabular` `tabular-nums`)
- Accents: committed `pine` (`#1E3729`) / `pineHover` (`#15281D`) / `pineSoft` (`#DCE8DD`), secondary `russet` (`#B44C2E`) / `ochre` (`#B88736`)
- Layout: Asymmetric two-column desktop workspace (`lg:grid-cols-[minmax(0,1fr)_340px]`) pairing the interactive 3-step booking sheet with the sticky deep-pine *Buchungsblatt* live itemized summary; mobile sticky bottom bar with expandable breakdown drawer.
- Never use browser `alert()` / `confirm()` dialogs; use `showToast(msg)` instead.

### Booking Flow Architecture (`index.html`)
- **Step 1 (`#step1`):** Service selection (`SERVICES`: Haus · Garten · Haustiere, Stall · Weide · Hoftiere, Übernachtung vor Ort), travel-zone selection (`ZONES`), and «Gut zu wissen» info popovers (`#optionInfoPopup`).
- **Step 2 (`#step2`):** Interactive two-click **Start- & End-Date range picker** (`selectDate`, `previewRangeEnd`, `renderMonthCalendar`) with explicit `Von` / `Bis` date cards, connected range ribbon across days, and visit frequency selector (`Wie oft?`, omitted for overnight).
- **Step 3 (`#step3`):** Client, pet (`Keine Tiere` toggle), tasks/notes, optional email, required phone, hidden honeypot (`botcheck`), and Swiss nDSG privacy consent form (`#bookingForm`).
- **Step 4 (`#step4`):** Background Web3Forms JSON submission (`https://api.web3forms.com/submit`, host contact `info@huetedienst-gabriel.ch`) and calm personal confirmation screen with single «Neue Anfrage» button.
- **Host Admin Modal (`#hostModal`, gated via `?admin=1` or `#admin`):** Manages persisted weekly blocked weekdays (`hg_blocked_weekdays`, merged with `availability.json`) and local request log (`hg_requests`).

### GitHub Pages Path Rules
- Keep all local asset references as **relative paths** (e.g., `assets/favicon-v2.png`, `availability.json`) so they work cleanly both at the root (`https://huetedienst-gabriel.ch/`) and under `/preview/`.
- Keep `canonical`, `og:url`, `og:image`, `twitter:image`, `sitemap.xml`, and `robots.txt` pointing to absolute `https://huetedienst-gabriel.ch/...` URLs (without `www.`).

## Verification Checklist Before Merging

1. **JavaScript syntax check** (extract inline `<script>` blocks from `index.html` and validate with Node):
   ```bash
   python3 -c "import re; s=re.findall(r'<script>(.*?)</script>', open('index.html').read(), re.S); open('/tmp/check.js','w').write('\n'.join(s))" && node --check /tmp/check.js && rm /tmp/check.js
   ```
2. **Asset & path check:** Confirm all referenced local files exist under `assets/` and use relative paths.
3. **Swiss orthography check:** Verify no `ß` characters crept into German UI strings.
4. **Post-merge deploy check:** Confirm `pages-build-deployment` succeeds and `https://huetedienst-gabriel.ch/` returns `HTTP 200` with the expected changes.
