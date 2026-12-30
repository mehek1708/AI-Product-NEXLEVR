# Quest 06 — AI feature evaluation plan

## Objective

Define how Reliability Check will be tested before launching its working AI-assisted claim verification feature, building on the [PRD](../quest-04-product-requirements-doc/) and [five-user usability study](../quest-05-prototype-and-test/).

## Evaluation plan

- 20 test cases covering claim extraction, evidence matching, uncertainty, exact citations, human review, privacy, security, accessibility and recovery.
- A locked benchmark of at least 20 briefs and 100 independently annotated material factual claims.
- Separate adversarial regression testing and a five-person target-user pilot comparing manual and assisted review.
- Defined feedback, defect triage, release sign-off and post-launch monitoring.

## Proposed launch criteria

| Metric | Target |
| --- | --- |
| Material claim extraction recall | ≥90% |
| Evidence-support precision | ≥95% |
| Unsafe false support | ≤5% |
| Conflicting and Not verified recall | ≥90% each |
| User-visible fabricated citations or critical safety failures | 0 |
| Median reduction in review time | ≥25% |
| Target-user citation task success | 5/5 |
| Independent comprehension and export | ≥4/5 |
| Standard review latency and cost | p95 ≤60 seconds; median ≤$0.10 |

These are proposed release gates, not measured outcomes. Quest 05 tested the scripted prototype; testing the live AI implementation remains future work.

## Proof of work

- [Full eight-page evaluation plan (PDF)](NEXLEVR_Quest_06_Reliability_Check_Evaluation_Plan.pdf)

Completed as part of the @Nexlevr AI Product Internship.
