---
id: ISS-028
type: issue
title: Does Mistral 5 Nano pass the reference capture on own hardware?
status: open
created: 2026-12-29
updated: 2026-12-29
sources: ["[[SRC-064-findings-from-the-shop-example-runs]]"]
related: ["[[QR-001-model-independence]]", "[[QR-010-small-agent-context]]"]
tags: [issue]
severity: minor
kind: question
category:
raised-by: agent
owner:
resolved: null
---

# Does Mistral 5 Nano pass the reference capture on own hardware?

**What's unresolved.** Mistral 5 Nano is the local reference model, but it has only run in the vendor's cloud. Open points:

- Which hardware is enough, for example a Mac Studio with 256 GB or a server?
- Is a context window of 128K practical there?
- Is the speed acceptable for a capture with many questions?

The Issue is settled when the reference capture has passed once on own hardware, without help.

**Affects.** [[QR-001-model-independence|QR-001]], [[QR-010-small-agent-context|QR-010]].

**Context / evidence.** Until own hardware is available, the model may run in the vendor's cloud ([[SRC-064-findings-from-the-shop-example-runs|SRC-064]]). In four captures of the Shop Example interview in the cloud, the context held 106,000 to 113,000 tokens after the capture. Peter Gerstbach decides once hardware is available.

**Options.**
1. It passes: the reference model runs on own hardware from then on.
2. It does not pass: choose another local reference model, or change the context window in [[QR-010-small-agent-context|QR-010]].

**Resolution.**
