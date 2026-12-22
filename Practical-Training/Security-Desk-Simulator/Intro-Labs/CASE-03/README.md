# Case 03 – Blocked Removable Media Transfer

![Status](https://img.shields.io/badge/Status-Reviewed-blue) ![Severity](https://img.shields.io/badge/Severity-Low-green) ![Closure](https://img.shields.io/badge/Closure-Disputed-orange)

> Security Simulator | Introductory SOC training | Simulated incident

## 1. Incident Overview

| Field | Details |
|---|---|
| Case ID | ALT-2974 |
| Alert | Removable Media Write Blocked |
| Source | Endpoint |
| Severity | Low |
| User | Sarah Johnson (`sjohnson`) |
| Host | SD1083 |
| Alert time | December 20, 2026, 12:07 PM |
| Investigation date | December 21, 2026 |
| File | `Regional-Offsite-Deck.pdf` |
| USB serial | `7K2A-91F4` |
| Submitted disposition (self-reported) | Escalated |
| Expected disposition | Duplicate |

## 2. Learning Objectives

- Investigate blocked removable-media transfers and potential data loss.
- Correlate endpoint and Data Loss Prevention (DLP) alerts.
- Distinguish attempted exfiltration from successful data transfer.
- Document missing telemetry and select evidence-based closure codes.

## 3. Initial Alert

The endpoint agent on SD1083 reported blocking a write of `Regional-Offsite-Deck.pdf` to a removable device with serial `7K2A-91F4`. The alert was consistent with potential exfiltration over physical media. It did not establish malicious intent or successful exfiltration.

## 4. Tools Utilized

| Tool or interface | Role |
|---|---|
| SOC Queue | Initial alert visibility and case review |
| Case Response | Documented notification to IT Operations |
| Resolution Guide | Reviewed expected correlation procedure |
| Simulator Feedback | Retrospective review of expected closure |

Alert Console, Endpoint and Company Chat are relevant for further verification; independent searches or chat records are not established by the supplied screenshots.

## 5. Evidence Collected

| Evidence | Finding | Source |
|---|---|---|
| Host, file and USB serial | SD1083, Regional-Offsite-Deck.pdf, 7K2A-91F4 | Initial alert |
| Transfer outcome | Write blocked | Initial alert |
| User awareness | User reportedly unaware and attending meetings | Original response note |
| Related DLP alert | Same host, file and USB device, a few minutes apart | Retrospective simulator feedback only |
| Number of attempts | One, according to user confirmation described by simulator | Retrospective feedback only |
| Queue visibility | Four free alerts; no separate DLP alert visible | Original queue screenshot |

### Evidence screenshots

- [Initial alert](Evidence/LOW_ALERT_TICKET%281%29.webp)
- [Resolution guide](Evidence/LOW_ALERT_STEPS%281%29.webp)
- [Response and expected closure](Evidence/LOW_ALERT_CORRECT_CLOSING%281%29.webp)
- [Original free-alert queue](Evidence/Original-SOC-Queue.webp)

## 6. Investigation Timeline

| Date and time | Event |
|---|---|
| Dec. 20, 12:07 PM | Endpoint alert generated |
| Dec. 21, 10:35 PM | IT Operations notified |
| Dec. 21, 10:36 PM | IT Operations response marked done |
| After closure | Simulator identified Duplicate as expected disposition |

Exact closure time and the related DLP alert timestamp are unavailable.

## 7. Technical Analysis

The blocked write represents an attempted file transfer, not proof of data theft. The reported lack of user awareness warranted further investigation into device ownership, authorization and the process responsible for the write.

The simulator's intended exercise was alert deduplication. Two products reportedly observed the same event. Hostname and approximate time alone are insufficient to establish duplication; matching the filename, USB serial and confirmation of one attempt provide stronger evidence.

If independently verified, the DLP case should remain the primary investigation record because it contains policy details. The endpoint alert should be linked to that case and closed as Duplicate.

## 8. Scope and Impact

One endpoint, one assigned user, one identified file and one removable device were described. The reported write was blocked. Successful exfiltration, other affected hosts, malicious intent and the sensitivity of the file were not established. Broader incident scope remains unverified.

## 9. Response Actions

I notified IT Operations at 10:35 PM; the response was marked done at 10:36 PM. My recorded response note was:

> A file was blocked from being downloaded onto a removable drive that the end user had no clue about as they are in back to back meeting all day

The completion marker does not independently prove security containment or establish that IT Operations was the correct escalation destination. No additional containment actions are claimed.

## 10. Final Classification

- **My disposition (self-reported):** Escalated.
- **Simulator's expected disposition:** Duplicate.
- **Retrospective assessment:** Escalation was defensible if suspicious activity remained unresolved and the related case could not be located. It is not established as definitively correct. The simulator's expected closure is appropriate if the duplicate is verified.

## 11. Case Closure and Analyst Note

### Improved note based on available evidence (retrospective)

The endpoint agent blocked an attempted write of Regional-Offsite-Deck.pdf on SD1083 to USB serial 7K2A-91F4. The assigned user reportedly did not recognize the activity. Successful exfiltration has not been established. IT Operations was notified. The corresponding DLP alert was not visible in the available queue, preventing independent confirmation of duplication. Further investigation of authorization, device ownership and related security events is warranted.

### Expected note if the duplicate is independently verified

ALT-2974 and the corresponding DLP alert describe the same transfer attempt involving SD1083, sjohnson, Regional-Offsite-Deck.pdf and USB serial 7K2A-91F4. Matching indicators, closely aligned timestamps and confirmation of a single attempt support deduplication. Retain the DLP case as the primary investigation record, reference its verified case ID and close ALT-2974 as Duplicate.

These are proposed notes, not original closure submissions or claims of completed actions.

## 12. MITRE ATT&CK Mapping

| Technique | Description | Evidence status |
|---|---|---|
| T1052 | Exfiltration Over Physical Medium | Simulator-provided suspected mapping |
| T1052.001 | Exfiltration over USB | Potentially applicable sub-technique |

Neither mapping establishes a confirmed adversary or successful exfiltration.

## 13. Simulator Feedback

The simulator expected Duplicate because a separate DLP alert reportedly described the same host, file and USB device, with timestamps a few minutes apart. It stated that Sarah Johnson confirmed one attempt and recommended investigating the alert with policy details.

The resolution guide displayed 5/5 steps. This is guide progress, not proof that each action was completed. No points result is available in the supplied screenshots.

### Simulator Limitations and Disputed Classification

The original queue showed four free alerts: phishing, unrecognized sign-in, sustained high CPU and the blocked removable-media transfer. It also stated that the remainder of the queue was part of the Security Simulator. No separate DLP alert was visible.

This suggests a possible free-tier case dependency, access restriction or loading issue. It does not prove a simulator bug: the related alert may have been accessible through another interface, or queue visibility may have changed. The primary DLP case ID and raw records were not supplied.

I dispute the assumption that duplication could be independently verified from the visible queue, not the validity of deduplication when supporting evidence exists. Further verification or developer confirmation is needed.

## 14. Mistakes and Areas for Improvement

| Area | Corrective action |
|---|---|
| Alert correlation | Search all accessible queues and the Alert Console for matching host, file and USB identifiers. |
| Endpoint analysis | Identify the process responsible for the write and verify authorization. |
| User verification | Confirm device ownership and whether the user recognizes the attempt. |
| Escalation routing | Consult security procedures before choosing a team. |
| Documentation | Record missing evidence, searches performed and the primary case ID if found. |
| Closure selection | Keep the case open or escalate appropriately if evidence remains insufficient; use Duplicate only after verification. |

These are recommended improvements, not assertions that every search was omitted.

## 15. Lessons Learned

During this investigation, I believed further investigation was necessary because the attempted transfer was suspicious and the assigned user reportedly did not recognize it. The simulator expected a duplicate closure, but the corresponding DLP alert was not visible in my free-alert queue.

This case strengthened my understanding of alert correlation, DLP and the importance of documenting limitations in security telemetry. Moving forward, I will search all accessible tools, verify matching indicators and identify the primary investigation record before closing a duplicate. I will distinguish verified findings from assumptions and retrospective simulator feedback.

## 16. Skills Demonstrated

- Endpoint alert triage and incident documentation
- Recognition of potential removable-media data loss
- Security response communication
- Retrospective alert correlation and deduplication analysis
- Critical evaluation of evidence availability and closure criteria

---
[Return to SOC Reference Guide](../../SOC-Reference-Guide/README.md)
