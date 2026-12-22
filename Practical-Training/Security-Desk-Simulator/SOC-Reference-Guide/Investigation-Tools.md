# SOC Investigation Tools

[Back to reference guide](README.md)

The simulator menu confirms the following tools exist. The suggested uses below are general SOC practices, not verified simulator feature lists.

| Tool | Suggested use | Evidence to look for, if available |
| --- | --- | --- |
| Identity & Access | Investigate suspicious authentication and account access. | Sign-in results, devices, IPs, MFA, sessions, privileges. |
| Alert Console | Review and correlate security alerts. | Alert timestamps, severity, related events, affected assets. |
| Endpoint | Investigate suspicious device activity. | Processes, file activity, removable media, security control results. |
| Threat Intel Lookup | Enrich suspicious indicators. | IP, domain, URL or hash reputation and context. |
| Mailbox Audit | Investigate mailbox activity. | Access history, forwarding rules, mailbox changes. |
| Mail Security | Investigate suspicious email. | Sender, headers, URLs, attachments, delivery and quarantine status. |
| Documentation | Review environment information, policies and SOPs. | Escalation criteria, contacts, approved tools and procedures. |
| Mock Interview | Practice explaining technical decisions. | Practice feedback, not incident evidence. |

## Suggested Tool Selection by Alert
| Scenario | Starting tools | Additional tools as evidence warrants |
| --- | --- | --- |
| Removable-media transfer | Endpoint, Alert Console | Documentation, Identity & Access |
| High CPU | Endpoint, Alert Console | Threat Intel Lookup, Documentation |
| Unrecognized sign-in | Identity & Access, Alert Console | Threat Intel Lookup, Documentation |
| Suspected phishing | Mail Security, Endpoint | Mailbox Audit, Identity & Access, Threat Intel Lookup, Alert Console |

## Documentation Categories
The supplied documentation screen shows Environment Overview, Email & Mail Server, Password & Security, Network & Connectivity, Server Documentation, Software & Licensing, Contacts & Escalation, Security Operations and Security Tooling.

Review relevant policies before performing response actions. Record the actual tool results, timestamps and evidence limitations in each case report. Do not assume a clean reputation lookup proves an indicator is safe.

## Tool Verification Log
| Tool | Interface reviewed? | Verified functions |
| --- | --- | --- |
| Identity & Access | Pending | TBD |
| Alert Console | Pending | TBD |
| Endpoint | Pending | TBD |
| Threat Intel Lookup | Pending | TBD |
| Mailbox Audit | Pending | TBD |
| Mail Security | Pending | TBD |
| Documentation | Menu only | Categories visible |
| Mock Interview | Pending | TBD |

## Original Reference
[Simulator tools menu](Screenshots/MAIN%20SCREEN%20TOOLS.webp)
