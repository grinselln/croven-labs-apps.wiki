# Getting Started

## Prerequisites

- PHP `TODO: version` with extensions: `pdo`, `curl`, `json`, `mbstring` (`TODO: confirm`)
- A web server (Apache/Nginx) or PHP's built-in server
- A database server (`TODO: MySQL / MariaDB / SQLite`)
- Composer, if a `composer.json` exists (`TODO`)
- Spotify developer credentials (only for the playlist exporter)

## Installation

```bash
git clone https://github.com/grinselln/croven-labs-apps.git
cd croven-labs-apps
```

## Configuration

All shared configuration is loaded by `config/bootstrap.php`. Typical values to set:

| Setting | Used by | Notes |
|---------|---------|-------|
| Database host / name / user / password | All apps | Loaded through `db.php` for Countdowns |
| Spotify client ID / secret / redirect URI | `spotify-exporter/config.php` | Never commit real secrets |
| OneDrive / B2 credentials | Events | `TODO: list variable names` |
| Session / admin settings | `events/api/auth.php` | `TODO` |

> Keep secrets in environment variables or an untracked config file, and add that file to `.gitignore`.

## Running locally

```bash
# From the repository root
php -S localhost:8000
```

Then browse to:

- `http://localhost:8000/apps/events/`
- `http://localhost:8000/apps/lineups/`
- `http://localhost:8000/apps/countdowns/`

## Database setup

`TODO:` document the schema or migration/seed script. At minimum list the tables for countdown events, calendars and icons, plus those used by events, favorites and memories.
