---
title: Overview
---
caps (short for *capabilities*) explores how teams of AI agents could keep a
software project in good shape with less of a person's attention.

## The problem

Much of the work of running a project is not the project itself: keeping
documentation current, finding and fixing bugs, updating the libraries a project
depends on, tidying code, and patching security weaknesses. This work should be
continuous and largely automatic. Today it still needs a person to drive it, and
the tools built to automate it need looking after too.

Tools that guide agents also tend to ask the person to decide too much. Once a
decision has been written down, every detail of it waits for that person, even
details an agent could sensibly work out for itself when circumstances change.

## The idea

caps is exploring a single pattern for teams of agents, set up in different ways
to provide different capabilities:

- **A lead for each kind of work.** A "Head of" documentation, bugs, security or
  another area is responsible for what work gets done and how good it is. The
  lead does none of the work itself. It gathers reports from its team and decides
  whether to order more work. It acts when something changes and also looks for
  improvements on its own initiative, more so in areas like security.
- **A team behind each lead.** Some team members find work that needs doing,
  some plan it, some do it and some review it. A team member can lead a team of
  its own, so the pattern can have as many layers as a job needs.
- **One point of contact for people.** A delivery manager gathers what the leads
  report and sorts out which decisions really need a person, so the person deals
  with one agent rather than many.

Underneath this is one question: how little input can agents take from a person
and still build what that person meant? The aim is for agents to do as much as
possible, but never so much that understanding or changing their work becomes
hard. One idea being tested is to record which decisions a person holds and which
agents may revise, so that agents can rework the details while the person's
intent stays fixed.

## Where the project is

caps is at an early stage. It is a space to think and to try things out. It
starts from a copy of the skills in myelin, a workflow tool for agents, and is
reworking them. It may later become part of myelin, or a separate project used
alongside it. The thinking so far, and the questions still open, are recorded as
discovery notes in the repository. The first decisions recorded are what caps is
for (everything below the decisions a person keeps for themselves), what it
starts from, and what goes on this site rather than in the README.

caps is open source under the MIT licence.
