# Denetim Cebi

**Field audits for parcel-delivery branches, done from a phone.** Tick the checklist, photograph the issues, count the cash, scan shipments, and the report, score, PDF and Excel are ready the moment you tap "Finish". No server: every record stays on the device.

![Denetim Cebi dashboard](docs/screenshots/dashboard-desktop.webp)

**Live demo:** https://perabayt.github.io/denetim-cebi/uygulama/ (tap "Örnek veriyle dene" to load sample data)
**Landing page:** https://perabayt.github.io/denetim-cebi/
**Case study:** https://emirhanerdal.com/work/denetim-cebi

## What it does

- **Audit types.** Three ready-made types (branch, transfer hub, vehicle and courier), each with its own checklist and info fields such as staff count, plate and mileage. New types can be added.
- **Checklist with evidence.** Mark items as compliant, non-compliant or not applicable. Add a photo or note to a failed item, or dictate the note by voice. Saved notes become suggestions next time.
- **Stamped photos.** Date, time and branch are burned into each photo, and you can mark it up with a red pen.
- **Cash count.** Enter banknote counts. The app calculates the difference and records it on the cash item automatically.
- **Shipment check.** Read barcodes with the camera where the browser supports it, or type them in.
- **Optional location** captured at the start of an audit.
- **Instant reporting.** Finishing an audit produces the report text, section scores, a PDF and an Excel file. The branch manager signs on screen.
- **Findings follow-up.** Findings get due dates, can be searched and rescheduled, and reminders go out over WhatsApp. A finding that passes in the next audit closes itself.
- **Planning.** Each branch has an audit frequency, and the home screen shows which branches are due.
- **Summaries.** Weekly activity report and monthly summary with text, branch ranking and Excel export.
- **Custom checklists** imported from Excel (columns: Category, Item, Severity).
- **Device transfer.** Move records between phone and computer. Nothing is deleted, and the most recent change wins.
- PIN lock, large text, light/dark theme, backup and restore, export of all records to Excel.
- Phone layout with bottom tabs; desktop layout with a sidebar and keyboard-friendly auditing.

## Tech

- Plain HTML, CSS and JavaScript (ES modules). No framework, no build step.
- IndexedDB for storage, a service worker for offline use, installable as a PWA
- SheetJS for Excel export and import
- Web APIs: `BarcodeDetector`, Web Speech (`SpeechRecognition`), Geolocation, Web Share, Web Crypto (PIN), print-to-PDF
- Rule-based scoring and report writing

## Screens

Home, an audit in progress, findings and the monthly summary on a phone:

![Mobile screens](docs/screenshots/mobile-screens.webp)

## Run locally

```bash
python -m http.server 8790
```

## Files

- `js/app.js`: screens and events
- `js/ui.js`: shared parts (bottom sheet, sharing, photos, voice notes)
- `js/tools.js`: cash count, barcode, signature, drawing on photos
- `js/report.js`: scoring and rule-based report text
- `js/excel.js`: Excel exports and checklist import (SheetJS, `vendor/`)
- `js/data.js`: default checklist, severity levels, date helpers
- `js/db.js`: IndexedDB
- `sw.js`: offline support. When you add a file, add it to the `FILES` list and bump the `CACHE` version.

## Notes

Concept tool. Branches, people and audits in the demo are sample data.

---

© 2026 Emirhan Erdal · [emirhanerdal.com](https://emirhanerdal.com)
