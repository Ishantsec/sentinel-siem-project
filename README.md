# Security Monitoring and Incident Investigation Using Microsoft Sentinel

Module 601IT – Individual Cyber Security Project (BSc Cyber Security).
Educational project. Secondary data only. No production systems, no live attacks, no private logs.

## Aim
To design, implement and evaluate a simple security monitoring and incident investigation workflow using Microsoft Sentinel (a cloud Security Information and Event Management, or SIEM, platform).

**Research question:** How effectively can Microsoft Sentinel support a SOC analyst in detecting and investigating a selected type of suspicious security activity?

## Scenario
One account making a very large number of file-access events (Windows Event ID 4663) on one computer in a short time.

## What is in this repository
| Folder | Contents |
|---|---|
| `dataset/` | Dataset notes, licence notice, and the reduced CSV used |
| `queries/` | The KQL (Kusto Query Language) queries, in the order they were run |
| `detection-rules/` | Documentation of the Sentinel scheduled analytics rule |
| `investigations/` | Sample investigation record |
| `docs/` | Evaluation, limitations and architecture notes |
| `screenshots/` | Evidence screenshots (see `screenshots/README.md`) |
| `references.md` | Sources |

## Environment
- Microsoft Azure free trial subscription
- Log Analytics workspace (UK South) with Microsoft Sentinel enabled
- Microsoft Defender portal used for Advanced hunting and Analytics rules
- Data loaded as a Sentinel **watchlist** named `fileaccess_sample` (see limitations)

## Dataset
Public sample data from Microsoft's Azure-Sentinel GitHub repository (MIT licence). Details in `dataset/DATASET.md`.

## Results in brief (all verified in Sentinel)
- 30,000 events loaded; 297 account-minute groups.
- Rule threshold: 200 or more events by one account on one computer in one minute.
- 46 minutes met the threshold; all were `Administrator` on `FS2022.kustoworks.com`.
- Threshold comparison and limitations: see `docs/evaluation.md`.

## Limitations
See `docs/evaluation.md`. This project does not claim to detect every attack or to represent a live SOC.

## Safety
No passwords, tokens, keys, subscription IDs or personal information are included.
