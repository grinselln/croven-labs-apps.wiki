# Lineups App

**Path:** `apps/lineups/`

Manages festival lineups, shows lineups and setlists, and exports playlists to Spotify.

## Pages and partials

| File | Role |
|------|------|
| `index.php` | Lineup Manager (main entry point) |
| `imports_logic.php` | Lineup import logic used by the manager |
| `imports_partial.php` | Import interface (UI partial) |
| `lineup_imports.php` | Alternate import interface (V2) |
| `LineupViewer.php` | Lineup viewer |
| `SetListViewer.php` | Setlist viewer |
| `lockscreen_partial.php` | Lock screen partial |
| `api/lineups_api.php` | Lineups JSON API |

## Import flow

1. The user opens `index.php`.
2. The import UI (`imports_partial.php`) posts back to `index.php`.
3. `index.php` hands the data to `imports_logic.php`, which parses and stores it.
4. Viewers render the updated lineup and setlists.

> `TODO:` document the accepted import format(s) (CSV, JSON, pasted text) and what V2 changes.

## Spotify exporter (`spotify-exporter/`)

| File | Purpose |
|------|---------|
| `playlists.php` | Fetches playlists from Spotify and exports them |
| `config.php` | Spotify client configuration |

Setup:

1. Create an app at the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
2. Add your redirect URI to the Spotify app settings.
3. Put the client ID, secret and redirect URI in `config.php` (or env vars). **Do not commit them.**
4. Open `playlists.php` and authorize.
