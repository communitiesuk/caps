---
title: How is content split between the README and the site?
date: 2026-12-05
---

# How is content split between the README and the site?

> **Directive for the implementer**: work under this record is done by the documentation team once caps has one. Until then, do it directly, at the maintainer's request.

## Context

caps has a README and a public site, built with proj-site 0.5.0: an
overview, an entry for each pull request, and weeknotes. Nothing says
which content belongs in which.

The two have drifted. After pull requests #10 to #14 the README said
caps works from its own copy of five myelin skills, while the overview
still said caps "may later become part of myelin, the workflow tool it
builds on". The README's status also reported progress ("The first
decision records say what caps is for and what it starts from"), and
its description repeated the overview.

myelin settled the same question for itself in its ADR 0007. The
maintainer asked for those principles to be brought into caps, and
chose a record over edits alone. The assistant's reason for a record:
the rule is what the documentation team will work to, so it should be a
decision the maintainer owns, not a habit copied across.

## Decision

**caps adopts the principles of myelin's ADR 0007, adapted because caps
has nothing to install or use yet. The site says what caps is, why, and
where it has got to. The README says how to work in this repository.**

The four rules below are the assistant's rendering of myelin's ADR 0007
and of its adaptation, which accepting this record confirms.

1. **The site is the source of truth** for what caps is, why it exists
   and where it has got to. When caps has something to use, the site is
   the source of truth for using it too.
2. **The README is minimal.** It holds a short description, a link to
   the site, a one-line status, and the notes for people working in the
   repository: where things are and how the repository records its
   work. myelin's README also holds the operating contract
   (requirements and opinions). caps has none yet.
3. **Nothing is hand-written twice.** Anything that must appear in both
   places is generated from one source. Only the principle carries
   over: myelin's generated content (the requirements and the
   install-scope warning) has no counterpart in caps yet. The short
   description is the one overlap rule 2 allows.
4. **Everything else goes to the site.** That includes progress, and
   any roadmap, which the site carries as Coming next.

Repository mechanics, such as which tool the repository's workflow is
built on, are notes for people working in the repository, so they
belong in the README and not on the site.

Not decided here: whether these principles move into proj-site itself,
which the maintainer expects and has asked for a proj-site issue on;
how generated content is produced in caps; and how weeknotes are
written.

## Alternatives considered

- **Make the edits in one pull request that cites myelin's ADR 0007,
  with no caps record.** Rejected: the maintainer chose the record.
- **One small pull request correcting the overview sentence and
  bringing the week 49 weeknote up to date.** Not chosen. The weeknote
  waits for the next one, due on a Thursday, and the overview sentence
  became this question.

## Consequences

- The documentation team, once caps has one, works to this rule. Until
  then this record settles each question of where content goes.
- The README and overview as they stand break the rule in three places.
  The README's status reports progress, where it should be one line.
  Its description carries the "Head of" sentence, which repeats the
  overview. The overview describes myelin as "the workflow tool it
  builds on", which is repository mechanics; it should say that caps
  starts from a copy of myelin's skills and is reworking them.
- Progress is reported once, on the site, so the README no longer goes
  out of date with each pull request.
- To revisit: when caps has something to install or use, the README
  gains an operating contract and rule 3 needs its generated content;
  and if proj-site takes these principles in, this record relies on
  proj-site's statement of them.

## References

- `docs/adr/0001-what-is-caps-for.md`: relied on; this record derives
  from it. Its Context gives myelin's README and site split as a worked
  example.
- `docs/adr/0002-what-does-caps-start-from.md`: relied on for what the
  overview should say caps starts from.
- myelin ADR 0007 (README requirements and opinions): the origin of the
  principles.
- proj-site 0.5.0: builds the site.
