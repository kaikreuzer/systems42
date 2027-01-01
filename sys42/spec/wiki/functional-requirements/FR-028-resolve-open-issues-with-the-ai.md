---
id: FR-028
type: functional-requirement
title: Resolve an open Issue
status: draft
created: 2026-10-16
updated: 2026-12-31
sources: ["[[SRC-010-clarify-loop-definition]]", "[[SRC-065-a-use-case-for-resolve-and-what-we-check-on-the-pages]]"]
related: ["[[DT-020-resolve]]", "[[ACT-003-resolve]]", "[[FR-010-requirements-dashboard]]", "[[FR-017-define-consistency-rules-as-checkable-guardrails]]", "[[STK-002-requirements-engineers]]", "[[STK-001-business-analysts]]", "[[CON-001-human-decides-agent-proposes]]", "[[ISS-022-rename-the-clarify-loop-to-resolve]]"]
tags: [functional-requirement]
aliases: [FR-028-clarify-open-issues-with-the-ai, Clarify open Issues with the AI, Resolve open Issues with the AI]
stereotype: use-case
level: sea
primary-actor: "[[STK-002-requirements-engineers]]"
use-case-scope: "[[CTX-001-systems42-scope]]"
parent: []
implemented-by: ["[[BB-006-loop-skills]]"]
priority: Should
lane: backbone
order:
goal: ["[[GOAL-002-reliable-specifications-faster]]"]
---

# Resolve an open Issue

## Goal

**Primary actor.** see `primary-actor:`
**Scope.** see `use-case-scope:` · **Goal.** Settle an open question and have the specification say what was decided.

## Rationale

[[DT-003-capture|Capture]] and [[DT-004-inspect|Inspect]] both end in a list of Issues. Without the third loop, [[DT-020-resolve|Resolve]], nothing turns an Issue into a change of the pages or notes it concerns.

**Success metric(s).** Time from an Issue being opened to its resolution.

## Stakeholders & interests

- [[STK-002-requirements-engineers|Requirements engineers]] need open questions settled quickly, so that the specification stays reliable.

## Preconditions

- The specification has at least one open Issue.

## Trigger

The requirements engineer asks Systems42 to resolve an Issue.

## Main flow

1. The requirements engineer names an Issue.
2. Systems42 names the options with their consequences and recommends one, with the reason.
3. The requirements engineer decides the whole question.
4. Systems42 updates every page, note or rule the decision affects, and nothing else.
5. Systems42 records the decision on the Issue and sets it to `resolved`.
6. Systems42 checks the changed pages, commits them and reports the changes.

## Extensions

- *1a.* The requirements engineer names no Issue. Systems42 lists the open Issues. Resume at step 1.
- *1b.* The named Issue does not exist or is already decided. Systems42 says so and lists the open Issues. Resume at step 1 ([[SRC-065-a-use-case-for-resolve-and-what-we-check-on-the-pages#Closing round|closing round]]).
- *1c.* Git shows uncommitted changes in the specification outside the inbox. Systems42 shows them and asks where they come from ([[SRC-065-a-use-case-for-resolve-and-what-we-check-on-the-pages#Closing round|closing round]]).
  - From an interrupted Resolve run: the requirements engineer names its Issue. Systems42 completes what is missing. Resume at step 4.
  - From anything else: Systems42 leaves them as they are and out of its own commit. If it has to change one of these pages, it says so first. Resume at step 2.
- *3a.* The requirements engineer discusses the options. Systems42 answers. Resume at step 3.
- *3b.* The requirements engineer postpones the decision, or decides but wants to wait with the change. Systems42 changes nothing. The use case ends.
- *3c.* The requirements engineer decides that nothing will be done, now or later. Systems42 records this on the Issue, sets it to `wontfix` and changes no other page or note. Resume at step 6.
- *3d.* The requirements engineer decides only a part. Systems42 carries out step 4 for this part, notes on the Issue what is settled and what is left, and sets it to `in-progress`. Resume at step 6.
- *4a.* The decision affects a requirement with delivery `implemented` or `partial`. Before the change, Systems42 warns that its delivery needs a fresh check ([[FR-033-warn-on-changes-to-delivered-requirements|FR-033]]). Resume at step 4.
- *4b.* After the change, a requirement could no longer be tested. Systems42 says so before the change. The requirements engineer adjusts or confirms the decision. Resume at step 4.
- *4c.* It is unclear how a diagram has to change. Systems42 asks. The requirements engineer answers. Resume at step 4.
- *4d.* The run is interrupted during steps 4–6, before the commit. What is written stays in the files, uncommitted. The use case ends. The next run finds it (*1c*).

## Minimal guarantee

Before the requirements engineer has decided, no page and no Issue changes.

## Success guarantee

The affected pages say what was decided. The Issue holds the original question, its options and the decision. One commit contains the change.

## Special requirements

- [[CON-001-human-decides-agent-proposes|CON-001]]: the human decides, Systems42 proposes. A decision is also the request to apply it, unless the requirements engineer says to wait.

## Hierarchy

- **Parent:** none (sibling of [[FR-016-spec-inspection|FR-016]]).

> [!note] Open points
> None.
