COUNTERDESK POS — PROFESSIONAL OFFLINE MVP (V2)
Cyber Cafe & Service Shop

INCLUDED
- Professional, responsive, senior-friendly interface
- Large, clear buttons and high-contrast styling
- New Entry, History & Edit, Manage Prices navigation
- Prominent Add New Item on the billing screen
- Add new catalog services from billing screen; saved to item catalog immediately
- Change catalog prices and add items from Manage Prices
- IndexedDB local transactions/services/settings
- PIN lock (default 1234; change from Manage Prices)
- Daily sales and transaction count; Today/Yesterday/Date filters
- CSV export (Excel-compatible)
- PWA manifest and offline cache/service worker

RUN ON WINDOWS
1. Extract the ZIP.
2. Open terminal/Command Prompt inside this folder.
3. Run: python -m http.server 8000
4. Open: http://localhost:8000

For installable PWA and offline service worker, use localhost or HTTPS. In Chrome/Edge,
look for Install App in the browser menu/address bar.

IMPORTANT LIMITATIONS
This MVP saves data locally in the browser on each device. Cloud database, shared
multi-device accounts, live sync, secure server authentication, backups, and a full
production-grade transaction editor are not included yet. Export CSV regularly.
Default PIN 1234 is only a basic local screen lock, not production security.
