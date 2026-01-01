# ES-001 Templates

**Applies to:** ES-001 Edition 1 with the conventions\
**Status:** Proposed\
**Updated:** 2026-12-20

These templates replace ES-001 Appendix A (C8).
Each template is the Appendix A template plus the fields that the conventions define.
Convention IDs (`C5`) refer to [`ES-001-conventions.md`](ES-001-conventions.md).

Rules for all record templates:

- Remove an optional section that the record does not need. Optional sections have the mark `(optional)`.
- Leave a header field empty when its value is not known (C7).
- Put links to related records in the header (C7).
- Add one line to `History` for each status change (C5).

| Template | Use for |
|---|---|
| [Project register](#project-register) | The register and the policy (C1, C12) |
| [Programme register](#programme-register) | More than one project (C24) |
| [Pointer register](#pointer-register) | A second repository of one project (C24) |
| [Mark baseline](#mark-baseline) | Mk |
| [Modification](#modification) | Mod |
| [Revision](#revision) | Rev |
| [Experiment](#experiment) | X, PoC |
| [Prototype](#prototype) | P, TD, SD |
| [Validation](#validation) | EVT, DVT, PVT, QUAL, TRIAL |
| [Change Request](#change-request) | CR |
| [Engineering Change Order](#engineering-change-order) | ECO |
| [Architecture Decision Record](#architecture-decision-record) | ADR |
| [Request for Comments](#request-for-comments) | RFC |
| [Observation](#observation) | OBS |
| [Release](#release) | Release, FR, SR, MR |
| [ES-001 block](#es-001-block) | `AGENTS.md` or `CLAUDE.md` (C27) |
| [Pull request line](#pull-request-line) | The PR template (C21) |

------------------------------------------------------------------------

## Project register

Path: `<docs-root>/project/project-register.yaml` (C1).

The smallest valid register (C1, C12). It is sufficient for a project with the §17 minimum set and the default policy:

```yaml
standard: ES-001
project:
  id: "ABC-001"
  name: ""
  owner: ""
policy:
  levels: [project-id, Mk, Mod, Rev, X, P, ADR, SemVer]
```

The full register follows. Each field outside the small form is optional and has a default (C12).
Add a field only when the project needs a value different from the default.

```yaml
standard: ES-001
edition: 1
conventions: "2026-12-20"     # The Updated date of the conventions in use.

programme:                    # Leave empty when there is no programme (C13).
  name: ""
  code: ""

project:
  id: ""                      # C13
  name: ""
  owner: ""
  status: proposed            # proposed | active | on-hold | retired
  adopted: ""                 # Date of adoption.
  adoption_commit: ""         # C23. Empty for a new repository.

design:                       # Only when levels include Mk.
  mark: "I"
  modification: 0             # C4
  maintained_marks: []        # Superseded Marks still in service (C19).

software:
  version: "unreleased"       # C22
  version_source: ""          # Example: package.json
  packages: []                # C24. Each: {name, path, version_source, tag_format}

artefacts: []                 # C18. Each: {slug, name, path, rev, status}

records:                      # Optional summaries (C1). The record files are the source of truth.
  current_baseline: ""
  active_experiments: []
  active_prototypes: []
  architecture_decisions: []

policy:                       # C12
  levels: [project-id, Mk, Mod, Rev, X, P, ADR, SemVer]
  docs_root: docs
  numbering_scope: project    # project | programme
  id_allocation: on-branch    # on-branch | reserve-first (C14)
  approval_evidence: optional # optional | required (C17)
  rev_overflow: double-letter
  versioning: semver          # semver | calver | continuous | other | none
  approvers:                  # C17. One person for each line.
    project_id: ""
    mark: ""
    mod: ""
    rev: ""
    experiment_prototype: ""
    adr: ""
    release: ""
    # Add one line for each other type in levels, such as cr, eco, validation.
  git:                        # C21, C28. Write `git: none` when there is no Git.
    branching_model: trunk-based      # gitflow | github-flow | trunk-based
    default_branch: main
    integration_branch: main          # develop under gitflow
    gitflow_cli: none                 # none | avh | next
    branch_prefixes:                  # Keep only the types that the model uses.
      feature: feature/
      bugfix: bugfix/
      release: release/
      hotfix: hotfix/
      support: support/
      experiment: experiment/
      prototype: prototype/
    commit_id_style: trailer          # trailer | subject-prefix
    pr_title_style: bracket-prefix    # bracket-prefix | bracket-suffix
    release_tag_format: "v{version}"
    baseline_tags: true
  deviations: []              # Each: {rule, local_rule, reason}. Optional: approved_by, date.

history: []                   # Optional log of policy changes, "<date> — <change> — <person>" (C12).
```

## Programme register

Path: `<docs-root>/project/programme-register.yaml` (C24).

```yaml
standard: ES-001
edition: 1

programme:
  name: ""
  code: ""
  owner: ""

projects:                     # Never remove an entry (C13).
  - id: ""
    name: ""
    status: active            # proposed | active | on-hold | retired
    register: ""              # Path or URL of the project register.
    succeeded_by: ""          # Only for a retired project.

history: []
```

## Pointer register

Path: `<docs-root>/project/project-register.yaml` in each repository that is not the home (C24).

```yaml
standard: ES-001
project:
  id: ""
home: ""                      # URL or path of the repository that holds the register.
```

------------------------------------------------------------------------

## Mark baseline

```markdown
# <PROJECT-ID> Mk <ROMAN-NUMERAL>

**Title:**  
**Status:** Proposed  
**Owner:**  
**Approver:**  
**Approval date:**  
**Supersedes:**  
**Superseded by:**  
**Removal date of this design:**  
**Support branch:**  
**Related ADRs:**  
**Related records:**  

## Purpose

## Design overview

## Major architectural characteristics

## Differences from the previous Mark

## Compatibility and migration

<!-- Give the steps, the rollback, and the date when the old design is removed (C19). -->

## Security and operational considerations

## Validation and acceptance criteria

## History before adoption (optional)

<!-- Only for a Mk I that is recorded as found (C23). -->

## Approval

<!-- Approver, date, and evidence (C17). -->

## History
```

Add `**Retroactive:** yes` to the header of a retroactive Mark (C19).

## Modification

```markdown
# <PROJECT-ID> Mk <ROMAN-NUMERAL> Mod <INTEGER>

**Title:**  
**Status:** Proposed  
**Owner:**  
**Approver:**  
**Approval date:**  
**Related CR:**  
**Related ADRs:**  
**Related records:**  

## Motivation

<!-- Link the ADR that holds the reason. Do not copy it (C7). -->

## Scope

## Design changes

## Compatibility impact

## Migration plan

<!-- Give the steps and the rollback. -->

## Risks

## Validation

## Approval

## History
```

## Revision

```markdown
# <ARTEFACT-NAME> Rev <LETTER>

**Artefact:**  
**Artefact slug:**  
**Owner:**  
**Status:** Draft  
**Date:**  
**Approver:**  
**Supersedes:**  
**Superseded by:**  
**Related records:**  

## Summary of changes

## Reason for revision

## Impact

## Migration (optional)

## Review and approval

## History
```

## Experiment

For a PoC, start the title with `PoC-<NN> —`.

```markdown
# X-<NN> — <TITLE>

**Project:**  
**Owner:**  
**Status:** Proposed  
**Created:**  
**Deadline:**  
**Related Mark / Mod:**  
**Related prototypes:**  
**Related records:**  
**Branch or commit:**  
**Recommendation:**  

## Question or hypothesis

## Background

## Approaches

<!-- For variants (X-03A, X-03B), see C3. -->

## Constraints and environment

## Success criteria

<!-- Write these before the results (§15). -->

## Method

## Results

## Conclusion

## References and evidence

## History
```

`Recommendation` takes a C6 value when the status becomes `Completed`.

## Prototype

For a TD or an SD, change the prefix and keep the two optional sections.

```markdown
# P-<NN> — <TITLE>

**Project:**  
**Owner:**  
**Status:** Planned  
**Created:**  
**Deadline:**  
**Related experiment or requirement:**  
**Related records:**  
**Repository:**  
**Branch:**  
**Commit:**  
**Archive tag:**  
**Disposition:**  

## Purpose

## Implementation scope

## Scenario (optional)

<!-- TD and SD only. -->

## Participating components (optional)

<!-- SD only. -->

## Architecture

## Setup and execution

## Test evidence

## Known limitations

## Security and privacy considerations

## References

## History
```

`Disposition` takes a C6 value when the status becomes `Evaluated`.

## Validation

```markdown
# <EVT|DVT|PVT|QUAL|TRIAL>-<NN> — <TITLE>

**Project:**  
**Baseline:**  
**Owner:**  
**Approver:**  
**Status:** Planned  
**Created:**  
**Environment:**  
**Outcome:**  
**Follows:**  
**Related records:**  

## Objective

## Entry criteria

## Test scope

## Trial conditions (optional)

<!-- TRIAL only (§5.5): duration, participants or systems, safeguards, metrics. -->

## Test procedure

## Results and evidence

<!-- Link automated checks and production evidence (C26). -->

## Defects and deviations

## Exit criteria

## Approval

## History
```

`Outcome` takes a C6 value when the status becomes `Completed`.

## Change Request

```markdown
# CR-<NNN> — <TITLE>

**Project:**  
**Status:** Proposed  
**Requester:**  
**Approver:**  
**Date:**  
**Affected baseline:**  
**Follows:**  
**Related records:**  

## Requested change

## Motivation and expected benefit

## Scope

## Compatibility and migration impact

## Security, privacy, and operational impact

## Options considered

## Decision

## Implementation references

## Verification

## History
```

## Engineering Change Order

```markdown
# ECO-<NNN> — <TITLE>

**Project:**  
**Status:** Draft  
**Approver:**  
**Approval date:**  
**Authorises CR:**  
**Affected baseline:**  
**Related records:**  

## Authorised change

## Conditions

## Implementation references

## Verification

## History
```

## Architecture Decision Record

The required parts are the header, `Context`, `Decision`, and `Consequences` (C9).

```markdown
# ADR-<NNN> — <TITLE>

**Status:** Proposed  
**Date:**  
**Decision owners:**  
**Related project / baseline:**  
**Supersedes:**  
**Superseded by:**  
**Amends:**  
**Amended by:**  
**Related records:**  

## Context

## Decision drivers (optional)

## Options considered (optional)

## Decision

## Consequences

## Risks and mitigations (optional)

## References (optional)

## History
```

## Request for Comments

```markdown
# RFC-<NNN> — <TITLE>

**Status:** Proposed  
**Date:**  
**Author:**  
**Decision owners:**  
**Outcome:**  
**Related records:**  

## Context

## Proposal

## Options considered

## Open questions

## Result

## History
```

`Outcome` takes a C6 value when the status becomes `Accepted` or `Rejected`.

## Observation

```markdown
# OBS-<NNN> — <TITLE>

**Project:**  
**Owner:**  
**Status:** Active  
**Observed:**  
**Related baseline or release:**  
**Superseded by:**  
**Related records:**  

## Observation

## Evidence

## Impact

## Follow-up

## History
```

## Release

For a labelled release, put the label in the title: `# SR-02 — v2.4.3`.

```markdown
# <PROJECT-ID> — v<MAJOR.MINOR.PATCH>

**Status:** Planned  
**Design baseline:**  
**Release date:**  
**Release owner:**  
**Release type:** Alpha / Beta / RC / GA / Maintenance  
**Tag:**  
**Changelog entry:**  
**Pre-releases:**  
**Related records:**  

## Summary

## Breaking changes

## Migration notes

<!-- Give the steps and the rollback. -->

## Validation evidence

## Known issues

## History
```

The lists of added, changed, and fixed items stay in the changelog (C22).
If the repository has no changelog, add `Added`, `Changed`, and `Fixed` sections to the record.

------------------------------------------------------------------------

## ES-001 block

Put this block in the agent file that holds the repository's own rules: `AGENTS.md` or `CLAUDE.md` (C27).
Replace the path and the approver. Remove the ADR line if the project does not use ADRs.

```markdown
## ES-001 designations

This repository uses ES-001 designations. Register: `docs/project/project-register.yaml`.

- Read the register before you name a record, a branch, a tag, or a release. Its `policy` block gives the repository's rules and the branching model.
- Use the `mk-one` skill to create a record or to change a status.
- ADRs are `docs/adr/adr-<NNN>-<slug>.md` with a `Status` field. Set a status instead of deleting a record.
- An ID is permanent. Only <APPROVER> approves a status of `Approved` or `Accepted`.
```

## Pull request line

Add this line to the pull request template (C21).

```markdown
**Designation:** <!-- ID and link to the record, for example [X-04](docs/experiments/x-04-streaming-stt.md). Write "none" for ordinary work. -->
```
