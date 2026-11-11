# Events App

**Path:** `apps/events/`

Tracks concerts and festivals: overall stats, a schedule view, favorites, uploaded media and memories.

## Pages

| File | Role |
|------|------|
| `index.php` | Event stats dashboard |
| `schedule.php` | Event schedule; embeds the media browser and memories modal |
| `nav.php` | Shared navigation partial |
| `b2_browser_modal.php` | Media browser modal |
| `memories_db_modal.php` | Memories viewer modal |
| `upload_helper.php` | Upload helper functions used by the media browser |

## API endpoints (`apps/events/api/`)

| File | Purpose |
|------|---------|
| `auth.php` | Session gate included by every page and API |
| `event_api.php` | Event data |
| `api_favorites.php` | Add/remove/list favorites |
| `admin_api.php` | Admin operations |
| `memories_api.php` | Memories read/write |
| `onedrive_ajax.php` | OneDrive access for media |

## Festival management (`apps/events/delete/`)

| File | Purpose |
|------|---------|
| `festivals.php` | Festival manager page |
| `imports_logic.php` | Festival import logic |
| `RockvilleSetList.php` | Rockville setlists view |

> The folder name `delete/` suggests this code may be legacy or scheduled for removal (`TODO: confirm and document status`).

## Request flow

```mermaid
sequenceDiagram
  participant U as User
  participant P as schedule.php
  participant A as auth.php
  participant N as nav.php
  U->>P: GET /apps/events/schedule.php
  P->>A: Check session
  A-->>P: Authorized
  P->>N: Render navigation
  P-->>U: Schedule + media browser + memories modal
```

## Common tasks

- **Add an event field:** update `event_api.php`, then the form/display in `schedule.php`.
- **Add a protected endpoint:** include `auth.php` at the top of the new file before any logic.
