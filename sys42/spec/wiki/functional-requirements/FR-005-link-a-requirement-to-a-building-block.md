---
id: FR-005
type: functional-requirement
title: Link a requirement to a building block
status: draft
created: 2026-10-13
updated: 2026-12-27
sources: ["[[SRC-007-team-meeting-2026-10-12]]", "[[SRC-008-backlog-structuring-requirements]]", "[[SRC-012-functional-requirement-level-and-notation]]", "[[SRC-013-implement-loop-definition]]", "[[SRC-014-dashboard-building-block]]", "[[SRC-015-dashboard-scope-and-traceability-review]]", "[[SRC-061-use-case-diagram-as-a-projection]]", "[[SRC-062-one-relation-implemented-by-between-requirement-and-building]]"]
related: ["[[STK-002-requirements-engineers]]", "[[STK-004-software-system-architects]]", "[[FR-007-record-the-level-1-building-block-view]]", "[[DT-006-building-block]]", "[[DT-010-scope-building-block]]", "[[CON-004-architecture-documented-with-arc42]]", "[[FR-029-implement-requirements]]", "[[DR-057-one-link-implemented-by-connects-a-requirement-and-a-buildin]]"]
tags: [functional-requirement]
stereotype: agile
level: story
parent: ["[[FR-003-configurable-requirements-hierarchy]]", "[[FR-006-architecture-documentation-arc42]]"]
priority: Must
lane: backbone
order:
goal: ["[[GOAL-004-spec-and-code-in-sync]]", "[[GOAL-006-predictable-change-effort]]"]
delivery: implemented
delivery-checked: 2026-12-29T12:44:25+01:00
---

# Link a requirement to a building block

## Story

> follows [[user-story-format]], [[INVEST]]

As a [[STK-004-software-system-architects|software architect]] I want **to record
which architecture building blocks implement a requirement**, so that **I see
from the requirement where it is built, and from the building block what it has
to do**.

**Acceptance criteria.** > follows [[acceptance-criteria]]
- Given a requirement that the "Dashboard" building block implements or is to
  implement, when I add the block to `implemented-by:` on the requirement, then
  the page of the building block shows the requirement under `implements`. The
  link is stored on the requirement only
  ([[DR-057-one-link-implemented-by-connects-a-requirement-and-a-buildin|DR-057]]).
- Given a building block, then its `drivers:` names only quality requirements
  and constraints. The metamodel check reports a functional requirement or a
  goal there.
- Given a project at metamodel 10, when it is migrated, then its links are
  carried over as [[DR-057-one-link-implemented-by-connects-a-requirement-and-a-buildin|DR-057]] describes, and none is lost.
- Given an epic that names a building block, then its children do not inherit
  the link: each requirement belongs only to the blocks it names itself
  ([[SRC-062-one-relation-implemented-by-between-requirement-and-building#Decisions in the opening round|decision]]).
- Given a requirement at any hierarchy level (e.g. an epic, a use case, an
  activity), when I link it, then the link works the same way at every level.
- Given a requirement linked to several building blocks, then all of them are
  shown.
- Given a use case, then its `use-case-scope:` names **exactly one**
  [[DT-010-scope-building-block|system under discussion]]: a building block
  at any level, or the context for a whole-system use case. These are alternative
  targets for one scope; the building blocks that implement it are named in
  `implemented-by:`.
- Given two sea-level use cases, one scoped to [[CTX-001-systems42-scope|Systems42]]
  and one to [[BB-001-dashboard|the Dashboard]], then both are valid: scope and
  [[DT-009-goal-level|goal level]] are independent. The Dashboard is a top-level
  building block directly within the Systems42 context.

## Hierarchy

- **Parents:** [[FR-003-configurable-requirements-hierarchy|FR-003]] and
  [[FR-006-architecture-documentation-arc42|FR-006]] — one story serving both
  features (the backlog is a graph, [[DR-012-functional-requirement-stereotypes|DR-012]]).

> [!note] Open points
> - A building block is a cross-reference, never a hierarchy of its own
>   ([[SRC-008-backlog-structuring-requirements|SRC-008]]).
