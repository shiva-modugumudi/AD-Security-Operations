# AD Security Operations — Syllabus

A concise, SOC-focused learning path for Active Directory and Domain Controller security.

## 1. Active Directory foundations
- Domain, forest, tree, OU and domain controller
- Users, groups, computers and service accounts
- DNS, LDAP, SMB and Group Policy
- AD objects, permissions and directory structure

## 2. Authentication and identity
- NTLM and Kerberos workflows
- KDC, TGT, TGS and SPNs
- Authentication tickets and service accounts
- LDAP authentication and delegation basics

## 3. Common AD attack techniques
- Password guessing and password spraying
- Kerberoasting and AS-REP roasting
- Pass-the-Hash and Pass-the-Ticket
- Golden Ticket and Silver Ticket
- DCSync and DCShadow
- Group Policy and privilege abuse
- Lateral movement and persistence

## 4. Windows logging and telemetry
- Advanced Audit Policy
- Logon, account, directory and Kerberos events
- Key Event IDs: 4624, 4625, 4648, 4662, 4672, 4768, 4769, 4771 and 4776
- Event context, fields, baselines and log gaps

## 5. SOC detection engineering
- Build detections from attack behaviours
- Map detections to MITRE ATT&CK
- SIEM queries and event correlation
- Thresholds, allowlists and false-positive tuning
- Detection validation and documentation

## 6. Threat hunting and investigation
- Suspicious logons and authentication patterns
- Service-account and privileged-account anomalies
- Kerberos ticket investigations
- Directory replication and permission changes
- Lateral movement and endpoint pivots

## 7. Incident response
- Alert triage and severity assessment
- Scope accounts, hosts and affected services
- Evidence collection and investigation timeline
- Containment, credential resets and recovery
- SOC report and lessons learned

## 8. AD security and hardening
- Least privilege and tiered administration
- MFA and privileged access controls
- Secure service-account management
- Credential Guard and endpoint protections
- Domain Controller security and monitoring
- KRBTGT password rotation planning and recovery considerations

## Hands-on outcomes

By the end, learners should be able to:
1. Explain AD and Kerberos authentication.
2. Recognize common identity attack patterns.
3. Investigate relevant Windows Security events.
4. Create and tune SIEM detections with ATT&CK mappings.
5. Perform a structured identity-threat hunt.
6. Recommend practical AD security controls.

## Lab requirements

- Isolated Windows Server AD domain and Windows client
- Appropriate audit policies enabled
- Elastic or Splunk for log analysis
- Test accounts and documented lab scenarios

**Safety:** Perform all exercises only in an isolated lab or an environment where you have explicit authorization.
