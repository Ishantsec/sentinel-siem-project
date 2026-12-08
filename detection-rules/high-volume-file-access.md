# Detection rule: High-volume file access by one account in one minute

| Setting | Value |
|---|---|
| Type | Scheduled query rule (Microsoft Sentinel analytics rule) |
| Name | High-volume file access by one account in one minute |
| Description | Alerts when one account makes 200 or more file access events (Event ID 4663) on one computer within one minute. Based on a public Microsoft sample dataset. Educational project only. |
| Severity | Medium |
| Status | Enabled |
| Run query every | 1 day |
| Lookup data from the last | 1 day |
| Alert threshold | Greater than 0 results |
| Event grouping | Group all events into a single alert |
| Suppression | Off |
| Incident creation | Default (on) |

## Rule query
```kql
_GetWatchlist('fileaccess_sample')
| extend T = todatetime(EventTime)
| summarize Events = count(), DifferentFiles = dcount(ObjectName), FirstEvent = min(T), LastEvent = max(T) by SubjectUserName, Computer, Minute = bin(T, 1m)
| where Events >= 200
| project Minute, SubjectUserName, Computer, Events, DifferentFiles, FirstEvent, LastEvent
```

## Why 200
See `docs/evaluation.md`. At 200 only one account on one computer is flagged; at 100, 22 more account-minutes are added, including computer accounts.

## Known issues
- The rule's "Test with current data" simulation failed twice (message: "Simulation failed. Try again in a few minutes."). The cause is not known. The query itself was run successfully in Advanced hunting (46 rows).
- The data is a static watchlist from 2022, not a live log feed, so the rule's 1-day lookback does not filter the rows by time.
