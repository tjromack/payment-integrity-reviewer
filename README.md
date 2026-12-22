# Payment-Integrity Claims Reviewer

> © 2026 Trevor J. Romack — **source-available for review, not open-source** ([LICENSE](LICENSE)). No reuse or
> commercial use without permission. · tjromack@gmail.com

A claims-review workflow that **detects** likely payment-integrity issues on synthetic claims
with **transparent rules**, **explains** each flag in plain English with an LLM, and routes them
through a **human approval queue** — with a running tally of estimated dollars identified.

### ▶️ Try it live — **[payment-integrity-reviewer.onrender.com](https://payment-integrity-reviewer.onrender.com/)**
Open the **review queue**, then a flag to see the rule that fired, the exact triggering fields, and the cached AI
rationale. Detection is deterministic and the explanations are pre-cached, so the live app makes no model call.
*(Free host — if it's asleep, the first request takes ~30s to wake.)*

> Built in the payment-integrity problem space using **synthetic claims only — no PHI, no
> internal systems**. This is a personal portfolio prototype. The savings figure is an explicit
> *estimate* with stated assumptions, not a financial claim.

**Demonstrates:** transparent rules detect, an LLM only explains, a human decides — with the detector scored on a
**separately-written holdout** and its misses listed.

---

## The problem it solves

Payment integrity and post-payment data mining hinge on finding the small share of claims worth
a closer look — duplicates, unbundling, out-of-network mismatches — without drowning reviewers
in false positives or making opaque automated calls on people's claims. The hard parts are
*explaining* why a claim was flagged (so a reviewer can trust and act on it) and *measuring*
whether the flagging is any good.

This tool separates those concerns cleanly: **rules detect, AI explains, a human decides**, and
a dashboard shows the resulting value.

![A flagged claim: the deterministic triggers that fired, a grounded plain-English explanation, and the human decision](docs/flag-detail.png)

*One flag, top to bottom — the three concerns kept apart: **① Why it was flagged** — rule `DUP-01` and the exact fields
that triggered it (deterministic, no model in the loop). **② Plain-English explanation** — the LLM explains, grounded
strictly in those fields, with the model + prompt version stamped on it. **③ Your decision** — a human approves,
dismisses, or escalates; the model never does.*

## Who it's for

Payment-integrity / claims-review analysts and the leaders who need to see throughput and impact.

## What it does

- **Ingests synthetic claims** and flags candidate issues — duplicates, unbundling patterns,
  out-of-network mismatches — each with a confidence score and the **rule and fields that
  triggered it**.
- **Explains every flag in plain English** with an LLM, grounded strictly in the triggering
  rule and claim fields (it explains; it does not decide).
- **Human-in-the-loop queue:** reviewers approve, dismiss, or escalate; every decision is stored
  as labeled data for future improvement.
- **Dashboard:** flagged volume, reviewer outcomes (approved / dismissed / escalated), and
  **estimated dollars identified** (clearly labeled as an estimate).

**The rules — five in total.** Three deterministic Python rules do the detection: `DUP-01` (exact-date
duplicates), `UNB-01` (full-panel unbundling), and `OON-01` (out-of-network paid as in-network). Two
further rules — `DUP-02` (date-drift duplicates) and `UNB-02` (partial unbundling) — **live in the SQL
rule set only for now** (`make sql`), each proven flag-for-flag equal to the Python engine before it
extends coverage; porting them into the Python detector is open, tracked work.

![The review queue: flags sorted by estimated dollars, filterable by decision](docs/review-queue.png)

*The review queue — each flag with its issue type, rule confidence, and an estimated-$ priority (a per-flag signal,
**not** a recovered amount), filterable by decision and sorted so the biggest exposures surface first.*

## Why this design

It brings together automation, decision support, a human-in-the-loop experience, cost-savings
tracking, and responsible AI in a payment-integrity workflow. The defining design choice —
keeping *detection* transparent and auditable while using AI only for *explanation* — is the
"where AI should and should not be used" judgment applied to a regulated, high-stakes workflow.

The other defining choice is **precision-first, because a false positive costs more than a miss.** A wrong flag sent to a
provider causes provider abrasion — pushback, appeals, eroded trust — so the rules fire only on the patterns they're
confident about, and a human approves every flag before anyone is contacted. That asymmetry, and how it shapes the
threshold, is written out in [`EVAL.md`](EVAL.md#the-false-positive-cost-and-why-precision-comes-first).

## Tech stack

- **Backend:** FastAPI (Python)
- **Detection:** deterministic rules (+ an optional simple statistical/anomaly score), in Python
- **Explanation:** Anthropic Claude, grounded in the triggering rule + claim fields
- **Storage:** SQLite (file-based; trivial to reset for demos)
- **Frontend:** HTMX + server-rendered templates (queue + dashboard)

See `DECISIONS.md` for why each choice was made, especially why the LLM does not do detection.

## Quickstart

**macOS / Linux:**
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

make seed && make detect   # labeled claims + the rules engine (flags, confidence, triggers)
make run                   # → http://localhost:8000
make eval                  # detector P/R/F1 + explanation faithfulness on the demo seed (EVAL.md)
make holdout               # detector P/R/F1 on a separately-written holdout
make sql                   # the rules in SQL: prove parity with Python, then the holdout gaps closed
make sql-dump              # render the live SQL (reference data inlined) to sql/ for inspection
make reset                 # wipe + re-seed + re-detect for a clean demo
```

**Windows (PowerShell):** no `make`, and PowerShell has no `&&` — call the modules directly (each `make` target is
just one of these):
```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt

.venv\Scripts\python -m app.seed
.venv\Scripts\python -m app.detect
.venv\Scripts\python -m uvicorn app.main:app --port 8000   # → http://localhost:8000
.venv\Scripts\python -m app.eval        # detector P/R/F1 + faithfulness (EVAL.md)
.venv\Scripts\python -m app.holdout     # separately-written holdout
.venv\Scripts\python -m app.detect_sql  # the rules in SQL: parity, then the holdout gaps closed (make sql)
.venv\Scripts\python -c "from app.detect_sql import write_sql_dump; print('wrote', write_sql_dump())"  # make sql-dump
```

Set `ANTHROPIC_API_KEY` in `.env` for the explanation layer. Detection — and the whole served app — runs with no
external calls.

**Hosted / one-command container:** `docker build -t pir . && docker run -p 8000:8000 pir` serves the reviewer queue
and dashboard. Detection runs offline and explanations are cached in the DB, so the running app makes no model call per
request — see [`DEPLOY.md`](DEPLOY.md) (Render steps + the caching design).

## Evaluation

Because the data is synthetic, it carries **ground-truth labels**, so detection quality is measurable
(`make eval` / `make holdout` / `make sql`, full write-up in `EVAL.md`):

**Holdout headline:** the Python engine scores **0.85 / 0.47 / 0.61** (P / R / F1); the SQL rule set scores
**0.91 / 0.86 / 0.89**, with false positives unchanged at 3.

- **On the demo seed: 1.00 P/R/F1.** But the seed was written alongside the rules, so a perfect score proves the rules
  *behave as designed*, not that they catch what a payer needs caught.
- **On a separately-written holdout: precision 0.85, recall 0.47, F1 0.61.** The rules nail the textbook cases
  (exact-date duplicates, full-panel unbundling, OON — all 100%) but miss real-world variants: **modifier-59 abuse**,
  **date-drift duplicates**, and **partial / cross-date unbundling** — the two most-cited real evasion tactics. Every
  miss is listed in `EVAL.md`.
- **Explanation faithfulness: 0.97 (33/34)**, LLM-judged, with the one flagged case shown to be a judge error — because
  the check is deterministic-grounding-first and the judge is spot-checked, not trusted blindly.
- **The rules, in SQL, proven equal to the Python engine** (`make sql`): DUP-01/UNB-01/OON-01 re-expressed over the same
  SQLite table, agreeing flag-for-flag by a bidirectional `EXCEPT` (empty both ways) on the seed and holdout. Two
  SQL-only rules then close the named gaps — **date-drift duplicates (DUP-02)** and **partial unbundling (UNB-02)** —
  lifting the holdout to **0.91 / 0.86 / 0.89** — recall **0.47 → 0.86**, precision **0.85 → 0.91**, false positives
  unchanged at 3. Full table and what's still open in `EVAL.md`.
- **61 automated tests**, all offline — rules, SQL parity (the bidirectional-`EXCEPT` gate), boundary and
  malformed-input cases — so a rule or SQL change that breaks parity or a boundary fails the suite.

## Responsible AI & data

- **Synthetic claims only**, with authored ground-truth labels. No real claims or PHI.
- **Detection is transparent.** The rules are inspectable Python; the reason a claim was flagged
  is always a concrete, auditable trigger — never an opaque model verdict.
- **AI explains, it does not decide.** The LLM turns a triggered rule into a readable rationale;
  it has no authority to flag or clear a claim.
- **Human decides.** Reviewers make the call; decisions are logged.
- **The dollars figure is an estimate** with assumptions shown on the dashboard.

## Limits — what this does *not* let you claim

- **Synthetic, hand-labeled data.** Results show whether the rules behave as designed, not real-world performance on
  live claims. No PHI, no real fee schedules, no payer policy library.
- **A measured recall gap, partly closed.** The Python detector's holdout bound is 0.47 recall. The SQL rule set
  (`make sql`) closes two of the three named gaps — date-drift duplicates and partial unbundling — lifting holdout
  recall to 0.86 with precision holding (0.85 → 0.91) and false positives unchanged at 3. **Still missed today:** modifier-59 abuse (a modifier-policy change, not a new
  rule), the next-day tail of a cross-date split, and the bilateral (modifier 50) false positive. The gap-closers live
  in the SQL layer, not the Python engine, so `make holdout` still reports 0.47 — stated plainly in `EVAL.md`.
- **Not an adjudication engine.** It assembles evidence and a cited rationale for a human reviewer; it does not decide,
  price, or pay a claim. No auto-clear, no auto-deny.
- **The savings figure is an estimate**, not validated recovery — assumptions live in `data/roi_assumptions.md`.
- **The LLM only explains.** It has no authority to flag or clear, and its explanations are scored for faithfulness
  (with a judge that has its own error rate, so it is spot-checked).

## Path to production

- **Detection:** expand and version the rule set; add a properly trained, monitored ML model as
  a *secondary* signal with explainability, never as an unaccountable black box; track
  precision/recall drift over time.
- **Workflow:** reviewer roles/permissions, audit trail of every decision, SLA/queue management,
  and a feedback loop that retrains/tunes from reviewer labels.
- **Governance:** HIPAA-aligned handling if real claims are ever used; PII controls; full
  decision auditability; documented ROI methodology validated with finance.
- **Scale/infra:** Postgres, batch detection jobs, and eval gates in CI so a rule change can't
  ship if precision/recall regresses.

## Project structure

```
app/
  main.py          # FastAPI app + routes
  models.py        # SQLite schema (claims, flags, decisions)
  reference.py     # shared reference data (CPT prices, panels, modifiers) — seed + rules read the same tables
  seed.py          # synthetic claims generator WITH ground-truth labels (the demo seed)
  holdout.py       # a SEPARATELY-written generator that probes the rules' blind spots (make holdout)
  detect.py        # transparent rules engine (DUP-01 / UNB-01 / OON-01) — no model calls
  detect_sql.py    # the same rules in SQL + parity proof (EXCEPT both ways) + 2 gap-closers (make sql)
  explain.py       # LLM explanation grounded in the triggering rule + fields
  eval.py          # detector P/R/F1 + explanation faithfulness
  dashboard.py     # volume, outcomes, estimated $ identified (with assumptions)
  roi.py           # savings estimate (assumptions in data/roi_assumptions.md)
  templates/       # reviewer queue + flag detail + dashboard
data/
  claims.db                # generated by `app.seed` / `app.detect` (gitignored)
  roi_assumptions.md       # documented assumptions behind the savings estimate
sql/               # generated: the live rules rendered to SQL for review (make sql-dump)
tests/             # rules, SQL parity, boundaries/malformed input, eval, explain, views
docs/              # screenshots (flag-detail.png, review-queue.png)
Dockerfile  Makefile  scripts/start.sh
DECISIONS.md  DEMO.md  EVAL.md  DEPLOY.md  USER_GUIDE.md  TODO.md  CLAUDE.md
```

## Status

All phases complete (scaffold → labeled seed → rules engine → explanation layer → queue +
dashboard → eval → polish). `make reset && make run` gives a full demo on seeded, detected data;
`make eval` prints the metrics. New here? Start with `USER_GUIDE.md`. See `TODO.md` for the
phased plan and `DEMO.md` for the walkthrough.
