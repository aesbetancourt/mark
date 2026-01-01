# ES-001 Implementation Conventions

**Applies to:** ES-001 Edition 1\
**Status:** Proposed\
**Updated:** 2026-12-20\
**Purpose:** Close the gaps and inconsistencies in ES-001 Edition 1 so that people and agents apply it the same way.

These conventions take priority over ES-001 Edition 1 where the two conflict.
ES-001 and these conventions take priority over other tools, skills, and repo habits, unless the repository's policy records a deviation (C12).
Each convention cites the ES-001 section it completes.
Fold accepted conventions into the next ES-001 edition (Appendix B).

A convention ID is permanent. Do not renumber conventions. Add new ones at the end.

**Light by default.** ES-001 must cost less than it gives.

- The rules of a project live in its repository, in the register's `policy` block (C12). The repository chooses its controls.
- Each control has the lightest default. A repository makes a control stricter only by a policy field.
- Ordinary work needs no designation (C25). Most changes need only a commit and, at release, a version.
- A field, a section, or a check that the project does not need is optional unless a convention says "must".

| Topic | Conventions |
|---|---|
| Register and policy | C1, C12, C13, C24 |
| Files, formats, templates | C2, C7, C8, C20 |
| Numbers and identity | C3, C10, C14, C15 |
| Baselines and revisions | C4, C11, C18, C19 |
| Status, outcome, approval | C5, C6, C16, C17 |
| Record types in use | C9, C25, C26 |
| Git and releases | C21, C22, C28 |
| Existing repositories and other tools | C23, C27 |

------------------------------------------------------------------------

## C1. Project register (§9.1, §10, A.1)

The register is the marker that a repository uses ES-001.

- Default path: `docs/project/project-register.yaml`.
- Schema: the `Project register` template in [`ES-001-templates.md`](ES-001-templates.md). It extends Appendix A.1.
- The register holds current state. Record files hold history.
- The register must parse as YAML. Put quotes around `mark`, `version`, and date values.

ES-001 §9.1 names `project-register.md`, but §10 and A.1 define YAML content.
Use the `.yaml` extension so that tools can parse the file.

**Docs root.** The docs root is the folder that holds `project/` and the record folders. The default is `docs/`.
Use a different docs root when `docs/` is a published site, is generated, or belongs to another tool.
Record the docs root in `policy.docs_root`. Every `docs/` path in these conventions is relative to the docs root.

**How to find the register:**

1. Look for `docs/project/project-register.yaml`.
2. If it is not there, read the ES-001 block in `AGENTS.md` or `CLAUDE.md` (C27). It gives the path.
3. If there is no block, search for a file named `project-register.yaml` that contains `standard: ES-001`.

**Required content.** Only `standard`, `project.id`, `project.name`, `project.owner`, and `policy.levels` are required.
Each other field takes its default when it is absent (C12).

**Register lists.** The record files are the source of truth for status. The lists below are optional summaries.
If the register has a list, keep it current. If it has none, do not add one.

| Field | Content |
|---|---|
| `records.current_baseline` | Path of the `Active` Mark's baseline record |
| `records.active_experiments` | X and PoC records with status `Proposed`, `Active`, or `On Hold` |
| `records.active_prototypes` | P, TD, and SD records with status `Planned`, `Active`, `On Hold`, or `Evaluated` |
| `records.architecture_decisions` | ADRs with status `Accepted` |
| `artefacts` | Each artefact under Rev control (C18) |

`project.status` uses these values: `proposed`, `active`, `on-hold`, `retired`.

## C2. Record locations and filenames (§6.3, §9.1)

Put each record type in its folder.
Make a folder only when its first record is written.

| Record type | Folder | Filename |
|---|---|---|
| Mk | `docs/baselines/mk-<numeral>/` | `baseline.md` |
| Mod | `docs/baselines/mk-<numeral>/modifications/` | `mod-<NN>.md` |
| Rev | `docs/revisions/` | `<artefact-slug>-rev-<letter>.md` |
| X, PoC | `docs/experiments/` | `<id-slug>-<title-slug>.md` |
| P | `docs/prototypes/` | `<id-slug>-<title-slug>.md` |
| TD, SD | `docs/demonstrators/` | `<id-slug>-<title-slug>.md` |
| EVT, DVT, PVT, QUAL, TRIAL | `docs/validation/` | `<id-slug>-<title-slug>.md` |
| CR, ECO | `docs/changes/` | `<id-slug>-<title-slug>.md` |
| ADR | `docs/adr/` | `<id-slug>-<title-slug>.md` |
| RFC | `docs/rfc/` | `<id-slug>-<title-slug>.md` |
| OBS | `docs/observations/` | `<id-slug>-<title-slug>.md` |
| Release, FR, SR, MR | `docs/releases/` | `v<MAJOR.MINOR.PATCH>.md` |

Slug rules:

- Use lowercase letters, digits, and hyphens.
- Make the ID slug from the canonical ID: `X-04A` → `x-04a`, `ADR-003` → `adr-003`, `PoC-01` → `poc-01`.
- Make the title slug from the record title, with a maximum of six words.
- Keep the filename when the title changes. The ID is the identity (§10.3).
- A file is the record of the ID at the start of its filename. Files such as `README.md`, `index.md`, and `template.md` are not records.

Example: `docs/adr/adr-004-adopt-application-managed-streaming.md`.

ES-001 §9.1 uses `cr-012.md` and `adr-001.md` without a title slug.
Those files are valid. New records use the full pattern.

Release files:

- Write one release record for each `MAJOR.MINOR.PATCH`. List its pre-releases (`-rc.1`) in that record.
- When the register lists packages (C24), put each package's records in `docs/releases/<package-slug>/`.
- When the version is not SemVer (C22), use `v<version-slug>.md`.

## C3. Number width and sequences (§4.4, §4.5, §5)

| Prefix | Minimum digits | First number | Example |
|---|---|---|---|
| X, P, PoC, TD, SD, EVT, DVT, PVT, QUAL, TRIAL, FR, SR, MR | 2 | `01` | `X-04` |
| CR, ECO, ADR, RFC, OBS | 3 | `001` | `ADR-003` |
| Mod (slug only) | 2 | `01` | `mod-01` |

- The width is a minimum, not a maximum. After `X-99` comes `X-100`.
- Each prefix has its own sequence. `EVT-01` and `DVT-01` can both exist.
- Gaps in a sequence are valid. Do not fill a gap.
- A number below the first number is valid only for a migrated record, such as `ADR-000` (C23).
- An existing ID with fewer digits is the same ID: `X-4` is `X-04`. Write the padded form.

**Letter suffixes** (`X-03A`, `P-03B`):

- A suffix identifies one approach of the investigation or one variant of the prototype line that has the same number.
- The record without a suffix (`X-03`) is the parent. It holds the question, the comparison, and the conclusion.
- Write a record for a variant only when the variant needs its own method, results, or disposition. If it does not, use a section in the parent.
- Start at `A`. Use `A` to `Z` in sequence.
- When you add variants to a parent that has started, keep the parent ID. Do not rename the parent to `A`.
- There is no suffix after `Z`. Allocate a new number and link it to the parent.
- A variant has its own status. The parent is `Completed` only when each variant is `Completed`, `Abandoned`, or `Void`.

## C4. Mod 0 and Mod sequence (§4.2, A.1)

The original configuration of a Mark is `Mod 0`.

- Do not write `Mod 0` in a designation. Write `SNT-001 Mk II`, not `SNT-001 Mk II Mod 0`.
- In the register, `modification: 0` means "no `Active` Mod in this Mark".
- The first modification is `Mod 1`.
- A new Mark resets the Mod sequence to 0.
- Mods are cumulative. `Mk II Mod 3` is the Mark with each `Active` or `Superseded` Mod from 1 to 3.
- Set Mods to `Active` in number order. Before a Mod becomes `Active`, each lower Mod of the Mark must be `Active`, `Superseded`, `Rejected`, `Abandoned`, or `Void`.
- To remove an `Active` Mod from the design, write a new Mod that reverses it. Do not decrease `modification`.

## C5. Status vocabulary and lifecycles (§4.3, §5.10, §11)

ES-001 §11 lists ten statuses, but its own lifecycles also use `Under Review`, `Approved`, `Evaluated`, and `Evolved`.
Appendix A.4 uses `Draft`, and §5.10 uses `Deprecated`.

Use this single status set:

`Draft`, `Proposed`, `Planned`, `Under Review`, `Approved`, `Active`, `On Hold`, `Evaluated`, `Completed`, `Accepted`, `Rejected`, `Superseded`, `Deprecated`, `Archived`, `Abandoned`, `Void`.

`Evolved` is not a status. Record it as the prototype disposition `evolve` (C6).

Statuses that ES-001 §11 does not define:

| Status | Meaning |
|---|---|
| Draft | In preparation. Not issued. |
| Under Review | Sent to the approver. No decision yet. |
| Approved | The approver approved the record. Implementation can start. |
| Evaluated | The prototype was assessed and has a disposition. |
| Deprecated | Still exists, but must not be used for new work. |
| Void | The record was made in error. No work was done under its ID (C15). |

Lifecycles:

| Record type | Lifecycle |
|---|---|
| Mk | `Proposed → Under Review → Approved → Active → Superseded → Archived` |
| Mod | `Proposed → Under Review → Approved → Active → Superseded` |
| Rev | `Draft → Approved → Superseded / Archived` |
| X, PoC | `Proposed → Active → Completed → Accepted / Rejected` |
| P, TD, SD | `Planned → Active → Evaluated → Archived` |
| EVT, DVT, PVT, QUAL, TRIAL | `Planned → Active → Completed` |
| CR | `Proposed → Under Review → Accepted / Rejected`, then `Accepted → Completed` |
| ECO | `Draft → Approved / Rejected`, then `Approved → Completed` |
| ADR | `Proposed → Accepted / Rejected`, then `Accepted → Superseded / Deprecated` |
| RFC | `Proposed → Under Review → Accepted / Rejected` |
| OBS | `Active → Completed / Accepted / Superseded` |
| Release, FR, SR, MR | `Planned → Completed → Deprecated` |

Meaning of the statuses that cause confusion:

| Record type | Status | Meaning |
|---|---|---|
| Mk, Mod | `Active` | The design is the current baseline on the main line. The register shows it. |
| Mk | `Superseded` | A later Mark is `Active`. The old design can still be in service (C19). |
| Mk | `Archived` | No code or deployment of this Mark remains. |
| X, PoC | `Accepted` / `Rejected` | The approver accepts or rejects the evidence and conclusion. The `Recommendation` field holds the result (C6). |
| P, TD, SD | `Evaluated` | The record has a disposition. A prototype with disposition `retain` stays `Evaluated` while it is in use. |
| CR, ECO | `Completed` | The change is implemented and its links are in the record. |
| OBS | `Completed` | The follow-up is done or moved to an issue, CR, or X. |
| OBS | `Accepted` | Recorded as an operational note. No action. |
| Release | `Deprecated` | The release is withdrawn (C22). |

Rules for all record types:

- `Under Review` is optional. Use it when a record waits for a decision.
- A Mk or Mod in `Proposed` or `Under Review` can go to `Rejected`.
- A record whose work is not complete can go to `On Hold` or `Abandoned`.
- A record on hold returns to the status it had before.
- An issued record under which no work was done can go to `Void` (C15).
- The final statuses are `Rejected`, `Abandoned`, `Void`, and the last status of each lifecycle. A record in a final status does not change status again (C16).
- A transition that the table does not show is not valid. Record a policy deviation (C12) if the project needs one.
- To correct a status that was set in error, set the correct status and add a `History` line with the reason `Correction`.

Record each status change in the record's `History` section:

```text
2026-12-20 — Proposed → Active — <person> — <reason>
```

Write `—` as the old status for the first line of a migrated record (C23).

## C6. Outcomes are fields, not statuses (§4.4, §4.5, §5.4)

The status shows where a record is in its lifecycle. The outcome shows what the record concluded.

| Record type | Field | Allowed values | Source |
|---|---|---|---|
| X, PoC | `Recommendation` | `adopt`, `repeat`, `defer`, `reject` | §4.4 |
| P, TD, SD | `Disposition` | `discard`, `retain`, `evolve`, `productise` | §4.5 |
| EVT, DVT, PVT, QUAL, TRIAL | `Outcome` | `pass`, `pass with deviations`, `fail` | §5.4 |
| RFC | `Outcome` | `ADR`, `CR`, `experiment`, `no change` | §5.11 |

ES-001 uses other words for the same values in §10.1 (`outcome: adopted`), §10.2 (`evolved-into-production-design`), and §15 (`archive`, `abandon`).
Use the values in this table.

| Value | Meaning |
|---|---|
| `repeat` | Do the investigation again under a new ID. Link the two records. |
| `evolve` | Continue the prototype code as the base of the next prototype or of production code. Record the design changes (§4.5 rule 5). |
| `productise` | Take the design to production. Record the changes that production needs. Do not assume that the prototype code is the production baseline (§4.5 rule 5). |
| `pass with deviations` | List each deviation and the person who accepted it. |

## C7. Record header format (§10.1, §10.2, Appendix A)

- Use the bold header fields of the templates (C8).
- Do not add YAML front matter to record files. The YAML in §10.1 and §10.2 is illustrative (§10).
- Write dates as `YYYY-MM-DD`.
- Write a person's name or a role in `Owner`, `Decision owners`, and `Approver` fields. An agent is not an owner or an approver (C17).
- Leave a field empty when its value is not known.

**Links:**

- Link a record with its ID as the link text and a relative path: `[ADR-004](../adr/adr-004-adopt-application-managed-streaming.md)`.
- Link in the two directions. When record A links record B, add A to B's header links.
- For a record in a different project or repository, write the full ID (C10) and its URL.

## C8. Templates (Appendix A)

[`ES-001-templates.md`](ES-001-templates.md) has one template for each record type, for the register, and for the repository files.
Those templates replace Appendix A. They add the fields that these conventions define.

| Record type | Template |
|---|---|
| Mk | Mark baseline |
| Mod | Modification |
| Rev | Revision |
| X, PoC | Experiment |
| P, TD, SD | Prototype |
| EVT, DVT, PVT, QUAL, TRIAL | Validation |
| CR | Change Request |
| ECO | Engineering Change Order |
| ADR | Architecture Decision Record |
| RFC | Request for Comments |
| OBS | Observation |
| Release, FR, SR, MR | Release |

A record made from an Appendix A template stays valid. Add a `History` section to it at its next status change.

## C9. ADRs in an ES-001 repository (§5.10, §10.3, §14.5)

ES-001 rules apply to every ADR in the repository:

- Use the ID `ADR-<NNN>` and the C2 filename.
- Use one ADR sequence for the project, also when ADRs are in more than one folder.
- Keep a superseded, rejected, or deprecated ADR with its status. Do not delete an ADR.

**Content:**

- An ADR holds one decision.
- The required parts are the header, `Context`, `Decision`, and `Consequences`. A short paragraph in each is sufficient. The other template sections are optional.

**After `Accepted`:** to change the decision, write a new ADR that supersedes the old one (C16).
You can correct spelling, links, and the status at any time.

**Other folders.** A project can keep ADRs for a bounded context in a second folder, such as `src/<context>/docs/adr/`.
Record each ADR folder in `policy.deviations`. The ID sequence stays project-wide.

Some tools and skills use `0001-slug.md` filenames, write no status, or delete superseded ADRs.
In an ES-001 repository, use the ES-001 rules instead. C23 gives the migration. C27 tells other tools.

## C10. Numbering scope and full IDs (§6.4)

ES-001 §6.4 does not give a scope for PoC, TD, SD, EVT, DVT, PVT, QUAL, TRIAL, FR, SR, or MR.
All of them are project-scoped.

The full ID is the project ID plus the record ID: `SNT-001-EVT-01`, `SNT-001-X-04`.

Write the full ID in these cases:

- The programme uses a programme-wide registry (`policy.numbering_scope: programme`).
- One repository holds more than one project (C24). Use the full ID in branch names, tags, commit trailers, and PR titles.
- A record cites a record of a different project.

In all other cases, write the short ID.

## C11. Corrected designation hierarchy (§3.4)

The §3.4 tree puts the design baseline and the other records at mismatched levels.
This is the intended structure:

```text
Programme
└── Project
    ├── Design baseline
    │   └── Mark (Mk)
    │       └── Modification (Mod)
    ├── Controlled artefacts
    │   └── Revision (Rev)
    ├── Experiments (X) and PoCs
    ├── Prototypes (P) and demonstrators (TD, SD)
    ├── Validation records (EVT, DVT, PVT, QUAL, TRIAL)
    ├── Change and decision records (CR, ECO, ADR, RFC, OBS)
    └── Software releases (SemVer, FR, SR, MR)
```

A Rev belongs to one artefact, not to a Mark or a Mod (§4.3).

## C12. Local designation policy (§4.3 rule 6, §4.4 rule 1, §6.4, §15)

ES-001 tells each project to choose and document its numbering policy and its Rev extension.
The policy is the `policy` block of the register. Do not write a second policy document.

Each field is optional except `levels`. An absent field takes its default.
A policy block with `levels` only is valid.

| Field | Content | Default |
|---|---|---|
| `levels` | The designation types that the project uses | The §17 minimum set |
| `docs_root` | The docs root (C1) | `docs` |
| `numbering_scope` | `project` or `programme` (C10) | `project` |
| `id_allocation` | `on-branch` or `reserve-first` (C14) | `on-branch` |
| `approval_evidence` | `optional` or `required` (C17) | `optional` |
| `rev_overflow` | The rule after `Rev Z` (C18) | `double-letter` |
| `approvers` | One named person for each change type (C17) | The project owner for each type |
| `versioning` | `semver`, `calver`, `continuous`, `other`, or `none` (C22) | `semver` |
| `git` | The branching model (C28) and the Git naming forms (C21), or `none` when there is no Git | C21 defaults |
| `deviations` | Each rule that the project does not follow | Empty |

Rules:

- Add a type to `levels` before you write the first record of that type.
- Write one `deviations` entry for each rule of ES-001 or of these conventions that the project does not follow.
- An entry has the rule ID, the local rule, and the reason. It can also have the approver and the date.
- A deviation cannot permit reuse of an ID, deletion of an issued record, or approval by an agent.
- The project owner approves each policy change. Git history records the change. The register's `history` list is optional.

## C13. Project identifiers (§3.2, §14.5)

**Format:** `<CODE>-<NNN>`.

- `CODE` has 2 to 5 uppercase letters or digits and starts with a letter.
- `NNN` has a minimum of 3 digits and starts at `001`.
- `CODE` must not be a record prefix: `X`, `P`, `POC`, `TD`, `SD`, `EVT`, `DVT`, `PVT`, `QUAL`, `TRIAL`, `FR`, `SR`, `MR`, `CR`, `ECO`, `ADR`, `RFC`, `OBS`, `MK`, `MOD`, `REV`.
- `CODE` must not be a key of the project's issue tracker. `SNT-123` as a ticket and `SNT-001` as a project cause confusion.

**No programme.** A project without a programme still needs a code.
Use the owner's portfolio code if the owner keeps a programme register (C24).
If there is none, make a code from the project name and use `001`. Leave `programme` empty.

**Life of a project ID:**

| Event | Rule |
|---|---|
| Rename of the project | Keep the ID. Change `project.name`. |
| Move to a different programme | Keep the ID (§3.2). Change `programme`. Add a line to the register's `history` list. The code in the ID then shows the origin only. |
| Retirement | Set `project.status: retired`. Add `retired` (date) and, if there is one, `succeeded_by`. Keep the register and the records. Never give the ID to a different project. |
| Split | The original project keeps its ID and its records. Each new project gets a new ID and starts each sequence at the first number. The new register sets `origin`. |
| Merge | One project survives and keeps its ID, or a new project gets a new ID. Retire each project that does not survive, with `succeeded_by`. |

After a split or a merge:

- Do not renumber or copy records. A record keeps the ID of the project that issued it.
- Cite an inherited record with its full ID (C10).
- If inherited record files move into the surviving repository, put them unchanged in `docs/inherited/<project-id-slug>/`.

## C14. ID allocation and collisions (§4.4 rule 2, §10.3, §14.5)

The **integration branch** is the branch where finished work first comes together (C28): `develop` under gitflow, and the default branch in the other models.

An ID is **provisional** until its record is on the integration branch. Then it is **issued**.
In a repository without Git, an ID is issued when its record file is saved.

- You can change or delete a provisional ID.
- An issued ID is permanent. Never give it to a different record.
- These rules apply to each number: record IDs, Mk numerals, Mod numbers, and Rev letters.
- Mk, Mod, and Rev numbers are allocated when the record is proposed. A rejected Mk or Mod keeps its number, and the next one skips it.

**Allocate.** The next number is one more than the highest number of that prefix in these places:

1. The record filenames in the working tree.
2. The register.
3. The record filenames on the other local and remote branches, when the repository has Git.

**Policy `on-branch`** (default). Allocate on the work branch. Do the collision check before the merge.

**Policy `reserve-first`.** Commit the new record, with its header and first status, to the integration branch before the work starts. That commit issues the ID.
A repository sets this policy when parallel work makes collisions frequent.

**X and P records.** The code branch of an X or a P does not merge (C28). Put the record itself on the integration branch, not on the code branch.

**Collision check.** A collision exists when two record files of one project have the same ID slug.
Do the check before each merge to the integration branch and in each audit.

| Collision | Resolution |
|---|---|
| Issued and provisional | The issued record keeps the ID. Renumber the provisional record before the merge. |
| Two provisional | The record that merges first keeps the ID. Renumber the other record before its merge. |
| Two issued | The record with the earlier `Created` date keeps the ID. If the dates are equal, the project owner decides. Renumber the other record. |

**Renumber:**

1. Allocate the next free number.
2. Change the filename, the title, and each link to the record.
3. For a record that was issued, add the header field `**Formerly:** <old ID>` and a `History` line with the reason `Collision`.
4. Use the new ID in new commits, branches, and PR titles. Do not rewrite pushed commits, pushed tags, or pushed branch names.

A renumber after a collision is the only permitted change to an issued ID.
Sequential IDs made in parallel can collide. ES-001 keeps them because the volume is low and people read the IDs.

## C15. Records made in error (§4.4 rule 2, §14.5)

| Case | Rule |
|---|---|
| Wrong title or wrong field | Correct the record. Keep the ID and the filename. |
| Filename does not follow C2 | Rename the file. The ID does not change. |
| Provisional record made in error | Delete the file. The number is free again. |
| Issued record that is a duplicate | Set `Void`. Link the record that stays. |
| Issued record of the wrong type | Set `Void`. Write a record of the correct type and link the two. |
| Issued record with no work started and no purpose | Set `Void`. |
| Work started and then stopped | Set `Abandoned`, not `Void`. Write what was learned. |

- A `Void` record keeps its file and its ID. Add a `History` line with the reason.
- Do not set `Void` after work was done under the ID. Other records and commits can cite it.

## C16. Supersession and reopening (§5.10, §11, §14.5)

**Supersession:**

- The new record's header has `Supersedes`. The old record's header has `Superseded by`. Write the two links.
- Set the old record to `Superseded` only when the new record becomes `Accepted`, `Approved`, or `Active`. A proposal does not supersede.
- A record can supersede more than one record, and more than one record can supersede one record. List each ID.
- A chain must not make a loop. The current record of a chain is the one without `Superseded by`.
- Each record links only its direct predecessor and its direct successor.
- If a later record changes only a part of an ADR, keep the ADR `Accepted`. Add `Amended by` to its header and `Amends` to the new ADR.
- To go back to an old decision, write a new record that supersedes the current one. Do not set the old record back to `Accepted`.

**Reopening:**

- Do not reopen a record in a final status (C5). Write a new record and link the old one with `Follows`.
- Example: a rejected CR that is sent again with changes is a new CR.
- A record that is `On Hold` is not final. It returns to its earlier status.
- A validation record that is `Completed` with outcome `fail` stays as it is. Do the test again under a new ID, such as `DVT-02`.

## C17. Approval (§5.4, §12)

- `policy.approvers` names the approver of each change type (§12.2). The default is the project owner.
- One person can hold all roles (§12.1).
- An agent cannot approve. An agent sets `Approved` or `Accepted`, or makes a Mk or Mod `Active`, only after the approver states the approval.

**Recorded approval** is the `History` line of the transition. It names the approver and the date.
Add a link to the evidence when one exists: a merged pull request, a commit SHA, or `Stated by <person>`.
When `policy.approval_evidence` is `required`, the evidence is necessary.

## C18. Revisions and controlled artefacts (§4.3, §7.1, §8.2)

A **controlled artefact** is a document or specification that has an entry in the register's `artefacts` list.
An artefact without an entry has no Rev. Git history is sufficient for it.

Each entry has these fields:

| Field | Content |
|---|---|
| `slug` | The permanent identity of the artefact. Set it one time. |
| `name` | The current name |
| `path` | The current path |
| `rev` | The letter of the `Approved` Rev |
| `status` | `current` or `withdrawn` |

**Current Rev.** The current Rev of an artefact is the `rev` value in the register.
Also write it in the artefact when its format permits a comment or a header line.
A `Draft` Rev does not change the register.

**Sequence:**

- `Rev A` is the first issued revision. Earlier drafts have no letter.
- Use all 26 letters, `A` to `Z`.
- After `Rev Z` comes `Rev AA`, then `Rev AB` to `Rev AZ`, then `Rev BA`. This is the `double-letter` policy (§4.3 rule 6).
- An abandoned `Draft` Rev keeps its letter. The next Rev takes the next letter (C14).
- A new Mark or Mod does not reset a Rev sequence (C11).

**Events:**

| Event | Rule |
|---|---|
| Artefact renamed or moved | Keep the slug and the Rev sequence. Change `name` and `path`. |
| Artefact deleted | Set the entry to `withdrawn`. Set its last Rev to `Archived`. Keep the Rev records. |
| Artefact split | Each new artefact gets a new slug and starts at `Rev A`. Its first Rev record links the origin. |
| Artefacts merged | The merged artefact gets a new slug and starts at `Rev A`. Withdraw the old entries. |

**Version.** A Rev letter is not a version. A published API keeps its own version (§4.3 rule 4).

**Designation.** When you write a Rev in a baseline expression (§7.1), name the artefact: `SNT-001 Mk II Mod 1, API Contract Rev C`.

## C19. Marks in practice (§4.1, §8.1, §13)

**First Mark.** `Mk I` is the first formally recognised baseline (§4.1 rule 1).

| Repository at adoption | Mk I record |
|---|---|
| No design yet | Status `Proposed`. Fill it when the first design is ready for approval. |
| A design in use | Status `Active`, as found (C23). |

A Mark does not depend on the version. A project at `0.3.0` has a Mark, and `Mk II` does not need `2.0.0` (§4.6).

**Retroactive Marks.** By default, do not make Marks for design generations before adoption.
The owner can declare an earlier generation as a Mark when a commit or tag identifies it.
Write its baseline record with status `Superseded` or `Archived` and the header field `**Retroactive:** yes`.
Then the current design takes the next numeral.

**When to write the record.** Write a Mk or Mod record when the owner decides to propose the baseline.
Use an RFC, an ADR, or an X for the discussion before that point. This keeps rejected numbers rare (C14).

**Change of Mark:**

1. The new Mark is `Approved` when the approver accepts the design.
2. The new Mark is `Active` when the main line first runs the new design in production or in a release. Set the old Mark to `Superseded` at that time.
3. Set the old Mark to `Archived` when its code and its deployments are gone. Until then, list it in `design.maintained_marks`.

A `Superseded` Mark in `maintained_marks` can get releases and Mods. Each release record states its design baseline.
A new Mark does not need one large release. How the project delivers it is the project's choice.

## C20. How to write and parse designations (§6.1, §6.2, §6.3)

| Designation | Pattern | Slug |
|---|---|---|
| Mark | `Mk ` + Roman numeral: `Mk X` | `mk-x` |
| Mod | `Mod ` + integer without padding: `Mod 1` | `mod-01` |
| Rev | `Rev ` + uppercase letters: `Rev C`, `Rev AA` | `rev-c`, `rev-aa` |
| Record ID | Prefix + `-` + digits + optional uppercase letter: `X-10`, `X-03A` | `x-10`, `x-03a` |
| Project ID | C13 | `snt-001` |

- **`Mk X` and `X-10`.** `Mk X` is Mark ten. `X-10` is experiment ten. A Mark always has `Mk ` before the numeral. An experiment ID always has a hyphen and digits after `X`.
- Never write a Roman numeral or the letter `X` alone as a designation.
- In a slug, the numeral follows `mk-`. The slug `mk-x-mod-01` is `Mk X Mod 1`. The slug `x-01-…` is experiment `X-01`.
- Write Roman numerals in standard subtractive form: `IV`, not `IIII`.
- Write the prefixes with the capitals shown: `Mk`, `Mod`, `Rev`, `PoC`. All other prefixes are uppercase.
- Write a title as `<ID> — <Title>` with an em dash. Use ` - ` where the tool does not accept an em dash.
- When more than one Mark is maintained (C19), write the Mark with each Mod: `Mk II Mod 1`, `mk-ii-mod-01`.

## C21. Git naming (§9.2–§9.5)

ES-001 fixes the ID in a name. The repository's existing convention fixes the other parts.
Record the forms in use in `policy.git`.

| Item | Rule | Default form | With an existing convention |
|---|---|---|---|
| Branch | Put the ID slug first after the type prefix. C28 gives the prefix, the base, and the merge target for each model. | `experiment/x-04-streaming-stt` | Keep the existing prefix: `feat/mod-01-agent-orchestration`, `spike/x-04-streaming-stt` |
| Release tag | The version (C22) | `v2.4.0` | Keep the existing tag format. |
| Baseline tag | Annotated. `baseline/<project-id-slug>-mk-<numeral>[-mod-<NN>]` | `baseline/snt-001-mk-ii-mod-01` | The same |
| Archive tag | Annotated. `archive/<id-slug>-<title-slug>` | `archive/x-04-streaming-stt` | The same |
| Commit message | Put the ID in a trailer. | `Refs: X-04` | The same. The subject follows the existing convention. |
| PR title | Put the ID in brackets at the start. | `[X-04] Evaluate streaming providers` | With a title check, put it at the end: `feat: evaluate streaming providers [X-04]` |
| PR body | Link the record file. | — | Add a `Designation` line to the existing template. |
| Milestone | §9.5. No milestone for a Rev. | `Mod 1 — Agent Orchestration` | The same |
| Label | One label for each record type in use. No label for each ID. | `experiment`, `prototype`, `adr`, `baseline` | Keep existing labels. |

**Commits:**

- A commit that belongs to no record needs no trailer.
- A commit that belongs to more than one record has one `Refs:` trailer for each.
- For a Mod, write the Mark: `Refs: Mk II Mod 1`.
- A repository without a commit convention can use the subject prefix `X-04: Add latency harness`. Record it as `commit_id_style: subject-prefix`.
- Do not use a subject prefix with Conventional Commits. `X-04:` reads as a commit type.

**Branches:**

- The branching model in the policy decides the branch types (C28). The §9.2 list is an example.
- The ID slug is required in the name when the work belongs to a Mod, CR, ECO, ADR, X, or P. It is optional for other work.
- A Mark is not a branch type (§9.2).
- A Mod can be one branch or several. Each branch name has the Mod slug.
- An `experiment/` or `prototype/` branch does not merge (C28). An experiment is time-bounded (§4.4, §14.3). The optional `Deadline` field records its end.
- Do not rename a branch or a tag that is pushed. Work in progress at adoption keeps its names (C23).

**Tags:**

- Put the baseline tag on the commit of the production branch where the Mk or Mod becomes `Active` (C28).
- A baseline tag or an archive tag must not start with the version tag prefix (`v`). Make these tags by hand, not with a release tool.
- Before you delete an unmerged branch, write the SHA of its last commit in the record and put an archive tag on that commit. Git deletes a commit that no ref keeps.
- Do not move or delete a tag that is pushed.

## C22. Versions, releases, and changelogs (§4.6, §5.6, §5.7, §9.3, §15)

**Version source.** The source of the version is the file or tag that the repository's tools read, such as `package.json`.
Record its path in `software.version_source`. Set `software.version` to the same value at each release.

| Repository state | Rule |
|---|---|
| No published release | Set `software.version: "unreleased"`. Do not make up a version. |
| Version `0.y.z` | Valid SemVer. No conversion. |
| Tags without `v`, or with a different prefix | Keep the tags. Record the format in `policy.git.release_tag_format`. New tags use the same format. |
| Versions that are not SemVer | Keep them. Set `policy.versioning` and add a deviation from §4.6. |
| Each commit deploys and there are no versions | Set `policy.versioning: continuous`. The release identity is the commit SHA and the date. Do not use release records, FR, SR, or MR. |
| A release tool owns the version, the tag, and the changelog | Let the tool write them. Do not write them by hand. |
| The project publishes no software, such as a documentation repository | Set `policy.versioning: none`. Remove the `software` block. |

- Never change, move, or delete a published version or tag.
- To change the tag format, state the first version that uses the new format in a deviation.
- The Mark, Mod, and Rev stay out of the version in each of these cases (§4.6).

**Changelog.** `CHANGELOG.md` is the list of changes for each release.
A release record links the changelog entry. It does not copy the `Added`, `Changed`, and `Fixed` lists.

**When a release record is necessary:**

- The release is the first one of a new Mk or Mod.
- The release has an FR, SR, or MR label.
- The release has breaking changes or migration steps.
- `policy.levels` includes `release-records`.

For other releases, the tag and the changelog entry are sufficient.

**Labels.** A release has a maximum of one FR, SR, or MR label. Each label has its own sequence (C3).

**Withdrawn release.** Set the release record to `Deprecated` and give the reason. Keep the tag. Publish the fix under a new version.

## C23. Adoption in an existing repository (§15)

ES-001 §15 covers a new project only. These rules apply when the repository has history.

- Change nothing that exists without the owner's approval. This includes files, tags, branches, and tool configuration.
- Designations apply to new work from the adoption date. Record the date and the commit in `project.adopted` and `project.adoption_commit`.

| Existing item | Rule |
|---|---|
| The design in use | It is `Mk I`, status `Active`, `modification: 0` (C19). |
| History before adoption | Write a short summary in the Mk I record, section `History before adoption`. Do not make records for old work unless the owner asks. |
| ADRs in a different format | Map and migrate them (below). |
| Changelog, versions, tags | Keep them (C22). |
| Branch, commit, and PR conventions | Keep them and add the ID (C21). |
| Work in progress | It keeps its branch and PR names. Give it an ID only if it is an X, a P, or a Mod. Link the branch in the record. |
| Documents that describe the design | They become controlled artefacts only if the owner chooses Rev control (C18). The current content is `Rev A`. |

**Existing ADRs:**

| Found | Rule |
|---|---|
| `0004-foo.md`, `ADR-0004.md`, `adr-4.md` | The ID is `ADR-004`. Keep the number. |
| A number that two files share | The older file keeps the number. Renumber the other file (C14). |
| A numbered file such as `0000-use-adrs.md` | `ADR-000` is valid for a migrated record (C3). |
| A status in different words | Map it to the C5 set: `accepted` → `Accepted`, `superseded by 0007` → `Superseded` with a link. |
| No status | Ask the owner. Do not assume `Accepted`. |
| A folder that is not `docs/adr/` | Move the files, or keep the folder and record a deviation from C2. |
| A tool that reads the filenames, such as adr-tools or Log4brains | Keep the filenames and record a deviation from C2. The ID mapping still applies. |
| Gaps where ADRs were deleted | The numbers stay used (C14). The owner can restore a deleted ADR from Git history with status `Superseded`. |

To migrate an ADR:

1. Rename the file with `git mv`: `0004-foo.md` → `adr-004-foo.md`.
2. Add the ID to the title and add the C8 header fields above the existing text.
3. Keep the existing text unchanged (C9).
4. Add a `History` line: `<date> — — → <status> — <person> — Migrated to ES-001`.
5. Update each link to the old filename.

## C24. Repository structures (§3.1, §3.2, §6.4)

| Structure | Rule |
|---|---|
| One project, one package, one repository | One register. This is the default. |
| One project with more than one package or deployable | One register and one set of sequences. List each package in `software.packages` with its name, path, version source, and tag format. Leave `software.version` out. |
| More than one project in one repository | Each project has its own docs root and register in its folder. The root has a programme register that lists them. Write full IDs in Git names (C10). |
| One project in more than one repository | One repository is the home. It holds the register and all records. Each other repository has a pointer register. |
| A programme of projects in different repositories | One repository holds the programme register. |

**How to choose one project or more.** Parts are one project when they have one owner and one design baseline.
Parts are different projects when each one can get a new Mark alone.

**Programme register.** Path: `docs/project/programme-register.yaml`. It lists each project ID, its name, its status, and the location of its register.
It is the only place that allocates project IDs for the programme. It keeps retired IDs (C13).

**Programme records.** A record that applies to all projects of a repository or programme uses the programme code as its prefix: `SNT-ADR-003`.
Put these records in the docs root next to the programme register. They have their own sequences.

**Pointer register.** Path: `docs/project/project-register.yaml`. It has `standard`, `project.id`, and `home` (the location of the home repository).
Allocate IDs only in the home repository. A baseline tag can exist in each repository. A release tag belongs to the package's repository.

## C25. When a change needs a designation (§8, §14.6, §17)

The §8 table does not say when no designation is necessary.

**Ordinary work needs no designation.** This is a feature, a bug fix, a refactor, or a dependency update.
It needs an issue or a pull request, and a version when it is released.
Give a designation only when a row of §8 applies.

**ADR.** Write an ADR for a significant architectural decision (§5.10).
The repository can define "significant" in a `deviations` entry or in its agent file. If it does not, the decision owner decides.

**Types outside the project's levels.** When a situation fits a type that `policy.levels` does not include, use the fallback:

| Type not in use | Fallback |
|---|---|
| PoC | X |
| TD, SD | P |
| RFC | An ADR with status `Proposed` |
| CR | An issue or a pull request. Add an ADR if the decision is significant (§5.10). |
| ECO | A reviewed pull request (§5.9) |
| OBS | An issue |
| EVT, DVT, PVT, QUAL, TRIAL | The `Validation` section of the Mk or Mod record |
| FR, SR, MR | The version only |
| Rev | Git history of the artefact |

If the project needs the type more than one time, add it to `policy.levels` (C12).

**Types that §8 does not list:**

| Situation | Use |
|---|---|
| The project's formal acceptance criteria are complete | `QUAL` |
| A pilot or an A/B test with a defined group, duration, and metric | `TRIAL` |
| A release needs an identity for its operational deployment | `FR`, with SemVer |

## C26. Validation records (§5.4, §5.5)

- Validation records are optional (§5.4). Use them only when the project needs a record of acceptance evidence.
- A validation record holds the §5.4 items: entry criteria, exit criteria, test environment, evidence, and approver.
- The stages are optional (§5.4). A project can use one stage without the others.
- Each record has the C6 outcome.
- A test that runs again gets a new ID (C16).

## C27. Other tools and skills (§9.1, §15)

**ES-001 block.** A repository that uses ES-001 has an ES-001 block in the agent file that holds its own rules: `AGENTS.md` or `CLAUDE.md`.
The block gives the register path and the rules that other tools break most often.
Use the `ES-001 block` template (C8). Put the block outside any section that a tool generates.

**Other skills.** A skill that writes a record in an ES-001 repository must follow the block.
For example, a skill that writes `docs/adr/0001-slug.md` and deletes old ADRs must use the C9 filename and must set a status instead.
Its ADR text can stay short. C9 requires only the header and three sections.

**Tools that own files:**

| Tool type | Rule |
|---|---|
| Release tool (semantic-release, Changesets, release-please) | It owns the version, the tags, and the changelog (C22). |
| ADR tool (adr-tools, Log4brains) | It owns the ADR filenames. Record the deviation (C23). |
| Commit or PR title check | Use the trailer and the bracket at the end of the title (C21). |

**The standard in the repository.** ES-001 §15 says to add the standard and the templates to the repository.
Do not copy them by default. A copy becomes out of date.
The register records the edition and the conventions date. The owner can ask for a copy in `docs/standard/`.

## C28. Branching models and gitflow (§9.2, §9.3)

ES-001 §9.2 shows `develop`, `feature/`, and `maintenance/`, but it does not name a branching model.
It gives no rule for `release/`, `hotfix/`, or `support/` branches, and no base or merge target for `experiment/` and `prototype/`.

Record the model in `policy.git.branching_model`: `gitflow`, `github-flow`, or `trunk-based`.
ES-001 works with each model. Do not change a repository's model to adopt ES-001.

| Model | Production branch | Integration branch (C14) | Work branches | Releases |
|---|---|---|---|---|
| `gitflow` | `main` | `develop` | The gitflow table below | `release/` and `hotfix/` branches. Tags on `main`. |
| `github-flow` | The default branch | The default branch | A short branch from the default branch, merged back with a pull request | Tags on the default branch |
| `trunk-based` | The default branch | The default branch | Commits to the default branch, or branches that merge in a day | Tags on the default branch |

In `github-flow` and `trunk-based`, name a branch `<prefix>/<id-slug>-<title-slug>` with the repository's prefixes (C21).
The `experiment/`, `prototype/`, baseline tag, and archive tag rules below apply to all three models. Read `develop` as the integration branch.

**Gitflow branches:**

| Type | Name | From | Merges to | ES-001 records that it carries |
|---|---|---|---|---|
| Production | `main` | — | — | Release commits only. Version tags and baseline tags go here. |
| Integration | `develop` | — | — | Records are issued here (C14). |
| Feature | `feature/<id-slug>-<title-slug>`, or `feature/<title-slug>` for work without a record | `develop` | `develop` | Mod, CR, ECO, ADR. Code adopted from an X or a P. |
| Bugfix | `bugfix/<title-slug>` | `develop` | `develop` | Usually none. An OBS or a CR if one exists. |
| Release | `release/<MAJOR.MINOR.PATCH>` | `develop` | `main` and `develop` | The release record, an FR label, a planned MR label. RC tags. |
| Hotfix | `hotfix/<MAJOR.MINOR.PATCH>` | `main`, or a support branch | `main` and `develop`, and an open release branch if there is one | An SR label. An urgent MR label. The release record when C22 requires one. |
| Support | `support/<MAJOR>.x` or `support/<MAJOR>.<MINOR>.x` | A release tag | Nothing | An old release line. It can keep a `Superseded` Mark in service (C19). |
| Experiment | `experiment/<id-slug>-<title-slug>` | `develop` | Nothing | The code of an X or a PoC |
| Prototype | `prototype/<id-slug>-<title-slug>` | `develop` | Nothing | The code of a P, a TD, or an SD |

`hotfix/` replaces the `maintenance/` prefix of §9.2 under gitflow.

**Feature and bugfix:**

- `feature/mod-01-agent-orchestration`, `feature/adr-004-application-managed-streaming`, `feature/tenant-rate-limits`.
- When the work belongs to more than one record, name the branch for the Mod or the CR. Cite the other records in commit trailers (C21).

**Release:**

- Write the version without `v` in the branch name. The git-flow tool adds the version tag prefix when it makes the tag.
- On the release branch, change the version in the version source and in `software.version` (C22).
- Put release-candidate tags on the release branch by hand: `v2.5.0-rc.1`.
- Write the release record on the release branch with status `Planned` when C22 requires a record.
- The finish merges the branch to `main`, makes the tag `v<MAJOR.MINOR.PATCH>` on `main`, and merges back to `develop`.

**Hotfix:**

- A hotfix takes the next PATCH version. Change the version on the hotfix branch.
- If a release branch is open when the hotfix finishes, also merge the hotfix into the release branch. Keep the version of the release branch.
- A hotfix that starts from a support branch merges only to that support branch. Its tag goes on the support branch.

**SR and MR.** An SR is a hotfix. A planned MR goes through a `release/` branch, because its changes come from `develop`.
An MR uses a `hotfix/` branch only when `develop` holds work that must not ship with it.

**Support:**

- Start a support branch from the last release tag of the line: `support/1.x` from `v1.9.3`.
- Do not put a Mark in the name. `support/mk-i` is not valid, because a Mark is not a branch type (§9.2).
- Write the support branch in the Mark's baseline record and list the Mark in `design.maintained_marks` (C19).
- A support branch does not merge to `main` or `develop`. Move a fix to `develop` with a new `bugfix/` branch.

**Experiment and prototype:**

- These are ordinary Git branches. They are not git-flow branch types, because the tool would merge them at the finish.
- Keep the X or P record on `develop`, not on the experiment branch. The branch holds the code only (C14).
- These branches do not merge into `develop` or `main`.
- Adopted code goes into `develop` through a `feature/` branch. That branch cites the X or P record in its commit trailers and its pull request.
- Before you delete the branch, write the SHA of its last commit in the record and make the archive tag (C21).

**ID allocation.** Under gitflow, `develop` is the integration branch, so IDs are issued there (C14). A record on a `hotfix/` or `release/` branch is issued when the branch merges to `develop`.

**Status timing:**

| Event | Status change |
|---|---|
| `release/` or `hotfix/` branch starts | The release record is `Planned`. |
| The finish puts the version tag on `main` | The release record is `Completed`. |
| The release that first has a new Mk or Mod gets its tag on `main` | The Mk or Mod is `Active`. Put the baseline tag on the same commit. |

You can write these status changes on the release branch before the finish. If the finish does not occur, correct the status (C5).
In `github-flow` and `trunk-based`, a Mk or Mod is `Active` at the commit on the default branch that C19 gives.

**git-flow tool configuration.** Record the tool in `policy.git.gitflow_cli`: `none`, `avh`, or `next`.
These are the settings that agree with this convention:

| Setting | git-flow AVH key | git-flow-next key | Value |
|---|---|---|---|
| Production branch | `gitflow.branch.master` | `gitflow.branch.main` | `main` |
| Integration branch | `gitflow.branch.develop` | `gitflow.branch.develop` | `develop` |
| Feature prefix | `gitflow.prefix.feature` | `gitflow.branch.feature.prefix` | `feature/` |
| Bugfix prefix | `gitflow.prefix.bugfix` | `gitflow.branch.bugfix.prefix` | `bugfix/` |
| Release prefix | `gitflow.prefix.release` | `gitflow.branch.release.prefix` | `release/` |
| Hotfix prefix | `gitflow.prefix.hotfix` | `gitflow.branch.hotfix.prefix` | `hotfix/` |
| Support prefix | `gitflow.prefix.support` | `gitflow.branch.support.prefix` | `support/` |
| Version tag prefix | `gitflow.prefix.versiontag` | `gitflow.branch.release.tagprefix` and `gitflow.branch.hotfix.tagprefix` | `v` |

- The version tag prefix of the two tools is empty by default. Set it to `v`, or record the empty prefix in `release_tag_format` (C22).
- git-flow-next reads the AVH keys. Its default branch types are `feature`, `release`, and `hotfix`. Add `bugfix` and `support` as branch types if the project uses them.
- Do not add `experiment` or `prototype` as git-flow-next branch types.
- A repository that has different prefixes keeps them. Record them in `branch_prefixes` (C21).
- Change the tool configuration only with the owner's approval (C23).

Each name in this convention is a valid Git ref name.
