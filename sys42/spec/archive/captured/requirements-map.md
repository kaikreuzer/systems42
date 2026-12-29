---
title: Requirements map for all functional requirements
author: Claude (Claude Code), for Peter Gerstbach
date: 2026-12-27
origin: Working session of Peter Gerstbach with Claude on 2026-12-26 and 2026-12-27, a design review by Codex (gpt-6.3-astra) on 2026-12-27, and the GitHub issues named below, read on 2026-12-27
---

# Requirements map for all functional requirements

Claude wrote this note. Everything under "Decided" was decided or agreed by Peter Gerstbach in the session. It belongs to [systems42#43](https://github.com/systems42-org/systems42/issues/43): the projection `story-map` becomes `requirements-map`, for all stereotypes.

The map ships with metamodel 11 in v0.9.0, together with `implemented-by` ([systems42#105](https://github.com/systems42-org/systems42/issues/105)), which is a source of its own. The map depends on it in one point: the filter by building block reads `implemented-by`.

## Decided: the requirements map

**One map for all functional requirements, whatever their stereotype.** Since the amendment of DR-038 of 2026-12-08, `parent:` may cross stereotypes, and separate maps would cut such a hierarchy apart. This replaces the comment of 2026-11-18 on systems42#43, "one projection per notation". The use case diagram stays a projection of its own.

The arrangement follows `parent:` only. The map does not claim that a kite equals an epic, or a sea use case a feature. The level stays visible on every entry.

- **Columns:** the requirements without a parent, by `order`, else by ID. Those with neither parent nor children share one column.
- **Below them:** their children, stacked and indented. A requirement with several parents appears under each and is marked. A `parent:` that leads to no page is reported.
- **Card:** every requirement that is directly implementable by its stereotype (`implementable-levels`), also if it has children.
- **Card "not broken down yet":** a requirement that is not directly implementable and has no children, such as a feature without stories. It looks different and is counted separately.
- **Heading:** a requirement that is not directly implementable and has children.
- **Rows by release:** the roadmap entries of kind `release` in roadmap order, then one row "Without a release". Only the assignments on the roadmap count, as in the backlog ranking. A release is never inherited from a parent. A split use case appears under each release with its slice labels.
- **Order of the cards** in a row: by `priority`, then `order`, then ID, or by `order`, then ID. Missing values come last. Sorting applies among siblings, so a child stays with its parent.
- **Pages:** deprecated requirements are left out. Whether a requirement is a card or a heading is worked out on all remaining pages, before any filter.
- **Counts:** a requirement with several parents counts once in a total and once in each of its columns.
- **Goals:** the map shows only what the pages say. It does not claim that a child serves its parent's goal. The method stays open on which levels name a goal.
- **Method advice, no lint rule and no number:** if very many requirements stand side by side, check whether a common parent is missing or whether some are cut too small.

No new field is needed. The projection also reads `goal`, `status`, `delivery` and `implemented-by`.

The method defines which pages the map holds, parents, cards, release assignment, order and goals. Collapsing, filters, row choice and layout belong to the dashboard.

## The dashboard

How the dashboard shows the map, with its views, filters and layout, is a source of its own in the inbox of systems42-dashboard, `requirements-map-view-and-filters.md`. Two points matter here: the use case diagram and the map never compete for space, and the dashboard shows the map for older wikis too.

## Version

- The metamodel version rises for the map as well: by DR-055 it does so whenever a dashboard or a project has to react. `metamodel-version.md` names only "added, removed or renamed". A changed meaning of a projection is added there.
- The step `10-to-11` also rewrites links to `projection.story-map`, such as those in DR-046 and FR-048.

## What else is affected

**Method:** the projections `story-map`, `goal-tree` and `goal-coverage`, the relation `parent`, the type functional requirement, the rule `fr-traces-to-goal`, the story mapping guide and anchor, `metamodel.py`, the skill Inspect, `metamodel-version.md` and the changelog.

**Wiki:** DR-038 (amendment or a new decision record for the map), DR-046, FR-048, and RDM-004, which describes v0.9.0 with metamodel 10 only.

## Not part of this

- Wiki pages of their own for use case slices, and a delivery status per slice.
- New levels or a fixed mapping between Agile and use case levels.
- [systems42#97](https://github.com/systems42-org/systems42/issues/97), which moves the output formats out of the projection pages. It is not urgent and can come with a later metamodel version.

## Evidence

A clickable prototype that follows the rules above, with the data of three wikis (2026-12-27), is in the inbox of systems42-dashboard, next to `requirements-map-view-and-filters.md`.

| Wiki | Requirements shown | Columns | With `order` | Implemented without a release |
|---|---|---|---|---|
| systems42 | 61 | 12, or 24 grouped by goal | 3 | 18 |
| systems42-dashboard | 79 | 9 | 79, same as the ID | 10 |
| shop example (Opus) | 3 | 1 | 0 | 0 |

What the rules above give, to check the build against:

| Wiki | Cards | Not broken down yet | Headings |
|---|---|---|---|
| systems42 | 47 | 4 | 10 |
| systems42-dashboard | 19 | 43 | 17 |
| shop example (Opus) | 2 | 0 | 1 |

- One requirement in systems42 has several parents (FR-005), none in the other two.
- In the dashboard's wiki, 43 of the 62 requirements without children are features. They cannot be assigned to a release, only stories can.
- FR-043 in systems42 is an implemented use case with a story below it. A map with cards only for requirements without children would hide that.
- Today "Story Map by Release" leaves out features without stories, so three of the dashboard wiki's eight epics are missing.
- No slice is planned in any of the three wikis, so showing slices is untested.

Literature on the levels: Mike Cohn calls an epic a large user story without a fixed threshold. Jeff Patton equates activities with kite and user tasks with sea level. Alistair Cockburn treats a use case as a typical epic. None of the sources read gives a binding mapping between the two hierarchies.
