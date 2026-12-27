---
id: SRC-062
type: source
title: One relation implemented-by between requirement and building block
status: captured
created: 2026-12-27
updated: 2026-12-27
tags: [source]
source-type: document
origin: archive/captured/implemented-by.md
captured: 2026-12-27
sha256: d40df03a739526deacdbb1dd864d0cd7d9c77bedf9019c02694403b299033a79
captured-pages: ["[[ISS-026-do-we-need-both-links-between-requirements-and-building-bloc]]", "[[DR-057-one-link-implemented-by-connects-a-requirement-and-a-buildin]]", "[[FR-005-link-a-requirement-to-a-building-block]]", "[[FR-023-requirements-schemas]]", "[[FR-032-detect-requirement-drift]]", "[[FR-059-start-implement-from-a-roadmap-entry-or-building-block]]", "[[FR-066-migrate-project-files-when-the-metamodel-changes]]", "[[DT-023-implementation-baseline]]", "[[RDM-004-systems42-v0-9-0]]", "[[DR-053-ship-project-changing-metamodel-changes-as-frozen-migration]]"]
---

# One relation implemented-by between requirement and building block

Note on [systems42#105](https://github.com/systems42-org/systems42/issues/105): one link replaces `building-blocks:` and the requirements in a building block's `drivers:`, with the migration to metamodel 11.

## Decisions in the opening round

- The new decision record amends [[DR-036-arc42-building-blocks-and-drivers|DR-036]] in this one point and does not supersede it.
- `implemented-by:` is not inherited. It holds only for the requirement that names the building block itself, also where an epic above it names others.
- The rules for this one migration stand in [[DR-057-one-link-implemented-by-connects-a-requirement-and-a-buildin|DR-057]], those for every migration in [[FR-066-migrate-project-files-when-the-metamodel-changes|FR-066]].
- Projects without an installed kit are migrated by an agent, which runs `install.py migrate` and asks the human about what is left to decide.

## Closing round

1. **[[ISS-026-do-we-need-both-links-between-requirements-and-building-bloc|ISS-026]].** The decision answers it, so it is resolved.
2. **Decision-makers of [[DR-057-one-link-implemented-by-connects-a-requirement-and-a-buildin|DR-057]].** Peter Gerstbach, Gernot Starke and Peter Hruschka.
3. **Pages that only mention the former field names.** [[BB-001-dashboard|BB-001]] and [[DR-038-functional-requirement-notations-and-levels|DR-038]] change in the pull request that renames the fields.
4. **Release.** [[FR-005-link-a-requirement-to-a-building-block|FR-005]] belongs to [[RDM-004-systems42-v0-9-0|v0.9.0]].
5. **When [[DR-057-one-link-implemented-by-connects-a-requirement-and-a-buildin|DR-057]] becomes accepted.** In the pull request that builds the method change.
