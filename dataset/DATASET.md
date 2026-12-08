# Dataset

- **Source:** Microsoft Azure-Sentinel repository, folder `Sample Data/SecurityEvent`
  (https://github.com/Azure/Azure-Sentinel/tree/master/Sample%20Data/SecurityEvent)
- **Original file:** `SecurityEvent-WindowsFileAuditing-4663.csv` (about 24.6 MB, not included here)
- **Licence:** MIT License, Copyright (c) Microsoft Corporation (repository LICENSE file). See `NOTICE.md`.
- **Content:** 30,000 Windows Security events, Event ID 4663 ("an attempt was made to access an object"),
  from 4 Oct 2022 to 5 Oct 2022, two computers (`FS2022.kustoworks.com`, `FS1.kustoworks.com`),
  accounts `Administrator`, `FS2022$`, `FS1$` and `administrator`.
- **Nature:** Appears to be lab or sample data. No answer key says which events are malicious.

## Changes made (for Sentinel's watchlist upload limit)
`sentinel_file_access_watchlist.csv` keeps all 30,000 rows but only 7 columns:
RowId (added), EventTime (standardised to ISO format), Computer, EventID, SubjectUserName, ObjectName, AccessMask.
SubjectUserName, ObjectName and AccessMask were read from the original `EventData` JSON field.
Identifier columns (tenant ID, resource ID) were removed.
