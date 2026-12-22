# Case 02 – Phishing and Suspected Endpoint Compromise

![Status](https://img.shields.io/badge/Status-Reviewed-blue) ![Severity](https://img.shields.io/badge/Severity-Critical-red) ![Outcome](https://img.shields.io/badge/Closure-Incorrect-red)

> Educational investigation conducted in Security Simulator. This report documents my original attempt and retrospective analysis, not a production security incident.

## 1. Incident Overview

| Field | Details |
|---|---|
| Case ID | INC332366 |
| Affected user | Chris Nguyen (`cnguyen`) |
| Department | Engineering |
| Source | HelpDesk Escalation |
| Original escalation | October 24, 2026, 11:41 PM |
| SOC review | December 21, 2026 |
| Initial severity | Critical |
| Submitted closure | Resolved, No Further Action |
| Expected closure | Escalated to On-Call / Critical |
| Result | Incorrect closure |

## 2. Learning Objectives

- Distinguish HelpDesk remediation from verified security containment.
- Investigate phishing, potential credential exposure and endpoint compromise.
- Recognize identity verification requirements and critical escalation criteria.
- Document evidence, uncertainty and corrective actions accurately.

## 3. Initial Alert

The employee reported clicking a link in an apparently legitimate email. An unusual webpage indicated that the employee had been phished, and an unfamiliar application appeared on the computer. The ticket identified a rogue application installation and possible credential exposure. Both the account and endpoint required security review.

## 4. Tools Utilized

| Tool | Use during original attempt |
|---|---|
| Case Management | Reviewed the incident, previous escalation notes and closure options |
| Company Chat | Contacted the employee to confirm device functionality |

Identity & Access, Endpoint, Mail Security, Mailbox Audit, Alert Console, Threat Intel Lookup and Documentation are recommended for a future investigation; their use was not established in this attempt.

## 5. Evidence Collected

| Evidence | Finding | Limitation |
|---|---|---|
| Initial ticket | Phishing link clicked; unfamiliar application reported | Original email and application telemetry not provided |
| HelpDesk escalation notes | Password reset, MFA reset, rogue application removal and full security scan recorded | No independent verification of containment |
| Identity verification warning | Identity was not verified before the reset | Account recovery requires further review |
| Company Chat | Employee reported that the device was running smoothly | Normal functionality does not prove security |
| Simulator feedback | Incorrect closure; 0 of 7 required first-response actions | Expanded explanation and exact required actions unavailable |

## 6. Investigation Timeline

| Date/time (as displayed) | Event |
|---|---|
| October 24, 2026, 11:41 PM | Original HelpDesk escalation recorded |
| December 21, 2026, 10:47 PM | I contacted the employee; initial reply concerned a replacement charger |
| December 21, 2026, 10:48 PM | I clarified that I was following up on the phishing link; employee reported normal device operation |
| December 21, 2026, time not established | I closed the case and received incorrect-closure feedback |

## 7. Technical Analysis

I initially interpreted the completed HelpDesk actions and the employee's report of normal operation as sufficient evidence of resolution. This was incorrect. A password reset does not necessarily terminate existing sessions, application removal does not establish that persistence is absent, and a completed scan does not independently establish that all threats were removed. The identity verification warning also required attention.

## 8. Scope and Impact

The reported incident involved one employee and an endpoint. The endpoint identifier, application name, original URL, authentication logs and scan results were not supplied. Credential theft, active attacker access, persistence, additional affected accounts and data exfiltration remain unverified. The simulator requires critical escalation, but the specific qualifying trigger is not visible in the supplied feedback.

## 9. Response Actions

### Previously recorded HelpDesk actions

- Password reset
- MFA reset
- Rogue application removed
- Full security scan completed

### My SOC actions

- Reviewed the existing ticket and escalation notes.
- Contacted the employee and clarified the incident being discussed.
- Submitted a closure note and selected Resolved, No Further Action.

The simulator recorded **0/7 required first-response actions** and zero actions that should not have been taken.

### Recommended corrective workflow (not performed)

1. Review incident response procedures and the case's required Response actions.
2. Verify the employee's identity through approved procedures before sensitive account recovery.
3. Investigate authentication history, active sessions and MFA changes.
4. Review endpoint telemetry and investigate the rogue application and potential persistence.
5. Examine the original phishing email, related recipients and mailbox activity.
6. Correlate indicators and determine incident scope; perform authorized containment as warranted.
7. Notify on-call security promptly when critical criteria are established, and document outstanding risks.

This is a proposed general SOC workflow, not the simulator's verified seven-action answer key. Escalation should not wait for all investigation steps when an on-call trigger is established.

## 10. Final Classification

**Submitted:** Resolved, No Further Action.

**Correct according to simulator:** Escalated to On-Call / Critical.

Previous remediation and normal device operation did not justify closure without further security investigation. Under the simulator's rules, critical incidents still require on-call escalation even after containment.

## 11. Case Closure and Analyst Note

### Original submission (verbatim)

> "Resolved, No Furthur Action" : Although ID wasn't verified first Help desk support got rid of the issue reset password and cleared the device

### Improved retrospective analyst note

> INC332366 – Escalated to On-Call / Critical. The employee reported clicking a suspected phishing link followed by installation of an unfamiliar application and concerns about account access. Previous HelpDesk notes recorded password and MFA resets, rogue application removal and a full security scan; however, identity was not verified before the reset. The employee reported normal device functionality, but account and endpoint security have not been independently established. Potential credential exposure, unauthorized sessions, persistence and incident scope require further investigation. The simulator identifies critical on-call escalation as the correct disposition. Actual on-call notification and complete containment are not documented.

## 12. MITRE ATT&CK Mapping

| Technique | Relevance | Evidence status |
|---|---|---|
| T1566.002 – Spearphishing Link | Potential phishing delivery mechanism | Candidate mapping |
| T1204.001 – Malicious Link | Employee reported clicking the link | Supported by incident narrative |
| T1078 – Valid Accounts | Potential unauthorized use of exposed credentials | Suspected, not confirmed |

These are retrospective candidate mappings, not simulator-confirmed attack techniques.

## 13. Simulator Feedback

| Metric | Result |
|---|---|
| Closure | Incorrect |
| Expected code | Escalated to On-Call / Critical |
| Required first-response actions | 0/7 |
| Actions that should not have been taken | 0 |
| Points off for first response (displayed) | 0 |
| Closure penalty displayed | -16 points |
| Account points displayed | 15 |
| Rank displayed | Rookie |

The displayed penalty and account balance are preserved as shown; the scoring mechanism is not established. The expanded “Show why” explanation was not supplied.

## 14. Mistakes and Areas for Improvement

| Mistake | Corrective action |
|---|---|
| Assumed prior remediation was sufficient | Independently validate containment and recovery |
| Recognized but did not adequately address identity verification warning | Follow approved identity verification procedures |
| Focused on device performance | Corroborate user reports with security telemetry |
| Did not complete required SOC response actions | Review the Response section and applicable procedures before closure |
| Selected incorrect closure code | Evaluate critical escalation requirements independently of remediation |

## 15. Lessons Learned

This was my second SOC investigation. I initially believed that the previous HelpDesk actions were all the necessary steps and that the incident was ready to close. After reviewing the simulator feedback, I recognized that I had confused restoring device functionality with confirming security containment.

Moving forward, I will independently validate previous remediation, investigate account and endpoint activity, review required response actions and evaluate escalation criteria before closing security incidents. I will also distinguish confirmed findings from assumptions and document unresolved risks.

## 16. Skills Demonstrated and Developed

**Practiced:** ticket review, user communication, escalation-note interpretation, case documentation and retrospective error analysis.

**Areas for further development:** phishing investigation, identity security, endpoint telemetry analysis, incident scoping, containment validation and critical escalation.

## Evidence Screenshots

Upload the following original screenshots to the `Evidence/` subfolder to enable these links:

| Screenshot | Description |
|---|---|
| [Initial ticket](Evidence/CRITICAL_ALERT_TICKET.webp) | Incident description and business impact |
| [Escalation notes](Evidence/CRITICAL_ALERT_TICKET2.webp) | Prior HelpDesk actions and identity verification warning |
| [User communication](Evidence/CRITICAL_ALERT_STEPS%281%29.webp) | Company Chat follow-up |
| [Original closure note](Evidence/CRITICAL_ALERT_CLOSING%281%29.webp) | Submitted analyst note |
| [Simulator feedback](Evidence/CRITICAL_ALERT_CLOSED.webp) | Incorrect closure and expected disposition |

---

[Return to SOC Reference Guide](../../SOC-Reference-Guide/README.md)
