# DBA_Donacion_Sangre — 3NF Normalization & Safe Migration (SQL Server)

Portfolio project focused on **relational database design, Third Normal Form (3NF) refactoring, data integrity checks, transactional migration, and backward-compatible reporting** in T-SQL.

## Problem Statement
The initial schema coupled donor and hospital records directly to transfusion/recipient events and repeated hospital contact data across rows:
- **Transitive dependencies in hospitals:** `RNC`, hospital name, phone, and email were repeated alongside event-level fields (`PROCEDIMIENTO`, `MEDICO`, `EXEQUATUR`).
- **Coupling & migration hazards:** Deduplicating `RNC` without pre-checks risks constraint failures, and positional pairing (`ROW_NUMBER()`) across multi-donor recipients must be audited before committing to production.
- **Validation & formatting rules:** Numeric checks (`NOT LIKE '%[^0-9]%'`) and length rules require clean, unformatted inputs or explicit guards.

## Architecture & Key Objects
- `dbo.TBL_RECEPTOR_SANGRE`: Recipient master records, blood type/Rh constraints, referral hospital, and intervention dates.
- `dbo.TBL_DONANTE_SANGRE`: Donor profile, clinical eligibility (`APTO`, `EN REVISION`, `NO APTO`), hemoglobin/weight fields, and reference to `CEDULA_RECEPTOR`.
- `dbo.CAT_HOSPITAL`: Normalized hospital catalog keyed by `ID_HOSPITAL` with `RNC` enforced as `UNIQUE`.
- `dbo.TBL_DONACION_ASIGNACION`: Transactional bridge linking recipient, donor, and hospital with `DATETIME2` audit timestamps.
- `dbo.VW_DONATION_REPORT`: Consolidated reporting view exposing English aliases and mapped status/procedure labels.

## Migration & Controls
- **Transactional safety:** Wrapped in `BEGIN TRY ... BEGIN TRAN ... COMMIT/ROLLBACK` with `SET XACT_ABORT ON`.
- **RNC deduplication:** Pre-checks conflicting attributes per `RNC` before inserting into `dbo.CAT_HOSPITAL`.
- **Indexing:** Nonclustered composite index on `dbo.TBL_DONACION_ASIGNACION (CEDULA_RECEPTOR, CEDULA_DONANTE)` with covering `INCLUDE` columns.
- **Verification:** Source vs. target row-count checks and distinct `RNC` validation after execution.

## Trade-offs & Next Steps
- **Residual coupling:** `CEDULA_RECEPTOR` remains on `dbo.TBL_DONANTE_SANGRE` in this phase; decoupling it fully enables multi-recipient history without relying on positional joins.
- **Physician catalog:** Extracting `CAT_MEDICO` (`EXEQUATUR` unique) is planned if physician repetition grows.
- **Schema alignment:** Keep `EXEQUATUR` lengths consistent across `TBL_HOSPITAL` and `TBL_DONACION_ASIGNACION`, and document negative/edge-case tests (`CHECK`/`FK` rejections).
