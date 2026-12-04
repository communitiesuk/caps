# caps

caps (short for *capabilities*) explores how teams of AI agents could keep a
software project in good shape with less of a person's attention. Each team is
led by a "Head of" one kind of work, such as documentation, bug fixing or
security, and a delivery manager decides what needs a person.

**Status:** early stage. This is a space to think and test. The first decision
records say what caps is for and what it starts from.

The project site explains the idea and tracks progress:
**<https://communitiesuk.github.io/caps/>**

## Where things are

- `docs/discovery/` holds discovery notes: the thinking so far, with its open
  questions. Start with
  [0001: a single capability pattern](docs/discovery/0001-capability-pattern.md).
- `docs/adr/` holds the decisions. Start with
  [0001: what is caps for?](docs/adr/0001-what-is-caps-for.md).
- `site/` holds the source of the project site, built with
  [proj-site](https://tessl.io/registry/mhclg-aaai/proj-site).

## How this repository records its work

caps was set up with [myelin](https://github.com/communitiesuk/myelin), a set
of agent skills installed through [tessl](https://tessl.io) (see `tessl.json`).
myelin has now been uninstalled here, so that caps can take its own copy of five
of myelin's skills and rework them. Until that copy is in place, no skill
governs how work is recorded.

Each change still goes on its own branch and lands through a pull request as a
merge commit. Each pull request adds an entry to the site's Latest updates page.
A required site check fails any pull request that leaves it out.

## Licence

[MIT](LICENSE)
