# Receiptify

Navy-blue receipt tracker for your phone. Photograph a receipt in the app, tag and itemise it, and export everything to a ZIP (CSV spreadsheets + photos) each month.

- Works offline once installed
- Data stays on your device (IndexedDB)
- Monthly export reminder on the day you choose

## Deploy on GitHub Pages
1. Create a new GitHub repo and upload everything in this folder (keep the `.github` folder).
2. Repo **Settings → Pages → Source: GitHub Actions**.
3. Push to `main`. Your app goes live at `https://<username>.github.io/<repo>/`.

## Install on your phone
- **iPhone (Safari):** open the link → Share → **Add to Home Screen**
- **Android (Chrome):** open the link → menu → **Install app**

## Month-end routine
Tap **Close month** on the Receipts screen: the ZIP backup downloads, the month moves to **Archive**, and you start fresh. Archived months can be opened, exported, renamed or restored.

## Exports
Files are named like `Receiptify - December 2026.zip` and contain `Receipts.csv`, `Line Items.csv` and a `Photos` folder (e.g. `2026-12-04 Officeworks 45.20.jpg`).

Note: browsers can't email or write to a folder on a schedule while the app is closed. Receiptify reminds you on your chosen day when you open it. Back up with the monthly ZIP, since clearing browser data erases local receipts.
