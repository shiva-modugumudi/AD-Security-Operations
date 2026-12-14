# AD Security Operations

**Active Directory & Domain Controller security for SOC analysts.**

A practical CyberLabz learning repository covering identity fundamentals, common AD attacks, Windows event analysis, threat hunting, detection engineering and defensive operations.

> **Focus:** Understand the attack path, identify useful telemetry, investigate suspicious activity and recommend effective controls.

## Learning path

| Module | Topics |
|---|---|
| 01. AD Fundamentals | Domains, forests, OUs, users, groups, domain controllers, DNS, LDAP and Group Policy |
| 02. Authentication | NTLM, Kerberos, KDC, TGT, TGS, SPNs and authentication flows |
| 03. AD Attack Techniques | Password spraying, Kerberoasting, AS-REP roasting, Pass-the-Hash, Pass-the-Ticket, DCSync, DCShadow and Golden/Silver Tickets |
| 04. Windows Telemetry | Security logs, audit policies, Event IDs 4624, 4625, 4648, 4662, 4768, 4769, 4771 and 4776 |
| 05. Detection Engineering | Detection logic, baselining, correlation, false-positive tuning and MITRE ATT&CK mapping |
| 06. Threat Hunting | Identity anomalies, privileged account activity, lateral movement and persistence |
| 07. Incident Response | Triage, investigation pivots, containment, recovery and reporting |
| 08. Hardening | Tiered administration, least privilege, MFA, Credential Guard, auditing and KRBTGT protection |

## Practical labs

- Review Windows authentication and account-management events.
- Investigate Kerberos ticket activity and service-account exposure.
- Hunt for password spraying and suspicious privilege changes.
- Identify replication-rights abuse and unusual directory access.
- Build and tune SIEM detections with ATT&CK technique references.
- Document findings in a SOC investigation report.

## What each detection should include

- Use case and objective
- Data source and required Event IDs
- Detection logic and ATT&CK mapping
- Investigation steps and triage pivots
- False-positive considerations
- Recommended response and hardening

## Suggested lab environment

Use an isolated, authorized Windows Server domain lab with Windows client systems and a SIEM such as Elastic or Splunk. Generate test activity only in systems you own or are permitted to assess.

## Who this is for

SOC analysts, blue-team learners, detection engineers and security professionals working with Windows identity environments.

## About CyberLabz

CyberLabz — practical cybersecurity learning focused on SOC operations, threat detection and incident response.

---

**Disclaimer:** This repository is for education and authorized defensive security testing only. Do not test techniques against systems without explicit permission.

