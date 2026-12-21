# Tabletop Hunt Exercise: Northstar Financial Group

**Fictional scenario — all entities, events, and evidence below are synthetic.** This exercise does not represent a real victim, incident, or verified Scattered Spider operation.

## Scenario

Northstar Financial Group is a fictional regional financial institution. The security team receives a report that an employee account may have been recovered through an unusual support interaction. Shortly afterward, the identity provider records a successful sign-in from a device not previously associated with the employee.

## Objectives

- Validate identity, help-desk, endpoint, and cloud log availability.
- Test the hypotheses in `../intelligence/hunt-hypotheses.md`.
- Correlate events to a common user, device, and session.
- Practice evidence-based escalation and executive communication.
- Identify detection and process improvements.

## Injects

### 1 — Account recovery

A synthetic help-desk record shows an account recovery request with incomplete verification notes.

**Discuss:** Which fields validate the recovery? Can the ticket be correlated with directory and IdP events? Who owns account-holder verification?

### 2 — New-device sign-in

A successful sign-in is recorded from a device not previously seen for the account.

**Discuss:** Is the device managed and compliant? Is the source network expected? Are there concurrent sessions? Does conditional access provide useful risk context?

### 3 — Authentication-method change

An authentication method is added or re-registered shortly before the new-device sign-in.

**Discuss:** Was the change approved? Who initiated it? Is there an independent record of verification?

### 4 — Privileged activity

A synthetic audit event shows an attempted privileged role assignment.

**Discuss:** Did it succeed? Is the actor authorized? Is there an approved change record? What downstream activity followed?

### 5 — Endpoint correlation

Falcon telemetry shows unusual remote administration or script activity on an endpoint associated with the account.

**Discuss:** Does the process tree support or weaken the compromise hypothesis? Is IT support or approved automation a plausible explanation? Are other endpoints or accounts affected?

## Analyst worksheet

| Field | Exercise response |
|---|---|
| Hypothesis | |
| Scope and time window | |
| Data sources queried | |
| Synthetic evidence observed | |
| Benign explanations considered | |
| Evidence gaps | |
| Confidence | |
| Escalation decision | |
| Recommended control / detection | |
| Owner and retest date | |

## Expected outputs

1. A timeline linking or separating the injected events.
2. An assessment distinguishing evidence from assumptions.
3. A list of telemetry and process gaps.
4. Prioritized detection and control recommendations.
5. An executive summary describing business exposure, confidence, and next actions.

## Scoring rubric

- **Strong:** Correlates events across sources, validates benign explanations, identifies missing telemetry, and communicates confidence and business impact accurately.
- **Developing:** Finds individual anomalies but does not establish a defensible sequence or validate process context.
- **Needs improvement:** Treats a single alert as proof, omits evidence handling, or attributes activity without support.

## Debrief

The objective is not to “confirm the actor.” It is to determine whether the observed behaviors warrant incident response, identify missing evidence, and improve the institution's ability to detect and contain identity compromise.
