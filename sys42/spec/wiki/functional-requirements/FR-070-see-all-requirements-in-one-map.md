---
id: FR-070
type: functional-requirement
title: See all requirements in one map
status: draft
created: 2026-12-28
updated: 2026-12-28
sources: ["[[SRC-063-requirements-map-for-all-functional-requirements]]"]
related: ["[[STK-003-product-owners]]", "[[DT-034-projection]]", "[[DR-018-projections-from-typed-edges]]", "[[DR-038-functional-requirement-notations-and-levels]]", "[[DR-046-roadmap-owns-release-assignments]]", "[[FR-048-record-roadmap-entries]]", "[[FR-069-see-who-uses-a-system-and-for-what-in-a-use-case-diagram]]"]
tags: [functional-requirement]
stereotype: agile
level: story
parent: ["[[FR-003-configurable-requirements-hierarchy]]"]
implemented-by: ["[[BB-002-metamodel]]"]
priority: Should
lane: backbone
order:
goal: ["[[GOAL-002-reliable-specifications-faster]]"]
delivery: implemented
delivery-checked: 2026-12-29T12:44:25+01:00
---

# See all requirements in one map

## Story

> follows [[user-story-format]], [[INVEST]]

As a [[STK-003-product-owners|product owner]] I want **one map of all functional requirements, arranged by their parents and by release**, so that **I see the whole scope at a glance, what each release delivers, and what is not broken down yet**.

There is one map for all stereotypes, because a parent and its child may have different stereotypes and separate maps would cut such a hierarchy apart. The method defines the requirements map as a [[DT-034-projection|projection]]: which requirements it holds, and how it arranges, orders and counts them. The dashboard's own specification says how it looks, what collapses and which filters it has ([systems42-dashboard#227](https://github.com/systems42-org/systems42-dashboard/issues/227)).

**Acceptance criteria.**

> follows [[acceptance-criteria]]

Which requirements:

- **Given** functional requirements of different stereotypes, **then** one map shows all of them, each with its level.
- **Given** a deprecated requirement, **then** the map leaves it out.

Columns:

- **Given** a requirement without a parent that has children, **then** it has a column of its own, with its children stacked and indented below it. The columns follow `order`, then ID.
- **Given** requirements with neither parent nor children, **then** they share one column.
- **Given** a requirement with several parents, **then** it appears under each of them and is marked.
- **Given** a `parent:` that leads to no page, **then** the map reports it.

Cards and headings:

- **Given** a requirement at a level its stereotype declares directly implementable, **then** it is a card, also when it has children.
- **Given** a requirement at another level without children, **then** it is a card marked "not broken down yet".
- **Given** a requirement at another level whose children are all deprecated, **then** it is a card marked "not broken down yet".
- **Given** a requirement at another level with children that are not deprecated, **then** it is a heading.
- **Given** a filter that hides the children of a heading, **then** the heading does not become a card.

Releases:

- **Given** roadmap entries of kind `release`, **then** each has a row, in the order of the roadmap, and a last row holds the cards without a release.
- **Given** a requirement that a roadmap entry of kind `release` and one of kind `deliverable` both name, **then** its card stands only in the row of the release.
- **Given** a requirement that only a roadmap entry of kind `deliverable` names, **then** its card stands in the row without a release.
- **Given** a requirement whose parent is assigned to a release and which has no assignment of its own, **then** it stands in the row without a release.
- **Given** a use case whose slices are assigned to several releases, **then** it appears under each of them, with the labels of the assigned slices.

Order and counts:

- **Given** cards in one row that have the same parent or stand in the shared column, **then** they follow `priority`, `order` and ID, or `order` and ID, as the reader chooses. Cards without a value come last.
- **Given** a requirement with several parents, **then** it counts once in the total and once in each of its columns.
- **Given** cards marked "not broken down yet", **then** the map counts them separately from the other cards.

Goals:

- **Given** a requirement whose parent names a goal that the requirement does not name itself, **then** the map does not show that goal on the requirement.

**Scope.** out: pages of their own for use case slices, a delivery status per slice, and a mapping between Agile and use case levels.

## Hierarchy

- **Parent:** see `parent:`.

> [!note] Open points
> None.
