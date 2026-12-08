# Evaluation

## Data loaded
30,000 rows loaded as a watchlist. Counts per account and computer matched an independent check of the same file.

| Account | Computer | Events |
|---|---|---|
| Administrator | FS2022.kustoworks.com | 21,405 |
| FS2022$ | FS2022.kustoworks.com | 3,639 |
| Administrator | FS1.kustoworks.com | 2,656 |
| FS1$ | FS1.kustoworks.com | 2,163 |
| FS2022$ | FS1.kustoworks.com | 135 |
| administrator | FS1.kustoworks.com | 2 |

## Threshold test (297 account-minute groups in total)
| Threshold (events per minute) | Account-minutes flagged |
|---|---|
| 100 or more | 68 |
| 200 or more | 46 |
| 300 or more | 40 |
| 500 or more | 8 |

At 100 to 199 events: Administrator on FS2022 12, Administrator on FS1 2, FS2022$ on FS2022 7, FS1$ on FS1 1.

## Strengths
- Simple and easy to explain.
- Finds the busiest minutes clearly and reproducibly.
- Output includes useful fields for investigation (account, computer, minute, event count, different files).

## Limitations
- No answer key: the dataset does not say which minutes are malicious, so a true false-positive or false-negative rate cannot be calculated.
- The rule counts events, not different files. The most different files in any one minute was 29, so it does not show "one account touching hundreds of different files".
- It cannot separate backups, scans and copying from malicious activity.
- A slow attacker spread over many minutes would not reach the threshold.
- Data is a static watchlist from 2022 and not a live log feed, so real-time behaviour, ingestion delay and the lookback window were not tested.
- The rule simulation tool failed, so the rule was tested through the query in Advanced hunting.
- Threshold of 200 was chosen from this one dataset and may not suit other environments.
- Possible false positives: computer accounts and backup or scan jobs at 100 or more events per minute (not proven).

## Possible improvements
- Add a different-files count to the rule.
- Compare each account with its own normal level.
- Exclude known service accounts after confirming with the owner.
- Use a live data connector instead of a watchlist.
- Add entity mapping (account, host) so incidents show who and where.
