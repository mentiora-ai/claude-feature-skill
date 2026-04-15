# /feature — A Structured Workflow for Claude Code

Stop letting your AI coding agent freestyle. This is a single prompt that transforms Claude Code into a disciplined software engineer that plans before it codes, gets its own work reviewed, and ships clean PRs.

## What it does

When you type `/feature add dark mode support`, Claude will:

1. **Scan your codebase** — Launches a sub-agent to find reusable code, scimilar patterns, and potential conflicts *before* writing a single line
2. **Clarify before coding** — Asks focused questions in a loop until it actually understands what you want (no more "I assumed you meant...")
3. **Write a plan and get it reviewed** — Drafts an implementation plan, then spawns 3 independent AI reviewers (Security, Quality, Devil's Advocate) to tear it apart
4. **Build the approved plan** — Implements exactly what was agreed, reusing existing code from the scan
5. **Review its own code** — Runs the same 3 reviewers on the actual diff before you see it
6. **Ship a clean PR** — Creates a well-structured pull request with context, decisions, and testing notes

**The whole time, it tracks its own progress.** The prompt file doubles as a living checklist — after each step, Claude updates the checkboxes and evidence fields in the file itself. You can see exactly where it is, what it decided, and why.

It also auto-detects whether you're **building something new** or **fixing a bug**, and adjusts the workflow accordingly.

## Setup (30 seconds)

**Option 1 — Just tell Claude:**

Copy-paste this into Claude Code:

```
Set up the /feature workflow for my project from https://github.com/mentiora-ai/claude-feature-workflow — clone the repo, copy feature.md and checklist.md into .claude/commands/, then verify the setup works by confirming both files exist and /feature would be available as a slash command.
```

**Option 2 — Do it yourself:**

```bash
mkdir -p .claude/commands
curl -o .claude/commands/feature.md https://raw.githubusercontent.com/mentiora-ai/claude-feature-workflow/main/feature.md
curl -o .claude/commands/checklist.md https://raw.githubusercontent.com/mentiora-ai/claude-feature-workflow/main/checklist.md
```

Either way, type `/feature <description>` in Claude Code and you're running.

**How it works:** `/feature` is a thin wrapper. When you invoke it, Claude copies `checklist.md` into a `.features/<date>-<slug>/` directory in your project, then follows the checklist step by step — updating the copy as it goes. When it's done, the completed checklist stays behind as a record of what was built, why, and what the reviewers caught.

## Why this exists

Most people use AI coding agents like autocomplete — they type a request, get code back, and hope it's right. This works for small changes, but falls apart for anything non-trivial because the agent:

- **Doesn't understand your codebase** — it writes new code instead of reusing what's there
- **Doesn't ask questions** — it makes assumptions and builds the wrong thing
- **Doesn't review its work** — it ships the first thing that runs

This prompt fixes all three. It's a structured workflow that forces the agent to think before it codes.

### The Living Checklist

The prompt file IS the state. After every step, Claude updates checkboxes and fills in evidence fields in the file itself. This means:

- **You can see exactly where it is** — open the file mid-run and see what's done, what's next
- **Evidence is captured** — not just "did it" but "what it found" and "what it decided"
- **No context drift** — Claude re-reads its own progress before each step, staying on track even in long sessions
- **Auditable** — when it's done, you have a complete record of the entire development process

### The Council Pattern

The most interesting idea here: **the agent reviews its own work using independent sub-agents with different roles.**

Each reviewer runs in isolation — they don't see each other's reviews, which prevents groupthink. A Security Reviewer looks for vulnerabilities. A Quality Reviewer checks for bugs and complexity. A Devil's Advocate tries to break everything.

This catches real issues. Not because AI is a perfect reviewer, but because three reviewers with different mandates find different problems than a single pass ever would.

### The ReAct Clarification Loop

Instead of asking one round of questions and moving on, the agent runs a **think-act-observe loop**:

1. **Think** — What's the biggest thing I don't understand yet?
2. **Act** — Ask the user one focused question with concrete options
3. **Observe** — Update understanding, re-assess confidence
4. **Repeat** — Until "I could write a plan the user would approve without changes"

For trivial tasks, zero questions. For complex features, as many as needed. The agent decides.

## How it compares to winging it

| | Without /feature | With /feature |
|---|---|---|
| Planning | Agent guesses | Agent clarifies, scans, plans |
| Codebase awareness | Reads files as needed | Systematic pre-scan for reuse |
| Review | You review everything | 3 AI reviewers catch issues first |
| Bug investigation | Guess-and-check | Hypothesis-evidence-verdict |
| Progress tracking | Hope it remembers | Living checklist with evidence |
| PR quality | "Added feature" | Structured with decisions and context |

## Customization

The prompt is designed to work with any project out of the box. But you can customize it:

- **Quality gates** (Step 5): Replace the test/lint commands with your project's actual commands
- **Council roles** (Steps 4 & 6): Change the reviewer prompts to focus on what matters to your project (e.g., add a Performance Reviewer, remove Security if it's an internal tool)
- **Skip rules**: S-size features already skip the scan and council. Adjust the size thresholds if your "small" is different

## FAQ

**Does this work with other Claude Code models (Sonnet, Haiku)?**
Yes, but it works best with Opus. The council reviewers will use whatever model your session is running.

**How long does it take?**
S features: 2-5 minutes. M features: 10-20 minutes. L features: 20-40 minutes. The council reviews add ~1 minute each. It's slower than freeform coding, but the code that comes out is significantly better.

**Can I use this with Cursor / Copilot / other tools?**
No, this is Claude Code-specific. It relies on Claude Code's sub-agent system (the Agent tool) and slash command infrastructure.

**Will this work for my language/framework?**
Yes. The prompt is language-agnostic. The codebase scan, planning, and review steps work regardless of tech stack.

## About this repo

These are **example shapes to adapt**, not the system we run internally. At [Mentiora](https://mentiora.ai) we use a more advanced version of this workflow that's deeply integrated into our development pipeline.

We're sharing these patterns because we believe the approach matters more than any single implementation. Take what's useful, reshape it for your team, and make it your own.

## License

MIT — use it however you want.
