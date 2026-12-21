# Divinitee Packing List Generator

A browser-based packing list application based on the uploaded Excel template.

## Features
- Enter style, PO, date, fit, description, colour, location and carton dimensions.
- Add or remove sizes and locations.
- Enter order, PO, cut and packed quantities size-wise.
- Automatically calculates packed totals, balance, packed percentage and carton count.
- Distributes packed pieces into cartons up to the selected pieces-per-carton capacity (default 25).
- Exports an Excel workbook and supports printing.

## Run locally
Open `index.html` in Chrome or Edge. Excel export loads SheetJS from a CDN, so an internet connection is needed for export.

## Publish free with GitHub Pages
1. Sign in at https://github.com and create a new **public** repository, e.g. `packing-list-generator`.
2. Choose **Add file → Upload files** and upload `index.html`, `styles.css`, `app.js`, and `README.md` from this folder.
3. Commit the files to the `main` branch.
4. Open repository **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main`, folder `/ (root)`, then click **Save**.
7. Wait for the Pages URL to appear. It will look like `https://YOUR-USERNAME.github.io/packing-list-generator/`.

No backend or paid hosting is required. The app runs in the browser; data is not sent to a server. Download/export your Excel file to keep a copy.

## Calculation note
Cartons are filled sequentially by size, with a maximum total of the configured pieces-per-carton value per carton. The final carton may contain fewer pieces. This is an automatic size-wise distribution model; if your buyer requires a different carton-mixing rule, adjust the packing inputs or ask for that rule to be added.
