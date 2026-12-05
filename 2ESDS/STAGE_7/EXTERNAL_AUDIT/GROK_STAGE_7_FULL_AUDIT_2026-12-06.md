# Stage 7 — Full criteria audit 7.1–7.7

**Date:** 2026-12-06  
**Code repository:** [MyFajr/2esds](https://github.com/MyFajr/2esds)  
**Implementation branch:** `feature/stage-7-persistence`  
**Audited HEAD:** `aa3eb01a2a0a0a159db4e1c6b1d8d24c618b7fb8`  
**Exact CI:** [#439 — SUCCESS](https://github.com/MyFajr/2esds/actions/runs/47582709608)  
**CI evidence:** TypeScript PASS, Lint PASS, Prettier PASS, 41 test files / 246 tests PASS, Production Build PASS.

## Executive result

The requested full audit of 7.1–7.7 has now been performed. The current branch is materially improved and the latest exact-HEAD CI is green, but **Stage 7 is not ready to be declared fully complete**. The audit found remaining data-model, integrity, archive-resource, backup and migration gaps. Green CI does not prove those missing contracts.

This is an implementation audit, not a claim of Desktop/Android runtime acceptance. No PR was merged, no default branch was changed, and no live vault, notes, Obsidian settings or actual `data.json` were accessed or modified by this audit.

## 7.1 — Persistent schema and compatibility

**Status: PARTIAL — closure blocked.**

Verified:
- Versioned snapshot and record types exist.
- Palette, Background and Category are discriminated separately.
- Unknown fields on individual records are carried through the record objects in the current repository path.
- Migration rejects a future schema version.

Gaps:
- `LibrarySnapshot` contains only schemaVersion, records and recents; no persisted library preferences.
- Required conceptual fields are absent from record contracts: content hash, import provenance, last-applied/last-used metadata and a complete trash-record model.
- Category contract lacks the full quick-bar/cover-mode semantics described by the product specification.
- The current schema is version 1 and does not yet represent the full Stage 7 data contract.

Evidence: `src/features/persistence/types.ts`, `library-repository.ts`, `package-format.ts`; product specification §§18.1–18.10.

## 7.2 — Repository and durable storage

**Status: PARTIAL — closure blocked.**

Verified:
- Production composition uses one plugin-data adapter boundary rather than scattering direct loadData/saveData calls.
- LibrarySession serializes its own queued persistence calls.
- Corrupt persisted data is rejected without replacing the existing in-memory repository.
- Latest fix preserves unrelated root-level plugin data fields during a library save.

New fixes in this audit:
1. `LibrarySession.syncCatalogFromLibrary()` now replaces the catalog even when the persisted library is empty. This prevents demo/stale catalog entries from surviving an empty library or the deletion of its final item.
2. `saveLibraryToPluginData()` now reads the existing plugin-data envelope and preserves unrelated root-level fields instead of silently dropping them.
3. Added regression tests for both behaviors.

Remaining gaps:
- No durable transaction/generation compare-and-swap is demonstrated at the host-storage boundary.
- The in-process save queue protects one LibrarySession instance; it is not evidence of cross-instance or host-level transaction isolation.
- Unknown extension fields at the library-snapshot root are not demonstrated to survive the full repository read-modify-write cycle.

## 7.3 — CRUD, categories and Trash

**Status: PARTIAL.**

Verified:
- Palette/Background create, read, update, duplicate, move, favorites, tags and soft-trash operations exist.
- Category create, rename, reorder, merge, move, pin/hide and cover operations exist.
- Revision checks and Palette/Background category ownership checks are present.

Gaps:
- Trash is represented primarily by `trashedAt` on records; there is no complete separate TrashRecord model with the full restoration metadata in §18.5.
- Reversible category trash/restore/permanent-delete is not exposed as a complete category lifecycle.
- Category deletion currently uses reassignment/block dispositions rather than the full reversible Trash contract.

## 7.4 — Favorites, recents and activity

**Status: PARTIAL.**

Verified:
- Favorite state and recent events are part of the persisted library snapshot.
- Recent events distinguish open/apply/use and are projected into the catalog.

Gaps:
- Library preferences are not persisted.
- The ActivityLog is a separate in-memory log; durable history/activity-event retention and lifecycle are not demonstrated.
- Last-applied/last-used timestamps are not part of the record contract.

## 7.5 — Import/export and ZIP safety

**Status: PARTIAL — integrity and resource handling remain blockers.**

Verified:
- Logical package manifest and record validation exist.
- Palette and Background export scopes remain separate.
- Per-entry import selection, category destination mapping, conflict classification/diffs, explicit replacement confirmation, apply-to-all with exceptions, and nested ZIP navigation are present.
- Limits are enforced: 50 MiB per archive, 150 MiB cumulative uncompressed data, 10,000 entries and nesting depth 3.
- ZIP paths/entries, CRC and unsupported structures are checked by the custom parser.

Gaps:
- Package integrity uses FNV-1a, not the SHA-256 required by the package contract. The source explicitly labels this token non-cryptographic.
- The ZIP implementation is STORE-only. DEFLATE and broader ZIP compatibility are unsupported.
- The importer reads the selected archive as a complete byte array. Subarray views reduce copies, but this is not streaming/chunked processing and no measured Android heap bound exists.
- The dependency research document still records the binary ZIP adapter as blocked pending an explicit package-policy decision.
- No real Obsidian Desktop/Android file-picker/download verification was supplied.

Evidence: `package-format.ts`, `zip-container.ts`, `platform/obsidian/persistence/package-file-io.ts`, `docs/stage-7/ZIP_DEPENDENCY_RESEARCH.md`.

## 7.6 — Backup and restore

**Status: PARTIAL — generation-level durability not proven.**

Verified:
- Backup artifacts validate through the package parser and migration chain.
- Pre-operation recovery points are stored in the plugin-data envelope.
- Startup detects interrupted imports and backup restores; ambiguous or missing recovery state blocks automatic mutation.
- Interrupted imports retain their intent for explicit resume.

Gaps:
- Backup currently serializes records and recents; preferences and durable activity history do not exist in the snapshot to be backed up.
- Restore uses repository snapshot replacement plus recovery-point rollback. A host-level generation pointer/atomic durable swap, or equivalent proof that the previous persisted generation always remains intact across a failed host write, is not established.
- No live Obsidian host crash/restart test was run.

## 7.7 — Migrations and recovery

**Status: PARTIAL.**

Verified:
- Ordered migration chain exists.
- v0→v1 migration adds default metadata fields.
- Future schema versions and migration gaps are rejected.
- Startup recovery rolls back interrupted imports/restores using a stored recovery point.

Gaps:
- Only one migration step (v0→v1) exists; the full target schema and forward migration path are not implemented.
- Migration tests cover the simple v0→v1 path and future-schema rejection, not the full matrix of malformed, partial, unknown-field and interrupted migration inputs.
- A guaranteed backup-before-migration workflow is not established for a future migration that changes persisted user data.
- The migrated snapshot is loaded into the in-memory repository; a complete migration commit/recovery protocol at the durable host boundary is not demonstrated.

## Cross-stage integration and runtime evidence

- Stage 7 branch is based on `feature/stage-6-7-integration-qa` HEAD `48550143d09699f2059ad5811e64d21862952cc6`.
- Stage 6.2–6.6 later advanced separately to `2888ae6aaced3951610e2d3c97d14f47f6fa6dfa`; compare shows the Stage 7 branch is 10 commits behind that line. This is an integration-drift item for the Stage 6 audit; the branches were not merged.
- Obsidian Desktop/Android file-picker and lifecycle runtime QA: **NOT VERIFIED**.
- Android heap/performance measurements: **NOT MEASURED**.
- Stage 8: **NOT STARTED / OUT OF SCOPE**.

## Disposition

**Stage 7 remains IN PROGRESS; do not mark 7.1–7.7 fully closed yet.** The most important closure blockers are the incomplete persisted schema/preferences/provenance model, non-SHA-256 package integrity, non-streaming STORE-only ZIP implementation, and unproven durable generation-level restore/migration guarantees.

### Verified code changes in this audit

- `eb2a77043ffd0eb043f34f2bb22edba3070a267c` — clear stale catalog contents when the authoritative library is empty.
- `247f5968f122f79879ae84c02a5747ed2267e3c1` — regression test for empty-library projection.
- `076e71cf29be5b67a525a8e90a36ce65aa5bba02` — preserve unrelated root-level plugin data fields on save.
- `aa3eb01a2a0a0a159db4e1c6b1d8d24c618b7fb8` — regression test for plugin data preservation; exact CI #439 SUCCESS.

### Next required work

1. Complete the canonical persisted schema, including preferences, provenance, hashes, last-used metadata and reversible Trash.
2. Resolve ZIP package policy and implement SHA-256 integrity plus a tested mobile-safe bounded/streamed path.
3. Prove durable restore and migration rollback at the actual host-storage boundary.
4. Re-run the complete 7.1–7.7 matrix after those changes.
5. Perform Desktop/Android owner runtime QA before claiming runtime acceptance.
