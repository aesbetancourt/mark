# Repositories with more than one package, project, or repository

Reached from [`ADOPT.md`](ADOPT.md) step 2 and [`INVENTORY.md`](INVENTORY.md) row 16.
The rules are in C24, C10, and C13 of [`standard/ES-001-conventions.md`](standard/ES-001-conventions.md). This file tells you which structure applies and what to write.

## 1. Find the structure

Ask the user this question for the parts that the inventory found: "Can each part get a new design generation alone, with its own owner?"

| Answer | Structure | Write |
|---|---|---|
| No. The parts share one design and one owner. | One project, more than one package | One register at the repository root. One `software.packages` entry for each package that has a version. No `software.version`. |
| Yes | More than one project in one repository | One register and one docs root in each project folder. One programme register at the repository root. |
| The project also has code in a different repository | One project, more than one repository | The register and all records in the home repository. A pointer register in each other repository. |
| The projects are in different repositories and share a programme | A programme | A programme register in the repository that the owner names. One register in each project repository. |

Done when each part belongs to one project, and each project has one location for its register.

## 2. Apply the structure

**One project, more than one package:**

1. Record each package's tag format in its entry, such as `{package}@{version}`. Keep the format that exists (C22).
2. Put release records in `docs/releases/<package-slug>/` (C2).
3. Use one set of record sequences. A record names the packages that it affects in its text.

**More than one project in one repository:**

1. Get a project ID for each project (C13). Write the programme register with all of them.
2. Write full IDs in branch names, tags, commit trailers, and PR titles: `experiment/snt-002-x-04-cache`, `Refs: SNT-002-X-04` (C10).
3. For a record that applies to all projects, use a programme record: `SNT-ADR-003` (C24).
4. Do the collision check of `SKILL.md` one time for each docs root.
5. Put one ES-001 block in the root agent file. List each register path in it.

**One project, more than one repository:**

1. Ask the user which repository is the home.
2. In each other repository, write the `Pointer register` template (C8) and the ES-001 block. The block gives the home location.
3. Allocate IDs only in the home repository. If you cannot read it, stop and ask the user for the next free number.

**A project is split, merged, moved, or retired:** apply the C13 table. Change the programme register in the same change.

Done when each register parses as YAML, each project ID is in the programme register, and no two projects share a docs root.
