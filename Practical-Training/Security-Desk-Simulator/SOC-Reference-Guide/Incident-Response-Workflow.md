# SOC Incident Response Workflow

[Back to reference guide](README.md)

## Purpose
This proposed personal workflow supports consistent Tier 1 SOC investigations. Follow the simulator's actual SOPs and escalation requirements when they differ. Do not delay urgent containment or escalation to complete documentation.

## 1. Alert Triage
- Record the case ID, timestamp, initial severity, affected user and asset.
- Identify the reported activity and immediate risk.
- Prioritize urgent alerts and check for critical escalation criteria throughout the investigation.

## 2. Review Documentation
- Identify applicable policies, SOPs and authorized response actions.
- Confirm escalation contacts and responsibilities.

## 3. Evidence Collection
- Select relevant tools using the [Investigation Tools guide](Investigation-Tools.md).
- Record timestamps, source tools, observed results and related alerts.
- Contact appropriate personnel when necessary; distinguish reported statements from independently verified facts.
- Preserve relevant evidence without exposing sensitive information in public reports.

## 4. Analysis and Correlation
- Determine whether activity was expected, suspicious or malicious.
- Correlate events across available sources.
- Separate confirmed findings, hypotheses and unknowns.
- Investigate whether controls succeeded and whether related activity bypassed them.

## 5. Scope and Impact
- Identify affected accounts, hosts and data.
- Determine whether unauthorized access occurred, was used or remains active.
- Check for successful data transfers and critical escalation triggers.

## 6. Response
- Take authorized containment or remediation actions as warranted.
- Verify action results; do not equate an attempted action with a successful one.
- Escalate promptly when required and document remaining work.

## 7. Case Closure
- Consult the [Case Closure Codes](Case-Closure-Codes.md).
- Apply the simulator's exact criteria, not merely the original alert severity.
- Write an analyst note explaining the evidence, impact, response and disposition.

## 8. Post-Investigation Review
- Record simulator feedback, actual score if provided, mistakes and lessons learned.
- Identify missed evidence and improve future investigations.
- Map MITRE ATT&CK techniques only where supported by evidence; distinguish suspected from confirmed techniques.

## Pre-Closure Checklist
- [ ] Relevant documentation reviewed.
- [ ] Affected user, asset and timeline identified.
- [ ] Relevant logs and indicators reviewed.
- [ ] Authorization and control effectiveness assessed.
- [ ] Unauthorized access and activity assessed.
- [ ] Data transfer and incident scope assessed.
- [ ] Critical escalation criteria checked.
- [ ] Necessary response actions completed or handed off.
- [ ] Response results verified where possible.
- [ ] Closure code justified by evidence.
- [ ] Remaining unknowns documented.
- [ ] Analyst note completed.

## Evidence Log Template
| Timestamp / timezone | Source | Observation | Interpretation / limitation |
| --- | --- | --- | --- |
| | | | |

## Original Reference
[Simulator alert queue](Screenshots/MAin%20Screen.webp)
