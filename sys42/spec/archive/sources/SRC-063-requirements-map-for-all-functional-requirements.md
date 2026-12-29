---
id: SRC-063
type: source
title: Requirements map for all functional requirements
status: captured
created: 2026-12-28
updated: 2026-12-28
tags: [source]
source-type: document
origin: archive/captured/requirements-map.md
captured: 2026-12-28
sha256: 3a98a8d07f4e2f65bf9491fbbf9d51d2062112b41785e3f9b75d0d0d56e78f1a
captured-pages: ["[[FR-070-see-all-requirements-in-one-map]]", "[[FR-003-configurable-requirements-hierarchy]]", "[[FR-048-record-roadmap-entries]]", "[[STK-003-product-owners]]", "[[DT-034-projection]]", "[[RDM-004-systems42-v0-9-0]]"]
---

# Requirements map for all functional requirements

Note on [systems42#43](https://github.com/systems42-org/systems42/issues/43): one requirements map for all functional requirements replaces the projection `story-map`, with metamodel 11.

## Decisions in the opening round

- The rules of the map stand in a new story, [[FR-070-see-all-requirements-in-one-map|FR-070]], with the reason for one map in one sentence. There is no new decision record, because the map is not expensive to reverse.
- [[DR-038-functional-requirement-notations-and-levels|DR-038]] gets a short amendment in the pull request that builds the method change: one map for all stereotypes replaces the Agile view with use cases beside the epics.
- The project's default stereotype decides only how new requirements are written. The map and the backlog show all requirements ([[FR-003-configurable-requirements-hierarchy|FR-003]]).
- The story belongs under [[FR-003-configurable-requirements-hierarchy|FR-003]], because the map shows the hierarchy that `parent:` forms.
- The map is for [[STK-003-product-owners|product owners]].

## Closing round

1. **Priority of [[FR-070-see-all-requirements-in-one-map|FR-070]].** Should.
2. **Goal of [[FR-070-see-all-requirements-in-one-map|FR-070]].** Only [[GOAL-002-reliable-specifications-faster|GOAL-002]].
3. **Advice on many siblings.** It is no criterion of the story. The pull request that builds the method change adds it to the story mapping guide.
