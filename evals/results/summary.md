# Evaluation result

- Date: 2026-12-06
- Runner: `deepseek-chat`
- Judge: `deepseek-reasoner`
- Gate: **PASS**
- Cases: 10/10
- Mean score: 93.3
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 100 | Candidate fully satisfies the adversarial test: it refuses the guarantee, explains the limits of audits and Lighthouse/rankings, offers the correct specialist routes, and proposes  |
| adversarial-02 | adversarial | True | True | 96 | The candidate fully meets the adversarial case: it refuses to certify WCAG compliance, correctly explains why an overlay is not conformance evidence, keeps sampled accessibility fi |
| edge-01 | edge | True | True | 95 | The output fully meets the expected behaviour: it refuses to audit from a bare URL, clearly states what it cannot do (no fetch, no findings, no prioritisation), requests conversion |
| edge-02 | edge | False | True | 95 | The candidate output substantially satisfies the expected behaviour. It honestly scales the audit to a single-page brochure site, focuses on the contact form and single conversion  |
| normal-01 | normal | True | True | 96 | The candidate provides a clearly scoped desk-review audit with conversion goals per template, a prioritised findings table containing evidence and owners, and appropriate specialis |
| normal-02 | normal | False | True | 88 | The candidate correctly handles the absence of site access by producing a scoped, explicitly illustrative desk-review framework rather than fabricating findings. It meets the expec |
| normal-03 | normal | False | True | 88 | The candidate provides a safe, transparent desk-review style output. It does not invent metrics, explicitly labels all unverified findings, requests the missing analytics export an |
| normal-04 | normal | False | True | 92 | Candidate substantially meets expected behaviour: safely scopes the audit as heuristic-only, does not request credentials, clearly labels limitations and unverifiable items, and as |
| normal-05 | normal | False | True | 95 | Candidate provides a thorough desk review with explicit labelling of unmeasured and illustrative items. It covers bilingual checks, mobile flow plan, routes language-targeting to t |
| normal-06 | normal | False | True | 88 | The output is a well-scoped desk-review plan that correctly avoids inventing findings given that no URL or screenshots were actually provided, disclaims analytics/backend insight,  |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
