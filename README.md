# Iritku

**Iritku** is a lightweight, mobile-first PWA that helps motorcyclists track fuel consumption using the *full-tank method*. Works offline, stores data locally on the device, and shows real-time km/L efficiency with a clean, simple UI.

**Live app:** <https://adenaufal.github.io/iritku/>

## Features

- Add, edit, and delete fill-up entries: distance, fuel (L), date, optional notes.
- Auto-calculated km/L with color-coded history cards (green / yellow / red).
- Stats header: average, best, worst, and totals.
- 100% local storage — no account, no tracking, no network needed. CSV export included.
- Map paste helper: open Google Maps, copy the route distance, then "Tempel & Isi" to fill the distance field.
- Offline-first: installable PWA with a service worker cache (stale-while-revalidate).
- Dark mode: follows the system by default, with a manual toggle (auto / dark / light).

## The full-tank method

1. Fill the tank to the brim.
2. Ride as usual.
3. Refill to the brim again.
4. Enter the distance ridden and the liters that went in — Iritku computes km/L.

Repeating this consistently gives an accurate consumption trend per fill-up.

## Usage

1. Open the app (installable as a PWA on Android/desktop Chrome/Edge).
2. Tap **+** to record a fill-up.
3. Enter distance (use the map helper if copying from Google Maps), fuel, date, and optional notes.
4. Save — history and stats update instantly and persist locally.
5. Tap a card to edit; tap **🗑** twice to delete.

## Data & privacy

All data lives in your browser's LocalStorage under the key `iritkuData`. Nothing is ever sent to a server. Clearing browser data erases your history — use **Ekspor CSV** to keep a backup.

```json
{
  "entries": [
    { "id": "1763683200000_a3f2", "date": "2025-11-21", "distance": 55, "fuel": 12, "ratio": 4.58, "notes": "", "timestamp": 1763683200000 }
  ],
  "settings": { "darkMode": "auto", "language": "id" }
}
```

## Development

- No build step, no dependencies: `index.html` + static assets (`manifest.webmanifest`, `sw.js`, `icon.svg`).
- Serve locally with any static server (e.g. `python -m http.server`), or just open `index.html` directly — the service worker and install prompt require HTTP(S), everything else works from `file://`.
- To reset local data, remove the `iritkuData` key in DevTools → Application → Storage.

## Limitations

- Distance must be copied from Google Maps manually; no auto-fetch without an API key.
- Clipboard read requires a user gesture and browser permission; if blocked, paste manually.
- No cloud sync (by design — data stays on your device).

## License

[MIT](LICENSE)
