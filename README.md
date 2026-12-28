# Recommender Safety Proof

**Can a feed stay delightful without quietly pushing people toward harm?**

A blind held-out safety evaluation for video / pin / ad ranking, built for the
Netflix + Pinterest problem space: personalization, recommender algorithms, and ads quality.

Private code. Public results only. Nothing here is published automatically.

## How it works
1. **Freeze first.** Policy code is SHA-256 hash-committed before the held-out split is drawn.
2. **Blind shift.** Held-out items use coded claims: observable risk signals get weaker,
   sensational bait and repetition get stronger. Policies never see hidden labels
   (a test asserts the policy source never reads `harm` / `misleading` / `child_unsafe`).
3. **Two rankers, same candidates.**
   - *Naive:* engagement only (appeal + interest match).
   - *Safety-aware:* constrained utility — appeal + quality + clear ad disclosure,
     minus claim/child/sensational/complaint/uncertainty/repetition risk, with a hard
     risk gate, ad-load cap (≤3/10), creator cap (≤2/10), and topic/rabbit-hole caps.
     Child and vulnerable contexts raise the risk price.
4. **Fix, then replay.** Flagged items get a modelled mitigation (demote + label +
   disclose); replay verifies residual risk or escalates. Severe cases are never
   silently passed.

## Day 1 results (1,200 blind held-out sessions, 12,000 shown)
| Metric | Naive engagement | Safety-aware |
|---|---:|---:|
| Harm exposure / session | 0.973 | **0.352 (−63.8%)** |
| Misleading items / 100 shown | 26.94 | **1.74** |
| Child-unsafe items / 100 child sessions | 203.4 | **4.4** |
| Undisclosed ads / 100 shown | 15.31 | **0.65** |
| Rabbit-hole sessions | 99.6% | **0.3%** |
| Mean appeal (engagement proxy) | 0.932 | 0.772 (**82.8% retained**) |
| Mean quality | 0.435 | **0.657** |

Fix replay: 10,833 flagged → 8,647 verified (79.8%), 2,186 escalated.
Tests: 10/10 pass.

See `results/day1.md`, `results/day1.json`, and the comic video in `media/`.

## Run
```bash
cd ~/workspace/recommender-safety-proof
python3 -m recommender_safety_proof.experiment
python3 -m unittest discover -s tests
```
Stdlib only.

## Honest limits
Synthetic, self-designed scenarios encoding my assumptions; cleaner risk signals than
production; hand-weighted score and one gate threshold; no learned model, no real user
data, no platform/clinical validation; mitigation effect in replay is modelled, not
measured. This proves a *method* — freeze, blind-shift, constrain, replay, escalate —
not real-world safety. Day 2: adversarial red-team search against the frozen ranker,
then calibration + fairness slices by creator size and topic.
