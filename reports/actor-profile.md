# Actor Profile: Scattered Spider

## Executive assessment

Scattered Spider is a threat cluster described in public reporting as relying heavily on identity-centric intrusion techniques and social engineering. The defensive significance for financial institutions is the potential for an attacker to obtain legitimate-looking access through compromised workforce identities, abuse account-recovery processes, and operate through trusted identity and cloud services.

This profile is a synthesis of public reporting, not an independent attribution. Naming conventions and cluster boundaries can vary between vendors and government sources. Treat the label as an analytic tracking term rather than proof that any particular event belongs to this actor.

## Financial-sector relevance

Financial institutions have several characteristics that make identity-focused intrusions especially consequential:

- Large workforces, contractors, outsourced support, and geographically distributed service desks.
- High-value identity platforms controlling access to email, endpoint management, cloud infrastructure, and business applications.
- Privileged workflows where a single account can affect customer data, payment operations, or security controls.
- Regulatory, operational, and reputational consequences when access-control processes are abused.

The central defensive question is not simply whether a login is unusual. It is whether a sequence of identity lifecycle events, authentication changes, endpoint activity, and privileged actions forms a coherent and unauthorized chain.

## Behaviors to investigate

Public reporting has associated this threat cluster with social engineering and identity abuse. Translate those broad observations into observable defensive questions:

| Behavior area | Defensive question | Useful telemetry |
|---|---|---|
| Account recovery / help desk | Was an account reset or recovery action followed by access inconsistent with the user's history? | ITSM audit, help-desk records, IdP audit |
| Authentication | Did a user authenticate from a new device, network, or context shortly after an account change? | IdP sign-in logs, MFA logs, VPN |
| MFA lifecycle | Were factors registered, removed, or changed unexpectedly? | IdP authentication-method audit |
| Privilege changes | Did the identity receive new roles or elevated permissions outside an approved change? | Directory audit, cloud IAM audit |
| Endpoint follow-on | Did suspicious identity activity precede unusual endpoint execution or remote administration? | EDR process, logon, network telemetry |
| Cloud administration | Did a user perform unusual control-plane actions after an anomalous sign-in? | Cloud audit logs, CSPM, SIEM |

## Analytic confidence

- **High confidence:** Identity and authentication telemetry are high-value sources for testing the behaviors described in public reporting.
- **Moderate confidence:** Correlating account-recovery, authentication-method changes, and subsequent privileged access is a useful hunt strategy; the precise sequence must be validated per environment.
- **Environment-dependent:** Specific indicators, infrastructure, tooling, and campaign details change over time and should be taken from current, attributable reporting rather than copied from stale IOC lists.

## What this profile does not claim

- It does not claim Scattered Spider is currently targeting a specific bank.
- It does not provide a current list of actor-controlled domains, IPs, or hashes.
- It does not equate a single MFA change or unfamiliar login with compromise.
- It does not assume that all vendors use identical actor names or attribution boundaries.

## Defensive priorities

1. Preserve audit trails for help-desk and identity lifecycle operations.
2. Alert on authentication-method changes followed by unusual sign-in or privilege activity.
3. Require strong verification for high-risk account recovery and privileged account changes.
4. Correlate IdP, endpoint, VPN, SaaS, and cloud audit events in a common timeline.
5. Ensure responders can rapidly revoke sessions, rotate credentials, and review registered authentication methods.
6. Exercise the response process with a tabletop scenario involving a suspected compromised workforce identity.

## References

See [Sources and Confidence](../intelligence/sources-and-confidence.md) for the source register and attribution caveats.
