---
id: DT-028
type: domain-term
title: Rule
status: draft
created: 2026-12-02
updated: 2026-12-31
sources: ["[[SRC-006-inspect-loop-definition]]", "[[SRC-065-a-use-case-for-resolve-and-what-we-check-on-the-pages]]"]
related: ["[[DT-004-inspect]]", "[[DT-027-metamodel]]", "[[FR-071-check-the-pages-of-a-specification]]", "[[ISS-009-inspect-vocabulary-collides-with-constraint-type]]"]
tags: [domain-term]
aliases: [rule, metamodel rule]
bounded-context: Systems42 method
agreed: false
stereotype:
---

# Rule

**Definition.** A statement that must be true of the specification, with its reason. The lint or [[DT-004-inspect|Inspect]] checks it and reports every breach as a finding.

**In context.** A rule stands in one place: on its own page in the [[DT-027-metamodel|metamodel]] (`sys42/method/metamodel/rules/`, `construct: rule`), for example `rule-fr-traces-to-goal` (an epic or feature names the goal it serves), or in the list of rules for pages ([[FR-071-check-the-pages-of-a-specification|FR-071]]). Skills, type pages and templates tell the author the rule beforehand, the check finds what still went wrong.

**Distinguish from.**
- *Constraint*: the content type in C3, a limit on the solution space. A rule is about the spec, a constraint limits the system.
- *Guardrail*: the Inspect source's word for the same thing. The wiki uses only "rule".
