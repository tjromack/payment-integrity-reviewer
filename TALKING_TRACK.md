# Talking Track — Payment-Integrity Claims Reviewer

> Your study reference for speaking on this project. Stage in the portfolio arc: **AUGMENT** (flag
> problems and explain them, but keep AI on a tight leash). This project draws the sharpest line in
> the portfolio about what AI is and isn't allowed to do.

## ⚡ At a glance

- **Pitch:** Flags claims issues (duplicates, unbundling, out-of-network) with auditable rules, has AI
  explain each in plain English, and routes every one to a human.
- **Architecture:** A deterministic rules engine detects (DUP-01 / UNB-01 / OON-01 with rule ID +
  triggering fields); a constrained LLM explains only; reviewers approve/dismiss/escalate (append-only).
- **Signature decision:** Rules detect, AI explains, human decides — the LLM gets *zero authority*
  over what's flagged.
- **Eval story:** Detection precision/recall/F1 by issue type + near-miss rejection (17/17), and
  explanation faithfulness of 0.97 (deterministic check + LLM-as-judge).

---

## The 60-second pitch

**Business framing:**
"This spots likely payment-integrity issues on claims — duplicates, unbundling, out-of-network
mismatches — explains each one in plain English, routes it to a reviewer, and tracks the dollars
identified. The discipline that makes it defensible: the *detection* is transparent rules you can
audit, AI *only* writes the explanation, and a human makes every decision. Nothing about why a claim
was flagged is a black box."

**Technical framing:**
"Three concerns deliberately separated. A deterministic Python rules engine detects — DUP-01,
UNB-01, OON-01 — each flag carrying its rule ID, the exact triggering fields, and a rule-derived
confidence. Claude explains, grounded strictly in that rule and those fields, and is *forbidden* from
inventing reasons, recommending an outcome, or deciding to flag or clear. Reviewers approve, dismiss,
or escalate, stored append-only as labels — which doubles as a future training signal."

---

## Architecture (rules detect · AI explains · human decides)

```
synthetic labeled claims ──▶ RULES detect (DUP-01 / UNB-01 / OON-01)
                                   │  flag = rule ID + triggering fields + confidence
                                   ▼
                             AI explains (grounded in rule+fields ONLY; prompt versioned)
                                   │
                                   ▼
                             reviewer queue ──▶ approve / dismiss / escalate (append-only labels)
                                   │
                                   ▼
                             dashboard: volume, outcomes, ROI (Identified vs Confirmed)
```

- `app/detect.py` — the three transparent rules. Plain Python you can read and reason about.
- `app/explain.py` — the constrained LLM layer; records model id + prompt version (`explain-v2`) on
  every explanation so each is reproducible.
- `app/reference.py` — CPT prices, unbundling panel definitions, distinct-service modifiers.
- `app/roi.py` — the estimated-dollars math; assumptions documented in `data/roi_assumptions.md`.
- `app/eval.py` — detector metrics + explanation faithfulness (below).
- Tables: `claim`, `flag`, `decision` (append-only).

---

## The eval story (prove detection AND explanations)

Because the seed data carries ground-truth labels, you can measure both halves:

1. **Detection on the demo seed** — precision / recall / F1 = 1.00 by issue type, with the near-miss
   check (issue-like-but-legitimate claims correctly NOT flagged — 17/17). That seed was written
   alongside the rules, so 1.00 measures that they behave as designed.
2. **Detection on a separately-written holdout** — the Python engine scores precision 0.85, recall 0.47,
   F1 0.61. The holdout probes what the rules were not tuned on (modifier-59 abuse, date-drift duplicates,
   partial and cross-date unbundling); it measures coverage, and every miss is listed with the fix
   direction. The same rules re-expressed in SQL (`make sql`) then close two of those gaps — date-drift
   (DUP-02) and partial unbundling (UNB-02) — lifting the holdout to 0.91 / 0.86 / 0.89, false positives
   unchanged at 3.
3. **Explanation faithfulness — 0.97** — a two-layer check: a deterministic keyword/field match
   *plus* an LLM-as-judge with a versioned rubric (`faithful-judge-v1`) for "no invented reasons."
   Both must pass.

---

## The signature decision

**Rules detect (auditable), AI explains (constrained), human decides.** (DECISIONS 002.) In regulated
claims work, *why* a claim was flagged must be auditable — an LLM verdict is opaque and
non-deterministic, so the LLM is given **zero authority** over detection or ranking. It only does
what it's genuinely good at: readable natural language.

---

## The measured recall gap

- **The demo seed scores 1.00 because it is rule-aligned by construction; the Python engine scores 0.47
  recall on the holdout.** That gap is the real measurement: the three Python rules catch the textbook
  cases and miss the real-world variants. Two of those gaps are now closed in the SQL rule set —
  date-drift duplicates (DUP-02) and partial unbundling (UNB-02) — lifting holdout recall **0.47 → 0.86**
  with no new false positive. Modifier-59 abuse (a modifier-policy change), the next-day tail of a
  cross-date split, and the bilateral (mod-50) false positive remain, and are the stated fix direction
  in `EVAL.md`.
- The **ROI number is an estimate**, not recovered dollars — which is why it's labeled "dollars
  *identified*," split from "Confirmed," with adjustable assumptions surfaced on the dashboard.

---

## Other things worth mentioning

- **The rules, concretely:** DUP-01 = duplicate claim lines; UNB-01 = unbundling (billing a
  panel's components separately to inflate payment); OON-01 = out-of-network mismatch — the three
  Python rules. Two more live in the SQL rule set only (`make sql`): DUP-02 (date-drift duplicates)
  and UNB-02 (partial unbundling).
- **ROI assumptions are documented and adjustable** (duplicate 100%, unbundling gap calc, OON 35%
  delta) — the method is on the dashboard, not buried.
- **The human loop builds the dataset:** every approve/dismiss/escalate is a stored label, so the
  workflow generates the labeled data a future ML secondary signal would need.
- **Graceful degradation:** detection works with no API key; explanations are skipped and reported,
  fillable later with `make explain`.

---

## The one-liner to remember

> **"Rules detect, AI explains, a human decides — the AI never gets authority over what's flagged,
> only over how it's described."**
