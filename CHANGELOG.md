# Release Notes

## Javel Migration 0.0.1
Created to be used together with Javel. The main idea was to bring the Laravel style to Java, but the project did not move forward.

## Aurora 0.0.1 (formerly Javel Migration)
Java-only migrations, with no need for Javel.

- Renamed: `com.aurora` package, `aurora-migrate` artifact and `aurora_*` tables.
- Fixed the control tables and `datetime()` on PostgreSQL.
- Fixed `addColumn` with multiple columns.
- Fixed version ordering (`V2` before `V10`).
- Errors when loading migrations are now shown.
- Unknown commands now raise an error.

**Limitation:** on MySQL, a migration that fails halfway is not undone.