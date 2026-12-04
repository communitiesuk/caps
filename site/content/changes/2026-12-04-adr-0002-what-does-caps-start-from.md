---
title: A second decision record says what caps starts from
date: 2026-12-04
theme: Starting point
refs: ["docs/adr/0002-what-does-caps-start-from.md", "docs/adr/0001-what-is-caps-for.md", "docs/discovery/0001-capability-pattern.md"]
---
The team has proposed that caps starts from its own copy of myelin, the workflow
tool it was set up with, at version 0.6.2. Five of myelin's skills are copied in
unchanged: the ones for recording decisions, reading a project's history,
branching and landing work, checking setup, and guided discovery. Planning,
writing skills and test-first coding are left out, because in caps that work
belongs to teams of agents that can run in parallel. The copy is then reworked
inside caps, so the other projects that use myelin are not disturbed.
