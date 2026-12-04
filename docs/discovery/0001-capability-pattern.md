---
title: A single capability pattern for teams of agents, and how much they may do without the human
status: in-progress
date: 2026-12-04
---

# A single capability pattern for teams of agents, and how much they may do without the human

## Problem

The maintainer's attention is going to the wrong things, in two ways.

1. **Maintenance is still the human's to drive.** Documentation, bug
   fixing, dependency updates, refactoring and vulnerability patching
   should be continuous and largely automated. The tools built to
   automate some of it need the human too: proj-site was built to take
   documentation and project-visibility work off the maintainer, and now
   needs maintaining and troubleshooting itself.
2. **myelin defers too much.** It makes the human state intent down to
   levels where an agent's decision would do. It treats every recorded
   decision as equally the human's, so when circumstances change,
   re-deciding the details comes back to the human. There is one rule
   for what needs human attention, where it should loosen or tighten
   with the work.

The worked example: on 2026-12-03 the maintainer spent an afternoon
deciding what stays in myelin's README and what moves to its proj-site.
ADR 0007 (README requirements and opinions) recorded the README's
contents before proj-site existed, and myelin could not change any of
it without the human. The intent in that ADR (a new user meets the
operating contract before running anything, friction stays low, no
duplicated material that can drift) did not change. Only how it was met
did, and an agent could have worked most of that out from the intent.

Several longer-standing strands came together in the same picture:

- myelin's review loop and revision process, with their verdicts on
  downstream artefacts, work well and should extend to more of myelin.
- Parts of myelin that are bundled should split out, e.g. testing with
  its own planning and implementation loop.
- Planning and implementation are linear and should run in parallel
  wherever they can.

The aim is **one capability pattern, set up as many instances** to
provide different capabilities.

## What we've covered

### Where this work lives: not decided

caps is a separate repository because the form is not known yet. It may
be absorbed into myelin, or follow proj-site as a separate project used
alongside myelin (as myelin's discovery 0007, core plus extensions,
proposes for roadmap). For now caps is a space to think and test in.

### The pattern: a lead with a team, at any depth

- An instance is a **lead** (a "Head of …") with a **team**. The pattern
  is recursive: a team member can itself be a lead with a team, so there
  can be any number of layers between the lead and the agents doing the
  work.
- Roles vary between instances. Finders (survey the repository for work),
  planners (estimate the work a job needs), doers (do it) and reviewers
  (judge how closely the result matches the intent) are examples, not a
  fixed set. Not every role need report to the lead.
- The **lead decides and does none of the work**. It is responsible for
  what work gets done and for its quality. It combines its team's reports
  and orders more work, or decides not to. If the docs were judged up to
  date yesterday and nothing has changed, no effort is spent.
- **Leads both react and act on their own initiative.** A new PR starts a
  round of checking, but a lead also looks for work unprompted. How
  proactive a lead is differs by capability: a documentation lead now and
  then improves the language or reorganises the site, while a security
  lead red-teams and patches continuously.
- **Finding and doing are the two halves of a team.** For documentation:
  find what needs improving and what new docs are missing, then write
  them. The same split fits bugs, dependencies, refactoring and
  vulnerabilities.

### The Delivery Manager: the human's single point of contact

The maintainer talks to a **Delivery Manager**, which gathers from the
Heads of … and runs a team that sorts, triages and prioritises the work
that needs the human. It is itself an instance of the pattern, whose
output is a prioritised queue of things that need the human.

### How much agents may do without the human

**The test.** Agents do as much as possible without the human, but not
so much that understanding and reworking what they did, when the human
wants a change, becomes painful. In principle this can be measured: how
much the human had to read, and how much had to be undone.

**Prototype against product is not the setting.** Either can need more
human involvement: a prototype because the idea is still vague and the
human's thinking develops through it, a product because it is deployed
into a service. Splitting this into "how settled is the intent" and
"what does drift cost" was considered and rejected: both are about
intent. The underlying question is one:

> How little human input can an agent take and still faithfully build
> what the human meant? How much can it be relied on to infer?

myelin today answers "very little inference". The Delivery Manager's job
becomes guarding intent: deciding which decisions only the human can
make, which an agent can infer from what the human has already said, and
possibly checking afterwards whether the inferences held, so the line
can move as trust builds.

### Decision records: one artefact type, a graph, ownership per artefact

The thinking moved in three steps.

1. **Separate the intent the human holds from what follows from it.** In
   ADR 0007 the intent is the human's; the README/site placement follows
   from it and could be re-decided by an agent, with reviewers checking
   against the intent. The maintainer agreed this division is right.
2. **Ownership belongs to a whole artefact, not part of one.** Marking
   parts of one ADR as owned and others as changeable is fiddly. Intent
   comes at many levels ("a low-friction UX", "use Svelte for the
   frontend"), and the human may want a specific, low-level choice to
   stick as much as a broad one. Some decisions are the human's; others
   are inferred by agents as extensions of the human's.
3. **A separate "record of intent" upstream of ADRs was considered and
   dropped.** It splits levels artificially, other levels could always be
   found, and they cannot all be listed. The current direction instead:
   **rename the ADR to a decision record (DR), and let a DR derive from
   other DRs.** Level is then a DR's position in the graph, not a type.

The resulting picture, to test:

- Every DR has an **owner**: the human, or an agent that inferred it from
  a DR above it.
- To hold part of a decision and let the rest go, split it into two DRs
  with different owners (in the spirit of myelin's #128: split units
  until they line up).
- An agent may revise a DR it owns, provided reviewers confirm it still
  serves the human-owned DRs above it. A change to a human-owned DR goes
  to the human through the Delivery Manager.
- The human can **adopt** an agent's DR (make it theirs, so it sticks)
  and **let go** of one of theirs.

### Connections to existing myelin work

- `docs/discovery/0003-escalation-and-orchestration.md`: four kinds of
  "this needs a human", and the conclusion that a merge-time landing gate
  is the wrong framing (#233).
- `docs/discovery/0007-core-plus-extensions.md`: a core with projects
  built on it.
- Roadmap #198, strand 3 (how agents are organised and reviewed):
  extending the review loop, reviewers as agent definitions, more
  reviewer personas.
- #119 (testing as its own process), #234 (plan steps that can run in
  parallel), #84 (numbering races under parallel agents), #143
  (concurrent sessions collide), #57 (updater), #219 (security review
  before release).
- #237 (a stage 0 for capturing the problem and preferences) and #185
  (principles and long-form thinking): candidates for where top-level,
  human-owned DRs come from.
- #94 (decision decomposition) and #120 (dependencies between ADRs recorded
  only as prose): both ask for DRs that derive from DRs.

### [2026-12-04] Evidence: a documentation team's work, done by hand

Right after this note landed, the same session did a run of
documentation work: it rewrote the site overview, brought the week's
weeknote up to date (twice), added a README, and gave the GitHub repo a
description and a link to the site (caps PRs #4 to #6). The maintainer
observed that this is exactly what the documentation team would do
autonomously. Mapped onto the pattern:

- **Finders.** The agent spotted the weeknote calling the overview "in
  flight" after it had merged. The maintainer spotted the missing README,
  repo description and `dev` branch. A finder comparing the repository
  against a checklist of what a project should have could have caught all
  of these. myelin's setup check did not flag the missing `dev` branch,
  because the trunk falls back to `origin/HEAD`.
- **Doers.** Writing the overview, README, description and weeknote.
- **Reviewers.** The only check was proj-site's site check, which
  confirms each PR adds an entry but not that what the entry says is true
  or complete. The agent's own slip (listing a merged change as in flight)
  passed it. A reviewer judging content against the repository's actual
  state would have caught it.
- **What needed the human.** One sentence of intent ("caps is for
  capabilities"). The overview, README, description and weeknote all
  followed from it and from this note. The human also approved each step,
  which is the kind of call a documentation lead could make instead.

This supports the central question above: a single sentence from the human
was enough for the rest of the work to follow. It also gives a concrete
first test for the documentation instance: given that sentence and this
note, could a team produce the same changes, catch the weeknote slip, and
bring the human nothing but the intent question?

### [2026-12-04] What caps is, relative to myelin: everything below the decisions the human owns

The maintainer asked whether caps is a more capable version of myelin's
right-hand side: everything after the ADR (plan, implement, review, land).
Partly, and the agreed framing goes further.

**Where it matches.** myelin's right-hand side runs one artefact at a
time, in a line, started by the human. Teams of finders, planners, doers
and reviewers, in parallel, are a more capable version of it.
"Implementing decisions" was on the original list of capabilities, and
the strands about wider review loops, splitting out testing and running
in parallel are all improvements to that side.

**Where it goes further:**

- **Work that doesn't start from a decision.** The right-hand side starts
  only from an ADR. Most maintenance work (stale docs, bugs, outdated
  dependencies, vulnerabilities) has no decision upstream: finders
  discover it. That is a new way into the process, already an open
  problem on myelin's roadmap #198 ("entering the process at a later
  stage: maintenance, bug fixes with no ADR").
- **The boundary moves.** In myelin the ADR marks where the human's work
  ends and the agents' begins. Decision records with an owner each (above)
  remove that fixed line. Agents would write and revise their own DRs
  below the human's, working on what is now the left-hand side, and the
  Delivery Manager controls where the boundary sits.

**The framing, agreed with the maintainer:** caps is everything below the
decisions the human owns, not everything right of the ADR. Today the two
come to the same thing, because myelin makes the human own every ADR. The
difference is the point: the human wants to own fewer, higher-level
decisions, and the agents' side grows upwards to meet them.

**Consequence for where caps lives.** A better right-hand side would
naturally become part of myelin. Moving the boundary also changes what
myelin's left-hand side is, so it is a larger change to myelin's core,
which bears on the open question of whether caps is absorbed or stays
separate.

### [2026-12-04] The route: bring myelin's structures into caps, rework them, then try a team

**The order changed.** This note's first next step was to sketch the
documentation team. The decision-record model now comes first. Without a
rule for which calls are an agent's to make, a team sketch can only
produce a better right-hand side of myelin: in the evidence entry above,
the human still approved every step. The change is not made in myelin,
which is in use in other projects and would break. caps takes a copy of
the relevant myelin structures, brings them in line with this note, and
then tries the team idea on them.

**What is imported.** Five skills from myelin 0.6.2: `adr` (to be renamed
`dr`), `history`, `git-workflow`, `setup` and `facilitated-discovery`.
Left out, to belong to teams in caps:

- `plans`, because myelin planning is linear and caps execution should
  run in parallel;
- `skill-forge` and `test-first-workflow`, which are monolithic in the
  same way.

myelin is uninstalled from caps first, so the import is neither governed
by the installed copy nor competing with it for the same triggers. The
import is then unchanged, as a local plugin that records its base
version, with the import commit carrying an `Origin:` trailer pinned to
the myelin 0.6.2 revision. Renaming, cutting the references to plans and
any split of skills wait for the rework, since the discovery below will
rewrite the same text.

**Two records come before the import.** caps needs a statement of why it
exists, and of the fact that its skills started life as myelin 0.6.2.
myelin #237 asks whether a problem statement is its own artefact or the
opening of a discovery note. The answer to test here follows from step 3
of "Decision records" above: no new type, but a root decision record,
authored by the human, from which everything else derives. There are two
questions, so two records:

1. What is caps for?
2. What does caps start from?

The second derives from the first, which makes it a real case of a DR
deriving from a DR. Both are written as ADRs under myelin 0.6.2 before
the uninstall, and become the first records converted to the DR form.
Under 0.6.2 the link between them can only be prose.

**Who lands a DR, from the maintainer.** This is one of the reasons for
moving from ADR to DR.

- If the human made any of the decisions that go into a DR, the human
  lands it and is identifiable as owning those decisions.
- If the human made none (an agent inferred the DR, with one or more of
  the human's DRs upstream), the agent lands it and is identifiable as
  its author.
- The human can adopt an agent-authored DR, and can also allow a DR to be
  adopted by agents. So besides the author there may need to be an
  "adoptable" tag, to tell what must stick from what can change.

The agent's reading of this, not yet agreed: author and adoptable are two
properties. Author is a fact about how the DR came to exist and never
changes. Adoptable is the current state and changes when the human adopts
or releases a DR, so it is the one a landing test would read. Agents in
caps commit and merge under the maintainer's git and GitHub identity, so
"who merged" cannot identify the author: authorship has to be recorded
explicitly.

**`git-workflow` is central, and may need splitting.** Most of the effort
in myelin went into `git-workflow`, and the maintainer expects much of it
to be central to caps. The rework should go carefully through it and the
DR skill together, particularly a DR deriving from a DR. The maintainer
asked whether it has become bloated and should split into separate skills
(branching, worktrees, pull requests), noting that `history` is largely
git in practice. The agent proposed a different cut, not yet agreed:

- **Workspace and landing**: `begin`, `land`, worktrees, pull requests,
  the merge and cleanup (Rules 5 to 8, 10, 11, 13 and 14). Nearly all of
  it is in the script, behind one trigger.
- **Decision graph**: the trailers, derivation, the verdicts on a
  revision's downstreams, the gate at land, ownership, and the three
  `history` queries (Rules 9 and 15, plus all of `history`). `history` is
  the read side of the trailers `git-workflow` writes, and `land` already
  calls its script.

**What the discovery on the decision graph has to cover.** Much of the
machinery for a DR deriving from a DR exists: `Derives-From` is keyed on
paths, `history downstream` follows it transitively, and a revision must
give a verdict on every downstream. What needs working out:

- **Who lands**, as above, and where author and adoptable are recorded.
- **Derivation.** The ADR skill keeps "produced from" (`Derives-From`) and
  "relies on" (a prose References section) as different relations. The
  agent's view is that a DR deriving from a DR moves the second into the
  graph, so both need redefining. The maintainer did not follow this
  reasoning; it is to be gone through.
- **Revision.** `land` defers an untouched downstream "until a plan
  derives from it", which needs a new condition once plans are gone. More
  generally, the revision process needs rethinking for several teams
  working asynchronously.
- **What an artefact is.** `git-workflow` defines it by a table of
  governing skills, three of which caps drops. To be gone through.
- **IDs.** Branch names take the artefact's number, which races under
  parallel agents (#84). Numbering has been a perennial problem and needs
  a rethink.

## Open questions

- **Decision records.** How author and adoptable are recorded (frontmatter
  or a trailer; who merged the DR cannot serve, see the 2026-12-04 entry
  on the route) and how a DR changes hands. How DR-to-DR derivation fits
  the revision process and verdicts. How a discovery note relates to a
  top-level DR. What replaces plans as the unit a team works from.
- **Trust.** How the system decides how much an agent may infer, whether
  that differs by capability or by part of the graph, and how inferences
  are checked against the test (what the human had to read, what had to
  be undone).
- **The Delivery Manager.** What it brings the human, in what form, and
  how often; how it ranks items across Heads of ….
- **Leads.** What starts a round, how proactive each lead is, and what
  limits a lead's spending of effort. How a lead's instance is set up:
  which roles, which layers, which reviewers.
- **Parallel work.** How parallel teams and agents avoid colliding on
  branches, numbers and the main checkout (#84, #143).
- **Running it.** Which host-harness features to use (agent definitions,
  hooks, the Workflow tool, scheduled tasks) for continuous and parallel
  work.
- **Where it lives.** Whether caps becomes part of myelin or a separate
  project.

## Next steps

In order, as agreed on 2026-12-04:

1. Write the two records, "What is caps for?" and "What does caps start
   from?", as ADRs under myelin 0.6.2.
2. Uninstall myelin from caps.
3. Import the five skills, unchanged, as a local plugin recording its base
   version, 0.6.2.
4. Run discovery on the decision graph, as a second note deriving from
   this one, covering the list in the entry above. Rework ADR 0007 on
   paper as a small DR graph (the human-owned intent above, an
   agent-owned placement DR below) as its test case, alongside the two
   records from step 1.
5. Rework the skills from that note: the `dr` skill, the decision graph,
   and workspace and landing.
6. Sketch the documentation team's instance (roles, what starts a round,
   what it brings the human) and run it.

Not yet placed in that order:

- Take the DR idea, with #94 and #120, through discovery in myelin when
  it is ready, since it changes myelin's core artefacts.
- Review the host harness's features for continuous and parallel work
  before designing how instances run.
