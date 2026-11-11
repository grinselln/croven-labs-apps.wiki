# Architecture Overview

## Repository layout

```
croven-labs-apps/
├── apps/
│   ├── events/        # Concert events, schedules, media, memories
│   │   ├── api/       # auth.php, event_api.php, api_favorites.php,
│   │   │              # admin_api.php, memories_api.php, onedrive_ajax.php
│   │   └── delete/    # festivals.php, imports_logic.php, RockvilleSetList.php
│   ├── lineups/       # Lineup manager, viewers, imports
│   │   ├── api/       # lineups_api.php
│   │   └── spotify-exporter/   # playlists.php, config.php
│   └── countdowns/    # Countdown board
│       └── api/       # events.php, calendars.php, icons.php
│           └── includes/       # db.php, response.php
└── config/
    └── bootstrap.php  # Application bootstrap / configuration
```

## System diagram

```mermaid
flowchart TD
  User(("User"))
  Spotify{{"Spotify API"}}

  subgraph Events["Events app"]
    EHome["index.php<br/>Event Stats"]
    ESched["schedule.php"]
    Auth["api/auth.php<br/>Session gate"]
    EApis["event_api / api_favorites /<br/>admin_api / memories_api"]
    Media["Media browser +<br/>upload_helper.php"]
  end

  subgraph Lineups["Lineups app"]
    LHome["index.php<br/>Lineup Manager"]
    Viewers["LineupViewer /<br/>SetListViewer"]
    Export["spotify-exporter/<br/>playlists.php"]
  end

  subgraph Countdowns["Countdowns app"]
    CPage["index.php<br/>Countdown Board"]
    CApis["api/events, calendars, icons"]
  end

  subgraph Shared["Shared runtime"]
    DB["includes/db.php"]
    Resp["includes/response.php"]
    Boot["config/bootstrap.php"]
  end

  User --> EHome & ESched & LHome & CPage
  EHome & ESched & EApis --> Auth
  ESched --> Media
  LHome --> Viewers
  User --> Export --> Spotify
  CPage --> CApis --> DB & Resp
  DB --> Boot
```

## Design principles

1. **Page + API split.** Each app has user-facing PHP pages and a set of `api/` endpoints that return JSON.
2. **Partials for UI reuse.** Shared UI pieces (navigation, lock screen, import interface, modals) are PHP partials included by the main pages.
3. **Shared runtime is minimal.** Only the Countdowns app currently uses the shared DB and response helpers (`TODO: confirm whether Events/Lineups use bootstrap.php directly`).
4. **Session-gated access.** Every Events API endpoint checks the session through `auth.php` before doing work.

## External integrations

| Service | Used by | Purpose |
|---------|---------|---------|
| Spotify API | Lineups → `spotify-exporter/` | Fetch and export playlists |
| OneDrive | Events → `api/onedrive_ajax.php` | Media/memories source |
| Backblaze B2 (`b2_browser_modal.php`) | Events | Media browsing/storage (`TODO: confirm`) |
