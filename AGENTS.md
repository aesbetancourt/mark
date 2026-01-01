## mk-one

This repo defines the ES-001 designation system and ships the `mk-one` skill that applies it in other repositories.
There is no code. The deliverables are `standard/` and `skills/mk-one/`.

- The files in `skills/mk-one/` cite ES-001 section numbers (`§8`, `A.5`) and convention IDs (`C1`–`C28`). A convention ID is permanent: add new conventions at the end. When you change a section number, update every citation.
- Keep each rule in one place. Rules go in `standard/ES-001-conventions.md`, templates in `standard/ES-001-templates.md`, and procedures in `skills/mk-one/`. The skill cites rules by ID and does not restate them.
- Human-facing documents go in `standard/`. Skill-only procedure files go in `skills/mk-one/`.
- `skills/mk-one/standard` is a symlink to `standard/`. Keep a single copy of each document.
- Change `standard/ES-001.md` only through an edition change (Appendix B). Put gap fixes in `standard/ES-001-conventions.md` first.
- Write rules, procedures, and the skill in ASD-STE100 style. Keep quoted text from ES-001 as written.
