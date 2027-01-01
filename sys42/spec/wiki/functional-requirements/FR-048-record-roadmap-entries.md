---
id: FR-048
type: functional-requirement
title: Record roadmap entries
status: draft
created: 2026-12-06
updated: 2026-12-29
sources: ["[[SRC-047-record-roadmap-entries]]", "[[SRC-063-requirements-map-for-all-functional-requirements]]", "[[SRC-064-findings-from-the-shop-example-runs]]"]
related: ["[[FR-044-record-project-resources-and-teams]]", "[[ISS-005-req42-assets-and-teams-excluded-without-rationale]]", "[[DR-046-roadmap-owns-release-assignments]]"]
tags: [functional-requirement]
stereotype: agile
level: story
parent: ["[[FR-045-requirements-documentation-req42]]"]
implemented-by: []
priority: Must
lane: backbone
order:
goal: []
delivery:
delivery-checked:
---

# Record roadmap entries

## Story

As a [[STK-003-product-owners|product owner]], I want **to record planned deliverables in R5 (Roadmap)** so the team can see what will be delivered, who is responsible, and when.

**Acceptance criteria.** > follows [[acceptance-criteria]]

- Given a planned deliverable, when Capture records it in R5 (Roadmap), then its entry describes what will be delivered and links either to functional requirements or to architecture building blocks.
- Given a planned release whose requirements are not written yet, when Capture records it with only its title and release key, then metamodel lint accepts the entry without a target and Inspect names it as a hint, not as a finding. A deliverable needs at least one target.
- Given behaviour that applies only from a later release, when Capture records it, then it is a requirement of its own, or an extension of its own in a use case, assigned to that release. Quality requirements and domain terms cannot be assigned to a release. A sentence there that applies only later links the release.
- Given requirements of different releases that contradict each other, when Inspect checks the wiki, then it does not report the difference as a contradiction.
- Given entries with delivery timing at day, month, quarter, or year precision, when the roadmap is ordered chronologically, then each entry keeps its stated precision and sorts by the start of its period. Entries with open timing come last.
- Given a named person or team responsible for a deliverable, when Capture records the entry, then it links to the existing stakeholder or team resource page if available and otherwise names the person or team in prose. An entry can also leave responsibility open.
- Given an entry that draws on project resources, when Capture records it, then `uses` links the relevant resources from R4 (Resources & Teams), independently of who is responsible for delivery.
- Given a requirement at a level its stereotype declares directly implementable, when a release entry links the requirement, then it can assign the whole requirement. This also applies to project-defined stereotypes.
- Given a directly implementable requirement whose stereotype supports implementation in slices, when a release entry assigns a slice, then it identifies the specific part to deliver. For example, each assignment to a Use Case identifies its main flow or one directly listed extension, such as `1a`. A release can assign several slices separately.
- Given two releases assigning the same whole requirement, the same slice, or a whole requirement and one of its slices, when metamodel lint checks the roadmap, then it reports the overlapping scope and both releases. Distinct, non-overlapping slices can belong to different releases.
- Given a release assignment to a requirement at a non-implementable level, or to an unsupported or missing slice, when metamodel lint checks the roadmap, then it reports the release entry and the invalid assignment.
- Given a valid roadmap release assignment, when the project defines release grouping for the [[projection.requirements-map|requirements map]] and [[projection.backlog-ranking|backlog ranking]], then both Meta projection declarations use the roadmap assignment. In the corresponding dashboard checks, a view that includes a split requirement shows it under each release that assigns one of its slices, with the assigned slice labelled.
- Given a project with legacy `release` values, when it adopts roadmap-based assignments, then a one-time migration matches each named legacy release value exactly to a roadmap release key and assigns the whole eligible requirement. Legacy values carry no slice information. It creates draft entries for missing named releases and leaves unknown delivery dates and responsibility open. Empty values, `backlog`, and `unscheduled` remain unplanned. The migration stops before making changes and lists the affected pages if a match is ambiguous or a requirement at a non-implementable level names a release. After a successful migration, it removes the legacy field. Work without a roadmap release assignment is unplanned.

## Hierarchy

- **Parent:** [[FR-045-requirements-documentation-req42|Requirements documentation (req42)]].

The resource links depend on [[FR-044-record-project-resources-and-teams|R4 (Resources & Teams)]]. [[DR-046-roadmap-owns-release-assignments|The release-assignment decision]] explains the source of the requirements map and ranked backlog. The [[SRC-047-record-roadmap-entries#Closing round|closing round]] records priority and the review refinements.
