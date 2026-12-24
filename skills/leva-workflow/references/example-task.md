# T003: Add bookmark CRUD API

| Field | Value | Field | Value |
| --- | --- | --- | --- |
| **Phase** | 2 - Core features | **Area** | api |
| **Status** | review | **Priority** | high |
| **Depends on** | T002 | **Blocks** | T004 |
| **Parallel with** | - | **Spec** | [PRD §3: Bookmarks API](../docs/prd.md#bookmarks-api) |

## Goal

Expose REST endpoints to create, list, update, and delete bookmarks backed by the SQLite database set up in T002.

## Context

- Local-first app; database is SQLite via `better-sqlite3` with the `bookmarks` table (`id`, `title`, `url`, `created_at`, `updated_at`) created in T002.
- Follow the existing route handler pattern in `app/api/health/route.ts` and return errors as `{ error: string }`.
- Validate requests with Zod; `url` must be a valid http(s) URL.

## Breakdown

- [x] Add `lib/validation/bookmark.ts` with Zod schemas for create and update payloads
- [x] Implement `GET /api/bookmarks` returning all bookmarks, newest first
- [x] Implement `POST /api/bookmarks` validating input and returning `201` with the created row
- [x] Implement `PATCH /api/bookmarks/:id` and `DELETE /api/bookmarks/:id` returning `404` when missing
- [x] Add tests covering validation errors and the CRUD round trip

## Out of scope

- Search and tag filtering (planned for Phase 3)
- Auth or per-user bookmarks

## Files

| Path | Action |
| --- | --- |
| `app/api/bookmarks/route.ts` | create |
| `app/api/bookmarks/[id]/route.ts` | create |
| `lib/validation/bookmark.ts` | create |
| `tests/api/bookmarks.test.ts` | create |
| `lib/db.ts` | update (add typed query helpers) |

## Acceptance criteria

- [x] `GET /api/bookmarks` returns `200` with an array of bookmarks, newest first.
- [x] `POST /api/bookmarks` returns `201` with the created bookmark; invalid input returns `400`.
- [x] `PATCH` and `DELETE` update or remove the matching row and return `404` for unknown IDs.
- [x] Automated tests pass against a temporary SQLite database.

## Verification

```bash
npm test -- tests/api/bookmarks.test.ts
# Expected: Test Files 1 passed, Tests 9 passed
```

## Manual validation

- [ ] Run `npm run dev`, then `curl -X POST localhost:3000/api/bookmarks -H 'content-type: application/json' -d '{"title":"OpenCode","url":"https://opencode.ai"}'`; returns `201` with the new bookmark.
- [ ] Open `http://localhost:3000/api/bookmarks`; the new bookmark appears in the list.
- Send a `POST` with `"url":"not-a-url"`; returns `400` with an error message (converted to unit/integration test coverage in `tests/api/bookmarks.test.ts`; automated, no manual checkbox).

## Notes

- Duplicate URLs are rejected with `409`; the PRD didn't specify this, so it was added to keep the list clean.
- `PATCH` accepts partial updates (`title` and/or `url`).

## Outcome

- Created the bookmark API routes, validation schemas, and 9 tests; `npm test -- tests/api/bookmarks.test.ts` passes.
- The invalid-URL `Manual validation` item was converted to automated coverage in `tests/api/bookmarks.test.ts` and passes; it stays a plain list item without a checkbox.
- `Files` matched the plan; `lib/db.ts` gained typed query helpers.
- Pending: human manual validation for the remaining checkbox items (curl checks above); no blockers. Task stays in `review` with trailing ` *` in the index.
