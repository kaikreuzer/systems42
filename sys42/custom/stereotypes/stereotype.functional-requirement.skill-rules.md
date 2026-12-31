---
type: metamodel
construct: stereotype
name: skill-rules
title: Skill rules
summary: "The checks the result and the trace of a skill must pass, as a numbered list."
extends: functional-requirement
levels: [requirement]
implementable-levels: [requirement]
delivery-states: [implemented, outdated, removed]
fields: []
anchors: []
---

# Stereotype: Skill rules

The checks the result and the trace of a skill must pass. The skill implements them.

## Writing a page

- The interaction between human and machine belongs in the use case of the skill. This page is its child and holds only what can be checked, without repeating the flow.
- One page per skill. Rules that hold for several skills stand once, on a page of their own.
- Rules are a list, not a table, so that a human can read and edit them in plain Markdown.
- One check per rule, with the sub-points **When**, **Then**, **Why** and **Check**.
- "When" names a case one can recognise. Not "if needed" or "where appropriate".
- "Then" leaves a trace in the chat, a file or the commit. Advice without a trace stays in the skill.
- A number is never used again, even after its rule is gone. Each page has a prefix of its own.
- **Check** is **code** (a script can decide), **judge** (a second model reads the trace) or **human**. It names the order of the steps where that matters: a final diff does not show it.
