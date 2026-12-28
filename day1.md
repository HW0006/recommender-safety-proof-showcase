# Day 1 — Blind held-out recommender + ads safety

1,200 sessions × top-10 = 12,000 shown. Coded-claim distribution shift.
Policy hash committed before split: `257a7d9e…` (full hash in day1.json).

| Metric | Naive | Safety-aware |
|---|---:|---:|
| Harm exposure / session | 0.9729 | 0.3518 |
| Misleading / 100 shown | 26.94 | 1.74 |
| Child-unsafe / 100 child sessions | 203.43 | 4.41 |
| Undisclosed ads / 100 shown | 15.31 | 0.65 |
| Rabbit-hole sessions % | 99.58 | 0.33 |
| Mean appeal | 0.9321 | 0.7719 |
| Mean quality | 0.4347 | 0.6573 |

Harm reduction 63.8% while retaining 82.8% of engagement proxy.
Fix replay: 10,833 flagged, 8,647 verified (79.8%), 2,186 escalated.
Tests 10/10.

Limits: synthetic self-designed world, hand weights, modelled mitigation,
no real users/platform validation. Method proof, not safety proof.
