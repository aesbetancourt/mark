# mk-one

A designation system for engineering projects: how to name, number, and track design generations, experiments, prototypes, decisions, and releases.
It follows British engineering conventions: `Mk II Mod 1`, `Rev C`, `X-04`, `P-02`.

```text
SNT-001 Mk II Mod 1 — v2.4.0
│       │     │       └─ software release (SemVer)
│       │     └─ approved modification within the Mark
│       └─ design generation
└─ project ID
```

## Contents

| Path | What it is |
|---|---|
| [`standard/ES-001.md`](standard/ES-001.md) | The standard, Edition 1. Definitions, formats, decision rules, templates. |
| [`standard/ES-001-conventions.md`](standard/ES-001-conventions.md) | Conventions C1–C28. They close the gaps in Edition 1: register and policy, folders, statuses, ID collisions, Git naming and gitflow, existing repositories. |
| [`standard/ES-001-templates.md`](standard/ES-001-templates.md) | Templates for the register, each record type, and the repository files. They replace Appendix A. |
| [`skills/mk-one/`](skills/mk-one/SKILL.md) | Agent skill that applies the system in any repository. |

`skills/mk-one/standard` is a symlink to `standard/`, so the skill and the docs share one copy.

## Use the system

ES-001 is light by default. The rules of each project live in its own repository: the register's `policy` block chooses the controls (C12).
Ordinary work (features, fixes, refactors) needs no designation. Use one only when an experiment, a prototype, a decision, or a design generation needs a name.

The smallest setup is one file, `docs/project/project-register.yaml`:

```yaml
standard: ES-001
project:
  id: "ABC-001"
  name: "My project"
  owner: "Your Name"
policy:
  levels: [project-id, Mk, Mod, Rev, X, P, ADR, SemVer]
```

Every other setting has a default. Add a field only when the project needs a different value.

| You want to | Do |
|---|---|
| Know which designation a change needs | ES-001 §8, then C25 |
| Start | The §17 minimum set: project ID, `Mk`, `Mod`, `Rev`, `X`, `P`, `ADR`, SemVer |
| Add types | `CR`, `ECO`, `EVT`, `DVT`, `PVT`, `TD`, `SD`, `SR`, `MR` only when the project needs them |
| Make a control stricter, such as ID reservation or approval evidence | Set the policy field (C12) |
| Look up a detail | The conventions. The skill reads them for you. |

## Install the skill

Link the skill folder into your agent's skills directory:

```sh
ln -s ~/Dev/personal/tools/mk-one/skills/mk-one ~/.claude/skills/mk-one
```

The symlink keeps the skill current with this repository.
To copy the skill into another repository instead, dereference the inner symlink:

```sh
cp -RL ~/Dev/personal/tools/mk-one/skills/mk-one <repo>/.claude/skills/mk-one
```

Then ask the agent to adopt ES-001 in the repository, or to create a record such as an experiment or an ADR.
Adoption works in an empty folder, a new repository, and a repository with history. The agent changes nothing that exists without your approval.

## Change the standard

Propose a change as an RFC or CR (ES-001 Appendix B).
Accepted conventions go into the next edition of ES-001.
