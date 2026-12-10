# Project 04: Insider Threat and Data Exfiltration Investigation

## Overview
A hands-on SOC simulation investigating a Data Loss Prevention (DLP) alert involving a Finance employee who copied company files from a shared drive and uploaded data to an unauthorized personal cloud-storage service.

> **Environment:** Real IT / SentryScope simulated SOC environment. This project documents a training simulation, not an investigation of a real organization.

## Scenario
The alert concerned Tyler Holt (`tholt`), a Finance employee who had submitted his resignation, effective in two weeks. A DLP rule triggered after a multi-gigabyte upload from his workstation, `LT-THOLT`, to a personal file-sharing destination.

## Investigation findings

### Source data and transfer
Search results and correlated events showed:
- `tholt` copied **3.2 GB** from `\\finance-share\Q4-Reports` to the local Downloads folder on `LT-THOLT`.
- A proxy event recorded an upload of **3.1 GB** from `LT-THOLT` to `personal-drive-share.io`.
- A normal-hours login from the corporate LAN was also present in the search results.
- A scheduled endpoint backup sync completed on `LT-THOLT`; this was a separate event in the results.

### Destination-domain assessment
The SentryScope Threat Intelligence lookup classified `personal-drive-share.io` as **Suspicious**, not Malware. The simulation described it as a consumer file-sharing service that was not an approved corporate destination and noted that uploads to it required investigation as a policy violation rather than an automatic malicious verdict.

## Containment actions completed
The Phase 3 checklist and Assets view confirmed:
1. Isolated workstation `LT-THOLT` (IP shown in the simulation as `10.0.3.41`).
2. Disabled Tyler Holt's account (`tholt`).
3. The other Finance workstation, `LT-MGARCIA`, remained Healthy, and the other account remained Active.

The screenshots show no blocked IP addresses. No IP-blocking action is claimed in this report.

## Closure
The alert was closed as a **True Positive**. The case note shown in the simulation states: `Workstation isolated and account disabled.`

The positive classification reflects the confirmed unauthorized data transfer / DLP policy violation in the exercise. The threat-intelligence result for the destination was **Suspicious**, not a finding that the domain itself was malware.

## Tools and concepts
- SentryScope simulated SIEM and Alert Queue
- DLP alert review
- Search and correlated-event analysis
- Proxy and endpoint event review
- Threat-intelligence domain lookup
- Asset and account containment
- Data exfiltration over a web service (MITRE ATT&CK `T1567`, as labeled in the simulation)

## Evidence screenshots
The [`screenshots/`](screenshots/) folder contains the task briefing, DLP/HR context, investigation evidence, threat-intelligence lookup, containment results, and alert closure in a readable order. Duplicate screenshots from the latest upload were excluded.

## Skills demonstrated
- Tracing data from a shared drive to a workstation and external destination
- Comparing copied volume with uploaded volume
- Assessing an unapproved cloud destination using threat intelligence
- Distinguishing a policy violation from a malware verdict
- Containing a departing employee's access and workstation
- Documenting and closing a DLP incident

---
*Portfolio note: All names, hostnames, domains, events, and response actions described here are from the simulated training environment. Do not represent this exercise as real-world employer experience.*
