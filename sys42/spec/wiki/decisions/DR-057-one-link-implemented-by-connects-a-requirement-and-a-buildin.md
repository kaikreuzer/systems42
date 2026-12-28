---
id: DR-057
type: decision-record
title: One link, implemented-by, connects a requirement and a building block
status: accepted
created: 2026-12-27
updated: 2026-12-28
sources: ["[[SRC-062-one-relation-implemented-by-between-requirement-and-building]]"]
related: ["[[DT-006-building-block]]", "[[DT-010-scope-building-block]]", "[[ISS-026-do-we-need-both-links-between-requirements-and-building-bloc]]"]
tags: [decision-record]
aliases: []
kind: architecture
decided: 2026-12-27
decision-makers: [Peter Gerstbach, Gernot Starke, Peter Hruschka]
consulted: []
informed: []
drivers: ["[[FR-005-link-a-requirement-to-a-building-block]]", "[[FR-059-start-implement-from-a-roadmap-entry-or-building-block]]", "[[QR-006-every-fact-in-one-place]]"]
amends: ["[[DR-036-arc42-building-blocks-and-drivers]]"]
superseded-by: []
---

# One link, implemented-by, connects a requirement and a building block

> follows [[MADR]]

## Context and Problem Statement

Two links connect a functional requirement and a [[DT-006-building-block|building block]]. `building-blocks:` on the requirement says which blocks it concerns (assignment). `drivers:` on the block says which requirements it answers (rationale, [[DR-036-arc42-building-blocks-and-drivers|DR-036]]). In practice the two are not kept in step, and nobody can tell from a missing link whether it is missing on purpose. In this wiki, 22 of 30 linked pairs have only one of the two. How many links do we need?

## Decision Drivers

- Every fact has one place ([[QR-006-every-fact-in-one-place|QR-006]]).
- [[FR-059-start-implement-from-a-roadmap-entry-or-building-block|Implement]] and the delivery check start from the requirement.
- Whoever captures a requirement writes its page, not the page of the block.

## Considered Options

1. Keep both links with their two meanings.
2. Keep both, and Inspect reports a pair that has only one.
3. One link, stored on the requirement: `implemented-by:`.
4. One link, stored on the building block: `implements:`.

## Decision Outcome

Chosen option: **3**. One link cannot fall out of step with itself, and the requirement is the better place for it:

- Building blocks are few and long-lived, while requirements keep arriving. A new requirement usually meets a building block that exists.
- The list stays short. In this wiki and the dashboard's, a requirement names at most 3 building blocks, while one building block has 25 requirements. Stored there, every new requirement would change that page, and parallel branches would collide on it.
- The delivery check compares the page of the requirement, so it notices a changed assignment.

A building block that is created later is added to the requirements it implements.

The rules:

- `implemented-by:` on a functional requirement names the building blocks that implement it or are to implement it. It replaces `building-blocks:` and the relation `concerns`. It says nothing about the delivery status.
- The inverse, `implements`, is a projection on the page of the building block and is never stored.
- `drivers:` on a building block names only quality requirements and constraints. This changes point 1 of [[DR-036-arc42-building-blocks-and-drivers|DR-036]], and the distinction between assignment and rationale ends for functional requirements. On all other types `drivers:` stays as it is, on decision records with goals and functional requirements.
  Quality requirements and constraints stay in `drivers:` because they shape how a building block is built. Often no single block fulfils them: decisions, concepts and the solution strategy contribute too. A functional requirement is assigned to the blocks that implement it, so a missing link is a gap. A missing driver is not. A functional requirement that shapes the architecture is named in the `drivers:` of a decision record.
- `use-case-scope:` stays a field of its own. It names the one system a use case is written for ([[DT-010-scope-building-block]]), which can differ from the blocks that implement it.

[[FR-005-link-a-requirement-to-a-building-block|FR-005]] holds the rules for the link.

### Migration

The step `10-to-11` changes each project once:

- `implemented-by:` holds every building block that `building-blocks:` on the requirement or `drivers:` on the block named before. In this wiki, [[FR-050-install-systems42-into-a-repository|FR-050]], [[FR-051-install-systems42-into-an-empty-repository|FR-051]] and [[FR-052-install-systems42-into-an-existing-repository-without-changi|FR-052]] get [[BB-008-starter-kit-release-builder-and-installer|BB-008]] this way.
- `building-blocks:` is removed, and so are functional requirements and goals from the `drivers:` of building blocks.
- The step lists every goal it removes. A goal that no requirement of the same building block names stays in place, and a human decides.
- A requirement that only had its field renamed keeps its delivery status. One that got a building block added is reported as outdated, and a human confirms it once ([[FR-032-detect-requirement-drift|FR-032]]). In this wiki these are FR-051 and FR-052.

### Consequences

- Good: one place to maintain, and a missing link is a gap.
- Bad: a building block no longer names a goal. The way from a block to a goal leads through the requirements it implements.
- Bad: a requirement names a part of the solution. A building block added later changes the requirement's page, and if the requirement is already implemented, a human confirms its delivery again.
- Bad: every project with building blocks migrates, and dashboards have to read the new field.

### Confirmation

The metamodel check rejects a functional requirement or a goal in the `drivers:` of a building block.

## Pros and Cons of the Options

- **Option 1:** no migration, but two links that drift apart, and a reader of a block has to collect from both.
- **Option 2:** gaps become visible, at the price of keeping every pair twice.
- **Option 4:** follows the order of work where the architecture comes after the requirements, and keeps the requirement free of the solution. But the list on a building block grows with every requirement, Capture would have to change a second page each time, and the delivery check would miss a changed assignment.
