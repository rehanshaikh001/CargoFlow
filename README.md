# CargoFlow — Static Freight Forwarding Import Workspace

A browser-only HTML5/jQuery application for importing forwarding job spreadsheets, matching master values, grouping job rows by MBL ID, and generating local booking/job records.

## Run locally
- Open `index.html` in a modern browser, or preferably serve this directory with a static web server.
- Place the four vendor JavaScript files listed in `LOCAL-DEPENDENCIES.md` in the root. No CDN requests are used by the app.
- No build step or nested folders are required.

## Publish on GitHub Pages
Upload every project file into the repository root. Enable GitHub Pages from the repository's main branch/root. Keep all asset paths relative (`./styles.css`, `./app.js`).

## Workbook rules
- Worksheet name must be `Job Details` (case-insensitive).
- Each non-empty row below the header is one job row.
- Required headers: `Job No`, `MBL ID`, `MBL No`.
- Header matching is name/alias based, case-insensitive and insensitive to spaces, underscores and punctuation. Column order is irrelevant.
- Rows with the same MBL ID are grouped into one booking.
- Job No must be unique within the imported worksheet.
- A single MBL ID must resolve to one consistent MBL No.

## Supported header aliases / fields
Job No, MBL ID, MBL No, HBL ID, HBL No, POL, POD, FPD, Booking Till, Vessel, Shipper, Consignee, Carrier, Sending Agent, Receiving Agent, Container Type, Container No, ETD, ETA, Packages, Gross Weight, Volume, Commodity, Remarks.

## Persistence and important limitation
This edition stores masters, completed booking groups and import history in `localStorage` on the current browser/device. Workbook data is parsed in memory and is not uploaded to a server. Local browser storage is not a shared company database, not a secure multi-user store, and not a substitute for transactional persistence. Clearing site data or using another browser/device may remove or hide these records. Export completed sessions to CSV for backup.

For real production use, add an authenticated backend API and database transactions. The current static build deliberately does not claim server-side booking creation or shared master validation.

## What's new
- Icons now render correctly; theme toggle icon updates.
- CSV files import (single sheet is treated as Job Details); template downloads as XLSX.
- Job Nos already imported earlier are flagged; faster MBL conflict check.
- Column mapping chips, 300-row preview cap, backup/restore JSON, Esc closes dialogs.
- Banner shows any missing plugin file.

## Files
All files are in the root directory:
- `index.html`
- `animations.css`
- `jquery.min.js` (download separately)
- `lucide.min.js` (download separately)
- `xlsx.full.min.js` (download separately)
- `sweetalert2.all.min.js` (download separately)
- `styles.css`
- `app.js`
- `animations.css` — motion system and reduced-motion support
- `LOCAL-DEPENDENCIES.md` — vendor download instructions
- `README.md`
