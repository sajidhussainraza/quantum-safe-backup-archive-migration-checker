<p align="center">
  <img src="assets/banner.svg" alt="Quantum Safe Backup Archive Migration Checker banner" width="1280">
</p>

<h1 align="center">Quantum Safe Backup Archive Migration Checker</h1>

<p align="center"><strong>Assess declared backup and archive estates for post-quantum migration: retention mapping, archive encryption, key escrow, media refresh, restore testing and destruction. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Archives are harvest-now-decrypt-later targets. Migrate the copies too. This tool turns a declared archive estate posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: quantum cryptography.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 quantum_safe_backup_archive_migration_checker.py examples/sample-hardened.json
python3 quantum_safe_backup_archive_migration_checker.py examples/sample-exposed.json --format json
python3 quantum_safe_backup_archive_migration_checker.py examples/sample-critical.json --format csv --output report.csv
python3 quantum_safe_backup_archive_migration_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "archive_estates": [
    {"id": "archive-estate-1", "criticality": "critical",
     "retention_mapped": true, "archive_encryption_inventoried": false}
  ]
}
```

Each archive estate declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `retention_mapped` | critical | 20 | Archive retention not mapped |
| `archive_encryption_inventoried` | critical | 18 | Archive encryption not inventoried |
| `key_escrow_reviewed` | high | 14 | Key escrow not reviewed |
| `reencryption_planned` | high | 12 | Archive re-encryption not planned |
| `media_refresh_scheduled` | high | 12 | Media refresh not scheduled |
| `restore_tested` | medium | 10 | Restore not tested |
| `destruction_process_defined` | medium | 8 | Destruction process not defined |
| `migration_timeline_documented` | low | 6 | Migration timeline not documented |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
