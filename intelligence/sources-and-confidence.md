# Sources and Confidence

## Source register

The following public sources are starting points for validating the actor profile and defensive hypotheses. Review the source itself before operational use; this repository does not reproduce every source detail.

1. **CISA – Cybersecurity Advisory AA23-320A**  
   [Scattered Spider](https://www.cisa.gov/news-events/cybersecurity-advisories/aa23-320a)  
   Government advisory describing the threat cluster and defensive mitigations. Use the advisory's own wording and date when citing specific behaviors.

2. **MITRE ATT&CK – Scattered Spider (G1015)**  
   [Group profile](https://attack.mitre.org/groups/G1015/)  
   Structured technique references. ATT&CK mappings are behavioral taxonomy, not proof that a technique occurred in a particular incident.

3. **MITRE ATT&CK – Enterprise Matrix**  
   [Enterprise matrix](https://attack.mitre.org/matrices/enterprise/)  
   Reference for validating technique identifiers, names, and platform applicability.

4. **CISA – StopRansomware resources**  
   [StopRansomware](https://www.cisa.gov/stopransomware)  
   General defensive guidance for ransomware readiness and response. Use actor-specific claims only where a source explicitly supports them.

## Source-handling rules

- Prefer government advisories, original incident reports, and first-party vendor research.
- Record publication date, last-updated date, and retrieval date when adding a new source.
- Preserve the source's confidence language; do not upgrade an assessment such as "may" or "likely" into certainty.
- Keep actor attribution separate from observed behavior.
- Avoid treating infrastructure or indicators from an old campaign as currently active.
- Do not publish indicators without provenance, context, first/last-seen dates where available, and confidence.
- If sources disagree on aliases or cluster boundaries, document the disagreement rather than forcing a single answer.

## Confidence model used in this project

| Rating | Meaning |
|---|---|
| High | Directly supported by a primary government advisory or multiple independent, credible sources. |
| Moderate | Supported by credible reporting, but scope, attribution, or sequence is not fully established. |
| Low | Plausible analytic hypothesis requiring corroboration; not presented as established actor behavior. |

## Analytic discipline

This project distinguishes three kinds of statements:

- **Reported:** A source explicitly describes the behavior.
- **Assessed:** The analyst interprets why the behavior matters to a financial institution.
- **Hypothesis:** A testable proposition that must be evaluated against telemetry.

A hunt hypothesis can be valuable even when it is not a confirmed actor-specific technique. Label it accordingly.

## Update log

- **2026-12-21:** Initial source register created. The CISA and MITRE links are included as foundational references. A fresh review of source revisions and newer reporting remains a validation task before operational use.
