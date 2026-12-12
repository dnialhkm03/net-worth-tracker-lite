# Net Worth Tracker Lite

A streamlined personal net worth, holdings, and savings distribution Progressive Web App (PWA) designed for quick tracking, offline caching, and two-way URL data sync with the Pro version[cite: 15].

## Live Links & Companion App

* **Lite Version:** `https://dnialhkm03.github.io/net-worth-tracker-lite/`[cite: 15]
* **Pro Version:** `https://dnialhkm03.github.io/net-worth-tracker-pro/`[cite: 15]

Users can switch between **Lite** and **Pro** and carry their saved app state across via compressed URL hash transfer (`#sync=...`) using `lz-string`[cite: 15].

## Key Features

* **Overview:** View active financial goals, net worth versus net invested capital, asset allocation, and liability distribution[cite: 15].
* **Portfolio & Holdings:** Log monthly balances, review detailed ledgers across assets and liabilities, and manage holdings (such as shares, grams, coins, and realized P/L)[cite: 15].
* **Savings & Debt Distribution Router:** Allocate savings or debt payments and sync deposited amounts from logged monthly records[cite: 15].
* **Settings, Backup & Restore:** Configure main and custom financial goals, global currency/rate settings, accounts and categories, JSON backup/import, and full data reset[cite: 15].
* **PWA & Offline Support:** Includes `manifest.json` (`NW Lite`) and a service worker (`sw.js`, cache `nw-tracker-lite-v1`) for standalone app installation and offline fallback[cite: 15].

## Tech Stack & Dependencies

* **Frontend:** HTML5, CSS3, Vanilla JavaScript[cite: 15]
* **Styling & UI Icons:** Tailwind CSS (CDN), Lucide Icons (CDN)[cite: 15]
* **Charts:** Chart.js (CDN)[cite: 15]
* **URL Sync Compression:** `lz-string` (CDN)[cite: 15]
* **Storage:** Browser `localStorage` (`nw_prov2_data`, `savedCalculatorTotal`)[cite: 15]

## Hosting & Deployment on GitHub Pages

1. Keep the app files at the **root** of the repository (`index.html`, `manifest.json`, `sw.js`, and `icon-180.png`, `icon-192.png`, `icon-512.png`)[cite: 15].
2. In your repository **Settings → Pages**, set the source branch (e.g., `main`) and root folder (`/ (root)`).
3. Ensure `start_url` and `scope` in `manifest.json` match your published repository path[cite: 15].

## Privacy Note

All portfolio, account, and financial data is stored locally in the user's browser (`localStorage`) and transferred client-side in URL hashes (`#sync=...`) when switching versions—no external backend database is used to store personal financial records[cite: 15].
