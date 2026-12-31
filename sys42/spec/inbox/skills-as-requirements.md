# Skills as requirements

Claude wrote this note. Peter Gerstbach decided every point in the sessions of 2026-12-29 and 2026-12-31. Codex reviewed an earlier version of the rules in two rounds.

## Decided: how a skill is described

- One use case per skill holds the interaction between human and machine.
- One page of the stereotype `skill-rules` per skill holds what can be checked. It is a functional requirement and a child of the use case.
- Rules that hold for several skills stand on one page of their own.
- The use case and the rules are the requirement, the skill is the implementation.
- The stereotype is for the Systems42 project only and does not ship.
- Rules are lists with sub-points, not tables, so that a human can read and edit them in plain Markdown.

## Decided: Resolve is the first example

FR-028 becomes a use case on sea level. Its acceptance criteria move into the flow and the rules.

- Main flow: the human names an Issue. Systems42 names the options with their consequences and recommends one, with the reason. The human decides. Systems42 updates every page, diagram or rule the decision affects, records the decision, sets the Issue to `resolved`, checks, commits and reports.
- No Issue named: Systems42 lists the open ones. Until now the list always came first.
- Question back: Systems42 answers and waits.
- Postponed, or decided but not to be applied yet: nothing changes.
- Nothing will be done: the Issue becomes `wontfix`, no other page changes.
- Only a part decided: that part is applied, the Issue becomes `in-progress` and says what is settled and what is left.
- A delivered requirement is affected: Systems42 warns before the change (FR-033).
- A measure or guarantee becomes pointless or untestable: Systems42 says so before the change.
- Unclear how a diagram changes: Systems42 asks.
- A decision is an answer in this run. It is also the request to apply it, unless the human says to wait. A second question would only cost time.

Rules for Resolve:

- R1: the question and the options on the Issue stay as they were, so that later readers see what the choice was.
- R2: the status fits the decision, because the list of open Issues must be right.
- R3: the Issue says what was decided and what is left, and nothing the human did not say.
- R4: no page still states a replaced value or word as valid, not even inside a sum or a sentence.
- R5: the same value or word stays where it means something else.

## Decided: rules for all loops

They hold for every run that changes the wiki.

- L1: no change that needs a decision comes before the answer. Mechanical fixes that the skill allows need none.
- L2: every change follows from the source, the finding or the decision of the run, or keeps the index, dates and diagrams up to date.
- L3: changed pages carry the date of the run and have no lint finding.
- L4: a complete run leaves nothing uncommitted, and the commit subject starts with the name of the loop.
- L5: the report names the changes, the open questions and every step that was not done. It claims nothing the files do not show.

This page counts as implemented only when every loop skill has been checked against it.

## Decided: trials

- A trial keeps the chat and the order of the actions. It reports every path and every rule as kept, broken, not reached or not evaluable.
- A broken rule is a defect of the skill, unless the human decides otherwise.
