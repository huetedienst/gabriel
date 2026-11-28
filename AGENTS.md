# AGENTS.md — Hütedienst Gabriel

Project memory and operating guidelines for AI agents and contributors working in `huetedienst/gabriel`.

## Mandatory Git & Release Workflow

**Never push directly to `main`. Every change must go through a Pull Request and be merged via PR.**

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
5. Review the **live PR preview** automatically deployed by `.github/workflows/pages.yml` to **`https://huetedienst.github.io/gabriel/preview/`** (while production at `https://huetedienst.github.io/gabriel/` stays pinned to `main`).
6. Merge the Pull Request into `main` (and delete the feature branch) once approved:
   ```bash
   gh pr merge <pr-number> --squash --delete-branch
   ```
7. After merging to `main`, verify that the `Deploy GitHub Pages (Production & PR Preview)` workflow completes cleanly and that the live production URL serves the change.
8. Sync local `main` back (`git checkout main && git pull --ff-only`).

---

## Project Overview

- **Product:** Hütedienst Gabriel — **HAUS • TIER • STALL** online booking app for Manuela Gabriel (Ferien- & Alltagshilfe in Ennetmoos, Sarnen & Umgebung, NW/OW, Switzerland).
- **Live Production URL:** https://huetedienst.github.io/gabriel/ (deployed from `main`)
- **PR Preview URL:** https://huetedienst.github.io/gabriel/preview/ (automatically built for open PRs without touching production)
- **Hosting:** GitHub Pages via GitHub Actions (`.github/workflows/pages.yml`, HTTPS enforced, `.nojekyll` enabled).
- **Tech Stack:** Single-file static HTML + Tailwind CSS (via CDN) + Google Fonts (`Fraunces` display, `Plus Jakarta Sans` body) + vanilla JavaScript. No build pipeline or package manager is required.

## Repository Structure

```text
.
├── AGENTS.md           # Project memory & agent guidelines (this file)
├── index.html          # Complete 4-step booking UI, calendar, .ics export & Host Admin modal
├── .nojekyll           # Bypasses Jekyll processing on GitHub Pages
├── readme.md           # Repository README
└── assets/
    ├── logo.png        # Cropped transparent-background emblem (header, favicon, touch icon)
    └── og-image.jpg    # 1200x630 Open Graph preview image for WhatsApp & social links
```

## Key Domain & Implementation Conventions

### Swiss German (`de-CH`) & Locale
- Keep all user-facing copy in Swiss Standard German (`de-CH`): **use `ss`, never `ß`** (e.g., `giessen`, `Grüsse`, `Grosstiere`, `Strasse`).
- Currency is **CHF** (`CHF 38/Std.`, `CHF 52/Std.`, `CHF 135`).
- Dates use Swiss format (`DD.MM.YYYY`) and the calendar follows Swiss week order (**Monday–Sunday**: `Mo.`, `Di.`, `Mi.`, `Do.`, `Fr.`, `Sa.`, `So.`).

### Visual Design System
Defined in `tailwind.config` inside `index.html`:
- Surfaces: `cream` (`#F7F5EE`), `paper` (`#FDFCF8`), `sand` (`#EDE7DA`), `borderWarm` (`#D8CEBE`)
- Typography: `ink` (`#3B3224`), `inkMuted` (`#6D614F`), `font-display` (`Fraunces`), `font-sans` (`Plus Jakarta Sans`)
- Accents: `terracotta` (`#E85A3C`) / `terracottaDark` (`#C9462A`), `sage` (`#6B7C59`) / `sageLight` (`#E7ECE1`), `ochre` (`#C89B54`)
- Never use browser `alert()` / `confirm()` dialogs; use `showToast(msg)` instead.

### Booking Flow Architecture (`index.html`)
- **Step 1 (`#step1`):** Service selection (`SERVICES`: Gruppe A, Gruppe B, Übernachtung), daily hours selector (`renderHoursSelector`), optional add-ons (`ADDONS`), and travel-time zone (`ZONES`: Sarnen ab 17:15 Uhr, Ennetmoos/Stans ab 17:45 Uhr).
- **Step 2 (`#step2`):** Multi-day *Ferienzeitraum* selector (`changeVisitDays`), full-month Swiss calendar grid (`renderMonthCalendar`, `shiftMonth`) with past-date/blocked-weekday rules and multi-day range highlighting, plus zone/weekend-aware time slots (`getAvailableSlotsForDate`, `renderTimeSlots`).
- **Step 3 (`#step3`):** Client, pet, house, key-handover, care notes, and Swiss nDSG privacy consent form (`#bookingForm`).
- **Step 4 (`#step4`):** Booking confirmation summary, prefilled `mailto:` inquiry (`buildMailtoURL`), `.ics` calendar file download (`downloadICS`), Google Calendar link (`buildGoogleCalendarURL`), clipboard copy (`copyBookingSummary`), and Google Form fallback link.
- **Host Admin Modal (`#hostModal`):** Triggered via `Kalender-Admin`. Manages host email (`localStorage` key `hg_host_email`, fallback `DEFAULT_HOST_EMAIL`), auto-`mailto` toggle (`hg_auto_mailto`), weekly blocked weekdays (`blockedWeekdays`, default Monday `[1]`), local request queue, and Google Apps Script sync snippet.

### GitHub Pages Path Rules
- Because the site is served under the `/gabriel/` subpath (`https://huetedienst.github.io/gabriel/`), always use **relative paths** for local assets (e.g., `assets/logo.png`, never `/assets/logo.png`).
- Keep `og:url` and `og:image` pointing to absolute `https://huetedienst.github.io/gabriel/...` URLs.

## Verification Checklist Before Merging

1. **JavaScript syntax check** (extract inline `<script>` blocks from `index.html` and validate with Node):
   ```bash
   python3 -c "import re; s=re.findall(r'<script>(.*?)</script>', open('index.html').read(), re.S); open('/tmp/check.js','w').write('\n'.join(s))" && node --check /tmp/check.js && rm /tmp/check.js
   ```
2. **Asset & path check:** Confirm all referenced local files exist under `assets/` and use relative paths.
3. **Swiss orthography check:** Verify no `ß` characters crept into German UI strings.
4. **Post-merge deploy check:** Confirm `pages-build-deployment` succeeds and `https://huetedienst.github.io/gabriel/` returns `HTTP 200` with the expected changes.
