# SOC Analyst Reference Guide

## Overview
This guide documents my ongoing practical Security Operations Center (SOC) training using Security Simulator. It provides a repeatable approach to alert triage, evidence collection, incident analysis, response, escalation and case closure.

My objective is to develop the investigative judgment and documentation skills expected of a Tier 1 SOC analyst, while learning from mistakes and improving my decision-making.

## Reference Library
| Resource | Purpose |
| --- | --- |
| [Case Closure Codes](Case-Closure-Codes.md) | Select the appropriate disposition and escalation level. |
| [Investigation Tools](Investigation-Tools.md) | Identify tools relevant to each investigation. |
| [Incident Response Workflow](Incident-Response-Workflow.md) | Follow a consistent investigation process. |
| [Screenshots](Screenshots/) | Original simulator reference images. |

## Initial Training Queue
| Alert | Initial severity | Category |
| --- | --- | --- |
| Blocked removable-media transfer on SD1083 | Low | Endpoint |
| Sustained high CPU on SD1018 | Medium | Endpoint |
| Sign-in from an unrecognized device | High | Identity |
| User clicked an email link and PC is acting up | Critical | HelpDesk escalation |

Initial severity is not a final incident classification. Investigations must establish the actual scope and impact.

## Learning Objectives
- Distinguish legitimate activity from security incidents.
- Correlate evidence across security tools.
- Understand containment, remediation and escalation.
- Write evidence-based analyst notes.
- Review simulator feedback and document lessons learned.

## Source and Scope
This is a personal training reference, not an official company SOP. The closure criteria are based on the supplied simulator screenshots. Tool use cases and the investigation workflow are suggested analyst practices, pending verification against the simulator's internal documentation. All listed cases are simulated; listing a case does not indicate completion.
