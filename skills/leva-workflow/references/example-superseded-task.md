# T010: Harden backup path creation and durability

| Field | Value | Field | Value |
| --- | --- | --- | --- |
| **Phase** | 2 - Core features | **Area** | backup |
| **Status** | superseded | **Priority** | medium |
| **Depends on** | T008 | **Blocks** | - |
| **Parallel with** | - | **Spec** | [PRD §2](../docs/prd.md#backup) |

## Goal

Create backup directories safely and make backup writes durable.

## Breakdown

- [ ] Create backup paths with restrictive permissions
- [ ] Flush and fsync backup files before reporting success

## Out of scope

- Backup retention policy

## Acceptance criteria

- [ ] Backup directories are created with owner-only permissions.
- [ ] Completed backups survive an immediate restart.

## Verification

```bash
npm test -- tests/backup.test.ts
# Expected: all tests pass
```

## Manual validation

- [ ] Run a backup and inspect directory permissions.

## Notes

- Superseded by T019: T019 now covers preflight checks, durable backup writes, and path hardening in one task.
- Skipped; do not execute.

## Outcome

- Not executed. Moved to `tasks/superseded/task-010.md` during plan adjustment.
