# Findings from the Shop Example runs

Claude wrote this note. Peter Gerstbach decided every point under "Decided" in the session of 2026-12-29. It belongs to systems42#274.

## Decided: releases

- A release may stand in the roadmap without any target, with only its title and release key. It is an outlook until its requirements are written. Metamodel lint accepts it, and Inspect names it as a hint, not as a finding. A deliverable still needs at least one target.
- Behaviour that applies only from a later release is a requirement of its own, or an extension of its own in a use case, assigned to that release. Requirements of different releases may contradict each other, and Inspect does not report that as a contradiction.
- Quality requirements and domain terms cannot be assigned to a release. A sentence there that applies only later links the release.

Reason: models filled the required field with any requirement, or left the release out.

## Decided: models

- A local model of 26 to 32 billion parameters is "won't, for now". It did not pass the reference capture without help. This may be different in a year.
- Mistral 5 Nano becomes the local reference model, in the reference set of QR-001 and as the yardstick of QR-010. It replaces Gemma 4 26B there.
- Until own hardware is available, the reference model may run in the vendor's cloud. Running it on own hardware stays open.
- The limit of 32,000 tokens for the method files of a loop stays.

## Decided: every fact in one place

- QR-006 also applies to the skills. A skill holds the procedure, a type page holds what belongs on a page, and the anchors (req42, Q42) hold the coverage.
- Exceptions are allowed where they are justified.

## Decided: a final check in Capture

- Capture ends with a final check by the model against the original: what is missing, changed, invented or was not asked. No script judges the content.
- The lint reminds of the check while a capture is not committed. In two runs without the reminder, Mistral 5 Nano skipped the check; in two runs with it, it did the check.

## Decided: no change

- A crosscutting concept names only quality requirements and constraints as drivers.
- A source record is not changed when a later decision departs from its source. The Issue holds the decision.
- An Issue stays in progress while its question is to be checked again later. The requirement states what applies now.
- Systems42 does not recommend a second model that looks for gaps.
