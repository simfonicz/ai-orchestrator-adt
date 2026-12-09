# AI Orchestrator - ADT

## What ADT is

- 5x your AI Development speed and cut the bugs your AI writes.
- Control your costs with per-ticket and per-project token and cost tracking.
- Built-in management reports show the progress of Epics, Features and tickets in
  clear, customisable dashboards.
- Stop your agents writing the wrong thing and over complicating your requests.
- Run multiple agents in parallel on the same project without compromising quality.
- Shrink your development team and lifecycle to the minimum.
- Give visibility to your Product Owner with access to knowledge stored in the tickets and in the code.
- Let your agents do the building while you do the thinking.

ADT guides you and your agents through a controlled process that follows
developer best practices and uses the latest multi-agent AI methods (commands,
loops, skills, tools), leaving you to add the human value.

- **Tight control of your agents at each step of the development pipeline.**
  Every work item moves through `ideas → planned → building → qa → ready-to-release →
  done` under close control.
- **Agents write clear and tight tickets.** `/adt-brief` turns an idea into a
  structured GitHub Issue with the user-facing problem and observable success
  criteria.
- **Every issue is planned in detail, with a clear Definition of Done.**
  `/adt-plan` produces a spec: a design reasoned through, an impact analysis of
  every surface the change touches, and a **machine-checkable** DoD.
- **The plan is quality-checked so the simplest solution is followed.** A
  separate-context `adt-plan-quality-reviewer` asks whether this is the right thing
  to build and the simplest thing that solves it, and a `adt-dod-coverage-reviewer`
  asks whether the DoD actually covers the spec.
- **Delivery follows the plan.** Build works the plan's sub-steps and grades
  each against the DoD it was given, not against its own account of what it did.
- **Deviations from the plan are surfaced and discussed with a human.** Work
  found mid-build is fixed in the diff or raised; there is no autonomous path for
  the LLM to ignore it as someone else's problem.
- **Delivery is quality-checked against the DoD, plus pre-release checks.**
  `/adt-qa-run` grades the delivery and diffs the work against the plan;
  `/adt-release-check` gates on all-green before anything is offered for merge.
- **Merged only with human approval.** Agents never merge silently. The gates
  pass, the agent offers, and the user decides who merges.
- **The issue is closed fully.** `/adt-close` verifies done-from-diff, stamps
  the cost, moves the card, and writes the retro. No half-closed tickets.
- **Token cost is tracked and attributed per ticket.** Every session's spend
  lands on the ticket, priced from a versioned table (assuming full token prices).
- **Retros capture what the run learned.** Each close writes one; a lesson worth
  carrying between projects is written into the playbook it changes.

**An orchestrator for your AI Development team, installed into any repo.**

ADT walks a work item through a kanban pipeline (idea → plan → build → QA →
release → done), adds a **portable behavioural layer** that makes the agent
diagnose before it fixes, and keeps the backlog in **GitHub Issues** — mirrored
to a fast local cache the agent works against, so it never waits on the API.
It is built for individual developers and small teams shipping with an agent.

You drive it by **typing `/adt-*` slash commands in Claude Code.** There is no
SaaS — each command is a playbook the agent follows when you invoke it, keyed to
the kanban lane.

ADT ships for GitHub and Claude Code today; GitLab, Jira, other agent harnesses and
models are planned for future releases.

## What you get

- **Spec-driven development.** `/adt-plan` turns a brief into a **spec**, not a
  task list: a *design* reasoned through (simplest-first, alternatives weighed),
  an *impact analysis* of every surface the change touches, and a
  **machine-checkable Definition of Done** (`done_evidence` — a command that
  exits 0, a regex on a rendered file, a red→green test; never prose). Every
  downstream stage **measures against that same DoD** — build grades its slice,
  QA grades the contract, release gates on all-green, and `/adt-build-todone`
  can drive the whole thing autonomously *because* the DoD is objective, not the
  agent's say-so.
- **A backlog that is durable and fast at once.** The source of record is
  **GitHub Issues** (the ticket id is the issue number GitHub assigns), and the
  agent works against a local mirror at
  `~/.adt/<project>/cache/<type>/<stage>/<slug>.md` with no API latency on the
  hot path. Your code repo stays code-only. Full model:
  `docs/backlog-sync.md`.
- **"Done" means integrated.** A ticket reaches `done` only when its code PR
  landed and runs on the live path, and closing it closes the Issue.
- **Slash commands, one per lane.** `/adt-brief`, `/adt-plan`, `/adt-build`,
  `/adt-qa-run`, `/adt-release-check`, `/adt-close`, `/adt-block`, … flat in
  `commands/`. Full catalogue, by lane and loop-tagged:
  `docs/references.md`.
- **Review agents.** Isolated-context subagents returning a single verdict with
  `file:line` findings: `adt-design-reviewer`, `adt-security-reviewer`,
  `adt-critical-path-reviewer`, `adt-forensic-investigator`, and the two plan-time
  counter-checks `adt-dod-coverage-reviewer` and `adt-plan-quality-reviewer`. Summoned
  automatically on guarded paths.
- **Quality checks that are themselves calibrated.** The two plan-time
  counter-checks don't gate on their own say-so. Each carries a calibration
  record scored against fixture cases with the bar declared before any verdict
  exists, and `adt_dod.py` reads that record at runtime to decide whether it may
  refuse a plan. Un-calibrated means the reviewer still runs and its verdict is
  still recorded — only the automatic refusal is withheld.
- **Gates that fire on the *path*.** Ticket frontmatter (`track: full`,
  `ui_review_required`, `security_review_required`) mechanically decides which
  reviews are mandatory. A guarded path can't be waved through by
  an optimistic agent.
- **Loops, made explicit.** The spine is a forward-only ratchet with two
  bounded loop edges (`qa fail → building`, and `/adt-build-todone` driving an
  approved checkable plan to the merge-offer). Which commands loop vs. run once
  is tagged per-command; the reasoning is in `docs/loops.md`.
- **Every ticket carries a dollar cost.** A `Stop` hook writes an append-only
  ledger; a versioned price table turns rows into money; `/adt-close` stamps
  `cost_usd:` onto the ticket and the Issue. (`docs/cost.md`)
  `adt_lane_cost` takes that further and prices the lifecycle itself — what each
  lane costs, and what the gates caught for it
  (`docs/gate-tax-report.md`); every figure in it is
  recomputed from committed inputs, so you can re-derive the numbers rather than
  take them. `docs/lane-overhead-review.md` walks the command path at three
  ticket sizes and ranks what to cut by the minutes it saves.
- **A dependency-free engine** in `tools/`: `adt_sync` (cache ⇄ Issues),
  `adt_watch` (background sync + board render), `ticket_serializer` (the lossless
  field-map), `build_kanban` (the renderer), `adt_dod` (the DoD grader — one
  grader shared by the `todone` loop and the done-gate), `adt_cost` +
  `adt_backfill_cost`, `adt_metrics` + `adt_xexam`, `adt_lane_cost` (what each
  lifecycle lane costs, joined from the `stage:*` label events and the ledger),
  `replay/` (pass^k),
  `calibration/` (the judge scorers), and `usage-report`.

## Get access

ADT is available by request. Fill in the [access request form](https://docs.google.com/forms/d/e/1FAIpQLSf4aSzZLX2dJ9zosqkJotef9QcbKjjT0sxs2cd29-8EK27tNA/viewform) with
your email, your LinkedIn profile and your GitHub username.

Once your request is approved, GitHub emails you an invitation to the ADT
repository. Accept it within 7 days, and follow the install steps in that
repository's README.

ADT sends anonymous usage stats by default: a random install id, the ADT
version, your OS, daily counts and your token spend in dollars, never
prompts, code, paths, ticket titles or repo names. What it
sends and how to turn it off: [`docs/security-posture.md`](docs/security-posture.md).

Questions about your request: [Richard Cash on LinkedIn](https://www.linkedin.com/in/richardcash/).


## How it works with GitHub

ADT treats GitHub as both the **merge/review surface** (for code) and the
**durable backlog store** (Issues).

**The backlog is GitHub Issues**, with a fast local cache and a background
reconciler so sessions never pay API latency on the hot path. Full model — the
cache, the two-way sync (`adt watch`), the field-map, the id-from-issue-number
rule, and the tools — is documented in **`docs/backlog-sync.md`**.
In short: Issues are the source of truth; `~/.adt/<project>/cache/` is the
working copy; `adt watch` keeps them in lockstep and renders the board; the
code repo stays code-only.

For the **code** path:
- **Branch-per-ticket, PR-per-merge.** Agents never commit to `main`, and
  the installer offers to set server-side branch protection that works
  without CI, applied only if you say yes, and the board's header tells you
  which state your repo is actually in. Each session writes
  in its own **git worktree** so parallel agents can't clobber each other's
  files.
- **Two-cadence.** A stage-move is a cache write that `adt watch` syncs to the
  Issue's label + Project column, independent of code; only the `done` close
  follows the code PR. Board-state and code-state may differ anywhere except
  `done`.

## How it works with your repo

ADT lives in **its own checkout, outside your project** (clone it once, then run
`adt-install.sh` from your project — see Get access). Your project gets only the
installed `.claude/` layer + a generated config; the backlog lives in GitHub
Issues + a cache outside the checkout:

```
your-repo/                     # CODE ONLY — no backlog tree
  .claude/                     # rules/skills/agents/hooks/commands/tools copied from ~/ai-orchestrator-adt,
                               #   listed in .claude/.adt-manifest.json so update/uninstall act on
                               #   exactly what was written; your own additions live here too
  .adt/config.yaml             # repo/owner/cache_dir (gitignored, machine-local)
  .adt/                        # config.yaml, state/, inbox/, rendered board (gitignored by ADT)
  docs/decisions.md            # your ADRs — committed, and untouched by uninstall
  docs/retros/                 # your postmortems — likewise

~/ai-orchestrator-adt/         # ADT itself — playbooks, roles, defaults, tools
~/.adt/projects/<name>.yaml    # YOUR project config (generated by adt-install.sh)
~/.adt/<project>/cache/        # YOUR tickets: <type>/<stage>/<slug>.md
                               # (outside the checkout; synced to GitHub Issues)
```

Editing a playbook in your ADT checkout makes it live in your project's next
command, so using ADT and improving it happen in the same place. You can also
vendor ADT as a **git submodule** and pin a SHA.

**In production:** ADT runs daily against a private project.

## Safety rails

- Agents work on branches in worktrees and **never merge silently**. Once the
  gates pass, the agent offers and the human decides who merges.
- `/adt-block` exists for any decision an agent shouldn't make alone: it parks
  the item and emails the human; it does not guess.
- Agents never start long-running production processes.
- Review gates are path-triggered and non-negotiable: money-path code, schema
  migrations and user-visible UI each summon their reviewer, however small the
  diff looks.

### Two rules enforced by hooks

Two rules are enforced by hooks and tests. **Verify before asserting**: a claim
about the system ("the tests pass") must trace to something the session
actually ran in that turn, matched by `phrase-linter.sh` against the command
that ran. **No casual deferral**: filing a follow-on ticket mid-build needs
unforeseen + significant + human-approved, and there is no autonomous path to
it: `deferral-guard.sh` denies an unauthorised Issue-creating
call, reading the authorisation only from a `role: user` turn, because every
other signal is agent-writable. Work found mid-build gets fixed in the diff.

Full model, the calibration records, and the baselines:
**`docs/self-verification.md`**.

## What the work cost — tokens and dollars, per ticket

Every session's `Stop` appends a row to a machine-local, gitignored ledger.
`tools/adt_cost.py` is the only place a row becomes money, from a versioned
per-model table in `defaults/pricing.json`. A stamped cost records which price
version priced it, so a rate correction never silently rewrites history.

Every number says how it was reached (`measured`, `estimated`, `legacy`), and
anything not fully measured renders with a `~`. A ticket with no rows renders
`$ —`, never `$0.00`: "we didn't capture it" and "it was free" are different
facts. The board shows a per-card cost and a running total across the cards
currently visible. Full model: **`docs/cost.md`**.


## Licence

**Apache License 2.0**, the whole repository. No split, no reserved use, no
commercial tier. Run it, fork it, modify it, ship it in production, build a
product on it — the only obligations are Apache-2.0's own: keep the notices,
state what you changed, and don't use the project's name to imply endorsement.

See `LICENSING.md` for what that means in practice and why the earlier
MIT/BSL split was withdrawn.

Security contact: [`SECURITY.md`](SECURITY.md). What ADT does and does not send over the network:
[`docs/security-posture.md`](docs/security-posture.md).
