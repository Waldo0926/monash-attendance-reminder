# Monash Attendance Helper

[![Type](https://img.shields.io/badge/Type-Chrome_Extension-2563eb?style=for-the-badge)](#)
[![Tech](https://img.shields.io/badge/Tech-JavaScript-7c3aed?style=for-the-badge)](#)
[![Platform](https://img.shields.io/badge/Platform-Windows_%7C_macOS_%7C_Linux-16a34a?style=for-the-badge)](#features)
[![License](https://img.shields.io/badge/License-All_Rights_Reserved-dc2626?style=for-the-badge)](#disclaimer-and-license)
[![Docs](https://img.shields.io/badge/Docs-docs.sxwen.com-1e5eff?style=for-the-badge)](https://docs.sxwen.com/attendance/)
[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-Add_to_Chrome-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/monash-attendance-helper/mnbkcmgkjmfngcifndchaidndhdfafcd)

**English** | [简体中文](README.zh-CN.md)

> Current extension build: **v1.3.52**. Version history: [CHANGELOG.md](CHANGELOG.md). Illustrated setup guide: [docs.sxwen.com/attendance](https://docs.sxwen.com/attendance/).

A privacy-focused Chrome extension that helps Monash students discover recent attendance activities, locate matching codes across Gmail, Ed Discussion, and Moodle, review everything on one confirmation page, and submit only after explicit student confirmation. Default mode requires **no manual timetable**.

> **Important:** This project is not an unattended auto-attendance bot. It prepares attendance details for review; students must confirm actual attendance before any record is submitted.

## Features

- **Cross-platform browser support:** runs on Windows, macOS, and Linux in desktop Chrome or Chromium (via Chrome Web Store or unpacked load), with zero macOS-only runtime dependencies.
- **Automatic discovery:** reads recent activities from the signed-in Monash Attendance profile from last week through the end of the current week, retaining completed records separately by course, activity, class number, and time.
- **Multi-source code lookup:** checks **Gmail**, **Ed Discussion**, and **Moodle** in order, parsing text tables directly, running bundled local OCR on image tables, and unzipping `.docx` attachments in memory for OCR without touching disk.
- **Break-aware week matching:** learns real week dates from Moodle section headers across mid-semester breaks instead of guessing by calendar week count.
- **Safe review & background reconciliation:** separates "this week" vs. "last week", locks "not started" classes, flags ambiguous OCR spellings for review, executes scan and final DOM reconciliation in one background pass, and records persistent debug logs on the confirm page.
- **Configurable reminders & optional manual mode:** fires Chrome notifications in the host system's timezone and supports a manual fallback timetable.

## How it works

Keep Monash Attendance, Gmail, Monash Moodle, and Ed Discussion signed in under the **same Chrome profile**:

```text
Monash Attendance (recent activities & completed status)
  ↓
Gmail ──► Ed Discussion ──► Moodle (code lookup + in-memory .docx / local OCR)
  ↓
Match by course / activity / class / date / time + final live DOM reconciliation
  ↓
Review page (explicit student confirmation for incomplete classes only)
```

### Moodle fallback

For unresolved classes, the extension navigates from `My units` into relevant unit Week/section pages and Attendance activities where codes are posted directly inside Moodle.

### Status labels

- **completed:** already recorded in Attendance and blocked from resubmission.
- **not started:** scheduled start time is still in the future; checkbox remains disabled even if an early code was found.
- **high confidence:** matched code ready for student review and submission.
- **needs review:** ambiguous or lower-confidence candidate requiring manual verification.
- **not found:** "this week" usually means the code is not yet posted; "last week" indicates a missing submission to check manually.

## Install in Chrome (Windows / macOS / Linux)

Step-by-step screenshots live at [docs.sxwen.com/attendance](https://docs.sxwen.com/attendance/).

### From the Chrome Web Store (recommended)

1. Open [Monash Attendance Helper on the Chrome Web Store](https://chromewebstore.google.com/detail/monash-attendance-helper/mnbkcmgkjmfngcifndchaidndhdfafcd) and click **Add to Chrome** for automatic updates.
2. Pin the extension icon, open **Options**, and confirm Gmail, Moodle, Ed Discussion, and Monash Attendance are signed in on the same Chrome profile.
3. Keep automatic discovery enabled, set this semester's **Week 1 Monday** date, set reminder time(s), and click **Save, then test now** to run a background discovery and reconciliation pass.

### From the zip (unpacked)

Use this to test pre-release changes without keeping both copies installed in one profile:

1. Download [monash-attendance-helper.zip](https://docs.sxwen.com/downloads/monash-attendance-helper.zip) and unzip it (or download/clone this repository).
2. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select the extracted folder directly (the prebuilt zip has `manifest.json` at its root; if you cloned this repository instead, select its **`extension`** subfolder).
3. Reload from `chrome://extensions` after updating so the displayed version matches `manifest.json`.

## Daily use and semester export

![Extension popup showing codes found this week and action buttons](docs/screenshots/popup.png)

1. Click the extension icon to see weekly progress (such as `4/5`) and click **Find codes now** (or click a scheduled reminder notification) to open the confirm page.

![Confirm page listing classes with codes, status labels, and declaration checkbox](docs/screenshots/confirm-page.png)

2. Tick only classes you actually attended, check the attendance declaration at the bottom, and click **Confirm and submit selected records**. The extension submits each code, reopens that day in Attendance to verify completion, and reports per-class success or failure.

![Settings page highlighting Week 1 Monday, save button, and Export semester history](docs/screenshots/export-history.png)

3. Because Monash Attendance rejects backdated entries older than roughly a week, **Export semester history** on the Settings page re-runs discovery from Week 1 through today (reusing cached codes first) and exports a CSV record you can share with a unit coordinator.

## Manual timetable fallback and web configurator

When automatic discovery fails, an optional manual course list accepts unit code/name, Moodle or Ed URL, optional Ed category, class groups, and weekday/start time (`examples/` holds demonstration configs only). You can build `attendance-helper-config.json` visually with the `site/` web configurator and import it under Settings.

## Privacy, safety, and limitations

- **Local execution & zero tracking:** passwords, cookies, emails, course pages, and timetables never leave Chrome. Tesseract OCR worker, WASM core, and English model run locally inside the extension package (`extension/vendor/`), communicating only with Monash services, Gmail, and Moodle's signed CloudFront asset host (`d25zr1xy094zys.cloudfront.net`). Full details: [PRIVACY.md](PRIVACY.md).
- **Mandatory human confirmation:** Attendance codes do not prove physical presence, so completed/not-started rows are blocked, missing codes are never guessed, and submission requires ticking the attendance declaration.
- **Known limits:** each Chrome profile needs its own setup; only `.docx` attachments (not PDFs) are extracted; multi-read OCR drops disagreeing spellings (for example `W47VD / W4ZVD`) to `needs review`; reloading in `chrome://extensions` is needed when upgrading from pre-v1.3.48 builds for CloudFront permission; scanning ends at Sunday of the current week; upstream portal HTML changes can break selectors.

## Development and testing

```sh
node --test tests/*.test.mjs
cd site && npm ci && npm test && npm run lint
```

Regression tests verify multi-account Gmail discovery, class matching, bundled local OCR offline packaging, Moodle fallback, completed-row identity, final DOM reconciliation, non-resubmission, `executeScript` timeouts, week-label handling, and not-started guards.

### Project structure

```text
extension/   Chrome extension source, manifest, and bundled local OCR
site/        Graphical web configurator (Vite/tests/lint)
examples/    Sample configuration files (demo data only)
scripts/     Packaging and CI scan scripts (build-store-zip.sh)
tests/       Automated parser and regression tests
```

## Disclaimer and license

Student-built helper tool, **not an official Monash University product**. Follow Monash attendance, academic-integrity, and IT policies, and submit records only for classes you genuinely attended.

Copyright © 2026 Waldo. All rights reserved. Fellow Monash students may use this repository or extension as-is for personal attendance tracking; modified redistribution or stripping out the manual confirmation step to build an unattended auto-submitter is not permitted. Use is at your own risk.
