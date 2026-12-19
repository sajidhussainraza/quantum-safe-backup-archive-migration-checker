# Lab Guide

1. Copy `examples/sample-exposed.json` and replace the synthetic values with your declared archive estate posture.
2. Run `python3 quantum_safe_backup_archive_migration_checker.py your-file.json` and read findings most severe first.
3. Fix critical and high findings, re-run, and gate CI with `--fail-below 75`.
4. Verify every declaration against the live system; this tool audits declarations, not reality.
