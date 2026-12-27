---
title: One relation implemented-by between requirement and building block
author: Claude (Claude Code), for Peter Gerstbach
date: 2026-12-27
origin: Working session of Peter Gerstbach with Claude on 2026-12-27, a design review by Codex (gpt-6.3-astra) on 2026-12-27, and systems42#105, read on 2026-12-27
---

# One relation implemented-by between requirement and building block

Claude wrote this note. Everything under "Decided" was decided or agreed by Peter Gerstbach in the session. It belongs to [systems42#105](https://github.com/systems42-org/systems42/issues/105). Gernot Starke agreed to the issue on 2026-12-27, and Peter Gerstbach settled the subject with Peter Hruschka by phone.

The change stands on its own. It ships with metamodel 11 in v0.9.0, together with the requirements map ([systems42#43](https://github.com/systems42-org/systems42/issues/43)), which is a source of its own.

## Decided: the relation

- `building-blocks:` on the functional requirement becomes `implemented-by:`, and the relation `concerns` gets the same name. The inverse, `implements`, is a projection on the page of the building block.
- A building block's `drivers:` no longer names functional requirements or goals. It keeps quality requirements and constraints.
- `use-case-scope:` stays a field of its own.
- A new decision record gives up the distinction between assignment and rationale.

## Decided: the migration

- One frozen step, `10-to-11`. It merges `building-blocks:` and the matching `drivers:` into `implemented-by:`. The same step rewrites the links the requirements map needs.
- The step lists the goals it removes from `drivers:`. The four in the dashboard's wiki are all named by a requirement of the same building block. A goal that is not is left for a human to decide.
- `install.py migrate` and `make sync` also run or require the new step, for projects without an installed kit.

## Decided: a migration that only renames never makes a delivery outdated

This holds for the steps `9-to-10` and `10-to-11` and for every later one.

- **Renamed or moved only:** the requirement stays implemented, without a check by a human. `delivery.py` applies the same rename to the old version of the page before it compares, as it already does for `notation:` and `release:`.
- **Something is added that the page did not say when it was checked:** the delivery is reported as outdated, and a human confirms it once. In systems42 these are FR-051 and FR-052, which get the building block BB-008 from the block's `drivers:`. The wikis of the dashboard and the shop have no such page.
- A real change to a requirement is still found, a later change of its building block included.

In systems42 the rename touches 21 of the 26 implemented requirements. Each step gets a test for all three cases.

## Order

Capture and decide, release a dashboard that supports 11, then merge the method and release v0.9.0.

## What else is affected

**Method:** the projection `addressed-by`, the relations `concerns` and `drivers`, the types functional requirement and building block, their templates, the metamodel lint, `delivery.py`, `candidates.py`, `install.py`, `new-project.sh`, the step `9-to-10`, which still asks a human to confirm the rename, the guide for migrations, the changelog, and the skills that read `building-blocks:` or `drivers:`.

**Wiki:** FR-005, FR-031, FR-032 and DT-023 (delivery check, what counts as drift), FR-059, FR-066 (migration), ISS-026, and RDM-004, which describes v0.9.0 with metamodel 10 only.

**Dashboard:** the detail diagram of a requirement reads `drivers:` and has to change too.

**Related issue:** [systems42#175](https://github.com/systems42-org/systems42/issues/175): the index of a building block needs to know which relations count.
