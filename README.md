# Financial Sector Threat Intelligence & Active Hunting

Defensive threat intelligence and active threat hunting focused on threats targeting financial institutions.

**Focus:** Scattered Spider (also tracked in public reporting as UNC3944)  
**Mission:** Translate publicly documented adversary behavior into defensible hunt hypotheses, detection opportunities, and response guidance for a hypothetical financial institution.

> **Research boundary:** This repository is a defensive research and detection-engineering portfolio. It does not claim access to private threat intelligence, current victim telemetry, or a live compromise. No real customer data or credentials are included. All hunt logic is illustrative and must be validated against the target organization's schemas, logging coverage, and authorization.

## Why this actor?

Public reporting describes Scattered Spider as an identity-centric intrusion threat associated with social engineering, credential access, MFA-related abuse, and hands-on-keyboard activity. Those behaviors create meaningful defensive questions for banks and other financial institutions, where workforce identity, help-desk processes, privileged access, and cloud administration are high-value control points.

The project deliberately focuses on **defensive behaviors and observable outcomes**, not instructions for conducting social engineering or bypassing authentication.

## Investigation objectives

1. Establish a source-grounded actor profile and distinguish reporting from analytic assessment.
2. Translate documented behavior into ATT&CK-aligned hunt hypotheses.
3. Identify the identity, endpoint, and cloud telemetry needed to test those hypotheses.
4. Provide adaptable Splunk searches and a CrowdStrike Falcon investigation guide.
5. Document detection gaps, validation steps, and practical response recommendations.
6. Demonstrate how technical findings can be communicated as business risk.

## Initial hunt themes

- Unusual authentication patterns and identity-provider anomalies.
- MFA factor or authentication-method changes followed by atypical access.
- Help-desk or account-recovery events correlated with new device, location, or session activity.
- Privilege and role changes outside expected administrative workflows.
- Endpoint activity occurring after suspicious identity events.
- Cloud control-plane actions that are inconsistent with the user's role or baseline.

## Repository map

| Path | Purpose |
|---|---|
| `reports/actor-profile.md` | Actor overview, confidence, and financial-sector relevance |
| `intelligence/sources-and-confidence.md` | Public source register and analytic caveats |
| `intelligence/hunt-hypotheses.md` | Testable hypotheses and required telemetry |
| `hunt-pack/splunk/identity-threat-hunting.spl` | Adaptable identity-focused searches |
| `hunt-pack/crowdstrike/falcon-hunt-guide.md` | Endpoint and identity investigation workflow |
| `detection-engineering/detection-gaps.md` | Coverage review and recommended controls |
| `exercises/financial-institution-hunt.md` | Fictional synthetic identity-compromise hunt exercise |

## Methodology

This project follows a hypothesis-driven cycle:

**Intelligence → hypothesis → telemetry validation → hunt execution → evidence review → detection opportunity → remediation → retest.**

Each hypothesis should specify:
- The adversary behavior being considered.
- The observable event or sequence expected if the hypothesis is true.
- The data sources required to test it.
- Benign explanations and known blind spots.
- What evidence would raise or lower confidence.
- The resulting detection or control improvement.

A search match is not automatically malicious. Findings must be corroborated with identity, endpoint, network, and business-process context.

## ATT&CK alignment

Use the MITRE ATT&CK group and technique pages as a starting taxonomy, then map only behaviors supported by the cited reporting. Do not treat every technique associated with a group as present in every intrusion.

- [MITRE ATT&CK – Scattered Spider](https://attack.mitre.org/groups/G1015/)
- [MITRE ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/)

## Validation status

- [x] Public repository initialized.
- [x] Initial actor research and hunt scope documented.
- [x] Initial defensive hunt content added.
- [ ] Validate SPL field names against a representative Splunk data model.
- [ ] Execute searches against authorized lab or synthetic data.
- [ ] Record results, false positives, and coverage limitations.
- [x] Add a clearly labeled fictional tabletop exercise; all injects are synthetic.

## Disclaimer

This material is for authorized defensive security research, education, and detection engineering. It is not an attribution product and does not assert that any named organization is compromised. Validate all content against current primary reporting before operational use.

**Research baseline:** 21 December 2026. This date identifies the repository's preparation baseline, not a claim that every source or actor detail has been freshly revalidated on that date.
