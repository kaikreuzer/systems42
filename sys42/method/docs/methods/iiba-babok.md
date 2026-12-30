# Requirement types of the BABOK Guide (IIBA) in Systems42

The BABOK Guide of the IIBA names four types of requirements. Systems42 has no
page type for each of them. This table shows where their content goes.

| BABOK Guide | In Systems42 |
| --- | --- |
| Business requirement | Usually a [goal](../../metamodel/types/type.goal.md): why the system is needed and how success is measured. In practice the term often also covers what the system must be able to do. That is a [functional requirement](../../metamodel/types/type.functional-requirement.md) at the highest level, such as an epic or a kite-level use case. |
| Stakeholder requirement | A goal with `beneficiary:`, and the goals and concerns on the [stakeholder](../../metamodel/types/type.stakeholder.md) page. What the stakeholder does with the system is a use case or an epic. |
| Solution requirement | [functional requirement](../../metamodel/types/type.functional-requirement.md) and [quality requirement](../../metamodel/types/type.quality-requirement.md) |
| Transition requirement | No page type of its own. Use a condition in a [roadmap entry](../../metamodel/types/type.roadmap-entry.md) or a [constraint](../../metamodel/types/type.constraint.md). |

There is no separate type for stakeholder requirements on purpose. The same need
would then stand on three pages: as a goal, as a stakeholder requirement and as a
functional requirement. A need that no goal covers yet goes on the stakeholder
page first. It becomes a goal when the project commits to it.
