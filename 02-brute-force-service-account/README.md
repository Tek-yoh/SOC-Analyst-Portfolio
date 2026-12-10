# Project 02: Backup Service Account Brute-Force Investigation

## Overview
A hands-on SOC simulation investigating a critical alert in which repeated failed authentication attempts against a backup service account were followed by a successful login.

> **Environment:** Real IT / SentryScope simulated SOC environment. This project documents a training simulation, not an incident at a real organization.

## Scenario
The alert, titled **“Multiple failed logins followed by success — svc-backup,”** identified a possible brute-force attempt against the `svc-backup` service account on `SRVR-BACKUP01`.

## Investigation findings
The correlated authentication events showed:
- Four failed logins for `svc-backup` from `91.203.44.12`, each with a bad-password result.
- A successful login from the same IP on the fifth attempt.
- The successful login occurred within 40 seconds of the first attempt.
- The alert was mapped to MITRE ATT&CK `T1110 – Brute Force` in the simulation.

## Triage and closure
The screenshots show Phase 1 triage and Phase 2 investigation marked complete. The final alert screenshot shows the alert closed as **True Positive**.

The alert interface presented these response options:
- Disable `svc-backup`.
- Isolate `SRVR-BACKUP01`.
- Block `91.203.44.12`.

## Evidence limitation
The screenshots supplied for this project do not include an Assets view or completed Phase 3 checklist confirming which of the three containment actions were executed. The closed-alert screenshot also shows an empty case-note field. This report therefore does not claim that the account was disabled, the server isolated, the IP blocked, or a case note submitted. Add screenshots of those completed actions or a submitted case note if available.

## Tools and concepts
- SentryScope simulated SIEM / Alert Queue
- Authentication log analysis
- Brute-force detection
- MITRE ATT&CK `T1110 – Brute Force`
- Incident triage and True Positive classification
- Account, host, and IP containment options

## Evidence screenshots
The [`screenshots/`](screenshots/) folder contains the mission briefing, critical alert, completed initial investigation phases, closeout instructions, and closed-alert evidence.

## Skills demonstrated
- Recognizing repeated authentication failures followed by success
- Identifying a potentially compromised service account
- Reviewing event sequence and timing
- Mapping activity to a MITRE ATT&CK technique
- Understanding containment choices and documenting evidence limitations
- Closing a confirmed alert as a True Positive

---
*Portfolio note: Account names, hostnames, IP addresses, alerts, and actions are from the simulated training environment. Do not present this as production incident-response experience.*
