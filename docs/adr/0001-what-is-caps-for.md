---
title: What is caps for?
date: 2026-12-04
---

# What is caps for?

> **Directive for the implementer**: when implementing this ADR, invoke the `plans` skill to produce the corresponding plan artifact. Do not begin implementation without a plan.

## Context

The maintainer's attention is going to the wrong things, in two ways.

- **Maintenance is still the human's to drive.** Documentation, bug
  fixing, dependency updates, refactoring and vulnerability patching
  should be continuous and largely automated. The tools built to automate
  some of it, such as proj-site, need maintaining by the human too.
- **myelin defers too much.** It makes the human state intent down to
  levels where an agent's decision would do, and treats every recorded
  decision as equally the human's. When circumstances change, re-deciding
  the details comes back to the human.

Two pieces of evidence, both in discovery note 0001:

- On 2026-12-03 the maintainer spent an afternoon deciding what stays in
  myelin's README and what moves to its site. The intent recorded in
  myelin's ADR 0007 had not changed, only how it was met, and an agent
  could have worked most of that out from the intent.
- On 2026-12-04 a run of documentation work in caps followed from one
  sentence of intent, but the human still approved every step, because
  nothing said which calls were an agent's to make.

caps had no record of why it exists. This is that record. It is written
as an ADR under myelin 0.6.2, the only decision record available at the
time.

## Decision

**caps is for everything below the decisions the human owns.** The human
owns fewer, higher-level decisions, and agents decide and do the rest:
they infer the decisions that follow from the human's, and find, plan,
do and review the work.

The shape of that purpose:

- **One capability pattern, set up as many instances.** An instance is a
  lead with a team, and provides one capability: documentation, bug
  fixing, dependency updates, refactoring, vulnerability patching,
  implementing decisions. Planning, testing and skill authoring belong to
  teams, and teams' work runs in parallel wherever it can.
- **Work need not start from a decision.** Most maintenance work has no
  decision upstream. Teams find it.
- **The boundary between the human and the agents is not fixed.** In
  myelin it sits at the ADR, because the human owns every ADR. In caps
  agents write and revise their own decision records below the human's,
  so the agents' side grows upwards to meet the decisions the human
  keeps.
- **The test for how far agents go.** Agents do as much as possible
  without the human, but not so much that understanding and reworking
  what they did, when the human wants a change, becomes painful. The
  underlying question is how little human input an agent can take and
  still faithfully build what the human meant.
- **caps is where this is tried.** It imports the relevant myelin
  structures, brings them in line with discovery note 0001, and tries
  the team idea on them. myelin itself is not changed.

This record is the root decision record of caps: authored by the human,
not adoptable by agents, and every other record derives from it. There
is no separate problem-statement artefact.

Not decided here: what caps starts from (the next record), how ownership
of a decision record is recorded and changes hands, where the boundary
sits and who moves it, and whether caps is absorbed into myelin or stays
a separate project.

## Alternatives considered

- **caps as a more capable right-hand side of myelin** (everything after
  the ADR: plan, implement, review, land, done by parallel teams).
  Rejected as too narrow. It keeps the human owning every decision, and
  it admits only work that starts from an ADR. Today the two framings
  come to the same thing; the difference between them is the point.
- **A separate problem-statement artefact for the why** (the question
  myelin #237 leaves open). Rejected: discovery note 0001 considered a
  separate record of intent above the decisions and dropped it, because
  it splits levels artificially. Level is a record's position in the
  graph, not a type.
- **Making the change in myelin.** Rejected: myelin is in use in other
  projects, and changing its decision records there would break them.
- **Writing this record as a plain document after uninstalling myelin.**
  Lighter, but with no review and no trailers. Not chosen.

## Consequences

- Every later record in caps is checked against this one. "What does
  caps start from?" is the first to derive from it. Under myelin 0.6.2
  that link can only be prose.
- This record and the next are the first to be converted to the decision
  record form, once the skills are reworked. Its root status (human
  authored, not adoptable) is stated in prose until that form can record
  it.
- A team sketch comes after the decision-record model. Without a rule
  for which calls are an agent's to make, a team can only be a better
  right-hand side of myelin.
- Moving the boundary changes what myelin's left-hand side is, so caps
  is a larger change to myelin's core than a better right-hand side
  would be. That bears on whether caps is absorbed or stays separate.
- The purpose relies on terms the discovery on the decision graph has
  still to define: owner, author, adoptable, derivation. Revisit this
  record's wording when that discovery settles them.

## References

- `docs/discovery/0001-capability-pattern.md`: the problem, the pattern,
  the test and the framing this record states.
- myelin #237 (a stage 0 for the problem statement) and #185 (principles
  and long-form thinking): this record is a concrete answer to test for
  where top-level, human-owned records come from.
- myelin ADR 0007 (README requirements and opinions): the worked example
  in Context.
