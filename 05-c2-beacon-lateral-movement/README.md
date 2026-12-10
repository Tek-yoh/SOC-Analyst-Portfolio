# Project 05: C2 Beacon and Lateral Movement Investigation

## Overview
A hands-on SOC simulation investigating a multi-stage intrusion that began with command-and-control (C2) activity on a helpdesk workstation and progressed to a file server and a Domain Admin account.

> **Environment:** Real IT / SentryScope simulated SOC environment. This project documents a training simulation, not an investigation of a real organization.

## Scenario
SentryScope generated a critical alert for C2 beaconing from `LT-CSINGH`, followed by lateral movement to `SRVR-FILES02`.

## Investigation evidence

### 1. Initial endpoint and network activity
The correlated events showed:
- A normal user login for `csingh` to `LT-CSINGH` at 08:14:02.
- An unsigned executable named `svchost32.exe` running from the Downloads folder and beaconing every 60 seconds.
- A DNS query for `update-cdn-sync.net`.
- An outbound HTTPS connection to `141.98.11.203:443`.
- EDR flagged the executable as an unknown binary and recorded its SHA-256 hash.

### 2. Threat-intelligence checks
- `update-cdn-sync.net` was classified by the simulation as a malicious C2 domain associated with a post-phishing loader family.
- The executable's SHA-256 hash was classified by the simulation as malicious and associated with a post-exploitation loader used for C2, lateral movement, and credential-theft tooling.

### 3. Lateral movement and privilege escalation evidence
Search results for `SRVR-FILES02` showed:
- The `csingh-helpdesk` credentials were used to log in from `LT-CSINGH` at 14:32:10; the account had not accessed this server before.
- A new scheduled task, `winupdate-task.exe`, was created to run as `SYSTEM`.
- The task accessed LSASS process memory, indicating credential-dumping behavior.
- The `asharma` Domain Admin account then successfully logged in to `SRVR-DC01` from `SRVR-FILES02`; this was the account's first login from that server.

## Containment actions completed
The simulation's Phase 4 checklist confirmed all five actions:
1. Isolated `LT-CSINGH`.
2. Isolated `SRVR-FILES02`.
3. Disabled the `csingh` account.
4. Disabled the `asharma` Domain Admin account.
5. Blocked the C2 IP address.

## Outcome
The alert was treated as a **True Positive**. The simulation displayed **Ticket Resolved** after the containment chain was completed.

## Tools and concepts
- SentryScope simulated SIEM / alert queue
- Endpoint, authentication, DNS, and firewall event review
- Threat-intelligence lookups for a domain, IP address, and file hash
- EDR alert review
- MITRE ATT&CK: `T1071 – Application Layer Protocol (C2)` (as labeled in the simulation)
- Incident response and containment

## Evidence screenshots
Screenshots are stored in the [`screenshots/`](screenshots/) folder and numbered in investigation order.

## Skills demonstrated
- Correlating endpoint, DNS, firewall, and authentication events
- Identifying suspicious beaconing behavior
- Validating indicators of compromise with threat intelligence
- Tracing lateral movement and credential-dumping evidence
- Recognizing Domain Admin account exposure
- Applying containment actions and documenting the outcome

---
*Portfolio note: All hostnames, accounts, indicators, alerts, and actions described here are from the simulated training environment. They should not be represented as real-world employer experience.*
