# Project progress: SAM_Tas_Grasshopper (2027-Q1)

Last updated: 2026-12-29. Active quarter: `sow/2027-Q1`. Frozen quarter: `sow/2026-Q4`.

This file starts the 2027-Q1 record. It does not repeat Q4 history: read the frozen Q4 record with `git show 4ba059188a3d01db403cd88a951ee8409863b5cd:PROJECT_PROGRESS.md`.

## Closeout: SAM_Tas_Grasshopper#18 (2027-Q1 bootstrap) - 2026-12-29

- **PR/status:** [SAM_Tas_Grasshopper#18](https://github.com/SAM-BIM/SAM_Tas_Grasshopper/pull/18) merged into `sow/2027-Q1` at `c7fe6247a04cab1e06c4c6b93cb1129c33925b0b` on 2026-12-29, on the owner's instruction.
- **Work:** agent files restored from Q4 with 2027-Q1 references (stale Q4 wording corrected before merge), progress record started, 21 deferred internal files removed (lists in the PR).
- **Validation:** PR checks passed; post-merge runs: [Build (Windows) success](https://github.com/SAM-BIM/SAM_Tas_Grasshopper/actions/runs/52580285872).
- **Remaining gaps:** no review was posted. Removed files remain on `sow/2026-Q4`.
- **Follow-up:** keep `sow/2027-Q1` open until the end of March 2027, then release to `master` through `release/2027-Q1` without the internal agent files.

## Frozen Q4 reference

- Frozen branch: `sow/2026-Q4` at `4ba059188a3d01db403cd88a951ee8409863b5cd`. Do not commit to it, except a post-merge docs-only closeout the owner has approved.
- Q4 release: `master` at `f678ee2d71d2973c27888738c46a00e4bd2c3550` after [SAM-BIM/SAM_Tas_Grasshopper#17](https://github.com/SAM-BIM/SAM_Tas_Grasshopper/pull/17) (release PR, merged by the owner).

## Unfinished work carried into 2027-Q1

- PR10 packaging and installed-build validation: not started.

## Log

- 2026-12-29: `sow/2027-Q1` created from `master`. `AGENTS.md` and `CLAUDE.md` restored from the frozen Q4 commit; quarter references updated. Deferred internal documents removed in the bootstrap PR (lists in its description).
