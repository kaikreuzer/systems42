---
id: BB-003
type: building-block
title: Metamodel check
status: draft
created: 2026-12-01
updated: 2026-12-31
sources: ["[[SRC-042-requirements-for-types-and-templates]]", "[[SRC-065-a-use-case-for-resolve-and-what-we-check-on-the-pages]]"]
related: ["[[DT-027-metamodel]]"]
tags: [building-block]
parent: "[[CTX-001-systems42-scope]]"
drivers: ["[[QR-006-every-fact-in-one-place]]"]
decisions: ["[[DR-035-explicit-metamodel]]", "[[DR-044-types-and-stereotypes-hold-the-rules-templates-hold-only-the-page]]"]
uses: ["[[BB-002-metamodel]]"]
location: sys42/method/scripts/metamodel-lint.py
state: current
superseded-by:
---

# Metamodel check

> follows [[arc42]] (section 5, black box)

## Purpose / Responsibility

Checks the [[DT-027-metamodel|metamodel]] automatically for consistency: the type pages, the templates and the dashboard's catalog against each other. Also checks the pages of a specification against their rules ([[FR-071-check-the-pages-of-a-specification|FR-071]]). Implemented as `metamodel-lint.py`.

## Interfaces

- Run by maintainers before a change is delivered, and with the dashboard tests.
- Reports every violation, naming the rule.
