# BanglaTrails — Bangladesh Tour & Route Planner

BanglaTrails is a responsive, zero-dependency web application for planning trips across all **8 divisions**, **24 destinations**, and **62 tourist sights** of Bangladesh. Built as a single, readable HTML file (`bangladesh-place-picker.html`) using pure HTML, CSS, and JavaScript, it runs directly in any modern browser or VS Code Live Server without build tools or frameworks.

## Features

- **Interactive Destination Explorer:** Browse all 8 divisions, 24 destinations, and 62 selectable tourist sights with instant search across divisions, destinations, regional hubs, and individual attractions.
- **Dhaka & Regional Connecting Routes:** Compare **89 route options** (53 from Dhaka and 36 regional connecting routes across 20 hub pairs, such as Barishal to Kuakata, Sylhet to Jaflong/Sunamganj/Srimangal, Chattogram to Cox's Bazar/Bandarban/Rangamati, and Cox's Bazar to Saint Martin's). Multi-leg routes include step-by-step transfers, estimated durations, fares, and clear source labels.
- **Safety Advisories & Notices:** Destinations with active restrictions, permits, or seasonal limits display warning indicators, alert banners, and sight-level status badges (last checked: 25 December 2026; manual updates required).
- **Live Photo Galleries:** Selecting any sight loads freely licensed photos and photographer credits from Wikimedia Commons with a lightbox preview and offline fallback links, while supporting custom local photos inside the `PLACES` data object.
- **Trip Planner & Budget Estimator:** Save routes and sights to **My Trip**, adjust traveler counts to automatically split shared boat, CNG, or vehicle fares, and view per-person and group transport estimates stored in `localStorage`.
- **Downloadable Final Roadmap:** Generate a print-ready roadmap with day tags, advisories, leg-by-leg transport, itemized budgets, and a pre-trip checklist. Export as **PDF (print)**, **standalone HTML**, **high-resolution PNG poster** (Canvas 2D), or **Markdown (`.md`)**.
- **Traveler Profile & Optional Sheet Sync:** Create a local profile with name, phone number, email, optional resized photo, consent confirmation, and a toggle to hide contact details on exported roadmaps. Follow [google-sheet-setup.md](./google-sheet-setup.md) to optionally send submissions to a restricted private Google Sheet via write-only Apps Script.
- **Five Curated Themes & Vector UI:** Switch between Emerald, Midnight, Sunset, Ocean, and Royal themes with a consistent inline SVG icon set (no emojis).

## How to Run

1. Clone or download this repository.
2. Double-click `bangladesh-place-picker.html` (or open it in VS Code with **Live Server**).
3. To edit routes, fares, warnings, or local photos, update `PLACES`, `WARNINGS`, and `LAST_CHECKED` inside the `<script>` section.

## Disclaimer

Fares and safety advisories are estimates for planning purposes only and do **not** update automatically. Always verify live schedules, ticket prices, permits, and local safety notices before travelling.
