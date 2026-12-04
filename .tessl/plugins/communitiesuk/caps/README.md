# caps plugin

caps's own copy of five [myelin](https://github.com/communitiesuk/myelin)
skills, to be reworked here without changing myelin for the other projects
that use it. See `docs/adr/0002-what-does-caps-start-from.md`.

## Base version

| | |
| --- | --- |
| Base | myelin 0.6.2 |
| Repository | `communitiesuk/myelin` |
| Tag | `v0.6.2` |
| Revision | `4936780e684ce69be91bec74c60775ff7bc420a7` |

Imported unchanged from `skills/` at that revision: `adr`,
`facilitated-discovery`, `git-workflow`, `history` and `setup`. Not imported:
`plans`, `skill-forge` and `test-first-workflow`, whose work belongs to teams in
caps. The skills still refer to those three and to myelin's own ADRs; that is
left for the rework.

`.tessl-plugin/plugin.json` is myelin's with the name, version and description
changed; its SessionStart hook is the same. `LICENSE.md` is myelin's.

To see what caps has changed since the import, compare `plugin/skills/` with
`skills/` in myelin at the revision above.

## Installing after a change

`tessl.json` lists this directory as a `file:` source, and tessl copies it to
`.tessl/plugins/communitiesuk/caps/`, which is what the agent loads. After
editing anything here, run `tessl install` so the copy matches. Edit this
directory, never the copy.
