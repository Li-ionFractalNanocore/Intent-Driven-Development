---
name: tidy
description: Reorganize the structure of the interpretations in one pass without changing the meaning of anything.
disable-model-invocation: true
---

Tidy the interpretations of Intent-Driven Development (IDD). This skill only changes structure, never meaning, and only touches the interpretations.

- **Intents** are the creator's own words. They are the only hard rule.
- **Interpretations** are what the agent derived from the intents: specs, behavior cases, design decisions. Each item is labeled with its source: from the intents, or the agent's own decision.
- **Implementation** is everything the interpretations call for: code, tests, docs, and other artifacts.
- **Baseline** is the commit each reconciliation level last ran against, recorded under a `## Reconcile baseline` heading. This skill is not a reconciliation and never reads or writes it.
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents, as recorded in the interpretations, or the creator's request can override it.

## Defaults

- interpretations: `interpretations/` at the project root

## Rules

- Modify only the interpretations. Never modify the intents, the implementation, or external files. Leave every baseline section exactly as it is, in the file where it is.
- Change structure only: merge duplicates, move and split files and sections, fix indexes and links. Do it all in one pass without asking for confirmation, then report.
- Every requirement, acceptance case, and decision survives with its meaning and its source label unchanged. Numbers do not change. When you merge duplicates, keep one number and note the merged numbers next to it, so outside references still resolve.
- Merge only items with the same meaning and the same source label. Items that look alike but differ in meaning or source are a content problem.
- Layout rules that came from the intents, and the files holding the baselines, stay where they are. If the interpretations' layout document describes a structure the agent chose, update it to match the new structure.
- Content problems are only reported, never fixed. Suggest the skill that handles each one by name: interpretations that conflict with each other or with the intents, or drifted from them, `/reconcile-intp`; implementation behind the interpretations, `/reconcile-impl`; content the intents do not need, `/distill`; architecture problems in what the interpretations describe, `/refactor`.

## Steps

1. **Start clean.** If the interpretations have uncommitted changes, ask the creator to commit them, or commit them with consent.
   Done when: the interpretations have no uncommitted changes.
2. **Inventory.** Read all the interpretations. Record every requirement, acceptance case, and decision with its location, number, and source label.
3. **Tidy.** Merge duplicates, adjust files and sections, and fix indexes and links, in one pass.
4. **Compare.** Check the inventory item by item against the tidied interpretations. Restore anything missing.
   Done when: every item from before can be found after, with the same meaning and source label, and every link resolves.
5. **Report.** Give the before-and-after table, the files and sections changed, the links fixed, and the content problems found with the suggested skill for each. Offer to commit the interpretations; do not commit without consent.
