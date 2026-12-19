# Checks

## Archive retention not mapped

Key `retention_mapped`, severity critical, weight 20. Unknown retention hides decade-long exposure. Fix: Map retention per archive and data class.

## Archive encryption not inventoried

Key `archive_encryption_inventoried`, severity critical, weight 18. Old backup crypto is rarely documented. Fix: Inventory algorithms and keys per archive set.

## Key escrow not reviewed

Key `key_escrow_reviewed`, severity high, weight 14. Escrowed classical keys unlock every archive. Fix: Review escrow design for PQC transition.

## Archive re-encryption not planned

Key `reencryption_planned`, severity high, weight 12. Cold data stays classically encrypted forever. Fix: Plan re-encryption or hybrid re-wrapping.

## Media refresh not scheduled

Key `media_refresh_scheduled`, severity high, weight 12. Tape and disk archives decay before migration. Fix: Schedule media refresh with crypto upgrade.

## Restore not tested

Key `restore_tested`, severity medium, weight 10. Untested archives fail when needed most. Fix: Test restores including key recovery.

## Destruction process not defined

Key `destruction_process_defined`, severity medium, weight 8. Expired archives linger as liability. Fix: Define certified destruction for expired media.

## Migration timeline not documented

Key `migration_timeline_documented`, severity low, weight 6. Undated archive migration slips past retention. Fix: Document phases, owners and dates.
