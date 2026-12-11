# SENARA Phase 0 Audit Report

## Status

Generated in Kaggle. Second-reviewer overlay sign-off is still **PENDING**.

## Counts

- Input annotation rows: 3568
- Manifest rows retained: 3484
- Rows excluded: 1
- Unique patients: 1566
- Split fingerprint: `7160dd62c1fd34a0686e8315ee76390f79165c7b1caf3ce820514dfa92ac924c`

## Rows by split

| split   |   rows |
|:--------|-------:|
| train   |   2380 |
| test    |    704 |
| val     |    400 |

## Patients by split

| split   |   patients |
|:--------|-----------:|
| test    |        349 |
| train   |       1034 |
| val     |        183 |

## Rows by lesion type

| lesion_type   |   rows |
|:--------------|-------:|
| calcification |   1815 |
| mass          |   1669 |

## Exclusions

| reason                |   rows |
|:----------------------|-------:|
| roi_mask_not_resolved |      1 |

## Required manual sign-off

- [ ] At least 40 overlays reviewed.
- [ ] Masses and calcifications checked.
- [ ] Both views and both sides checked.
- [ ] Odd or ambiguous cases checked.
- [ ] Second team member signs off.

## Output files

- `manifest.csv`
- `splits.csv`
- `exclusions.csv`
- `audit_summary.json`
- `splits.sha256`
- `overlays/`
