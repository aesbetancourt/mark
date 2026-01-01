# Set the Git naming of a repository

Reached from [`ADOPT.md`](ADOPT.md) step 3, and from [`SKILL.md`](SKILL.md) when the register has no `policy.git` or no `branching_model`.
The rules are in C21 (names), C22 (version tags), and C28 (branching models and gitflow) of [`standard/ES-001-conventions.md`](standard/ES-001-conventions.md).
This file gives the procedure to fit them to one repository.

ES-001 adds an ID to the repository's names. It keeps the convention and the branching model that exist.

## 1. Check for Git

If `git rev-parse --is-inside-work-tree` fails, write `git: none` in the policy and stop here.
C14 then issues an ID when its record file is saved. Do this file again when the repository gets Git.

## 2. Detect the branching model

```sh
git config --get-regexp '^gitflow\.'                       # git-flow tool settings
git branch -a --list develop '*/develop'                   # a develop branch
git for-each-ref --format='%(refname:short)' refs/heads refs/remotes |
  sed -E 's#^origin/##; s#/.*#/#' | sort | uniq -c         # branch prefixes
git rev-list --left-right --count <default>...develop      # is develop in use?
git log --merges --oneline -20 <default>                   # merges from pull requests
```

Take the first row that applies:

| Evidence | Model |
|---|---|
| `gitflow.*` settings exist | `gitflow`. Keys of the form `gitflow.branch.<type>.prefix` show git-flow-next. Keys of the form `gitflow.prefix.<type>` show AVH. |
| A `develop` branch that is ahead of the default branch or gets regular merges, or `release/` or `hotfix/` branches | `gitflow`, with `gitflow_cli: none`. Ask the user to confirm. |
| A `develop` branch that is not ahead of the default branch and has no recent commits | Not clear. Ask the user. |
| No `develop`. Work branches merge to the default branch through pull requests. | `github-flow` |
| No `develop`. Commits go to the default branch directly. | `trunk-based` |
| No commits | Ask the user. Propose `trunk-based` for one person. |

Record the model that the repository uses. Do not propose a different model.

Done when `branching_model`, `default_branch`, `integration_branch`, and `gitflow_cli` each have a value that the user confirmed or that the evidence shows.

## 3. Choose each form

Use rows 1, 3, 4, and 10 to 13 of the [`INVENTORY.md`](INVENTORY.md) detection. For a repository without commits, use the defaults.

| `policy.git` field | If the repository has a convention | If it has none |
|---|---|---|
| `branch_prefixes` | Under gitflow: the tool settings, or the C28 names. In the other models: the prefixes in use, such as `feat/`, `fix/`, `spike/`. Give one prefix to each type that the model uses. | The template defaults |
| `commit_id_style` | `trailer` | `trailer`. Use `subject-prefix` only if the user asks. |
| `pr_title_style` | `bracket-suffix` when a title check or Conventional Commits is in use. If not, `bracket-prefix`. | `bracket-prefix` |
| `release_tag_format` | The format of the newest release tag, such as `{version}` or `{package}@{version}`. Under gitflow, the tool's version tag prefix plus `{version}`. | `v{version}` |
| `baseline_tags` | `false` if a CI trigger matches `baseline/*` and the user keeps the trigger | `true` |

Done when each field of the `git` block in the `Project register` template has a value.

## 4. Check for clashes

| Check | Command | If it finds something |
|---|---|---|
| A branch that blocks a prefix | `git branch -a --list feature bugfix release hotfix support experiment prototype` | Git cannot make `experiment/x-04` when a branch `experiment` exists. Choose a different prefix. |
| A tag that blocks a namespace | `git tag --list baseline archive` | Choose a different tag prefix and record a deviation from C21. |
| Tags that look like baseline tags | `git tag --list 'baseline/*' 'archive/*'` | Tell the user. Do not reuse those names. |
| A CI trigger on all tags | Inventory row 13 | Propose a narrower pattern, or set `baseline_tags: false`. |
| A commit check that rejects trailers or brackets | Read the commitlint or hook rules | Change the form to one that the check accepts. Record it. |
| Under gitflow: the tool's version tag prefix and the newest release tag disagree | `git config gitflow.prefix.versiontag`, `git config gitflow.branch.release.tagprefix`, `git tag --list --sort=-creatordate \| head -1` | Keep the format of the tags that exist. Propose the tool setting that makes the same format. |
| Under gitflow: a `maintenance/` branch | `git branch -a --list 'maintenance/*' '*/maintenance/*'` | It keeps its name (C23). New work of that type uses `hotfix/` (C28). |

Done when each check has a result, and each clash has a decision from the user.

## 5. Write the policy

Write the `policy.git` block in the register. Write a `deviations` entry for each form that differs from C21, C22, or C28.

## 6. Propose the repository files and settings

Propose these items. Apply an item only after the user approves it.

| Item | Proposal |
|---|---|
| PR template exists | Add the `Pull request line` template (C8) to it. |
| No PR template | Offer to make `.github/pull_request_template.md` with the line. |
| Labels | Give the commands for one label for each record type in `levels`: `gh label create experiment`. The user runs them. |
| Milestones | Name them as §9.5 when the user makes one. Do not make milestones during adoption. |
| Baseline tag | Give the command for after the adoption commit is on the production branch: `git tag -a baseline/<project-id-slug>-mk-i -m "<PROJECT-ID> Mk I"`. |
| git-flow settings (only when `gitflow_cli` is `avh` or `next`) | Compare the settings with the C28 table. List each setting that differs, with its `git config` command. |

Before you propose a git-flow setting, read the help of the installed tool: `git flow version`, `git flow init --help`, `git flow config --help`.
The C28 table gives the keys of the two tools at the date of the conventions.
Do not rename a branch, a tag, or a commit that exists (C21).

Done when each of the six items is applied, declined, given to the user as a command, or not applicable.

## Reference: the forms in use

| Task | Command |
|---|---|
| Add an ID to a commit | `git commit -m "<subject>" --trailer "Refs: X-04"` |
| Find the commits of a record | `git log --all --grep='^Refs: X-04$'` |
| Check a new name | `git check-ref-format --branch feature/mod-01-agent-orchestration`, `git check-ref-format refs/tags/v2.5.0-rc.1` |
| Tag a release candidate on a release branch | `git tag -a v2.5.0-rc.1 -m "v2.5.0-rc.1"` |
| Archive an experiment or prototype branch | `git tag -a archive/x-04-streaming-stt experiment/x-04-streaming-stt -m "X-04 code"`, then write the SHA in the record, then delete the branch |
| Tag a baseline | `git tag -a baseline/snt-001-mk-ii-mod-01 <sha-on-production-branch> -m "SNT-001 Mk II Mod 1"` |
