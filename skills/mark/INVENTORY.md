# Inventory of an existing repository

Reached from [`ADOPT.md`](ADOPT.md) step 1 when the repository has commits, code, or documents.
The inventory finds what exists, maps it to ES-001, and proposes migrations. It changes nothing.
Convention IDs refer to [`standard/ES-001-conventions.md`](standard/ES-001-conventions.md).

Use read-only commands only. Skip the Git rows when there is no Git.

## 1. Detect

Give a result for each row. Write `none` when you find nothing.

| # | Item | How to detect | Maps to |
|---|---|---|---|
| 1 | Git state | `git branch -a`, `git remote -v`, `git symbolic-ref --short refs/remotes/origin/HEAD` | `policy.git.default_branch` |
| 2 | Version source | `package.json`, `pyproject.toml`, `Cargo.toml`, `*.gemspec`, `pom.xml`, `VERSION`, `version.*` | `software.version_source`, `software.version` (C22) |
| 3 | Tags | `git tag --list --sort=creatordate` | Tag format and `policy.versioning` (C22). No tag and no published package: `unreleased`. |
| 4 | Release tool | `.releaserc*`, `.changeset/`, `release-please-config.json`, `cliff.toml`, `.goreleaser.*`, release steps in CI | The tool owns the version, tags, and changelog (C27). |
| 5 | Changelog | `CHANGELOG*`, `HISTORY*`, `RELEASES*`, `gh release list` if `gh` is available | Stays the list of changes (C22). |
| 6 | ADRs | Folders named `adr`, `adrs`, `decisions`, `architecture/decisions`. Files that match `^[0-9]{3,4}-` or `^adr-?[0-9]+`. Tool files `.adr-dir`, `.log4brains.yml`. ADRs deleted in history: `git log --all --diff-filter=D --name-only --format= \| grep -iE 'adr\|decisions'` | ADR IDs and statuses (C9, C23) |
| 7 | Other records | Folders such as `rfcs`, `rfc`, `proposals`, `design`, `spikes`, `experiments`, `prototypes`, `poc` | Candidates for RFC, X, and P. The owner decides (C23). |
| 8 | Design documents | `ARCHITECTURE.md`, `docs/architecture*`, API contracts (`openapi.*`, `*.proto`, `schema.*`) | Candidates for controlled artefacts (C18) |
| 9 | Docs root | In `docs/`: `index.html`, `mkdocs.yml`, `conf.py`, `_config.yml`, `docusaurus.config.*`, `.vitepress/`. A CI step or a Pages setting that publishes `docs/`. | `policy.docs_root` (C1) |
| 10 | Branches and model | `git for-each-ref --format='%(refname:short)' refs/heads refs/remotes \| sed -E 's#^origin/##; s#/.*#/#' \| sort \| uniq -c`, `git config --get-regexp '^gitflow\.'`, `git rev-list --left-right --count <default>...develop` | `branching_model`, `branch_prefixes` (C28). Unmerged branches are work in progress (C23). |
| 11 | Commit convention | `git log -50 --format=%s`. Conventional Commits pattern, ticket keys, `commitlint*`, `.gitmessage`, commit hooks | `commit_id_style` (C21) |
| 12 | Pull requests | `.github/pull_request_template*`, `.gitlab/merge_request_templates/`, a workflow that checks PR titles | `pr_title_style`, the pull request line (C21) |
| 13 | CI tag and branch triggers | `on.push.tags` and `on.push.branches` patterns in `.github/workflows/*`, or the same in other CI files | A pattern that matches `baseline/*` or `archive/*` starts a workflow on those tags. |
| 14 | Issue-tracker keys | Keys such as `ABC-123` in commit subjects and branch names | The project code and the record prefixes must not equal a key (C13). |
| 15 | Agent files and skills | `AGENTS.md`, `CLAUDE.md`, generated blocks in them. Skills in `.claude/skills/`, `~/.claude/skills/`, `~/.agents/skills/` that write `docs/adr` or other records: `grep -rl 'docs/adr' <skills-dir>` | The ES-001 block location and the skills that it must correct (C27) |
| 16 | Structure | Workspace files (`pnpm-workspace.yaml`, `workspaces` in `package.json`, `Cargo.toml [workspace]`, `go.work`, `nx.json`, `turbo.json`, `lerna.json`). More than one manifest. | [`STRUCTURE.md`](STRUCTURE.md) |

Done when each of the 16 rows has a result.

## 2. Map and propose

Make one table for the user. Each row has: what you found, the ES-001 mapping, your proposal, and `needs approval: yes / no`.
Put the rows that need no approval in one summary line. Show a full row only when the user must decide.
A proposal that changes an existing file, tag, branch, or tool setting needs approval. A proposal that only sets a register value does not.

| Found | Proposal | Rule |
|---|---|---|
| A design in use | `Mk I`, `Active`, as found. No records for old work. | C19, C23 |
| Version in a file, releases exist | Use it as the version source. | C22 |
| Version in a file, but no tag and no published release | `software.version: "unreleased"`. Record the file as the source. | C22 |
| No version and each commit deploys | `versioning: continuous` | C22 |
| Tags that are not `v<SemVer>` | Keep them. Record the format, and a deviation if they are not SemVer. | C22 |
| A release tool | Leave its files to it. | C27 |
| ADRs in `NNNN-slug.md` form, no tool reads the names | Rename to the C2 form and add headers. Needs approval. | C23 |
| ADRs that a tool reads | Keep the names. Record a deviation. | C23 |
| ADRs without a status | Ask the owner for each status. | C23 |
| ADRs deleted in history | Tell the owner the numbers. Offer to restore them as `Superseded`. | C23 |
| `docs/` is a site or generated | A different docs root. Ask the owner for the name. | C1 |
| Branch prefixes in use | Keep them and add the ID slug. | C21 |
| git-flow configuration, or a `develop` branch in use with `release/` or `hotfix/` branches | `branching_model: gitflow` | C28 |
| A `develop` branch with no commits ahead of the default branch and no gitflow configuration | Ask the user if the repository uses gitflow. Keep the branch. | C28 |
| Conventional Commits or a title check | `commit_id_style: trailer`, `pr_title_style: bracket-suffix` | C21 |
| A CI trigger that matches `baseline/*` or `archive/*` | Change the trigger pattern (needs approval), or set `baseline_tags: false`. | C21 |
| A PR template | Add the pull request line. Needs approval. | C21 |
| A skill that writes ADRs in a different format | The ES-001 block corrects it. Tell the user which skill. | C27 |
| Unmerged branches and open PRs | They keep their names. Ask if one is an X, a P, or a Mod. | C23 |
| A ticket key equal to a record prefix or to the proposed project code | Choose a different project code. For a record prefix, use full IDs (C10) and record a deviation. | C13 |

Done when each section 1 result that is not `none` has a row in the table. Each row must show if it needs approval.

Return to [`ADOPT.md`](ADOPT.md) step 2 with the table.
