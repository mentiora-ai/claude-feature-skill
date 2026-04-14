# $NAME

Instructions AND progress tracker. Follow each step in order. Tick boxes and fill evidence
after EVERY step. Save this file to disk after each step.

> **Slug**: `$SLUG`
> **Branch**: `$SLUG`
> **Started**: $DATE
> **Feature dir**: `$FEATURE_DIR/`
> **Mode**: _(fill in Step 0)_
> **Size**: _(fill in Step 0)_

**Rules:**
1. Complete one step at a time. Tick boxes, fill evidence, save, then start the next.
2. Do NOT write code until the plan is approved (Step 3).
3. Ask questions with concrete options, not open-ended.
4. If a review finds a critical issue, fix it before continuing.

### Size guide

| Size | Description | Steps affected |
|------|-------------|----------------|
| **S** | Single-file or few-file change. No ambiguity. | Skip Step 1 (scan), skip Step 4 (council) |
| **M** | Multi-file feature, some design decisions. | Full workflow |
| **L** | Cross-cutting, multi-system, or high-risk. | Full workflow, all stops enforced |

---

## Step 0: Assess

**Detect mode** from the description:
- **BUILD** — "add", "create", "implement", "new", "redesign", "support"
- **FIX** — "fix", "bug", "broken", "error", "regression", "crash", "doesn't work"
- If ambiguous, ask the user.

**Assess size** based on the table above. State the size and move on.

- [ ] Mode: **BUILD** / **FIX**
- [ ] Size: **S** / **M** / **L**

**Evidence:**
- Mode:
- Size:
- Reasoning:

---

## Step 1: Scan the Codebase

> **Skip for S features** — tick as "skipped" and move on.

Launch a sub-agent (Agent tool, subagent_type: "Explore") to scan the codebase.
Do NOT scan in your main context — it would flood it with irrelevant code.

**BUILD mode — tell the scanner:**
> Scan this codebase for the feature "$NAME". Find:
> 1. Reusable code — components, hooks, utilities, services that can be reused or extended.
>    Include file paths, function names, and how they'd apply.
> 2. Similar precedents — features already built with a similar pattern and structure.
> 3. Collision risks — code this feature might conflict with or break.

**FIX mode — tell the scanner:**
> Scan this codebase for the bug "$NAME". Find:
> 1. Affected code paths — trace the data flow end-to-end.
> 2. Related tests — tests that cover or should cover this behavior.
> 3. Sibling patterns — other places using the same pattern (same bug elsewhere?).
> 4. Recent changes — `git log` the affected files for suspicious commits.

Present the key findings to the user before moving on.

- [ ] Scan completed (or skipped for S)
- [ ] Findings presented to user

**Evidence:**
- Scan mode:
- Reusable code found:
- Collision risks:
- Key insight:

---

## Step 2: Clarify Until Confident (ReAct Loop)

Do NOT jump to planning. Loop until you truly understand the feature.

**Repeat:**

1. **Think** — What is the biggest remaining uncertainty?
   - Business logic — what should happen?
   - Data model — what gets stored, where?
   - UX — what does the user see and do?
   - Edge cases — what happens when things go wrong?

2. **Act** — Ask the user ONE focused question with concrete options.

3. **Observe** — Record the answer. Update your understanding.

**Exit when** you can say: "I could write a plan the user would approve without major
changes." For well-defined tasks, zero questions is fine.

- [ ] Clarification complete (N questions)
- [ ] Confident — ready to plan

**Evidence:**
- Questions asked:
- Key decisions:

---

## Step 3: Plan

### BUILD mode

Write a concrete plan. For each item specify:
- What to do (specific file, function, or component)
- How it connects to existing code (reference scan findings)
- Tag: `[CODE]` (you implement) or `[MANUAL]` (user action)

**Before finalizing:**
- Is there a library that solves part of this? Don't reinvent.
- Are you duplicating something in the codebase? Extend instead.

Save the plan to `$FEATURE_DIR/plan.md`.
Present to user. **Do NOT write code until approved.**

### FIX mode

Be systematic. For each hypothesis:
1. **Hypothesis** — What you think the root cause is and why.
2. **Evidence** — Read the code, trace the flow, find proof.
3. **Verdict** — CONFIRMED or REFUTED.

If 3 hypotheses fail, STOP and ask the user.

Save the fix plan to `$FEATURE_DIR/plan.md`.

- [ ] Plan saved to `$FEATURE_DIR/plan.md`
- [ ] Plan presented to user
- [ ] **User approved** — do NOT proceed without this

**Evidence:**
- Plan items:
- _(FIX)_ Root cause:
- _(FIX)_ Hypotheses tested:
- User approval:

---

## Step 4: Council Review (Plan)

> **Skip for S features.**

Get the plan reviewed by 3 independent sub-agents launched in parallel.
Each reviewer sees ONLY the plan — not each other's reviews. This prevents groupthink.

**Reviewer 1 — Security:**
"Review this implementation plan for security issues: auth gaps, injection risks, data
leaks, missing input validation. Be specific — cite plan items and suggest fixes."

**Reviewer 2 — Quality:**
"Review this plan for code quality: unnecessary complexity, missing error handling at
system boundaries, over-engineering, duplication with existing code. Be specific."

**Reviewer 3 — Devil's Advocate:**
"Find problems. What will break? What edge cases are missed? What's the simplest version
that actually works — are we overbuilding? Be direct and specific."

After all 3 return:
- Fix valid security/quality issues in the plan.
- Accept or reject each devil's advocate point with a one-line reason.
- If a critical issue was found, fix the plan and re-run that reviewer only.
- Present updated plan + review summary to user.

- [ ] 3 reviewers launched in parallel
- [ ] Security findings addressed
- [ ] Quality findings addressed
- [ ] Devil's advocate dispositioned
- [ ] Updated plan presented to user

**Evidence:**
- Security issues:
- Quality issues:
- Devil's advocate — accepted:
- Devil's advocate — rejected:

---

## Step 5: Build

Implement the approved plan. Track progress against plan items.

**Coding rules:**
- Implement the plan — no unrequested features.
- Reuse code from the scan — don't rebuild what exists.
- No abstractions for one-time operations.
- No error handling for impossible scenarios.
- Comments explain *why*, never *what*.

After implementing, run your project's tests and linters:
```bash
# Adapt to your project:
# npm test / pytest / go test / cargo test
# npm run lint / ruff check / eslint / etc.
```

- [ ] Code implements the approved plan
- [ ] Plan items: N/N completed
- [ ] Tests pass
- [ ] Linter clean

**Evidence:**
- Files changed:
- Test result:
- Lint result:
- Plan items done:

---

## Step 6: Council Review (Code)

Same 3 reviewers, now on the **actual code diff**.

```bash
git diff
```

**Reviewer 1 — Security:**
"Review this diff for: injection, auth bypasses, hardcoded secrets, missing validation,
data exposure in logs or errors. Cite specific lines."

**Reviewer 2 — Quality:**
"Review this diff for: bugs, wrong logic, missing edge cases, dead code, unnecessary
complexity, style inconsistencies. Cite specific lines."

**Reviewer 3 — Devil's Advocate:**
"What breaks in production? What edge case hits first? What annoys the next developer?
Is anything over-engineered? Cite lines."

Fix valid findings. Re-run affected reviewers if needed.

- [ ] 3 reviewers launched on diff
- [ ] Security findings fixed
- [ ] Quality findings fixed
- [ ] Devil's advocate addressed

**Evidence:**
- Issues found/fixed:
- Re-reviews needed:

---

## Step 7: Create the PR

```bash
git add <relevant files>
git commit -m "<concise message>"
git push -u origin $SLUG
gh pr create --title "<title>" --body "$(cat <<'EOF'
## What & Why
<what and why>

## How it works
<technical summary>

## Key decisions
<non-obvious choices and rationale>

## Testing
<what was tested>
EOF
)"
```

- [ ] Changes committed
- [ ] PR created
- [ ] PR URL presented to user

**Evidence:**
- PR:

---

## Step 8: Wrap Up

Print:
1. **What was built** — 3-5 bullets
2. **Files changed** — grouped by area
3. **How to verify** — step-by-step with expected results
4. **Council findings** — what the reviewers caught (so the user sees the value)

- [ ] Summary presented
- [ ] All boxes in this checklist are ticked

**Evidence:**
- Steps completed:
- Council issues caught:
