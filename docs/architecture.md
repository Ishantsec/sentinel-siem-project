# Architecture (simple)

Public sample CSV (Microsoft GitHub, MIT)
  -> reduced CSV (7 columns, all 30,000 rows)
  -> Sentinel watchlist `fileaccess_sample`
  -> KQL queries in Advanced hunting
  -> Scheduled analytics rule (threshold 200 events per account per computer per minute)
  -> Alert / incident (none generated at time of writing) and sample investigation record

Replace this text with a diagram image (for example drawn in draw.io) before submission.
