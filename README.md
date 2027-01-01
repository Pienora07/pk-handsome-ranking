# pk-handsome-ranking
A sleek single-page interactive leaderboard ranking Pakistan's top actors, singers, models, and cricketers with live upvotes and auto-verified photos
# PK Handsome Ranking

A modern, single-page interactive leaderboard ranking Pakistan's most popular actors, movie stars, singers, models, and cricketers.

## Features
- **Single Ranked Leaderboard:** Clean podium spotlight for Top #3 plus a full scrollable ranking list.
- **Featured Positions:** `#1` and `#99` stay pinned with custom image URLs.
- **Auto Photo Loading & Verification:** Fetches public profile thumbnails automatically via the Wikipedia REST API and caches them locally in the browser; entries without valid photos are filtered out automatically.
- **Interactive Controls:** Live search, category filters, sorting (`Official Rank`, `Highest Votes`, `Name A–Z`), middle-list shuffle, and quick jump buttons (`Top #1` / `Jump #99`).
- **Upvotes & Custom Entries:** Upvote any entry or add new profiles directly in the browser (persisted in `localStorage`).
- **Responsive Dark UI:** Built with Tailwind CSS for mobile, tablet, and desktop.

## Live Demo
Enable **GitHub Pages** in this repository's settings to host it live:
`https://<your-username>.github.io/pk-handsome-ranking/`

## Tech Stack
- HTML5
- Tailwind CSS (CDN)
- Vanilla JavaScript
- Wikipedia REST API (public thumbnails)
- `localStorage` for client-side state & caching

## Run Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/pk-handsome-ranking.git
