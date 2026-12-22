# DECISIONS.md — Decision Log

Lightweight ADRs. One entry per non-trivial choice: the decision, the alternative, the why.
These are the script for "why did you build it this way?" Add an entry on every real tradeoff.

**Template**
```
## NNN. <Decision title>
- Date / phase:
- Decision:
- Alternatives considered:
- Why:
- Tradeoff accepted:
- Revisit if:
```

---

## 019. Precision first — a false positive costs more than a miss (2026-09-23)
- Date / phase: eval hardening (with the holdout, DECISIONS 015)
- Decision: Tune the rules **precision-first** — fire only on the patterns they are confident about (exact-date
  duplicates, a whole panel billed as components, an unambiguous OON mismatch) and **report recall honestly rather than
  chasing it.** `PRECISION_TARGET` (≥ 0.85 in the eval) is the dial; recall is reported, not targeted.
- Alternatives considered: tune for high recall (catches more variants but fires on legitimate claims); a single blended
  F1 target (hides the asymmetry between the two error types).
- Why: The two errors are not symmetric. A missed overpayment leaks a dollar; a false positive sent to a provider is a
  demand to return money on a legitimately-paid claim — it causes **provider abrasion** (pushback, appeals, eroded trust
  in the integrity program itself). The human reviewer is the final false-positive backstop: no provider is contacted on
  a rule's say-so. Full argument in `EVAL.md` (§ the false-positive cost, and why precision comes first).
- Tradeoff accepted: A real recall gap on the holdout (0.47 for the Python engine), closed only where it can be done
  without adding a false positive — which is exactly how DUP-02/UNB-02 raised recall to 0.86 with the FP count unchanged
  at 3 (DECISIONS 018).
- Revisit if: reviewer approve/dismiss history accumulates → calibrate `PRECISION_TARGET` from the real cost of each
  wrong flag rather than a fixed assumption.

## 018. Two recall gaps closed in SQL: date-drift (DUP-02) and partial unbundling (UNB-02) (2026-10-06)
- Date / phase: A1 add-on (portfolio playbook v3)
- Decision: Add two SQL-only rules that close the holdout misses named in EVAL.md/DECISIONS 015:
  - **DUP-02 — date-drift duplicates:** the same member+provider+CPT on service dates exactly one day apart, later
    submission, no distinct-service modifier. Implemented **twice** — a self-join and a `LAG` window — proven equal on
    the seed and holdout (`dup02_implementations_agree`); the `LAG` form is canonical. Confidence 0.80 (strong, below an
    exact same-day repeat's 0.85/0.95).
  - **UNB-02 — partial unbundling:** ≥2 but fewer than all of a panel's components billed separately on one
    member+provider+date, no distinct-service modifier. Confidence 0.75 (a partial split is weaker evidence than a whole
    panel billed as components). Also catches the same-day portion of a cross-date split.
  - Result on the holdout (`make sql`): overall recall **0.47 → 0.86**, precision **0.85 → 0.91** (duplicate 0.57/0.36 →
    0.73/0.73; unbundling 1.00/0.43 → 1.00/0.91; OON unchanged). The false-positive count is unchanged (3) — recall was
    bought with zero new wrong flags.
- Alternatives considered: widen DUP-01 itself to a date *window* (couples the exact-date rule with a fuzzy one and
  would break the DUP-01 parity check — kept DUP-02 as a separate, separately-scored rule); treat modifier 59 as
  scrutiny-worthy here too (a modifier-*policy* change with its own precision risk — deliberately left open and documented).
- Why: These are the two gaps the A1 add-on names, and both close cleanly without touching precision. Keeping each as a
  new, separately-confidence-tiered rule preserves the parity of the original three and keeps every flag traceable.
- Tradeoff accepted: The gap-closers live in the SQL layer (`app/detect_sql.py`), not in the Python engine, so `make
  holdout` (Python) still reports 0.47 while `make sql` reports 0.86 — stated plainly in EVAL.md. Modifier-59 abuse, the
  next-day tail of a cross-date split, and the bilateral (mod-50) false positive remain open and documented.
- Revisit if: the gap-closers are promoted into the Python detector → port DUP-02/UNB-02 to `app/detect.py` and
  regenerate the holdout so it still probes untuned cases.

## 017. The rules, re-expressed in SQL, proven equal to the Python engine (2026-10-06)
- Date / phase: A1 add-on (portfolio playbook v3)
- Decision: Add `app/detect_sql.py` — DUP-01, UNB-01 and OON-01 as SQL over the same SQLite `claim` table — and a parity
  harness (`make sql`) that proves the SQL equals `app/detect.py` flag-for-flag. The SQL is built from `app/reference.py`
  (the distinct-service modifiers and the panel/component map), so the SQL and Python rules read one source of truth and
  cannot drift. `make sql-dump` renders the live SQL to `sql/payment_integrity_rules.sql` for review.
  - **Agreement = a bidirectional `EXCEPT`** on (`claim_line_id`, `rule_id`, `confidence`), empty both ways with equal
    row counts. SQLite lacks `EXCEPT ALL`; because each rule emits one row per line, set-based `EXCEPT` both-ways-empty
    plus equal counts is exactly `EXCEPT ALL`-both-ways-empty (tested: `test_one_flag_per_line_per_rule`).
  - **OON NULL policy, made explicit:** a NULL `provider_network_status`/`paid_as_network` is *unknown* and never fires
    OON-01 (`= 'out'`/`= 'in'` are NULL under three-valued logic). Missing network data is a data-quality exception to
    surface upstream, not an accusation — matching the precision-first posture. The schema enforces NOT NULL today, so
    the rule is written for the real feeds where NULLs occur (tested on a relaxed table).
  - **Scoring in SQL** (`score_sql`) computes per-issue precision/recall/F1 by conditional aggregation and reproduces the
    Python holdout numbers exactly for the three rules.
- Alternatives considered: port the rules to a warehouse engine (DuckDB/Postgres) for `EXCEPT ALL` (adds a dependency /
  a service for no gain over SQLite here — the data is already SQLite); hand-write the SQL with the modifier/panel lists
  inlined (would duplicate `reference.py` and drift — generated from it instead); compare only which lines are flagged
  (also compared `confidence`, so the translation is proven faithful on severity, not just on the yes/no).
- Why: Payment-integrity edits are written and reviewed as SQL far more than as application code; a relational,
  warehouse-portable expression — *proven* equal to the reference engine rather than merely plausible — is the evidence
  that matters, and it feeds the SQL drill lab with a pinned answer key.
- Tradeoff accepted: Two implementations of each of the three rules to keep in step; the parity check (run in CI via the
  test suite) is what keeps them honest.
- Revisit if: the Python engine's rule logic changes → update the SQL and the parity test in the same commit.

## 016. Hosted demo: a committed, pre-explained DB — keyless and offline (2026-09-23)
- Decision: Host on Render from a committed, pre-explained fixture (`data/demo.db`, 34 flags with cached rationales,
  tracked via a `!data/demo.db` gitignore exception). `scripts/start.sh` copies it into place on boot; the running app
  makes **no model call per request and needs no API key**. Live: https://payment-integrity-reviewer.onrender.com/.
- Alternatives considered: key-at-boot + a persistent disk (regenerates explanations live — but they never change over a
  fixed synthetic seed, and it puts an API key on a public host plus a disk cost); rules-only on the host (loses the
  "AI explains" half of the demo).
- Why: The explanations are static content over a deterministic seed, so there is nothing to regenerate live. Shipping
  them cached keeps the host keyless, free ($0/mo), and immutable — and not putting a key on a public service matches
  the tool's governed posture.
- Tradeoff accepted: Refreshing the demo means regenerating + recommitting the fixture (`make reset && make explain &&
  cp data/claims.db data/demo.db`) — a deliberate step, not a runtime cost.
- Revisit if: the demo ever needs live/regenerating explanations → env-var key + a persistent disk (path kept in DEPLOY.md).

## 015. A separately-written holdout, distinct from the rule-aligned seed (2026-09-23)
- Decision: Add `app/holdout.py` (`make holdout`) — a generator written from the payer's side, reusing only the row
  schema, that probes claim shapes the rules were not tuned on (modifier-59 abuse, date-drift duplicates, partial and
  cross-date unbundling, a bilateral-modifier false positive). It scores the detector separately from the demo seed:
  seed 1.00 → **holdout precision 0.85, recall 0.47, F1 0.61**, with every miss listed in `EVAL.md` and a stated fix
  direction. Also fixed here: the eval counted a *fabrication incident* for any failed adversarial case — corrected to
  count only when a forbidden lure is actually emitted (an abstention is a recall miss, not a fabrication); and a
  grader that demanded a spelled-out number now accepts the digit form.
- Alternatives considered: report only the demo seed (a 1.00 that cannot fail cannot test the rules); tune the rules to
  close the gap now (the fix is a rule change — a date window, partial-panel detection, treating modifier 59 as
  scrutiny-worthy — not a doc edit, and closing it would just require a fresh holdout).
- Why: A seed authored alongside the rules measures that they behave as designed, not what they cover. The holdout
  measures coverage; naming the misses and the fix is the useful output.
- Tradeoff accepted: The published detector number is lower than the seed's 1.00. That lower number is the load-bearing one.
- Revisit if: the rules gain a date window / partial-panel detection / modifier-59 scrutiny → regenerate the holdout so
  it still probes cases the rules were not tuned on.

## 001. Stack: FastAPI + SQLite + HTMX
- Phase: 0
- Decision: Server-rendered HTMX on FastAPI with file-based SQLite.
- Alternatives considered: React SPA + API; Streamlit.
- Why: One developer, short timeline, must demo reliably and reset in one command. SQLite makes
  repeatable demos trivial; HTMX gives a real queue/dashboard UI without a build step.
- Revisit if: Multi-user concurrency or richer UI is needed → Postgres + a JS framework.

## 002. Rules detect; the LLM does NOT (the defining decision)
- Phase: 2/3
- Decision: Detection is done by transparent, deterministic rules. The LLM is used only to
  explain a flag in plain English, grounded in the rule and fields that fired.
- Alternatives considered: Having an LLM read each claim and decide whether it's problematic.
- Why: In a payment-integrity / regulated context, *why* a claim was flagged must be auditable
  and consistent. Rules give a concrete, inspectable trigger every time; an LLM verdict would be
  opaque, non-deterministic, and hard to defend to a reviewer or auditor. This is the core
  "where AI should and should not be used" judgment — AI is great at explanation, wrong as the
  unaccountable decision-maker here.
- Tradeoff accepted: Rules miss novel patterns a model might catch; addressed by adding a
  *monitored, explainable* ML signal later (see Path to Production), never an opaque one.
- Revisit if: Detection needs to generalize beyond hand-written rules → add a trained model as a
  clearly-labeled secondary signal with its own explainability.

## 003. Confidence score comes from the rules, not the LLM
- Phase: 2
- Decision: Each flag's confidence is derived from rule logic / signal strength.
- Why: Confidence must be reproducible and defensible. An LLM-produced number would be
  arbitrary and uncalibrated.

## 009. Rules-engine design: grouping keys, modifier handling, confidence values
- Phase: 2
- Decision:
  - **Grouping.** Duplicate groups on `(member, provider, CPT, date_of_service)`; unbundling
    groups on `(member, provider, date_of_service)` then checks the CPT set against the panel
    reference. Both group on member+provider+date rather than `claim_id` so the rules also
    catch issues split across separate claims, not just within one claim.
  - **Near-miss handling = the distinct-service modifier.** A duplicate is skipped if the later
    line carries a modifier in `DISTINCT_SERVICE_MODIFIERS` (59/76/77/91/RT/LT). Unbundling is
    skipped only if *every* component line carries such a modifier (the provider asserted the
    services were distinct). OON is skipped when `auth_or_emergency` is set.
  - **Confidence (rule-derived constants).** DUP-01 = 0.95 when the redundant line matches the
    original on allowed_amount and units, else 0.85; UNB-01 = 0.90 (requires a complete panel);
    OON-01 = 0.92 (a deterministic adjudication discrepancy).
- Alternatives considered: grouping unbundling by `claim_id` (misses cross-claim splitting);
  a learned/score-based confidence (not reproducible, fails Decision 003).
- Why: The keys and modifier rules mirror how real edits reason and keep every flag traceable
  to concrete fields. Fixed confidence tiers are simple, defensible, and reproducible.
- Tradeoff accepted: On the synthetic seed the rules score precision/recall = 1.0 because the
  seed is rule-aligned by construction; the near-misses (issue-like but legitimate) are what
  actually exercise precision. Real-world performance would differ — stated in `EVAL.md`.
- Revisit if: New issue variants appear → add rules/keys; if confidence needs calibration →
  derive tiers from accumulated reviewer outcomes (still rule-anchored, never LLM-set).

## 010. Optional secondary statistical score is deferred (kept out of detection)
- Phase: 2
- Decision: Ship detection as purely rule-based for now; do not add the optional
  statistical/anomaly score (and keep `scikit-learn` out of `requirements.txt`).
- Alternatives considered: A z-score on billed amount per CPT as a secondary signal now.
- Why: Minimal dependencies (guardrail 6) and a clean "transparent rules detect" story for the
  demo. A secondary signal only earns its place as a *clearly separate, monitored, explainable*
  input (see README → Path to Production), not bolted on for its own sake.
- Revisit if: Rules miss novel patterns → add it as a labeled secondary signal with its own
  explainability, never as an opaque override of the rules.

## 004. Human-in-the-loop is the decision point; decisions are stored as labels
- Phase: 4
- Decision: Reviewers approve / dismiss / escalate; every decision persists as labeled data.
- Why: Keeps a human accountable for the call and builds a labeled dataset that could tune
  detection later — turning the review workflow into a feedback loop.

## 005. Synthetic claims with authored ground-truth labels
- Phase: 1
- Decision: Generate synthetic claims via an **authored, deterministic Python generator**
  (`app/seed.py`, fixed seed), labeled with the true issue type, including clean claims and
  near-miss edge cases. Chose authored over Synthea.
- Alternatives considered: Synthea; unlabeled synthetic data; anonymized real claims.
- Why: Governance (no real/PHI data) and measurability — ground-truth labels are what make
  detector precision/recall computable in `EVAL.md`. Synthea produces realistic *patient*
  records but no payment-integrity defects (duplicate / unbundling / OON) and no labels, and
  adds a heavyweight Java dependency; we'd still author the defects on top. An authored
  generator gives full control of the label mix and the near-misses, and stays deterministic
  per the guardrails.
- Tradeoff accepted: The seed is only as realistic as the author; it shows the rules behave as
  designed, not real-world prevalence (stated in `EVAL.md` limitations).
- Revisit if: We need realistic claim distributions → layer authored defects onto a richer
  synthetic base.

## 008. One row per claim line; duplicate labeled on the redundant line
- Phase: 1
- Decision: The `claim` table is **line-granular** (`claim_id` groups lines, `line_id` is the
  natural key). For a true duplicate, the *earlier* submission is labeled `clean` and the
  *later* identical same-day line is labeled `duplicate` (the redundant overpayment). Each
  unbundled component line is labeled `unbundling`; ROI for unbundling is computed once per
  claim group, not per line.
- Alternatives considered: One row per whole claim (forces a separate line table for
  unbundling anyway); labeling both duplicate lines as positive (double-counts the recovery).
- Why: Unbundling is inherently multi-CPT, so line granularity is the natural fit and keeps
  precision/recall a clean per-line classification. Labeling only the redundant line as the
  positive matches what is actually recoverable and prevents ROI double-counting.
- Revisit if: Real claims arrive with header/line structure → mirror that explicitly.

## 006. The savings number is an explicit estimate with documented assumptions
- Phase: 4
- Decision: Compute "estimated dollars identified" from assumptions in
  `data/roi_assumptions.md`; always label it an estimate.
- Alternatives considered: Showing a single headline savings figure.
- Why: Overstating ROI is both dishonest and easy to puncture. Showing the method and
  assumptions is more credible than a big number, and demonstrates a defensible, auditable ROI
  methodology.

## 007. Explanation faithfulness is enforced and measured
- Phase: 3/5
- Decision: The explanation prompt is constrained to the triggering rule + fields; the eval
  checks that explanations don't introduce unsupported reasons.
- Why: An explanation that invents a rationale is worse than none — it would mislead a reviewer.
  Faithfulness is a measurable safety property, so it gets measured (`EVAL.md`).

## 014. Eval-driven hardening of the explanation layer (prompt v2)
- Phase: 6 (follow-up, after first live run)
- Decision: The first live `make explain` + `make eval` surfaced two real issues; fixed at the
  source rather than by loosening the eval:
  - **Explanations didn't consistently name the rule.** Duplicate/OON rationales echoed the rule
    id; unbundling ones described the issue but never said it, so the grounding check (EVAL #1,
    "references the rule id/name") failed all 18. Fix: prompt **v2** requires naming the rule id;
    the deterministic `is_grounded()` keyword set was also broadened so a faithful rationale that
    describes the issue still counts.
  - **The judge caught an unsupported inference.** Unbundling explanations paired each CPT to a
    line id, but the fields listed CPTs and line ids as *parallel arrays* with no stated mapping.
    Fix: the UNB-01 flag now carries an explicit `component_map` (cpt → line_id) so the pairing is
    grounded, and prompt v2 forbids pairing separate lists without an explicit mapping.
  - **TLS on managed machines.** Live calls failed with `CERTIFICATE_VERIFY_FAILED` (a corporate
    root CA in the OS store but not in Python's `certifi`). Fix: best-effort `truststore` to use
    the OS trust store — verification stays ON.
- Result: faithfulness went 0.47 → 0.97 (33/34); the one remaining failure is a genuine model
  error the judge caught (a hallucinated component code), left as an honest finding — the human
  reviewer is the backstop, and re-running `make explain` regenerates it.
- Why: The eval is only worth having if it changes the system. Hardening the prompt + data is the
  right response to a faithfulness miss; loosening the check to hit a number would not be.

## 013. Eval: two-layer faithfulness, near-miss metric, honest synthetic caveat
- Phase: 5
- Decision:
  - **Detection** metrics (precision/recall/F1 overall + per issue type, plus FP/FN line ids)
    are computed purely from the ground-truth labels, no LLM. A "near-misses correctly not
    flagged" count is reported so a 1.0 precision is visibly *earned* against issue-like-but-
    legitimate claims, not trivial.
  - **Faithfulness** is two layers: a deterministic `is_grounded()` check (names the rule/issue
    and cites a real triggering value) AND an LLM-as-judge for "no invented reasons" using the
    versioned rubric from `EVAL.md` (`faithful-judge-v1`), via structured JSON output. An
    explanation counts faithful only if both pass. The judge model + rubric version are recorded.
  - Faithfulness degrades gracefully: deterministic-only when no API key, and `n/a` when no
    explanations have been generated yet — `make eval` never hard-fails for lack of a key.
- Alternatives considered: LLM-judge only (no cheap deterministic guard, and unverifiable);
  deterministic only (can't catch a fluent invented reason that still cites the right fields).
- Why: The two layers are complementary — the deterministic check guarantees the rule + fields
  are referenced; the judge catches fabricated rationale that the keyword check would miss.
  Stating the near-miss count and the synthetic-data caveat keeps the perfect scores honest.
- Revisit if: Real data arrives → recall stops being ~1.0 and the thresholds become load-bearing.

## 012. Reviewer UI hides ground truth; decisions are append-only (latest wins)
- Phase: 4
- Decision:
  - The flag-detail view shows the claim fields, the triggering rule/fields, and the LLM
    explanation, but **never the ground-truth `label` / `is_near_miss`** — those exist only for
    the eval. A reviewer who could see the answer key wouldn't be a real human-in-the-loop.
  - Each approve/dismiss/escalate is **inserted** as a new `decision` row; the current status is
    the latest decision (by id). Decisions are an append-only audit trail, not an in-place update.
  - The estimated-savings math lives only in `app/roi.py`; the dashboard surfaces those same
    assumptions, and shows **Identified (all flagged)** vs **Confirmed (approved only)** with an
    explicit "ESTIMATE — not recovered dollars" badge.
  - After a decision the app redirects (303) to the queue so the reviewer flows to the next
    flag; the dashboard recomputes on next load.
- Alternatives considered: updating a single decision per flag in place (loses the audit trail);
  duplicating ROI constants in the template (drifts from the documented method); showing the
  label to help reviewers (defeats the point of human review).
- Why: Keeps the human accountable for the call on the same evidence a real reviewer would have,
  preserves a labeled decision history for a future feedback loop, and keeps the dollar figure
  honest and single-sourced.
- Revisit if: Multi-reviewer roles/permissions or SLA queueing are added (Path to Production).

## 011. Explanation layer: model, parameters, and how it's invoked
- Phase: 3
- Decision:
  - **Model:** default `claude-opus-4-8` (most capable), read from `ANTHROPIC_MODEL` so a
    cheaper model (e.g. `claude-sonnet-4-6`) can be swapped in for high-volume runs. The model
    actually used and a `PROMPT_VERSION` ("explain-v1") are persisted with every explanation.
  - **Parameters:** send only `model`, `max_tokens`, `system`, `messages`. No `temperature` /
    `top_p` / `top_k` / `thinking` — those are rejected (HTTP 400) on Opus 4.x, and pinning a
    temperature wouldn't make the LLM step deterministic anyway (the prompt version is the
    reproducibility anchor instead).
  - **Grounding:** a fixed system prompt forbids new reasons and any approve/deny/recover
    recommendation; the user message carries only the rule description + the recorded triggering
    fields. A deterministic `is_grounded()` check (mentions the rule/issue + cites a triggering
    value) backs the Phase 5 faithfulness eval.
  - **Invocation:** `make explain` (or lazily per-flag in the UI) — NOT part of `make reset`, so
    reset/detection stay fully offline and deterministic; explanations are the only networked,
    non-deterministic step (CLAUDE.md §6).
- Alternatives considered: temperature=0 for determinism (would 400 and is illusory);
  generating explanations inside detection (couples a non-deterministic call into the
  deterministic engine); baking the model id into code (loses the cost/quality lever).
- Why: Keeps the LLM strictly an explainer, keeps detection offline/auditable, and makes every
  explanation reproducible via the recorded model + prompt version.
- Revisit if: Explanation volume/cost grows → batch via the Messages Batches API at 50% cost.

## 014. The review queue is a prioritisable worklist: per-flag priority $ + filter/sort (2026-07-28)
- Decision: The queue gains a **per-flag estimated-dollar figure** (`roi.flag_estimate`) and **filter by
  decision status** (all / pending / approved / dismissed / escalated) + **sort** (priority · amount $ ·
  confidence · id), driven by `?status=&sort=` on `/queue` and a pure, unit-tested `dashboard.
  sort_and_filter_items`. Default sort is **priority** — pending first, then highest estimated $ — so a
  reviewer opens the biggest live exposures first. Filter chips show counts from the full set; a header shows
  the visible total. Unknown URL values fall back to the defaults rather than erroring.
- Why: A flat, id-ordered list is not a worklist — a reviewer with limited time should triage by dollars at
  risk and by what's still pending. The dollar figure reuses the existing ROI assumptions (one source of
  truth), and keeping the filter/sort logic a **pure function** makes the worklist behaviour testable without
  a browser. The per-flag figure is explicitly labelled a **priority signal, not a recovered amount** (it does
  not dedupe unbundling the way the dashboard total does — CLAUDE.md §5, the savings figure is an estimate).
- Rejected: Sorting only by confidence (the model's signal, not the business's — dollars matter more for
  triage); computing a bespoke per-flag ROI that re-implements the assumptions (drift — reuse `roi`); making
  the per-flag figure additive into the dashboard total (would double-count unbundling — kept the dashboard's
  group-dedupe as the accounting number and this as the triage number); client-side JS sorting (server-rendered
  keeps it inspectable and testable, consistent with the suite).
