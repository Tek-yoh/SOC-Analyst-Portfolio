# Project 03: Overnight Security Alert Triage

## Overview
A hands-on SOC simulation involving two overnight alerts that required separate investigation and different outcomes. The objective was to distinguish a legitimate unusual login from a confirmed account compromise, then document and close both alerts correctly.

> **Environment:** Real IT / SentryScope simulated SOC environment. This project documents a training simulation, not a real-world incident.

## Alert 1: Jennifer Chen (`jchen`) — False Positive
- Alert type: Unusual login location / new device login.
- Source IP: `203.0.113.44`.
- The SentryScope Threat Intelligence lookup classified the IP as **Clean** and described it as a consumer ISP range in Tokyo, Japan, with no known malicious activity.
- The available authentication event showed a successful login from this address with no prior login from that address.
- The exercise instructions required no account action for this alert.
- The alert was documented and closed as **False Positive**.

**Case-note summary:** Login reviewed; no evidence of compromise or known malicious IP activity. No account action required.

## Alert 2: Dana Thompson (`dthompson`) — True Positive
- Alert type: Multiple failed logins followed by success.
- Source IP: `45.142.212.61`.
- Authentication search results showed two failed password attempts followed by a successful login.
- The successful login was notable because the account had been dormant for 94 days.
- The exercise's threat-intelligence and containment workflow identified this as the malicious source requiring action.
- The `dthompson` account was disabled and the malicious IP was blocked.
- The alert was documented and closed as **True Positive**.

**Case-note summary:** Dormant account showed failed logins followed by successful access from a malicious IP. Account disabled and IP blocked. Confirmed True Positive.

## Key distinction
The two alerts had a similar unusual-login theme, but the evidence and response differed:
- `jchen`: clean IP reputation and no supporting evidence of compromise; no account change; False Positive.
- `dthompson`: repeated failed logins, subsequent success, 94-day dormant account, and malicious IP; disable account and block IP; True Positive.

## Tools and concepts
- SentryScope simulated SIEM / Alert Queue
- Authentication log review
- Threat-intelligence IP lookup
- Account containment
- Alert classification and case notes
- False-positive versus true-positive analysis

## Evidence
The [`screenshots/`](screenshots/) folder contains the available screenshots in investigation order. Some intermediate event details and the full threat-intelligence result for the `dthompson` IP are not included in this screenshot batch, so this report does not add unsupported details about them.

## Skills demonstrated
- Triage of multiple alerts without assuming they have the same cause
- Correlation of login failures, successful authentication, account dormancy, and IP reputation
- Choosing proportionate containment actions
- Recording rationale and closing alerts with the correct verdict

---
*Portfolio note: Usernames, IP addresses, systems, and events are from the simulated training environment. This exercise should not be represented as professional production incident-response experience.*
