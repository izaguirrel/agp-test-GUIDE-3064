# agp-test-GUIDE-3064

Test repo for **GUIDE-3064: Config Error Run Status**

## Purpose

This repo tests the "config error" run status feature that synthesizes a run when the Agent P GitHub Actions workflow fails before the CLI creates a run.

## Tests

| Test | Description |
|------|-------------|
| 1 | Invalid `agp.yml` produces Config error run |
| 2 | Gate/auth failure before CLI produces Config error run |
| 3 | Ordinary build failure does NOT create duplicate |
| 4 | Cancelling a run does NOT create Config error |
| 5 | Filter by Config error status |
| 6 | Config error runs are never billed |

## Dependency

This project pins `lodash@4.17.20` — an outdated version with known vulnerabilities, making it an updatable dependency for Agent P testing.
