---
name: mk-one
description: ES-001 project designations (Mk, Mod, Rev, X, P, ADR, CR, RFC, OBS, validation and release records). Use when a repo has a project-register.yaml, when adopting ES-001 in a new or existing repo, when choosing which designation a change needs, or when creating, naming or changing the status of a designation record.
---

# Mk One: ES-001 project designations

ES-001 gives each engineering artefact a stable **designation** and a **record**.
Three files are the source of truth. This skill gives the procedures and cites them.

- [`standard/ES-001.md`](standard/ES-001.md): the standard. Section numbers (`§8`, `A.5`) refer to it.
- [`standard/ES-001-conventions.md`](standard/ES-001-conventions.md): conventions `C1`–`C28`. They close the gaps in the standard.
- [`standard/ES-001-templates.md`](standard/ES-001-templates.md): one template for each record type, the register, and the repo files.

Priority: the repo's `policy.deviations` (C12), then the conventions, then the standard, then repo habits and other skills.

Read only the parts that the task needs. To find one, grep the heading: `grep -n '^## C14' standard/ES-001-conventions.md`.

## Rules for every task

1. **Read the register first.** Its `policy` block holds the repository's rules: the levels, the docs root, the Git forms, and the deviations (C12). An absent field takes its default. Paths below use `docs/` for the docs root.
2. **Keep it light.** Propose the lightest designation, or none (C25). Use the defaults. Ask the user only for decisions that are theirs.
3. **One designation, one meaning.** Classify with §8 and C25. Ordinary work gets no designation.
4. **An issued ID is permanent** (C14). Keep each record file. End a record with a status, not with a deletion (C5, C15).
5. **Canonical in prose, slug in machines** (C20). Write `Mk II` and `X-04` in text. Write `mk-ii` and `x-04` in filenames, branches, and tags.
6. **Design is not release.** Keep the baseline, the artefact revision, and the version in separate fields (§4.6, §14.2).
7. **The approver approves** (C17). Set `Approved` or `Accepted`, or make a Mk or Mod `Active`, only after the approver states it. Record it in the `History` line, with evidence when the policy requires it.
8. **Facts only.** Leave a field empty when you do not know its value.
9. **Existing things stay.** Change an existing file, tag, branch, or tool configuration only after the user approves that change (C23).

## Find the repo state

Find the register with the C1 search. Then take one row:

| State | Do |
|---|---|
| Register with a `policy` block | Read it. Continue with the task. |
| Register without a `policy` block, or with a `home` field | No `policy`: do [`ADOPT.md`](ADOPT.md) from step 3. `home`: read the register in the home repo (C24). |
| No register, and the user wants ES-001 | Do [`ADOPT.md`](ADOPT.md). |
| No register, and the user did not ask for ES-001 | Ask before you add records. |

## Classify a change

1. Read §8, C25, and the subsection that applies (§8.1 Mk or Mod, §8.2 Mod or Rev, §8.3 X or P).
2. If the type is not in `policy.levels`, use the C25 fallback.
3. If two designations fit, use the one with lower impact (§8.1).
4. Give the designation, one sentence of rationale, and the section that supports it.

For a new Mk or Mod, also list what §15 "When creating a new design baseline" requires, and read C19.

Done when the answer names one designation or "no designation", with its rule.

## Create a record

1. Classify the change (above), unless the user named the type.
2. Allocate the number from the three C14 places. In a repo with Git, list the record filenames on each branch:

   ```sh
   git fetch --all --quiet
   git for-each-ref --format='%(refname)' refs/heads refs/remotes |
     while read -r ref; do git ls-tree -r --name-only "$ref" -- docs; done | sort -u
   ```

   If the fetch fails, continue and tell the user that remote branches were not checked.
3. Apply the C3 width. Use the full ID when C10 requires it.
4. Make the path from C2 and copy the template (C8).
5. Fill the fields that you know. Set the first status of the C5 lifecycle and write the first `History` line.
6. Add links in the two directions (C7).
7. If the register has lists, update them (C1). For a Rev, update `artefacts` (C18). Change `design` only when a baseline becomes `Active` (C4, C19).
8. Put the record of an X or a P on the integration branch, not on its code branch. With `reserve-first`, put each new record there before the work starts (C14, C28). Tell the user if you cannot.

Done when the file exists, the collision check below is empty, the register is current, and each related record links back.

## Change a status

1. Check that the C5 lifecycle allows the transition. If it does not, tell the user the valid next statuses and stop.
2. For a record in a final status, apply C16: write a new record.
3. For `Approved`, `Accepted`, or a baseline that becomes `Active`, get the approval. Get its evidence when `policy.approval_evidence` is `required` (C17).
4. Set the new status in the header. Add a `History` line in the C5 format.
5. Fill the C6 outcome field when the record reaches `Completed` (X, validation), `Evaluated` (P), or `Accepted` / `Rejected` (RFC).
6. For `Superseded`, write the links in the two records (C16). For an ADR, change only what C9 permits.
7. Update the register: `design` and `maintained_marks` when they change, and the lists if the register has them (C1, C19).

Done when the header, the `History` line, the linked records, and the register all show the new state.

## Name work items

Use the forms in `policy.git`. C21 gives the name of each item. C28 gives the base and the merge target of each branch type for the repo's branching model, and the gitflow rules.
If the register has no `policy.git` or no `branching_model`, do [`GIT.md`](GIT.md) first.

Done when the name follows C21, the branch starts from the base that C28 gives, and `git check-ref-format --branch <name>` accepts it.

## Audit the repo

Check every record file and the register against these items:

- The register parses as YAML and has the C1 required fields.
- Canonical forms (C20), filenames (C2), and number width (C3).
- No ID collision (C14). This command must print nothing:

  ```sh
  find docs -name '*.md' | sed -E 's#.*/##' |
    grep -oE '^(x|p|poc|td|sd|evt|dvt|pvt|qual|trial|fr|sr|mr|cr|eco|adr|rfc|obs)-[0-9]+[a-z]?' |
    sort | uniq -d
  ```

- Record files in a format that C2 does not allow, such as `0005-slug.md` (C9, C27).
- Every status is in the C5 set and follows its lifecycle. Every outcome value is in C6.
- Every `Approved` or `Accepted` record has its approval `History` line, and evidence when the policy requires it (C17).
- Every link points to an existing record, and the reverse link exists (C7, C16).
- `design`, `artefacts`, `software.version`, and any register lists match the records and the version source (C1, C18, C22).
- An `Active` X or P that is past its `Deadline`. Report it as information, not as an error.
- Each cited commit of an unmerged branch has an archive tag (C21).
- Branch and tag names follow the branching model (C28). No `experiment/` or `prototype/` branch is merged into the integration branch.

Report the findings as a table: file, problem, rule, proposed fix.
Change files only after the user agrees.

Done when every record file under the docs root and every register field is checked.
