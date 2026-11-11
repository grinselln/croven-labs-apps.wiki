# Shared Runtime

| File | Responsibility |
|------|----------------|
| `config/bootstrap.php` | Loads application configuration; the Countdowns database helper depends on it |
| `apps/countdowns/api/includes/db.php` | Creates the database connection, loading config from `bootstrap.php` |
| `apps/countdowns/api/includes/response.php` | Consistent JSON success/error responses |

```
endpoint → db.php → bootstrap.php
endpoint → response.php
```

## Guidelines

- Include `db.php` rather than opening new connections in endpoints.
- Return all API output through `response.php` so clients get a consistent shape.
- Add new global settings to `bootstrap.php`, not to individual apps.

`TODO:` list the settings `bootstrap.php` defines and the standard JSON envelope, for example `{ "success": true, "data": ... }`.
