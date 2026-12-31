# Bulk Update for ClickUp: CSV Round-Trip

Export any ClickUp List to Excel-safe CSV, edit in Excel or Google Sheets, preview cell-level diffs, write updates back in place by Task ID (no duplicates), and roll back in 1 click.

## Overview

ClickUp's native Spreadsheets Importer only creates new tasks — re-uploading an edited CSV generates duplicates instead of updating existing tasks.

**Bulk Update for ClickUp: CSV Round-Trip** is a 100% local-first MV3 Chrome Extension with no backend server:

- **Privacy-first**: Your ClickUp Personal API Token (`pk_...`) stays in `chrome.storage.local` and is sent only to `https://api.clickup.com`.
- **Excel-safe CSV export**: UTF-8 with BOM encoding (`task_id` fixed in column 1), including subtasks, closed tasks, and Custom Fields.
- **Smart diff preview**: Normalizes Excel dates, dropdown names, labels, currency/numbers, and assignee emails before comparing so unchanged cells are never overwritten.
- **Safety net**: Automatically saves a local JSON backup snapshot before writing and provides 1-Click Rollback.

## Supported Fields (v1)

- **Standard Fields**: Name, Status, Priority, Due Date, Start Date, Assignees (by email), Tags
- **Custom Fields**: Short Text, Long Text, Number, Currency/Money, Dropdown, Date, Checkbox, URL, Email, Labels
- Unsupported Custom Field types are clearly marked as **Skipped** in the preview.

## Free vs. Pro

- **Free**: Unlimited CSV exports, up to 25 modified tasks per write-back, latest 1 local snapshot & 1-click rollback.
- **Pro ($39 one-time / $29 for the first 20 buyers with code `LAUNCH29`)**: Unlimited tasks per write-back, full local snapshot history, optional creation of new tasks for rows without `task_id`, up to 3 devices per license key (cached locally, auto re-verified every 7 days with 7-day offline grace).

## Note on ClickUp Free Forever Plan

ClickUp's own Free Forever plan enforces a 60-use lifetime limit on writing Custom Fields. This is ClickUp's own platform limitation, not a restriction of this extension. Standard fields have no such limit on ClickUp Free, and paid ClickUp plans (Unlimited, Business, Enterprise) have unlimited Custom Field writes.

## Links

- Pro License ($39 One-Time / $29 Launch): https://skadiluna.gumroad.com/l/csv-roundtrip-pro
- Landing Page & Live Demo: `docs/index.html` (GitHub Pages)
- Privacy Policy: `docs/privacy.html` (GitHub Pages)
- Chrome Web Store: Launching soon

---

*Independent third-party Chrome extension. Not affiliated with, endorsed by, or sponsored by ClickUp (Mango Technologies, Inc.).*
