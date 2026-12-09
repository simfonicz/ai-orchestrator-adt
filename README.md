# AI Orchestrator - ADT

**An orchestrator for your AI Leadership & Development team, from planning to delivery, installed into any repo.**
ADT compresses your delivery stack to the fundamentals of Epics, Features and tickets. Every ticket moves from idea to merged code through a structured pipeline,
handled by specialist agent roles, and can be owned by a small team of delivery specialists. It increases speed and quality
and controls costs. ADT ensures agents build the right thing and check their own work against a clear definition of done, and to high quality and security standards.

## The Benefits of ADT

- 5x your AI Development speed and cut the bugs your AI writes.
- Built-in management reports show the progress of Epics, Features and tickets in
  clear, customisable dashboards.
- Control your costs with per-ticket and per-project token and cost tracking.
- Stop your agents writing the wrong thing and overcomplicating your requests.
- Run multiple agents in parallel on the same project without compromising quality.
- Shrink your development team and lifecycle to the minimum.
- Give your Product Owner visibility of the knowledge stored in the tickets and in the code.
- Let your agents do the building while you do the thinking.

## How ADT delivers them

ADT guides you and your agents through a controlled process that follows
developer best practice and uses the latest multi-agent AI methods (commands,
loops, skills, tools), leaving you to add the human value.

- **You stay in control at every step.** Every work item moves through
  `ideas → planned → building → qa → ready-to-release → done`, and each stage
  has a gate it must pass before the next one starts.
- **Clear tickets from the start.** `/adt-brief` turns an idea into a
  structured GitHub Issue that states the user-facing problem and how you will
  know it is solved.
- **A detailed plan with a Definition of Done you can check.** `/adt-plan`
  produces a spec: a reasoned design, an analysis of everything the change
  touches, and a **machine-checkable** Definition of Done.
- **The simplest solution wins.** Before building starts, a separate
  `adt-plan-quality-reviewer` asks whether this is the right thing to build and
  the simplest way to build it, and an `adt-dod-coverage-reviewer` checks that
  the Definition of Done covers the spec.
- **What gets built matches the plan.** The build works through the plan's
  steps and grades each one against the Definition of Done it was given, not
  against the agent's own account of what it did.
- **Surprises come to you.** Work found mid-build is fixed in the same change
  or raised with you. The agent has no way to quietly set it aside as someone
  else's problem.
- **Delivery is checked before you see it.** `/adt-qa-run` grades the work
  against the Definition of Done and compares it with the plan, and
  `/adt-release-check` confirms every gate is green before anything is offered
  for merge.
- **Nothing merges without your say-so.** When the gates pass, the agent
  offers the merge and you decide who merges.
- **Every ticket is closed properly.** `/adt-close` checks the merged change
  against what the ticket promised, records its cost, moves the card and writes
  a short retrospective. No half-closed tickets.
- **You know what each ticket cost.** Every session's token spend is recorded
  against its ticket and priced from a versioned price table (assuming full
  token prices).
- **Lessons carry forward.** Each close writes a retro, and a lesson worth
  keeping is written into the playbook it changes, so later tickets and other
  projects benefit.

You drive ADT by **typing `/adt-*` slash commands in Claude Code.** Each command
is a playbook the agent follows for one stage of the pipeline. There is no SaaS
to sign up for. Your backlog lives in **GitHub Issues**, mirrored to a local
cache so the agent never waits on the GitHub API. ADT is built for individual
developers and small teams shipping with an agent.

ADT supports GitHub and Claude Code today. GitLab, Jira, other agent harnesses
and other models are planned for future releases.

## What you get

- **Work measured against an objective standard.** `/adt-plan` turns a brief
  into a **spec**, not a task list: a *design* reasoned through (simplest first,
  alternatives weighed), an *impact analysis* of every surface the change
  touches, and a **machine-checkable Definition of Done** (`done_evidence`: a
  command that exits 0, a pattern in a rendered file, or a test that goes from
  red to green, never prose). Build, QA and release all measure against that
  same Definition of Done. Because it is objective, `/adt-build-todone` can
  drive an approved ticket through the pipeline on its own.
- **A backlog that is durable and fast.** GitHub Issues are the record (the
  ticket id is the Issue number GitHub assigns), and the agent works from a
  local copy at `~/.adt/<project>/cache/<type>/<stage>/<slug>.md`, so there is
  no API delay while it works. Your code repo stays code only. Full model:
  `docs/backlog-sync.md`.
- **"Done" means it is live.** A ticket reaches `done` only when its code has
  merged and runs on the live path, and closing it closes the Issue.
- **One command for each stage.** `/adt-brief`, `/adt-plan`, `/adt-build`,
  `/adt-qa-run`, `/adt-release-check`, `/adt-close`, `/adt-block` and more, one
  file each in `commands/`. The full catalogue, by stage:
  `docs/references.md`.
- **Independent reviewers on the changes that matter.** Review agents with
  their own context return one verdict with `file:line` findings:
  `adt-design-reviewer`, `adt-security-reviewer`, `adt-critical-path-reviewer`,
  `adt-forensic-investigator`, and the two plan-time reviewers
  `adt-dod-coverage-reviewer` and `adt-plan-quality-reviewer`. They are called
  in automatically on guarded paths.
- **Reviewers you can trust.** Each plan-time reviewer is scored against test
  cases, with the pass mark set before any result exists, and `adt_dod.py`
  reads that score to decide whether the reviewer may block a plan. A reviewer
  that has not passed still runs and its verdict is still recorded; it just
  cannot block on its own.
- **Risky code cannot be waved through.** Ticket settings (`track: full`,
  `ui_review_required`, `security_review_required`) decide which reviews are
  mandatory, and a guarded path triggers its review however small the change
  looks.
- **A pipeline you can predict.** Work only moves forward, with two bounded
  exceptions: a failed QA goes back to building, and `/adt-build-todone` drives
  an approved plan up to the merge offer. Which commands loop and which run once
  is marked on each command; the reasoning is in
  `docs/loops.md`.
- **See what your process costs.** Every ticket carries a dollar cost
  (`docs/cost.md`). `adt_lane_cost` goes further and prices
  each stage of the lifecycle and what its gates caught
  (`docs/gate-tax-report.md`). Every figure is
  recomputed from committed inputs, so you can check the numbers yourself.
  `docs/lane-overhead-review.md` walks the pipeline at three ticket sizes and
  ranks the steps by how much time cutting them would save.
- **Management reports for the people you report to.** Epics, Features and
  tickets on a timeline, with owners, plan against actual, and cost. See
  [Management reports](#management-reports) below.
- **Nothing extra to install.** The engine in `tools/` uses only the Python
  standard library: `adt_sync` keeps the cache and Issues in step, `adt_watch`
  syncs in the background and renders the board and reports, `adt_dod` grades
  the Definition of Done, `adt_cost` and `adt_lane_cost` price the work, and
  `build_kanban` and `management_report` draw the board and the report.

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

## Safety rails: you stay in control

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

## Know what every ticket cost

Every session's `Stop` appends a row to a machine-local, gitignored ledger.
`tools/adt_cost.py` is the only place a row becomes money, from a versioned
per-model table in `defaults/pricing.json`. A stamped cost records which price
version priced it, so a rate correction never silently rewrites history.

Every number says how it was reached (`measured`, `estimated`, `legacy`), and
anything not fully measured renders with a `~`. A ticket with no rows renders
`$ —`, never `$0.00`: "we didn't capture it" and "it was free" are different
facts. The board shows a per-card cost and a running total across the cards
currently visible. Full model: **`docs/cost.md`**.

## Management reports

ADT writes a management report beside the board, at
`.adt/management-report.html`, and the board-sync watcher keeps it up to date.
It gives a Product Owner or manager a view of delivery without reading tickets
or code.

- **Epic › Feature › Ticket.** Every ticket sits under its Feature, and every
  Feature under its Epic. Start with all Epics, open one to see its Features,
  and open a Feature to see its tickets. Tickets not yet grouped appear under
  "Unassigned", and `/adt-group` proposes a grouping for the Product Owner to
  approve.
- **Progress at a glance.** Each level shows how many Epics, Features and
  tickets it holds, the percentage done, and how many are in flight, still
  ideas, or blocked, with a stage bar that shows the same split.
- **A timeline of the work.** Each row is a bar on a timeline. Show actual
  dates, planned dates, or plan against actual, zoom between quarter, month and
  week, and label the axis by week number or date.
- **Cost against budget.** Actual cost is shown at every level, and plan cost
  and cost variance appear when you show the plan. An Epic or Feature with its own plan dates or budget is
  measured against them, with the roll-up of its tickets alongside.
- **Choose your columns.** Product owner, dev, plan and actual start and
  finish, finish slip, plan cost, actual cost and cost variance. Your column
  and view choices are remembered in your browser.
- **Easy to share.** The report is one self-contained file that loads nothing
  from the network, so it opens offline and can be sent to anyone.


## Licence

**Apache License 2.0**, the whole repository. No split, no reserved use, no
commercial tier. Run it, fork it, modify it, ship it in production, build a
product on it — the only obligations are Apache-2.0's own: keep the notices,
state what you changed, and don't use the project's name to imply endorsement.

See `LICENSING.md` for what that means in practice and why the earlier
MIT/BSL split was withdrawn.

Security contact: [`SECURITY.md`](SECURITY.md). What ADT does and does not send over the network:
[`docs/security-posture.md`](docs/security-posture.md).
