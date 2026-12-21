# CrowdStrike Falcon Hunt Guide

## Purpose

Use Falcon endpoint and identity-related telemetry (where licensed and configured) to determine whether suspicious identity activity is followed by endpoint behavior that warrants investigation.

This is a workflow guide, not a claim that every Falcon tenant exposes the same event types or fields. Confirm product modules, event availability, retention, and query syntax in the tenant before execution.

## Investigation sequence

### 1. Establish the identity event

Start with the identity provider or directory audit record:
- User and immutable identity identifier.
- Event type and result.
- Initiating actor and affected account.
- Source IP, device, application, and session context.
- Authentication-method or password lifecycle changes.
- Related help-desk ticket or approved change.

Preserve the original event and its event identifier.

### 2. Pivot to endpoint context

Search Falcon telemetry for:
- Logons associated with the affected user.
- New or unusual endpoint associations.
- Process execution around the identity event.
- Unexpected remote administration or scripting activity.
- Credential-access or defense-evasion detections.
- New persistence mechanisms or security-control changes.
- Outbound connections inconsistent with the endpoint's normal role.

Use the actual Falcon event search and query capabilities available in your subscription. Avoid assuming that an identity-provider event is directly searchable in Falcon unless the integration is configured.

### 3. Build a correlated timeline

Normalize timestamps to UTC and record:
- Identity event time.
- First subsequent sign-in.
- Endpoint logon and process events.
- Privilege or group changes.
- Cloud control-plane activity.
- Any detection, containment, or remediation action.

Correlate on immutable user identifiers and device IDs where possible. Usernames alone can be renamed, reused, or represented differently across products.

### 4. Validate benign explanations

Before escalating, check:
- Approved ITSM ticket and change record.
- Device replacement or enrollment workflow.
- Administrator maintenance window.
- Software deployment or remote support activity.
- Travel, VPN, proxy, and corporate egress changes.
- Security testing or incident-response activity.

### 5. Escalation criteria

Escalate when multiple independent signals align, especially:
- User denies the account change or sign-in.
- No approved workflow supports the action.
- Identity activity is followed by suspicious endpoint behavior.
- Privileged access is added or used unexpectedly.
- Logging or security controls are altered without authorization.

## Evidence handling

Capture query text, time range, host ID, user ID, event IDs, detection references, and analyst notes. Preserve evidence according to the organization's incident-response and legal-hold requirements. Do not place customer data, secrets, tokens, or personal information in this public repository.

## Outcome categories

- **Confirmed malicious:** Evidence establishes unauthorized activity.
- **Likely malicious:** Multiple corroborating signals, but a key fact remains unresolved.
- **Benign positive:** Search matched legitimate activity with a validated explanation.
- **Inconclusive:** Data quality, retention, or context prevents a defensible conclusion.
- **No relevant activity observed:** No match in the available and validated telemetry; not proof of absence.

## Deliverable

The final hunt report should include an executive summary, scope, data coverage, methodology, evidence, ATT&CK mapping where supported, limitations, remediation owner, and retest criteria.
