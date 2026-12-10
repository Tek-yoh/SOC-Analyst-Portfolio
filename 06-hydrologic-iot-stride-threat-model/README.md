# Project 06: HYDROLOGIC IoT/OT STRIDE Threat Model

## Overview
This is a separate cybersecurity risk-assessment project for The Grand Marina, a 500-room luxury hotel using Hydroficient's HYDROLOGIC water-flow management system. The submitted report applies the STRIDE framework and CIA priorities to identify security risks and recommend mitigations.

**Project type:** IoT/OT threat modeling and risk assessment  
**System:** HYDROLOGIC water-flow management environment  
**Source document:** [`Hydrologic-STRIDE-Threat-Model.pdf`](Hydrologic-STRIDE-Threat-Model.pdf)

## System scope described in the report
The report identifies these components:
- Three HYDROLOGIC flow-management devices, one per water service line
- MQTT Broker routing messages between devices and the Cloud Server
- Cloud Server storing data, running analytics, and hosting the API
- Dashboard for operators and management
- Remote Controls for emergency shutoff and gate adjustments
- Related database, reports, consumption data, and operator access

## Work documented in the submitted PDF

### Asset inventory and CIA priorities
The report assigns confidentiality, integrity, and availability priorities to seven asset groups: HYDROLOGIC Devices, MQTT Broker, Cloud Server, Dashboard, Operators, Remote Controls, and Consumption Data. The MQTT Broker, Operators, and Remote Controls are assigned Critical availability priority; the MQTT Broker is Critical across all three CIA dimensions.

### STRIDE analysis
The submitted report includes a completed six-category STRIDE table for HYDROLOGIC Devices:
- Spoofing
- Tampering
- Repudiation
- Information Disclosure
- Denial of Service
- Elevation of Privilege

It also identifies high-risk scenarios involving the Cloud Server and Remote Controls in the risk summary. The report states that no risks were rated Critical under its current scoring method because the highest-impact findings had Medium likelihood and were therefore rated High.

### Recommended mitigations
The PDF proposes controls including:
- Unique device identities and certificate-based authentication
- Encrypted communications and sensor-data integrity checks
- Device activity and configuration audit logs
- MQTT client authentication, TLS, topic ACLs, connection limits, and restricted broker administration
- MFA, secure API authentication, database integrity checks, encryption, and RBAC for the Cloud Server
- Digitally signed gate-control commands, encrypted remote connections, audit logging, redundant communications, and local emergency shutoff
- MFA, input validation, audit logging, and role-based access for the Dashboard

## Review notes and items to complete

This folder preserves the submitted report as provided. Before presenting it as a finished threat-modeling deliverable, address these gaps visible in the PDF:

1. **Executive Summary:** Page 1 contains the assignment instructions, but no completed 2–3 paragraph executive summary for the General Manager.
2. **System Overview:** Page 1 includes the system description and a simple data-flow sketch. Consider converting it into a clear, labeled diagram.
3. **STRIDE coverage:** Page 3 labels Component 3 (Cloud Server) and Component 4 (Remote Controls) as “Same table structure,” rather than providing their full six-category scenario tables. The risk summary mentions selected threats for these components, but the detailed tables are not present.
4. **MQTT Broker and Dashboard:** The PDF contains mitigation recommendations for these components, but their complete six-category STRIDE scenario tables are not shown.
5. **Specific attack scenarios:** The assignment asks for detailed “how” scenarios. Expand the short risk-summary statements into concrete, component-specific attack paths.
6. **Risk scoring consistency:** Keep the stated likelihood/impact scoring method consistent across the component tables and the final risk summary.

## Portfolio classification
This is an IoT/OT security architecture and threat-modeling project. It is **not** one of the five SentryScope SOC alert-response missions. It is included as a separate sixth project so the two types of work remain accurately categorized.

---
*Academic/training project. The system and scenario are based on the submitted course document; this is not a production security assessment.*
