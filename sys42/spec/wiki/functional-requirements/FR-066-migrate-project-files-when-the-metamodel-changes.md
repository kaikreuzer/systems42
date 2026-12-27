---
id: FR-066
type: functional-requirement
title: Migrate project files when the metamodel changes
status: draft
created: 2026-12-19
updated: 2026-12-27
sources: ["[[SRC-056-frozen-migration-steps-per-metamodel-version]]", "[[SRC-062-one-relation-implemented-by-between-requirement-and-building]]"]
related: ["[[FR-064-update-an-installed-starter-kit]]", "[[QR-008-safe-evolution-of-derived-projects]]", "[[DR-053-ship-project-changing-metamodel-changes-as-frozen-migration]]"]
tags: [functional-requirement]
stereotype: agile
level: story
parent: ["[[FR-040-evolve-the-method]]"]
building-blocks: ["[[BB-008-starter-kit-release-builder-and-installer]]"]
priority: Must
lane: backbone
order:
goal: []
delivery: implemented
delivery-checked: 2026-12-19T15:14:39+01:00
---

# Migrate project files when the metamodel changes

## Story

> follows [[user-story-format]]

As a [[STK-005-development-teams|development team]] I want **`update` to migrate our project files when the target release changes the [[DT-027-metamodel|metamodel]]**, so that **our spec moves to the new layout and fields without losing work or its Git history**.

**Acceptance criteria.** > follows [[acceptance-criteria]]

- **Given** an installed kit whose metamodel version is older than the target release's, **when** I run `update`, **then** it runs every migration step between the two versions in order, taking the steps from the target kit, before it updates the Systems42 files ([[DR-053-ship-project-changing-metamodel-changes-as-frozen-migration|DR-053]]).
- **Given** pending migration steps and a working tree with uncommitted or untracked changes, **when** I run `update`, **then** it stops before changing anything and says to commit or stash first.
- **Given** a migration step, **when** it runs, **then** its changes are committed, the moves of files in a commit of their own before any rewrite, so Git keeps each file's history. The following update of the Systems42 files stays uncommitted for review.
- **Given** a conflict in the planned update of the Systems42 files, **when** I run `update`, **then** it stops before any migration step runs.
- **Given** a step that fails, or that cannot run at all without a human decision, **when** I run `update`, **then** it resets the project to the commit it started from, removes the files the steps created, and names the step and the reason.
- **Given** a step that meets a file needing judgement but can run without it, **when** it runs, **then** it leaves that file unchanged and lists it in `update`'s output and in the step's commit message.
- **Given** a step that only renames or moves what a delivered requirement says, **when** it has run, **then** the requirement keeps its delivery status ([[FR-032-detect-requirement-drift|FR-032]]). Where the step adds something, the delivery check asks a human to confirm once.
- **Given** a project without an installed kit, **when** an agent runs `install.py migrate`, **then** it runs the pending steps and lists what is left to decide, and the agent asks the human about it. `make sync` stops while the project files still need a migration step and names this command. Once they are migrated, it proceeds, also if the version file still names the older version.
- Each step that changes functional requirements has a test for a rename only, an addition, and a later edit.
- A migration step never prompts for input, so `update` also runs headless.
- Each release that ships a migration step verifies it on a project installed from the preceding release.

## Hierarchy

- **Parent:** [[FR-040-evolve-the-method]].

> [!note] Open points
> None.
