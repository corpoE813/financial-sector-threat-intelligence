# Detection Gap Assessment

## Objective

Assess whether the institution can detect and investigate identity-centric intrusion behavior. This is a control and telemetry review template; no actual bank environment has been assessed.

## Coverage matrix

| Control / telemetry | Why it matters | Validation question | Priority |
|---|---|---|---|
| IdP sign-in logs | Establishes authentication context | Are user, source, device, app, result, and MFA details retained? | Critical |
| MFA method audit | Detects unexpected factor lifecycle changes | Are add/remove/reset events captured with actor and target? | Critical |
| Help-desk / ITSM audit | Adds business-process context | Can identity resets be tied to verified tickets and agents? | High |
| Directory audit | Identifies group and role changes | Are privileged changes logged and attributable? | Critical |
| Cloud control-plane audit | Shows actions after identity access | Are administrative API operations centralized and searchable? | High |
| EDR process / logon telemetry | Correlates identity activity with endpoint behavior | Can analysts pivot from user to device and process timeline? | High |
| VPN / proxy telemetry | Adds network and session context | Are source addresses and session identifiers normalized? | Medium |
| Asset and identity inventory | Establishes business criticality | Can the team identify privileged users and critical systems? | High |

## Common failure modes to test

1. Identity audit events are not ingested or are retained for too short a period.
2. Authentication-method changes are logged but not alertable.
3. Help-desk records cannot be correlated to identity-provider events.
4. Privileged role changes lack approval context.
5. User identifiers differ across IdP, EDR, VPN, and cloud sources.
6. Cloud audit logging is incomplete or excluded from the central SIEM.
7. Detection logic relies on static IP reputation rather than behavior and context.
8. Alert ownership and remediation SLAs are undefined.

## Recommended detection opportunities

- Alert on high-risk authentication-method changes, with risk scoring based on user privilege and subsequent sign-in context.
- Correlate account recovery with new device, unusual location, and sensitive application access.
- Detect privileged role assignments outside approved change windows.
- Identify first-seen endpoint associations for privileged identities.
- Correlate identity anomalies with endpoint detections and cloud control-plane activity.
- Alert when audit logging is disabled, altered, or stops unexpectedly.

## Measurement

Track:
- Percentage of workforce and privileged identities covered by required audit sources.
- Event ingestion latency and retention.
- Percentage of identity lifecycle events attributable to a human actor and approved ticket.
- Detection precision and false-positive rate after analyst validation.
- Mean time from suspicious identity event to triage.
- Percentage of confirmed gaps with an assigned owner and completed retest.

Do not use raw alert volume as a proxy for program effectiveness. Measure whether hunts improve visibility, produce validated findings, and drive remediation.

## Retest standard

A gap is not closed merely because a detection rule was created. Retest with an authorized benign test or synthetic event, verify end-to-end ingestion and alert routing, document expected versus actual behavior, and assign an owner for any remaining issue.
