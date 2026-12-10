# Project 01: Phishing-Led Account Compromise Investigation

## Overview
A hands-on SOC simulation involving a Sales employee who reported a suspicious account-verification email. The SIEM subsequently detected an unusual login to the employee's account. The investigation focused on validating the suspicious activity and containing the confirmed compromise.

> **Environment:** Real IT / SentryScope simulated SOC environment. This project documents a training simulation, not an incident at a real organization.

## Scenario
Marcus Webb (`mwebb`) reported an email asking him to verify his account on a website he did not recognize. Shortly afterward, the SIEM generated an unusual-login alert for his account.

## Investigation findings
The alert and correlated events showed:
- DNS query for `sso-login-verify.com` from `LT-MWEBB`.
- Successful login for `mwebb` from `185.220.101.47`, with no prior login from that address.
- The account password was changed 90 seconds after the login.
- The Threat Intelligence lookup classified `185.220.101.47` as **Malicious**, describing it as a Tor exit node associated with credential-theft campaigns.

## Containment evidence
The Assets view and completed Phase 3 checklist show:
1. Marcus Webb's account (`mwebb`) was disabled.
2. The workstation `LT-MWEBB` was isolated.
3. The source IP `185.220.101.47` was blocked.

The simulation's alert view shows the incident closed as **True Positive**.

## Tools and concepts
- SentryScope simulated SIEM / Alert Queue
- Authentication and DNS event review
- Threat-intelligence IP reputation lookup
- Asset and account status review
- Incident triage and containment
- MITRE ATT&CK `T1078 – Valid Accounts` (as labeled in the simulation)

## Evidence screenshots
The [`screenshots/`](screenshots/) folder contains the mission briefing, alert evidence, threat-intelligence result, investigation checklist, containment checklist, asset state, and closeout instructions.

## Evidence limitation
The supplied closed-alert screenshot does not show a completed case-note entry. The investigation and containment are documented above from the visible evidence, but a case note should only be claimed if a separate screenshot or report confirms it was submitted.

## Skills demonstrated
- Investigating a user-reported phishing concern
- Correlating DNS and authentication events
- Validating a suspicious source IP with threat intelligence
- Identifying account compromise indicators
- Disabling a compromised account and isolating an endpoint
- Blocking a malicious source IP and closing an alert as a True Positive

---
*Portfolio note: Names, domains, IP addresses, systems, and actions are from the simulated training environment. Do not present this as production incident-response experience.*
