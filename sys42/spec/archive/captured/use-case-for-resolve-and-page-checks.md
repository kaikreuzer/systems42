# A use case for Resolve, and what we check on the pages

Claude wrote this note. It holds the decisions of Peter Gerstbach from the sessions of 2026-12-29 and 2026-12-31.

## 1. Resolve becomes a use case

A use case describes the interaction of a skill with the human, as FR-043 does for Capture. FR-028 is next. Other skills follow when they are changed anyway.

- The human names an Issue. If they name none, Systems42 lists the open ones.
- Systems42 names the options with their consequences and recommends one, with the reason. The human decides.
- Systems42 updates everything the decision affects and nothing else, records the decision on the Issue, checks, commits and reports. The question and the options stay as they were.
- Whole question decided: `resolved`. Only a part: `in-progress`, with what is left. Nothing will be done: `wontfix`, and no other page changes.
- Postponed, or decided but not to be applied yet: nothing changes.
- Before the change, Systems42 warns when a delivered requirement is affected (FR-033) or a requirement can no longer be tested. If a diagram is unclear, it asks.
- Nothing changes before the human has decided. A decision is also the request to apply it, unless the human says to wait.

## 2. What we check on the pages, and why

This becomes one requirement below FR-017, in prose, as a numbered list. Until now the checks stood only in the lint, often without a reason. A new check first gets its line and its reason there, then the lint follows.

Readable pages

- P1: the frontmatter can be read and stands there once. Every other check skips a page it cannot read.
- P2: the ID has the prefix of its type and exists once. Two branches can give the same number to different pages, and Git reports no conflict (ISS-017).
- P3: a page has only the fields of its type and stereotype, and the required ones are filled. The metamodel is the only statement of the schema (DR-035).
- P4: the status is one the type allows. A page with an invented status is missing from every list by status.
- P5: dates are valid. Otherwise nobody sees what is out of date.
- P6: an Issue has a date in `resolved:` when it is `resolved` or `wontfix`, and only then. Otherwise status and date contradict each other.

Links

- P7: every wikilink leads to a file. A file moved or deleted outside Obsidian breaks its links, and nobody notices (systems42#214).
- P8: a relation field names a page by a wikilink in quotes, not by its bare ID. No tool follows a bare ID; the dashboard showed a goal without its beneficiary (systems42#274).
- P9: a page of the wiki is linked by a wikilink, not by a Markdown link. That link leads nowhere, and the build of the website stops at it (systems42#274).
- P10: a relation field links only the types the relation allows. The views are built from these links; a wrong target gives a wrong or missing entry, without an error (systems42#154).
- P11: no page cites a file in the inbox. The human moves, renames and deletes these files (systems42#214).

Content

- P12: no placeholder of a template is left. The page looks finished although something is missing.
- P13: no measure stands without its number, such as "under X minutes". It looks decided, but nobody can test it.
- P14: a diagram page holds exactly one diagram, in the syntax it names. One page per unit is how every type works, and an agent has only one file to change (DR-042).

Sources

- P15: the original exists where the source record says, and is unchanged. The page must stay traceable to its source (DR-008).
- P16: the folder of the source records holds nothing else. Records are written by the agent, originals belong to the human (DR-006).
- P17: a source record has no empty section. An empty closing round means that nobody asked the open questions.

Not in this list: checks of the metamodel (FR-041), of the roadmap (FR-048), of the delivery status (FR-031) and of the actors of a use case (FR-068).

The lint does not check P4, P5 and P6 yet, and P3 only for goals, domain terms, diagrams, functional requirements and roadmap entries. A missing title is not reported either.
