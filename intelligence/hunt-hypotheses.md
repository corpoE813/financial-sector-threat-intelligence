# Hunt Hypotheses: Identity-Centric Intrusion

## Scope

These hypotheses translate publicly reported identity-focused intrusion patterns into defensive tests for a hypothetical financial institution. They are not claims that the actor used every sequence below in every campaign.

## H-01: Account recovery followed by anomalous authentication

**Hypothesis:** A workforce identity subject to an unusual password reset, account recovery, or help-desk intervention may subsequently authenticate from a new device, network, or location inconsistent with its baseline.

**Required telemetry**
- Help-desk / ITSM ticket and action audit.
- Identity-provider password reset and account recovery audit.
- Sign-in events with user, source IP, device, application, result, and authentication context.

**Analytic test**
Correlate account lifecycle events with successful sign-ins in a defined time window. Prioritize events with multiple independent anomalies rather than a single unfamiliar IP.

**Benign explanations**
New phone or laptop, travel, VPN egress changes, approved support activity, onboarding, or incident-response testing.

**Escalation evidence**
No matching approved ticket, user denial of the action, device not recognized, suspicious session activity, or subsequent privilege changes.

## H-02: Authentication-method change followed by privileged access

**Hypothesis:** An unexpected addition, removal, or modification of authentication methods followed by access to sensitive applications or privileged roles may indicate unauthorized control of an identity.

**Required telemetry**
- MFA / authentication-method registration audit.
- IdP sign-in logs.
- Directory and cloud role-assignment audit.

**Analytic test**
Identify authentication-method changes and correlate with later successful sign-ins, new device context, and privileged operations.

**Benign explanations**
User device replacement, planned MFA migration, help-desk-assisted enrollment, or approved administrator action.

**Escalation evidence**
No approved change, user disputes the change, unfamiliar sign-in context, or role assignment outside the change process.

## H-03: New privilege followed by unusual cloud control-plane activity

**Hypothesis:** A recently elevated identity performing sensitive cloud actions outside its normal role, time, or resource scope may represent abuse of newly acquired access.

**Required telemetry**
- Directory and cloud IAM role changes.
- Cloud control-plane audit events.
- IdP sign-in context and endpoint identity events.

**Analytic test**
Join role assignment and subsequent cloud actions by principal/user ID. Compare actions with peer-group baselines and approved change records.

**Benign explanations**
Approved maintenance, emergency access, deployment automation, or a role migration.

**Escalation evidence**
No change approval, unexpected principal, unusual resource scope, disabled logging, or activity from a device/session inconsistent with the account.

## H-04: Identity anomaly with endpoint follow-on

**Hypothesis:** A suspicious authentication sequence followed by unusual endpoint process, remote administration, or credential-access alerts may indicate an intrusion moving from identity access into endpoint activity.

**Required telemetry**
- IdP and VPN sign-in logs.
- EDR process, logon, network, and detection telemetry.
- Asset criticality and user-to-device mapping.

**Analytic test**
Build a time-ordered user and device timeline. Investigate whether the same identity/session context connects the identity event to the endpoint activity.

**Benign explanations**
IT support, software deployment, approved remote administration, and security testing.

**Escalation evidence**
Unapproved remote access, unexpected administrative tools, suspicious parent-child process relationships, or corroborating EDR detections.

## Prioritization

Prioritize a hypothesis when:
- The affected identity has privileged or sensitive access.
- Multiple independent data sources corroborate the sequence.
- The activity is inconsistent with the user's role and baseline.
- The activity lacks an approved business or change-management explanation.
- The organization cannot reliably determine whether the action was authorized.

## Hunt output

For every executed hunt, record:
1. Hunt ID and hypothesis.
2. Time range and data sources.
3. Query version and environment-specific field mappings.
4. Event volume and triage method.
5. Confirmed benign explanations.
6. Evidence supporting or refuting the hypothesis.
7. Detection and control gaps.
8. Owner, remediation, and retest date.

Do not record "no activity" as proof of absence unless source coverage, retention, parsing, and query logic have been validated.
