# Cycle 04 — F03 nine Stage5 Core-03 sorts

**HEAD:** `104ede5`  
**CI baseline prior:** `320f90e` SUCCESS

## Delivered

- `CatalogSortKey`: default | name | nameDesc | updatedAt | updatedAtOld | createdAt | createdAtOld | lastUsedAt | lastUsedAtOld
- `CatalogItem.createdAt` + `lastUsedAt` required; library bridge maps durable fields
- Repository sort + keyset cursor modes; stable id tie-break
- RU labels for all nine; select UI + `action.sort.set` cycles all keys
- Demo seed + unit fixtures updated; dist package refreshed

## Residual

- Date-range filters (today/7d/30d/custom) still not implemented
- Preference persistence of new keys needs host/session round-trip proof
- Full filter chip Apply/Reset matrix still partial
