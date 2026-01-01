# Adopt ES-001 in a repository

The adoption branch of [`SKILL.md`](SKILL.md). It works for an empty folder, a new repo, and a mature repo.
Convention IDs (`C12`) refer to [`standard/ES-001-conventions.md`](standard/ES-001-conventions.md).

During adoption you write new files. You change an existing file, tag, or branch only after the user approves that one change (C23).
Do not commit, tag, or push. Give the user the commands at the end.

## 1. Survey the repository

Run these read-only checks:

```sh
git rev-parse --is-inside-work-tree 2>/dev/null   # Is there Git?
git rev-list --count HEAD 2>/dev/null             # Are there commits?
ls -A                                             # Are there project files?
```

| Result | Repository kind | Next |
|---|---|---|
| No Git, or no commits, and no design or code files | **New** | Step 2 |
| Commits, code, or documents exist | **Existing** | Do [`INVENTORY.md`](INVENTORY.md), then step 2 |

A folder without Git is valid. Do not start Git unless the user asks.

Done when you can state the repository kind and, for an existing repository, the inventory table is complete.

## 2. Get the decisions from the user

Send one message. Fill every value with a proposal, so that the user can accept all of it with one reply.
For an existing repository, take the proposals from the inventory.

**Ask** these, with your proposal:

| Decision | Rule | Proposal |
|---|---|---|
| Project name, owner, project ID | C13 | From the manifest, the README, the folder name, or `git config user.name`. The ID is a code from the name plus `001`. Say that you did not check it against other projects. |
| Levels | §17, §14.6, C25 | The §17 minimum set. For a small utility: project ID, ADR, SemVer. |
| Each migration that needs approval | C23 | Your recommendation for each row |

**Show** these as defaults. Ask only when the evidence is not clear:

| Item | Default |
|---|---|
| Programme | None (C13) |
| Structure | One project. Use [`STRUCTURE.md`](STRUCTURE.md) only when the inventory found more than one package. |
| Docs root | `docs`, unless `docs/` is a site or generated files (C1) |
| Branching model | The model that [`GIT.md`](GIT.md) step 2 detects. Never propose a change of model. |
| Mk I | New repository: `Proposed`. Existing repository: `Active`, as found (C19). |
| Versioning | From the inventory (C22) |

Done when the user accepted or changed each value, and each migration row is `approved` or `declined`.

## 3. Set the Git naming

Do [`GIT.md`](GIT.md). It gives the `policy.git` value, with the branching model.

## 4. Write the register

1. Copy the `Project register` template (C8) to `<docs-root>/project/project-register.yaml`.
2. Fill it from steps 2 and 3. Set `adopted` to today. For an existing repository, set `adoption_commit` to the current `HEAD` if there is one.
3. Write one `deviations` entry for each rule that the repository does not follow (C12). The inventory and `GIT.md` name them.
4. Remove the blocks that the project does not use.

Write only the fields that differ from their defaults (C12). With the default policy, the small register of the template is sufficient.

Done when the file parses as YAML, the C1 required fields are present, and no field has a made-up value.
To check the parse, use `ruby -ryaml -e 'YAML.load_file(ARGV[0])' <path>` or `python3 -c 'import sys,yaml; yaml.safe_load(open(sys.argv[1]))' <path>`.

## 5. Write the Mk I record

Skip this step when `levels` does not include `Mk`.

1. Copy the `Mark baseline` template to `<docs-root>/baselines/mk-i/baseline.md`.
2. **New repository:** set status `Proposed`. Leave the design sections empty until there is a design.
3. **Existing repository:** describe the design as found, from the code and the documents. Fill `History before adoption` with a short summary and the adoption commit.
4. **Existing repository:** ask the user to approve the record as the baseline. Then set `Active` and write the `History` line (C17, C23).
5. Set `records.current_baseline` in the register.

Done when the record exists, its status agrees with C19, and an `Active` status has its `History` line.

## 6. Apply the approved migrations

For each migration row that the user approved in step 2, do the C23 procedure.
Leave each declined row unchanged and make sure that its deviation is in the register.

Done when each approved row is applied and the audit collision check of `SKILL.md` prints nothing.

## 7. Add the ES-001 block

1. Find the agent file that holds the repository's own rules: `AGENTS.md`, or `CLAUDE.md`. If there is none, make `AGENTS.md`.
2. Add the `ES-001 block` template (C8, C27) with the real register path and approver.
3. Put it outside each section that a tool generates. Look for markers such as `<!-- BEGIN:… -->`.
4. Change the ADR line to the repository's real ADR folder and pattern, or remove it when ADRs are not in `levels`.
5. If `CONTRIBUTING.md` exists, propose the same block for it. Add it only after the user approves.

Done when one agent file has the block, and the block's path opens the register.

## 8. Check and report

1. Do **Audit the repo** in `SKILL.md`. Correct each finding in the files that you wrote.
2. If the repository documents format or lint checks, run them on the files that you wrote. Correct the format until they pass. Keep the content.
3. Report to the user:
   - The files that you wrote and the existing files that you changed.
   - The policy: levels, and each value that differs from its default, with each deviation.
   - Each migration that the user declined.
   - The commands that are left for the user: the commit, the baseline tag when `baseline_tags` is true (C21), and each approved git-flow setting that you did not apply.
   - Each check that you could not do, such as remote branches without network access.

Done when the audit has no finding in the files of the adoption, the repository's checks pass or are reported as not run, and the report has all five items.
