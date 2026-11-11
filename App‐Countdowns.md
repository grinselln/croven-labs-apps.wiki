# Countdowns App

**Path:** `apps/countdowns/`

A countdown board for upcoming events, organized by calendar and decorated with icons.

## Structure

| File | Role |
|------|------|
| `index.php` | Countdown board UI |
| `api/events.php` | Create/read/update/delete countdown events |
| `api/calendars.php` | Calendars |
| `api/icons.php` | Icons |
| `api/includes/db.php` | Database bootstrap |
| `api/includes/response.php` | JSON response helpers |

Every endpoint loads the database through `db.php` and formats output through `response.php`.

## Endpoint pattern

```php
<?php
require __DIR__ . '/includes/db.php';
require __DIR__ . '/includes/response.php';

// 1. Read the request method and input
// 2. Query the database
// 3. Return JSON through the response helper
```

`TODO:` replace with the real helper names (for example `json_response()` / `json_error()`), supported HTTP methods and request/response examples.
