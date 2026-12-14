---
name: plan-harden-loop
description: >
  Iteratively red-team and harden a plan you just wrote, before you act on it,
  so review cannot drift off what the user asked for. Use automatically whenever
  you have just created or substantially revised an implementation, refactor, or
  multi-step plan and are about to execute or present it. Ground the plan, then
  drive repeated single hardening passes (the plan-harden skill) until
  convergence — a pass leaves no High/Critical issue (severity defined by this skill's Severity rubric) — anchored to the plan's
  ## Ratified requirements. Each pass has the reviewing agent edit the plan
  directly (not the plan author), then runs a fresh adversarial subagent on the
  edited plan to catch edit regressions. FULL is the default: every plan runs
  the full loop at a cap of 8 iterations and a rethink checkpoint every 2
  iterations. LIGHT is used only
  when the user specifically asks for it — one grounded red-team pass, no
  iteration record. A plan that merely looks routine does not qualify for LIGHT.
  Not for the validation loop that tests already-written code. Also invocable
  via /plan-harden-loop.
---

# plan-harden-loop — drive the hardening loop to convergence

You just created or substantially revised a plan and are about to act on it. Run
this loop first. It is the driver; each **pass** is the **plan-harden** skill.

**Re-run trigger:** any substantive edit to a plan (scope, approach, steps,
acceptance criteria, anything a reviewer's judgment rested on) invalidates the
review before it — loop again. Cosmetic edits (typos, formatting) do not.

## Pre-Step 0 — settle user-owned forks (before grounding / tier / red-team)

If the plan still has **unsettled user-owned forks** (product vision, preferences,
non-objective architecture, scope or priority the user owns), ask the user and
wait for an answer **before** Step 0 grounding, Step 0.5 tier pick, or any
red-team. Do not harden fake certainty.

## Step 0 — ground the plan (before any red-team)

1. **`## Ratified requirements` anchor.** Ensure the plan carries this block:
   the user's stated goals and any explicit priority ranking — **verbatim where
   the user gave priority language**, faithful paraphrase otherwise, **no reviewer
   editorializing**. This is the fixed invariant the loop preserves and every
   reviewer is anchored to. Only the user may change it. A genuinely mechanical
   plan escapes with `RATIFIED-REQS: N/A (single obvious objective — <one line>)`.
2. **Existing grounding.** Confirm the plan has its `## Consumers & rituals
   checked` section and `file:line` citations from source read this session (or
   `GROUNDING: N/A` with a reason). If missing, ground it before red-teaming —
   an under-grounded plan wastes red-team effort.

### Grounding requirements

- Every load-bearing claim about existing code carries a `file:line` citation from
  source read **this session**. Notes and prior summaries may locate a file; only
  live code substantiates a claim. Never write "verified" for a check not actually run.
- **Consumer enumeration:** for every contract, producer, field, or output the plan
  changes, search live code for read-sites (imports, path, column, and function
  references) and record them in a `## Consumers & rituals checked` section of the
  plan file, together with any project invariants you checked. If no code contracts
  are touched, that section says `GROUNDING: N/A (no code contracts changed)` plus
  a one-line reason.
- **Cheap execution probes** where reachability or flow matters (import check,
  schema dump, run the function on one input). Reading alone misses dead branches
  and unreached fix-sites.
- **Acceptance criteria must be falsifiable independently of the plan's assumptions:**
  wired-path tests, not isolated helpers; never hand-authored expected values that
  mirror the change.
- **Fragment coherence:** a plan assembled from multiple design passes gets one
  dedicated cross-task coherence read-through (vocabulary, sequencing, mutual
  test-breakage) before red-team.

Markers prove that sections exist. They do not prove the sections are honest.
Use `GROUNDING: N/A` and `PLAN-HARDEN: N/A`, each with a one-line reason, only
when they genuinely apply.

## Step 0.5 — pick the tier: LIGHT or FULL

**FULL is the default — every plan runs the FULL loop.** **LIGHT only when the
user specifically asks for it.** Looking routine is not a reason to choose LIGHT.

**LIGHT** declares `PLAN-HARDEN: LIGHT (<one-line reason>)` **on its own line** in
the plan file (a mid-sentence mention waives nothing), and then:

- **Still does** Step 0 grounding in full, and **one real red-team pass** (the
  `plan-harden` skill). Whether the plan's facts are true is independent of how
  strong the authoring model is — grounding is never relaxed, and neither is the
  independent review.
- **Skips** the bookkeeping: the `## Plan-harden loop` iteration record, the
  `## Ratified requirements` anchor, and the Step N reconciliation.
- **Converges at that one pass** unless the pass turns up a High/Critical issue,
  in which case fix it and re-run, or escalate to FULL if the finding shows the
  plan was not a light review after all.

Without an explicit user ask, run FULL.

## Reviewer-direct edit + post-edit verification

Each hardening pass **splits finding from fixing**. The original plan author does
**not** apply red-team fixes — the reviewing agent does, because it understood the
issues in context and is less likely to misread findings than a separate author
relaying them.

Per pass (detail in **plan-harden**):

1. **Red-team.** An independent reviewer subagent that did **not** write the plan
   finds issues; triage by severity. When the plan crosses a documented
   cross-module contract, touches safety-critical logic, or was assembled from
   multiple design passes, also run a **second** fresh reviewer so the review is
   not a single channel.
2. **The reviewing agent edits the plan directly** — resolve every Critical/High issue
   in the plan file (mediums when cheap, per the Severity rubric's loop actions). When an independent reviewer subagent ran, **that same
   subagent** performs the edit. If it cannot edit, spawn a dedicated
   **plan-editor** subagent handed the findings and the ratified-requirements
   anchor.
3. **Fresh adversarial verification** — spawn a **new** adversarial subagent that
   did **not** write the original plan and did **not** perform the edit. It
   red-teams the **edited** plan to catch regressions and new issues introduced
   by the fix. Triage its findings before recording the iteration.

### Anti-regression warning for the editing agent (mandatory)

Hand every editing agent that will modify the plan this warning **verbatim**:

> You are editing the plan to fix identified issues ONLY. Do not refactor, reorder
> scope, add "improvements" to unrelated sections, or rewrite passages that were
> not flagged. Prefer the **smallest change** that resolves each finding. Every
> unnecessary edit risks introducing new problems. Preserve the `## Ratified
> requirements` block unchanged. Park any spec-touching deviation instead of
> editing it in.

## Severity rubric

Every issue a reviewer reports is rated **Critical / High / Medium / Low** by the one
decision tree below, and nothing else decides a level. Severity comes from what the issue
does to the plan's requirements, not from how it feels. The block below is the reviewer
contract. **High means "must fix before executing", not "catastrophic"**: most Highs are
ordinary bugs, and a count of Highs is not a measure of danger.

### Severity rubric block for reviewers (MANDATORY)

Hand every reviewer — the initial reviewer, any second fresh reviewer, the post-edit
verifier — this block **verbatim**, beside the anti-regression warning, and require each
issue they report in this record format:

> **Severity rubric.** Severity is derived from what the issue does to the plan's
> requirements. The decision tree is the only place a level is decided; the loop-action table
> only says what the loop does with a level; the rules only define terms the tree uses.
> Record every issue as:
> `[SEVERITY] <issue> — Affects: <comma-separated R# or objective, each marked (entire|partial), and/or implicit, or none> — Failure path: <actual|possible>: <input or state -> wrong outcome, citing the plan or code text for a possible one; state the effect on the plan>`
> A pathless worry keeps its Affects value with Failure path `none (pathless)`; `n/a` only
> when Affects is none. (`objective` = the single objective of an N/A or LIGHT plan.)
> An issue Q3 lowered also ends with `— Q3: deferred (materiality): <one-line reason>` or
> `— Q3: caught by: <test>: <quoted input/assertion>`. "High" means must-fix, not catastrophic.
>
> **Decision tree** (the Affects field feeds it):
> - **Q1.** If an implementer follows the plan literally and this stays unfixed, is a
>   requirement left unmet — *actually*, or *possibly* with a stated plausible path (Rule 1)?
>   - Yes -> Q2.
>   - No (a pathless worry, or no requirement affected) -> **Medium** if a concrete
>     improvement of behavior, correctness, efficiency, required docs (docs a project rule or
>     documentation protocol demands that no R-item names), or a concrete hardening (including
>     strengthening a weak criterion) can be named; else **Low**. A wording or format fix
>     alone is not an improvement.
> - **Q2.** Is it either (a) the plan's purpose requirement failing **entirely**, actually
>   or possibly with a stated plausible path; or (b) **2+ distinct requirements actually
>   left unmet**, where any requirement only partly unmet counts only if a user would reject
>   the deliverable on it? (Rules 2-3)
>   - Yes -> **Critical**.
>   - No -> **High**, then Q3. (This covers one requirement unmet, a purpose requirement only
>     partly unmet, the implicit requirement on its own, and 2+ requirements failing only
>     possibly. Every unmet requirement is therefore at least High before Q3.)
> - **Q3. Materiality and downstream catch** (a High only; a Critical is never lowered).
>   Rule 6 limits which branch, if any, may lower a finding; within those limits:
>   - (a) **Materiality.** The Failure path is *possible* (not actual); a one-line reason
>     its condition is unlikely in the plan's real use, citing plan or code text or data, is
>     given; and if it did come true the planned work would still be worth doing and no
>     executed task or run output (review rounds, data runs, records marked approved or
>     reviewed) would need redoing -> **Low**, recorded `deferred (materiality): <reason>`.
>     Not fixed; does not block convergence. A reviewer or the main thread may apply it; the
>     next post-edit verifier may contest it, and a contested deferral goes to Rule 5.
>   - (b) **Downstream catch.** The finding names a deterministic test or check *already in
>     the plan* (not a review step) and quotes that test's specified input or assertion that
>     covers the Failure path; it runs before ship and before any run output the issue affects
>     is produced, and fixing it then redoes no other task or run output -> **Medium**, recorded `caught by: <test>: <quoted input/assertion>`.
>     The post-edit verifier re-confirms every `caught by` target is still in the plan; if
>     one was removed, the finding returns to its pre-Q3 level.
>   - Neither -> stays **High**.
>
> **Rules** (definitions the tree uses; none decides a level on its own):
> 1. **Terms.** *Actual* = the plan's own text, followed literally with no unstated
>    condition, produces the failure. *Possible* = it fails only under a stated condition,
>    given as a one-line *plausible* path (names a concrete input or state AND cites the plan
>    or code text that produces it). *Pathless worry* = neither.
> 2. **Requirements and purpose.** Requirements are the R-items, plus the **implicit
>    requirement** ("don't break existing behavior or safety"), defined as exactly: data
>    loss, a security hole, or something that reads or checks what the plan changes (a live
>    consumer: code, a test, a hook or a documented contract) now failing or being bypassed,
>    unless a ratified requirement calls for that change. Any other change to existing
>    behavior affects no requirement (Q1 No). The **purpose requirement** is the top-ranked
>    R-item if the user ranked them, otherwise the one stated as the plan's purpose or task
>    statement; if unclear, ask the user rather than guess. A `RATIFIED-REQS: N/A` plan has
>    one objective, which is its purpose. LIGHT plans have no R# block and are rated against
>    the plan's stated objective. **Entirely** = the requirement's deliverable is unusable or
>    absent everywhere it applies; if any usable part works, it is partial. For a possible
>    failure, judge this under the path's stated condition.
> 3. **Nesting and distinctness.** Requirements are *distinct* only if neither is part of
>    the other. The "narrowest" rule applies to a parent and its child (an issue touching a
>    requirement and a part of it counts once, as the part), not to siblings. *Sibling parts
>    of one parent* that are only partly unmet are rated by the effect on the plan, which the
>    reviewer states in the Failure path field so a second rater compares the stated effect
>    rather than a count; "would reject" = the deliverable is unacceptable to its user on
>    that part. Siblings each entirely unmet are distinct.
> 4. **Acceptance criteria and verification steps.** One that cannot verify the requirement
>    it covers is treated as a possible failure of that requirement (Q1, "Affects: R# via
>    acceptance criterion <n>"), and like any possible failure it still needs a Rule 1 path;
>    naming the input the criterion would miss is that path, and without one it is a pathless
>    worry. One that is merely weak but still catches the requirement affects no requirement
>    (Q1 No). It adds nothing to the 2+ count by itself.
> 5. When two reviewers rate the same issue differently, re-run the tree on the Failure path
>    text, naming the judgment in dispute. If they still differ, the higher rating stands only
>    if its rater quotes plan or code text, or names a concrete input, that the lower rater's
>    reasoning does not answer. Otherwise the main thread may keep the higher rating or send
>    the dispute to a fresh independent reviewer, whose ruling stands; the main thread
>    never lowers a rating on its own. A post-edit verifier may change a rating only by
>    quoting a tree branch.
> 6. **Protected findings.** Neither Q3 branch lowers: *ratified drift* (the plan's own text
>    contradicts or omits a ratified requirement, including "no task delivers it"; a test
>    written to the plan's spec would encode the drift, so no test can be its catcher); a
>    security hole; *actual* data loss; a Rule 4 acceptance criterion or verification step
>    that cannot discriminate (a criterion cannot be its own catcher); an *actual* failure
>    that would make the planned work pointless or force executed tasks or run output to be
>    redone. Any other failure path of a ratified requirement may be lowered by Q3 as
>    usual. *Possible* data loss may be lowered only by Q3(b), never Q3(a).

### Loop actions

| Level | What the loop does |
|---|---|
| Critical | Must fix. |
| High | Must fix. For a non-protected (Rule 6) implementation-detail High (its fix is confined to that task and changes no interface, no ratified behavior and no run output), adding a failing-first test to the affected task, one that fails on the Failure path's input, counts as the fix; prefer that to redesigning in the plan. |
| Medium | Fix in the current pass's edit step when cheap (a one-line or one-section edit with no cross-file effect); otherwise record `accepted medium`. A medium is checked by that pass's verification step and never causes an extra pass by itself. |
| Low | Record only; leave alone unless the editor is already on that line. A `deferred (materiality)` item is a Low: never fixed by the loop, listed with its reason in the convergence note. |

There are no low-cleanup passes. The default tolerance is "below High"; a user override
"tolerance LOW" means also fix every medium.

### Worked examples

Plan: add CSV export to a report page. Requirements: R1 (purpose) users can download the
report as CSV; R2 the CSV has every on-screen column; R3 10,000 rows export in under 5
seconds; R4 the CSV opens correctly in Excel.

1. The download handler is never wired to the export button, so no CSV can be downloaded.
   Actual, R1 entire -> Q1 yes, Q2(a) yes -> **Critical**.
2. No UTF-8 BOM (accents garbled in Excel, R4) and the plan's own benchmark shows 60 s for
   10,000 rows (R3). Two distinct requirements actually unmet -> Q2(b) yes -> **Critical**.
3. The column list omits one on-screen column; the download works. R2 partial, one
   requirement -> Q2 no -> **High**.
4. The export works for small months but the plan's loop stops at 1,000 rows. R1 partly
   unmet (usable part works) -> Q2(a) needs "entirely" -> **High**.
5. A parent requirement "export in CSV and TSV" has a part "TSV quoting"; only the quoting
   is wrong. Parent and part count once, as the part -> **High**.
6. A plan step overwrites the user's previously saved export with no prompt. Actual data
   loss, implicit requirement alone -> Q2 no -> **High**.
7. The acceptance criterion for R3 is "export feels fast"; a 30-second export would pass it.
   Cannot verify R3, input named (Rule 4) -> possible failure -> Q2 no -> **High**.
8. The plan builds the CSV by string concatenation; the reviewer worries it may be slow but
   shows no input or plan text. Pathless worry, a csv writer is a nameable improvement ->
   Q1 no -> **Medium**.
9. A code comment in the plan has a typo. Wording only, nothing nameable -> Q1 no ->
   **Low**.
10. The plan opens the download with `window.open` (step 4), which default pop-up blockers
    block, and the plan targets "all current browsers": R1 fails for every user of those
    browsers. Possible, judged under that condition R1 is entire -> Q2(a) yes ->
    **Critical**.
11. R2 is partly unmet (a decorative column is missing; a user would not reject the file)
    and R3 is partly unmet (a 12 s export on large months; a user would reject it). Only R3
    counts toward 2+, so one requirement -> **High**; had the user rejected both, Q2(b)
    would give **Critical**.
12. The plan deletes a helper that `pdf_export.py` imports (implicit requirement, actual)
    and omits an on-screen column (R2). Two distinct requirements actually unmet -> Q2(b)
    yes -> **Critical**.
13. The reviewer notes the CSV breaks if a column header contains a newline; headers are
    fixed constants in the plan's step 2. Possible, condition unlikely, and if hit the
    quoting fix redoes no task -> High at Q2, Q3(a) -> **Low**, `deferred (materiality):
    headers are fixed constants`.
14. Step 3 renames `rows_to_csv` but `tests/test_report_api.py` still imports the old name
    (implicit requirement, actual consumer breakage), and Task 3's planned check
    "`pytest tests/` passes" runs that file. Not protected; a deterministic planned check
    fails on it before ship; the fix is local -> Q3(b) -> **Medium**, `caught by: Task 3
    check: "pytest tests/ passes" (collects tests/test_report_api.py)`. An R2 bug the same
    way (the formatter drops trailing empty cells, and Task 3's planned test feeds a fixture
    with empty trailing cells) is also **Medium**; R2 left out of every task is ratified
    drift and stays **High** (Rule 6).
15. Example 7's "export feels fast" criterion, where the reviewer adds "execution review
    will notice slowness". A Rule 4 finding is protected (Rule 6): the criterion cannot be
    its own catcher -> stays **High**. Example 6 (data loss) likewise stays **High**.

## The loop

Default params (all per-task overridable by the user): **cap = 8**, tolerance
"below High" (the user override "tolerance LOW" also fixes mediums), **rethink at
iterations 2, 4, 6, 8**. This cap of 8 is for the plan. A separate loop that tests
written code is a different procedure and is not this skill. One loop with a
**re-classify after every pass** step, so an edit that introduces a new
Critical/High issue cannot slip through the convergence gate:

```
for i in 1..cap:
  run plan-harden pass i           # red-team -> triage (Severity rubric) -> reviewer
                                   # edits plan -> fresh adversarial verify -> triage -> record
  record Iteration i               # via plan-harden, + priority-fidelity verdict
  if i in {2,4,6,8}: RETHINK       # see below; record the Rethink line
  if churn (same task, new High in 2 consecutive passes): CHURN RETHINK  # see below
  RE-CLASSIFY all remaining issues, INCLUDING any from post-edit verification
  or introduced by this pass's edits (from i = 3, verifier findings block only
  within the verifier scope below):
    if any blocking Critical/High issue remains:
        continue                    # back to main hardening
    else:                           # no High/Critical left
        # an early converged-exit must NOT fire while a parked anchor deviation or
        # a rethink 'better-option' is awaiting user sign-off — route those first.
        if parked_deviation_pending or better_option_pending:
            convergence = 'raised to user'; break
        converged; break            # mediums were fixed when cheap or recorded
                                    # `accepted medium`; lows are only recorded
# cap reached without an early exit — mandatory user halt (never auto-ship):
convergence = 'raised to user — cap hit at iteration <cap>'
STOP: ask the user what to do (see Cap hit below). Do NOT present the plan as
final, or execute it, until they choose.
```

`no issues above medium` (literally: no blocking High/Critical left) is emitted ONLY when a
*re-classified* pass confirms no blocking Critical/High issue remains — never merely because
the cap ran out. Follow it on the same line with any `deferred (materiality)` items and any
non-blocking late findings (below), e.g. `no issues above medium (deferred: D1, D2; Medium (late): V3 — <one line>)`.

**Post-edit verifier scope from iteration 3 on.** A verifier finding blocks convergence
if it is (i) a regression this pass's edit caused (cite the edited text), (ii) an *actual*
High, (iii) a Critical or a protected High (Rule 6), or (iv) a *possible* High that neither
Q3(a) nor Q3(b) lowers. A late possible High that Q3 does lower is recorded as
`Medium (late)` or `deferred (materiality)` in the convergence note and does not force
another pass. The verifier also re-checks every `caught by` target and may contest any
deferral (Rule 5). Passes 1 and 2 keep full verifier scope.

## Rethink checkpoint (iterations 2, 4, 6, 8)

"Rethink" means **step back and re-evaluate optimality. Do not auto-switch
approaches.** At the end of an even iteration:

- Surface and challenge the plan's load-bearing **assumptions**.
- Weigh the current approach against realistic **alternatives**, judged on the
  **ratified requirements**.
- Conclude one of:
  - *confirmed-best* → continue the loop.
  - *better-option-found* → **surface it to the user; never silently switch.** A
    better option is a user decision, exactly like a spec deviation.
- Record a line: `Rethink @ iter <n>: confirmed-best` or
  `Rethink @ iter <n>: better-option — <what>`.

**Churn rethink (any iteration).** If two consecutive passes each raise a new High in the
same task or mechanism (typically a design against an adversary: quorum, canaries,
anti-gaming), stop fixing that task pass by pass and rethink it now. Conclude one of:
- *probe-first*: replace the detailed design with a cheap probe step and a decision
  point after it;
- *tests-first*: turn the task's open non-protected implementation-detail Highs into
  failing-first tests in that task (a fix, per the loop actions);
- *better-option*: surface it to the user, as above.
Protected findings (Rule 6) are never waived by this; they stay must-fix or go to the
user. Record `Rethink @ iter <n>: churn — <task>: <conclusion>`.

## Park, never absorb

A reviewer proposal that deviates from the `## Ratified requirements` anchor
(re-rank, change what is primary, add, drop, or re-emphasize a requirement) is
**parked, not absorbed**: record it, keep hardening the original ratified
objective, and batch it to the reconciliation below. Surface mid-loop only if a
parked item blocks further useful hardening. A permissive permission mode does
not turn a ratified-requirement deviation into an absorbable adjustment.

## Step N — final reconciliation before presenting or executing

Before you present the plan or execute an inline one, write a
`## Requirements reconciliation` section: map each ratified requirement and its
rank to how the final plan serves it (or `changed/dropped — approved by user on
<ref>`), and list every parked spec-touching item. This catches slow drift no
single pass flagged. A `RATIFIED-REQS: N/A` plan has nothing to reconcile — skip
it.

## Cap hit — mandatory halt (do not move on)

When the iteration **cap** is reached **without** an early converged exit (the
loop exhausted all `cap` passes), **stop** and **ask the user what to do**. The
plan is not treated as done.

Until the user answers:

- Do not present the plan as final or begin execution.
- Record convergence as **`raised to user — cap hit at iteration <n>`** (include
  a one-line summary of any Critical/High issues still open, any accepted
  mediums and any `deferred (materiality)` items).

When you ask, give each option what / pros / cons. Mark **(Recommended)** on
continue hardening only if Critical/High issues remain — otherwise recommend
explicitly on accept versus change approach. Typical menu:

1. **Continue hardening** — user raises the cap (or resets tolerance); resume the loop.
2. **Accept current plan** — user explicitly accepts the residual issues; record
   `raised to user — user accepted: <list>`, then you may exit or execute.
3. **Change approach** — user directs a substantive replan; invalidate prior review
   and loop again from Step 0 as needed.

Silence is not a choice. Wait for a real answer.

## Raise to the user — never silently absorb

- **Cap hit** (always — see above).
- Any parked spec-touching deviation, and any rethink `better-option`.
- Any significant change the loop forced, or issue caught, that materially affects
  scope, approach, or outcome — especially a fix that would deviate from agreed specs.
  Present options (what it is / pros / cons) and your recommendation.

## Exit

- **Converge** when a re-classified pass leaves no blocking Critical/High issue and no
  escalation is pending.
- **Cap = 8.** If the cap is hit without an early converged exit, do not keep
  hardening silently, do not auto-accept residual Critical/High issues, and do not ship — **halt
  and ask the user** (continue with a raised cap / accept the current plan /
  change approach). The user may override cap or tolerance per task.

The plan file's `## Plan-harden loop` record (written by each plan-harden pass)
plus the `## Requirements reconciliation` are the loop's written record. Emit the
locked vocabulary verbatim (see plan-harden's contract table). Record only passes
you actually ran. Never inflate the iteration count.
