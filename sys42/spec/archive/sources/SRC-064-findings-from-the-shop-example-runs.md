---
id: SRC-064
type: source
title: Findings from the Shop Example runs
status: captured
created: 2026-12-29
updated: 2026-12-29
tags: [source]
source-type: document
origin: archive/captured/shop-example-findings.md
captured: 2026-12-29
sha256: 626d9cffdd421b0e43385e3f16fefc7a0b5febba90d793f717d3b512ff39ff4f
captured-pages: ["[[FR-043-capture-a-source]]", "[[FR-048-record-roadmap-entries]]", "[[QR-001-model-independence]]", "[[QR-006-every-fact-in-one-place]]", "[[QR-010-small-agent-context]]", "[[ISS-028-does-mistral-5-nano-pass-the-reference-capture-on-own-hardwa]]"]
---

# Findings from the Shop Example runs

Note on [systems42#274](https://github.com/systems42-org/systems42/issues/274): decisions on releases, reference models, repeated facts and a final check in Capture, taken after the Shop Example runs.

## Decisions in the opening round

- The final check is a step of [[FR-043-capture-a-source|FR-043]], not a requirement of its own. The page counts as outdated until its implementation is checked again.
- [[QR-010-small-agent-context|QR-010]] names a context window of 128K instead of 64K. In four captures with Mistral 5 Nano the context held 106,000 to 113,000 tokens after the capture.
- Whether Mistral 5 Nano passes on own hardware is [[ISS-028-does-mistral-5-nano-pass-the-reference-capture-on-own-hardwa|ISS-028]], severity minor. It blocks no release. Peter Gerstbach decides once hardware is available.

## Closing round

1. **Repeated facts in skills.** A script checks copies only in the metamodel. In skills, only an AI or a human can check them ([[QR-006-every-fact-in-one-place|QR-006]]).
2. **Priority of [[QR-010-small-agent-context|QR-010]].** It stays Could, with a new reason: the maintainers use only frontier models and support smaller ones where possible. If that does more harm than good, the smaller ones are dropped.
3. **Size of a capture in [[QR-010-small-agent-context|QR-010]].** About 22,000 tokens, estimated from the file sizes, replaces 18,400.
