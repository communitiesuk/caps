---
title: caps now works from its own copy of five myelin skills
date: 2026-12-04
theme: Starting point
refs: ["docs/adr/0002-what-does-caps-start-from.md"]
---
Following the decision on what caps starts from, the team copied five skills
from myelin 0.6.2 into caps, unchanged: recording decisions, guided discovery,
branching and landing work, reading a project's history, and checking setup. The
copy records which version of myelin it came from, so later changes can be
compared against it. The skills' own tests pass in their new home. Reworking
them, so that agents can hold and revise some decisions themselves, comes next.
