# Promit — Literature Studio

A mobile-friendly web reading and study app hosted on GitHub Pages, paired with a Google Apps Script gatekeeper and a Google Sheets approval workflow.

## Features
- **Access Gate:** Name, email, and role registration backed by Google Apps Script (`LockService`) and a `Users` sheet (`Pending` → `Approved`).
- **Reading Stage:** Multi-item deck navigation, PDF upload (`pdf.js`), and long-press / right-click board actions (`Paste`, `Copy`, `Select All`, `Add PDF`).
- **Study Tools:** Highlighting, red underline, font sizing, undo/clear marks, dark/light mode, and a **Light / Lift Off** filter toggle.
- **Lookups & Media:** Word/sentence Bengali + English lookup (`translate.googleapis.com` + `dictionaryapi.dev`), saved vocabulary list, and a Wikipedia **See Picture** drawer with tint controls.
- **Export:** Bengali-safe print sheet export and `jsPDF` fallback for marked notes and vocabulary.
- **Header & Course:** Brand on the left, **Premium Course** modal/link on the right (`CONFIG.COURSE_URL`).

## Setup & Deployment
1. Open the bound Google Apps Script project from your Google Sheet (**Extensions → Apps Script**), paste `Code.gs`, and deploy as a **Web app** (**Execute as: Me**, **Who has access: Anyone**).
2. Set `CONFIG.APPS_SCRIPT_URL`, `CONFIG.COURSE_URL`, and `CONFIG.DEMO_AUTO_APPROVE: false` in `index.html`.
3. Push `index.html` to GitHub Pages and verify `YOUR_EXEC_URL?email=test@example.com` returns JSON.
4. In the `Users` tab of your Google Sheet, change a user's `Status` from `Pending` to `Approved` to unlock access.

## Links
- Facebook: https://www.facebook.com/faisalmahmudpromit
- Instagram: https://www.instagram.com/promitrahman/
- YouTube: https://www.youtube.com/channel/UClO93Tgk7TYijQ1DuMUfwjA

All rights reserved. Developed by Promit.
