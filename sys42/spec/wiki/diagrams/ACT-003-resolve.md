---
id: ACT-003
type: diagram
title: Resolve open Issues and update the spec
status: draft
created: 2026-10-16
updated: 2026-12-31
sources: ["[[SRC-010-clarify-loop-definition]]", "[[SRC-013-implement-loop-definition]]", "[[SRC-065-a-use-case-for-resolve-and-what-we-check-on-the-pages]]"]
related: ["[[DT-020-resolve]]", "[[ACT-001-capture]]", "[[ACT-002-inspect]]", "[[FR-028-resolve-open-issues-with-the-ai]]", "[[ISS-008-clarify-loop-is-referenced-but-undefined]]", "[[ISS-009-inspect-vocabulary-collides-with-constraint-type]]", "[[FR-029-implement-requirements]]", "[[FR-033-warn-on-changes-to-delivered-requirements]]", "[[ISS-022-rename-the-clarify-loop-to-resolve]]"]
tags: [diagram]
aliases: [ACT-003-clarify, Clarify open Issues and update the spec]
diagram-type: activity
syntax: plantuml
shows: ["[[DT-020-resolve]]", "[[ACT-002-inspect]]", "[[FR-028-resolve-open-issues-with-the-ai]]", "[[FR-033-warn-on-changes-to-delivered-requirements]]"]
---

# Resolve open Issues and update the spec

> [!note] Planned replacement
> [[FR-028-resolve-open-issues-with-the-ai|FR-028]] is the maintained definition of the Resolve
> flow. If a diagram is needed, generate it from the use case's main flow and
> extensions and use it to replace this diagram
> ([[SRC-065-a-use-case-for-resolve-and-what-we-check-on-the-pages#Closing round|closing-round decision]]).

**Trigger.** A human wants to improve the existing spec, by deciding open Issues or by providing new rules.

```plantuml
@startuml
|Human|
start
if (Issue named?) then (no)
  |AI|
  :List the open Issues;
  |Human|
  :Choose an Issue;
else (yes)
endif
|AI|
:Name the options with their consequences and recommend one;
|Human|
:Discuss the options and decide what to do with the Issue;
|AI|
if (Human's decision?) then (update, fully or in part)
  if (Affects a functional requirement with delivery implemented or partial?) then (yes)
    :Warn the human: its delivery becomes outdated and needs an implementation check;
  endif
  if (A requirement could no longer be tested?) then (yes)
    :Say so;
    |Human|
    :Adjust or confirm the decision;
    |AI|
  endif
  if (Unclear how a diagram has to change?) then (yes)
    :Ask;
    |Human|
    :Answer;
    |AI|
  endif
  :Update the pages, notes or rules the decision affects;
  note right
    Changed rules apply from the next Inspect on.
  end note
  if (Issue fully settled?) then (yes)
    :Mark the Issue resolved;
  else (in part)
    :Record what is settled and what is left, mark the Issue in-progress;
  endif
elseif (Will not be acted on, now or later?) then (yes)
  :Mark the Issue wontfix;
else (postponed, or not to be applied yet)
  :Change nothing;
  stop
endif
:Check the changed pages, commit and report;
stop
@enduml
```

**Outcome.** The pages or notes the Issue concerns, or the rules, are updated as the human decided. The Issue is `resolved`, `in-progress` when only a part of it is settled, or `wontfix` when the human decides that it will not be acted on, now or later. A postponed Issue keeps its status.

**Related.** [[DT-020-resolve]]. Fed by [[ACT-001-capture]] (input that fits no chapter) and [[ACT-002-inspect]] (findings). Product behaviour: [[FR-028-resolve-open-issues-with-the-ai]]. Delivery warning: [[FR-033-warn-on-changes-to-delivered-requirements]].

> [!assumption]
> Which stakeholder roles may run Resolve is not stated.
