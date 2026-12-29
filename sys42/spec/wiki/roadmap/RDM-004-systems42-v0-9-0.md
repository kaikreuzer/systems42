---
id: RDM-004
type: roadmap-entry
title: Systems42 v0.9.0
status: draft
created: 2026-12-23
updated: 2026-12-28
sources: ["[[SRC-061-use-case-diagram-as-a-projection]]", "[[SRC-062-one-relation-implemented-by-between-requirement-and-building]]", "[[SRC-063-requirements-map-for-all-functional-requirements]]"]
related: ["[[RDM-001-first-starter-kit-release]]", "[[DR-055-systems42-uses-semantic-versioning-the-metamodel-counts-revi]]", "[[DR-053-ship-project-changing-metamodel-changes-as-frozen-migration]]"]
tags: [roadmap-entry]
kind: release
release-key: "v0.9.0"
target-date:
responsible:
targets:
  - to: "[[FR-068-name-the-actors-and-the-scope-of-a-use-case-in-fields]]"
  - to: "[[FR-069-see-who-uses-a-system-and-for-what-in-a-use-case-diagram]]"
  - to: "[[FR-005-link-a-requirement-to-a-building-block]]"
  - to: "[[FR-070-see-all-requirements-in-one-map]]"
uses: []
---

# Systems42 v0.9.0

**Deliverable.** Ship metamodel 11. Since metamodel 10, use cases name their actors and their scope in fields ([[FR-068-name-the-actors-and-the-scope-of-a-use-case-in-fields|FR-068]]), and the method defines the use case diagram ([[FR-069-see-who-uses-a-system-and-for-what-in-a-use-case-diagram|FR-069]]). Metamodel 11 connects requirements and building blocks through one link, `implemented-by:` ([[FR-005-link-a-requirement-to-a-building-block|FR-005]]), and replaces the story map with one requirements map for all stereotypes ([[FR-070-see-all-requirements-in-one-map|FR-070]]). The release also ships every change listed under "Unreleased" in the changelog since `v0.8.0`.

**Version.** Both metamodel revisions make projects migrate, and the second can leave a delivery check to a human, so the minor number rises ([[DR-055-systems42-uses-semantic-versioning-the-metamodel-counts-revi|DR-055]]).

**Order.** A dashboard release that lists metamodels 10 and 11 among its supported versions comes first and is pinned here. The diagram itself is a requirement of the dashboard ([systems42-dashboard FR-082](https://github.com/systems42-org/systems42-dashboard/blob/main/sys42/spec/wiki/functional-requirements/FR-082-see-the-use-case-diagram.md)).
