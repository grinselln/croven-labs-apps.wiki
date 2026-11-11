# Security & Authentication

## Events app

`apps/events/api/auth.php` is the session gate. It is included by the Events pages (`index.php`, `schedule.php`) and by `event_api.php`, `api_favorites.php` and `admin_api.php`.

**Rule:** any new Events page or endpoint must include `auth.php` before doing work.

## Checklist for contributors

- [ ] Use prepared statements for all SQL
- [ ] Escape output (`htmlspecialchars`) in PHP views
- [ ] Validate and sanitize uploads in `upload_helper.php` (type, size, filename)
- [ ] Keep Spotify, OneDrive, B2 and database secrets out of Git
- [ ] Check admin permissions in `admin_api.php`
- [ ] Add CSRF protection to state-changing requests (`TODO: confirm current approach`)
- [ ] Review the Lineups lock screen and confirm what it protects (`TODO`)
- [ ] Make sure the Countdowns APIs enforce access where needed (`TODO`: they do not appear to use the session gate)

## Reporting issues

Please report vulnerabilities privately to the maintainer rather than in a public issue.
