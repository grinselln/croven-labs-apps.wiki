# Croven Labs Apps

Welcome to the wiki for **croven-labs-apps**, a PHP web project made up of three small apps that share one repository:

| App | Purpose | Path |
|-----|---------|------|
| [Events](Events-App) | Concert/festival tracking: stats, schedules, favorites, media and memories | `apps/events/` |
| [Lineups](Lineups-App) | Festival lineup management, setlist viewing, Spotify playlist export | `apps/lineups/` |
| [Countdowns](Countdowns-App) | A countdown board with calendars, icons and events | `apps/countdowns/` |

A small [Shared Runtime](Shared-Runtime) (`config/bootstrap.php` plus the countdown includes) provides configuration, database access and JSON responses.

## Start here

- [Architecture Overview](Architecture): how the pieces connect
- [Getting Started](Getting-Started): setup and local development
- [API Reference](API-Reference): endpoint index for all three apps
- [Contributing](Contributing): conventions and workflow

> **Note:** Items marked `TODO` need to be confirmed against the code (versions, table names, environment variables, etc.).
