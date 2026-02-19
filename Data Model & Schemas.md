_Owner: Team | Last updated: 2026-02-18 | Status: Current_

# Data Model & Schemas

## Purpose
Document the entity definitions, local storage schema, and migration strategy for TinyLines.

---

## Entities

### JournalEntry

The core (and only) domain entity. One entry is allowed per calendar date.

| Field | Dart Type | Storage Type | Nullable | Notes |
|-------|-----------|--------------|----------|-------|
| `id` | `String` | String (JSON key) | No | ISO date string: `YYYY-MM-DD`. Serves as the primary key and file name prefix. |
| `date` | `DateTime` | ISO 8601 string | No | Date-only (time component stripped to midnight). |
| `content` | `String` | Markdown file (`.md`) | No | The user's journal text. Stored separately from metadata for human readability. |
| `imagePath` | `String?` | String (JSON) | Yes | Absolute path to the attached image file on device. `null` if no image. |
| `createdAt` | `DateTime` | ISO 8601 string | No | Timestamp when the entry was first saved. |
| `updatedAt` | `DateTime` | ISO 8601 string | No | Timestamp of the most recent save. Auto-set on every `copyWith()`. |

**Constraints:**
- `id` must match `YYYY-MM-DD` format (enforced by factory constructors)
- Only one entry per date (enforced by the date-based ID)
- `content` may be empty string but not null

**Defined in:** `lib/models/journal_entry.dart`

---

## Local Storage Schema

TinyLines uses a **dual-file storage** strategy. Each journal entry is stored as two files:

### File Naming
```
{appDocumentsDir}/journal_entries/YYYY-MM-DD.md      ← entry content (plain text / markdown)
{appDocumentsDir}/journal_entries/YYYY-MM-DD.json    ← entry metadata
```

### JSON Metadata Format
```json
{
  "id": "2026-02-18",
  "date": "2026-02-18T00:00:00.000",
  "content": "Had a great walk today.",
  "imagePath": "/data/user/0/.../journal_entries/2026-02-18.jpg",
  "createdAt": "2026-02-18T09:15:00.000",
  "updatedAt": "2026-02-18T09:45:00.000"
}
```

> Note: `content` in the JSON is redundant with the `.md` file. The `.md` file is the authoritative source — on load, its content overwrites the JSON `content` field. The JSON field exists for round-trip serialization only.

### Image Files

Images are stored alongside entry files with the entry ID as the filename prefix:
```
{appDocumentsDir}/journal_entries/YYYY-MM-DD.{ext}   ← attached image (jpg, png, etc.)
```

The `imagePath` field in the JSON holds the **absolute path** to this file on the device. It is updated when the image is replaced or removed.

**Defined in:** `lib/services/storage_service.dart`

---

## Relationships (ERD)

TinyLines has a single-entity model:

```
JournalEntry (1) ──── (0..1) ImageFile
     │
     └── Identified by date (YYYY-MM-DD)
     └── One entry per date maximum
```

- A `JournalEntry` has zero or one associated image file
- There are no user accounts, tags, or categories in the current implementation
- Entries are independent — no parent/child relationships

---

## Migrations Strategy

**Current state:** Local-only storage with no migration tooling.

Since entries are stored as individual files, schema evolution is handled by:

1. **Additive fields:** New optional fields in `JournalEntry` use `??` fallbacks in `fromJson()` and won't break existing files
2. **Breaking changes:** If a field is renamed or removed, a one-time migration should run on app startup to rewrite existing `.json` files. No automated tooling is currently in place.
3. **No versioning header** exists in the current JSON schema — if migrations become necessary, add a `"schemaVersion"` field (starting at `1`) and check it on load.

**Planned Cloud (Firebase Firestore):**

When cloud sync is implemented, the target Firestore structure will be:
```
users/{uid}/entries/{dateId}
  → fields: id, date, content, imagePath (Firebase Storage URL), createdAt, updatedAt
```

Cloud images would be stored in Firebase Storage at `users/{uid}/images/{dateId}.{ext}`.

---

## Seed Data

No seed data is used. The app starts empty and entries are created by the user. For testing, `JournalEntry` instances are constructed directly in test helpers (see `test/providers/journal_provider_test.dart` and `test/screens/home_screen_test.dart`).

