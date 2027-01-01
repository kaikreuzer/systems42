---
id: ISS-001
type: issue
title: Zählt eine stornierte Bestellung als Bestellung?
status: open
created: 2026-12-20
updated: 2026-12-20
sources: []
related: ["[[DT-003-bestellung]]"]
tags: [issue]
severity: major
kind: question
category: requirements
raised-by: agent
owner: "[[STK-001-kaufer-in]]"
resolved: null
---

# Zählt eine stornierte Bestellung als Bestellung?

**What's unresolved.** Die Definition von Bestellung sagt nicht, ob eine stornierte Kaufanfrage weiter eine Bestellung ist.

**Affects.** [[DT-003-bestellung]]

**Context / evidence.** Beim Bootstrap wurde nur die abgeschickte Kaufanfrage definiert.

**Options.**
1. Ja, sie bleibt eine Bestellung und gilt als storniert — sie ist später noch auffindbar.
2. Nein, mit der Stornierung gibt es keine Bestellung mehr — die Aufzeichnung verschwindet.

**Resolution.** Noch offen.
