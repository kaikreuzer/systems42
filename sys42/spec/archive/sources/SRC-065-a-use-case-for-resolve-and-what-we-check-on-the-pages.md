---
id: SRC-065
type: source
title: A use case for Resolve, and what we check on the pages
status: captured
created: 2026-12-31
updated: 2026-12-31
tags: [source]
source-type: document
origin: archive/captured/use-case-for-resolve-and-page-checks.md
captured: 2026-12-31
sha256: 01204a8d4c40263feb7bd5b92b214a00420ef939f8b3e22de45e21aeb2c3976f
captured-pages: ["[[FR-071-check-the-pages-of-a-specification]]", "[[FR-028-resolve-open-issues-with-the-ai]]", "[[FR-017-define-consistency-rules-as-checkable-guardrails]]", "[[DT-028-rule]]", "[[DT-020-resolve]]", "[[DT-031-semantic-anchor]]", "[[ACT-003-resolve]]", "[[BB-003-metamodel-check]]"]
---

# A use case for Resolve, and what we check on the pages

Note with decisions of Peter Gerstbach: Resolve is described as a use case, and the checks on pages become one requirement with a reason for each.

## Decisions in the opening round

- P1 to P17 are called rules. The lint checks them, and a breach is a finding. "Guide" and "sensor" from the literature on harnesses are not adopted as terms.
- [[DT-028-rule|DT-028]] gets a new definition: a rule is a statement that must be true of the specification, with its reason. It stands in one place.
- The reasons of P4, P5, P6, P12 and P13 were not documented anywhere. Peter Gerstbach confirmed them.

## Closing round

1. **Priority of [[FR-071-check-the-pages-of-a-specification|FR-071]].** Should: a specification works without the lint, but its errors stay hidden.
2. **[[ACT-003-resolve|ACT-003]].** It gets the note "Planned replacement", as [[ACT-001-capture|ACT-001]] has. Only [[FR-028-resolve-open-issues-with-the-ai|FR-028]] is maintained.
3. **Does P3 cover the fields every page needs, such as the title?** Yes.
4. **The named Issue does not exist or is already decided ([[FR-028-resolve-open-issues-with-the-ai|FR-028]]).** Systems42 says so and lists the open ones.
5. **The run ends after the decision, before the commit ([[FR-028-resolve-open-issues-with-the-ai|FR-028]]).** What is written stays written, but uncommitted. The next run has to notice it. The changes may also come from another skill or from a human, and Git does not show which. So Systems42 asks where they come from and finishes only its own run. The use case describes only what is easy to build.
