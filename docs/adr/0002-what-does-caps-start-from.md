---
title: What does caps start from?
date: 2026-12-04
---

# What does caps start from?

> **Directive for the implementer**: do the uninstall and the import this record decides directly, at the maintainer's request. Later work under this record is done by teams, once caps has them.

## Context

caps exists to try a decision-record model and teams of agents
(discovery note 0001). The model needs changes to myelin's
workflow: an ADR becomes a decision record (DR), and a DR can derive
from a DR. Those changes cannot be made in myelin itself: it is in use
in other projects, and the change would break them.

caps has myelin 0.6.2 installed, vendored under `.tessl/plugins/`. caps
also needs a record that its reworked skills started life as myelin
0.6.2.

## Decision

**caps starts from a copy of myelin 0.6.2's structures, imported into
caps.** It does not start from a change to myelin.

**Five skills are imported:** `adr`, `history`, `git-workflow`, `setup`
and `facilitated-discovery`. `git-workflow` is where most of the effort
in myelin went, and much of it is expected to be central to caps.

**Three skills are not imported**, and what they do belongs to teams in
caps:

- `plans`, because myelin planning is linear and caps execution should
  run in parallel;
- `skill-forge` and `test-first-workflow`, which are monolithic in the
  same way.

**The shape of the import:**

- myelin is uninstalled from caps before the import, "to give a free
  hand to the import".
- The copy is taken from the myelin repository at its `v0.6.2` tag.
- By the assistant's proposal, which accepting this record confirms,
  the copy is a local plugin in caps, outside `.tessl/plugins/`, which
  `tessl install` overwrites.
- The skills are imported unchanged. The maintainer said `adr` is
  renamed, not when. By note 0001, renaming it to `dr`, cutting the
  references to plans and any split of skills wait for the rework, which
  will rewrite the same text.
- The origin is recorded twice. The plugin states its base version,
  0.6.2, in its own metadata, so it can be diffed against myelin later.
  The import commit carries an `Origin:` trailer of the form
  `communitiesuk/myelin@<rev>:<path>`, pinned to that tag's revision.

**The rework follows the import.** The imported `adr` skill and
`git-workflow` are reworked carefully, together, particularly so that a
DR can derive from a DR. The rework follows from the discovery on the
decision graph and is not work under this record.

**This record and ADR 0001 are written as ADRs under the installed
myelin 0.6.2, before the uninstall.** This record derives from ADR 0001.
Under 0.6.2 that link can only be prose. Both become the first records
converted to the DR form.

## Alternatives considered

- **Change the myelin workflow itself.** Rejected: myelin is in use in
  other projects, which the change would break.
- **Import all of myelin**, so the skills would not point at each other
  across two plugins. Rejected: the maintainer chose the five, because
  planning, skill authoring and test-first work belong to teams.
- **Sketch the documentation team first**, as note 0001 first proposed.
  Rejected: without a rule for which calls are an agent's to make, a
  team sketch can only produce a better right-hand side of myelin.
- **A separate problem-statement artefact type** for the origin (myelin
  #237). Rejected in favour of an initial decision record: note 0001
  considered a separate "record of intent" and dropped it.
- **Uninstall first and write the records as plain documents.**
  Rejected: they would have no review and no trailers.
- **Do the uninstall and the import in one change.** Rejected: the
  maintainer listed them as two steps.
- **Treat the import as a mechanical step under the discovery note**,
  with no record until the DR form exists. Superseded by the two
  records.

## Consequences

- caps can rework the skills, and other projects' myelin is untouched.
  The copy no longer follows myelin; the base version and the `Origin:`
  trailer allow a later comparison.
- No skill in caps picks up an accepted record until teams are defined.
  The five imported skills refer to plans, including in the
  `git-workflow` script, where a plan is an artefact type. Those
  references stay, pointing at a skill that is absent, until the rework.
- The SessionStart hook runs myelin's setup check from the vendored
  path, so it goes with the uninstall and returns with the import.
- To revisit: whether and how `git-workflow` is split, and what replaces
  plans, `skill-forge` and `test-first-workflow`.

## References

- `docs/adr/0001-what-is-caps-for.md`: relied on; this record derives from it.
- `docs/discovery/0001-capability-pattern.md`: the route, the decision
  record model and the questions left to the rework.
- myelin 0.6.2 (`communitiesuk/myelin`), and its issue #237 on where a
  problem statement is recorded.
