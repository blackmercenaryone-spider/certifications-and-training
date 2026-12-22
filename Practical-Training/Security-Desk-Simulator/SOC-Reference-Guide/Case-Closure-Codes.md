# SOC Case Closure Codes

[Back to reference guide](README.md)

## Closure Reference
The following criteria paraphrase the simulator's case closure instructions.

| Code | When to use | Example |
| --- | --- | --- |
| False Positive | No threat and nothing remains to do; the reported event did not occur as interpreted, or real activity was expected. | Approved admin script or legitimate new phone. |
| Resolved, No Further Action | A real, low-severity event was fully handled by an existing control; the analyst confirms it worked. | DLP block or email quarantined before exposure. |
| Contained | A real incident on one account or host; the analyst's own action ended attacker access, there is no evidence access was used, and no on-call criterion applies. | Revoking unauthorized app consent before use. |
| Escalated | A real incident that cannot be finished by the analyst and does not meet on-call criteria. | Known compromised password not yet changed, with no open attacker session; access used and ended; multiple hosts; notification outside security required. |
| Escalated to On-Call / Critical | At least one on-call criterion applies, even after containment. | Active attacker session or confirmed company data exfiltration. |
| Handed to HelpDesk | Non-security issue requiring a HelpDesk fix. | Misconfiguration or user error requiring support. |
| Duplicate | The same underlying event already has an open or recently closed case. | Correlated alert for an already documented event. |

## Mandatory On-Call Criteria
Any one of these requires critical escalation:
- [ ] A privileged account is in an outsider's hands.
- [ ] More than one account is actually compromised.
- [ ] An attacker is active now, including a live unrevoked session, beacon or connected remote access tool.
- [ ] Ransomware or a wiper is involved.
- [ ] Company data has actually left the company, regardless of who moved it.

Containment does not remove an applicable on-call escalation requirement.

## Important Distinctions
- A blocked transfer is not proof that all exfiltration was prevented. Check for related successful transfers.
- A suspicious login is not automatically a compromised account.
- An automatic security block is different from containment performed by the analyst.
- Multiple affected hosts and multiple compromised accounts have different escalation criteria.
- Do not confuse the initial alert severity with the final closure code.

## Analyst Note Template
```text
Alert / Case ID:
Affected user and asset:
Evidence reviewed:
Confirmed findings:
Scope and impact:
Response actions and verified results:
Remaining risks or unknowns:
On-call criteria assessment:
Closure code and justification:
```

## Original References
- [Closure codes — Part 1](Screenshots/CLOSE_CASE1.webp)
- [Closure codes — Part 2](Screenshots/CLOSE_CASE2.webp)
- [Closure codes — Part 3](Screenshots/CLOSE_CASE3.webp)
