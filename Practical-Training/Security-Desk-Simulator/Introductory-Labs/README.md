# Case 01 -- Unrecognized Device Sign-In

![Status](https://img.shields.io/badge/Status-Completed-success) ![Severity](https://img.shields.io/badge/Initial_Severity-High-red) ![Classification](https://img.shields.io/badge/Closure-False_Positive-blue) ![Points](https://img.shields.io/badge/Points-15-success)

## 1. Incident Overview

This introductory Security Simulator lab involved investigating a successful authentication from an unfamiliar device to determine whether it represented account compromise or legitimate user activity.

  Field              Details
  ------------------ -----------------------------
  Case ID            ALT-7164
  Platform           Security Simulator
  Alert              New Device Sign-In
  Affected user      Carol White (`cwhite`)
  Alert date         December 21, 2026, 8:04 AM
  Source             Identity
  Initial severity   High
  Final closure      False Positive
  Simulator result   Correct closure; +15 points

## 2. Learning Objectives

-   Investigate suspicious authentication activity.
-   Compare current sign-ins with historical account behavior.
-   Evaluate multifactor authentication (MFA) evidence.
-   Verify activity directly with the affected user.
-   Select an evidence-based case closure code.

## 3. Initial Alert

A successful sign-in from a device never previously associated with the account triggered a high-severity alert. The simulator identified potential Initial Access through valid credentials. An unfamiliar device alone did not establish compromise.

## 4. Investigation Tools

  ---------------------------------------------------------------------------------------------------
  Tool                                Role
  ----------------------------------- ---------------------------------------------------------------
  Identity & Access                   Review authentication history, device and network information

  Alert Console                       Correlate sign-in and MFA events using `user=cwhite`

  Company Chat                        Verify new-device activity with the user

  Case Management                     Record findings and close the alert
  ---------------------------------------------------------------------------------------------------

## 5. Evidence Collected

  -------------------------------------------------------------------------------------------------------------------------
  Finding                                  Significance
  ---------------------------------------- --------------------------------------------------------------------------------
  Sign-in succeeded on the first attempt   No preceding failures reported; not proof of legitimacy alone

  MFA completed                            Supporting evidence, but accidental approval remains possible

  Previously recognized network address    The user's company laptop had used the same home connection a few days earlier

  New phone                                User confirmed obtaining a new phone over the weekend

  Work email setup                         User confirmed configuring work email and personally approving the prompt
  -------------------------------------------------------------------------------------------------------------------------

The technical findings above are supported by the simulator's final explanation. The raw authentication logs are not included in the supplied evidence.

## 6. Investigation Timeline

  -----------------------------------------------------------------------------------------------------------
  Time                                Event
  ----------------------------------- -----------------------------------------------------------------------
  Dec. 21, 8:04 AM                    New-device sign-in alert generated

  Dec. 21, 10:42 PM                   User contacted through Company Chat and confirmed legitimate activity

  Following verification              Case closed as False Positive; simulator awarded 15 points
  -----------------------------------------------------------------------------------------------------------

Times are as displayed by the simulator; the exact closure time and timezone were not supplied.

## 7. Technical Analysis

The investigation compared the new-device sign-in with the account's historical activity. Successful MFA and a familiar city were not sufficient by themselves to establish legitimacy. The previously used home network address, known company laptop history and direct user confirmation provided corroborating evidence.

The simulator's seven-step resolution guide included reviewing sign-in history, checking first-attempt success, verifying MFA, comparing network addresses, contacting the user, correlating the MFA approval in Alert Console and documenting the closure. The guide displayed 7/7; this is guide progress, not an independently verified investigation score.

## 8. Scope and Impact

The alert concerned one user account and a newly configured mobile device. The available findings supported legitimate activity rather than unauthorized access. No compromise was identified in the reviewed findings. Broader environment-wide impact was not independently assessed.

## 9. Response Actions

I contacted the affected user to verify the sign-in and closed the case after determining that the activity was legitimate. No account containment, password reset or session revocation was documented as necessary.

## 10. Final Classification

**False Positive** --- The detected activity was real but expected. The user had configured a new phone for work email and confirmed the authentication. No further security response was required based on the simulator's findings.

## 11. Case Closure and Analyst Note

### Original analyst note

> False Positive: User obtained a new device and completed MFA on it and was successful

### Improved analyst note (post-lab reflection)

Investigation of the unrecognized device sign-in for `cwhite` determined that the activity was legitimate. Authentication succeeded on the first attempt and MFA was completed. The source network address matched historical sign-in activity from the user's company laptop. The user confirmed through Company Chat that she recently obtained a new phone, configured work email and personally approved the MFA prompt. These findings support expected new-device activity. No evidence of account compromise was identified in the reviewed findings. Closed as False Positive; no further security response required.

## 12. MITRE ATT&CK Mapping

  -----------------------------------------------------------------------------------------------------------
  Field                               Mapping
  ----------------------------------- -----------------------------------------------------------------------
  Suspected tactic                    Initial Access (TA0001)

  Suspected technique                 [T1078 -- Valid Accounts](https://attack.mitre.org/techniques/T1078/)

  Confirmed attack                    No
  -----------------------------------------------------------------------------------------------------------

The mapping describes the initial detection hypothesis, not a confirmed adversary technique.

## 13. Simulator Feedback

-   Correctly closed as False Positive.
-   Awarded 15 points.
-   Alert Triage achievement progress: 1 of 5 correct closures.
-   Rookie rank; 35 points remaining to Bronze at the time of closure.

The simulator emphasized that a familiar city and MFA approval alone were insufficient. Historical use of the same home connection and direct user confirmation supported the final decision.

## 14. Mistakes and Areas for Improvement

No incorrect closure was reported. My original analyst note, however, omitted the first-attempt authentication success, historical network address, known laptop activity and explicit user confirmation. In future investigations I will document the evidence supporting the decision, not just the outcome. I will also capture relevant raw log entries and timestamps when available and distinguish verified findings from assumptions.

## 15. Lessons Learned

-   High alert severity does not automatically establish a high-severity incident.
-   Successful MFA does not independently rule out account compromise.
-   Historical authentication behavior provides useful context.
-   Technical evidence and user confirmation should corroborate each other.
-   Proportionate responses avoid unnecessary business disruption.

## 16. Skills Demonstrated

Alert triage, identity and access management, authentication analysis, behavioral baselining, user communication, evidence correlation, incident classification and technical documentation.

## Evidence

-   [Initial alert](Evidence/HIGH_ALERT_TICKET.webp)
-   [Simulator resolution guide](Evidence/HIGH_ALERT_STEPS.webp)
-   [User verification and original analyst note](Evidence/HIGH_ALERT_CLOSING.webp)
-   [Successful closure and feedback](Evidence/HIGH_ALERT_CLOSED.webp)

------------------------------------------------------------------------

*This report documents a simulated training exercise, not a production security incident. The improved analyst note is a retrospective revision, not the original submission.*
