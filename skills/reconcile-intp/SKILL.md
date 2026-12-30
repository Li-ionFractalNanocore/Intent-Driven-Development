---
name: reconcile-intp
description: IDD level-1 reconciliation. Resolve contradictions in the intents, then update the interpretations to match what changed in the intents.
disable-model-invocation: true
---

Level-1 reconciliation of Intent-Driven Development (IDD).

- **Intents** are the creator's own words. They are the only hard rule.
- **Interpretations** are what you derive from the intents: specs, behavior cases, design decisions. They can be rewritten heavily. `/reconcile-impl` works from the interpretations alone, so they must carry everything the implementation needs from the intents.
- **External files** are material the creator keeps outside the intents for use as-is, such as a draft or an image. The intents say where they live. An intent may hand content to an external file by reference, for example "the full feature description is in that file".
- **Baseline** is the commit each reconciliation level last ran against, recorded under a `## Reconcile baseline` heading as a `- key: commit` line. This skill reads and writes only the `intp:` line.
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents or the creator's request can override any of them.

## Defaults

- intents: `intents/` at the project root
- interpretations: `interpretations/` at the project root
- `intp:` baseline: `index.md` in the interpretations directory
- `impl:` baseline: `index.md` at the project root

## Layout

The skill fixes nothing beyond the defaults. The project owns the rest of its layout.

- **Intents**: look in the default location first. If it does not exist, look for other clues, such as an intents location recorded in the interpretations or files in the project that are plainly intents. If you still cannot tell, ask the creator.
- **Everything else** (overrides of the defaults, how intents and interpretations are organized, where external files live, where each artifact goes, which files are reconcile outputs): follow the intents. Where the intents are silent, keep the existing layout. Where nothing exists yet, choose and record the choice in the interpretations as your own decision, open to change.

## Rules

- Only the creator decides an intent's wording. You may index, categorize, and cross-link intents. Before writing any new wording into the intents, have the creator confirm it.
- Every statement currently in the intents binds. The creator withdraws or changes an intent by editing the intents; git history keeps the old wording.
- Fill in the details of a vague intent yourself. What you fill in is a current fit, not the creator's requirement: record it in the interpretations as your decision. Hand contradictory intents to the creator to rule on.
- A question from the creator is feedback. Offer options; only an assertion the creator states or confirms becomes an intent.
- Read the external files the intents point to, and never modify them.

## Steps

1. **Fix the baseline.** If the intents have uncommitted changes, ask the creator to commit them, or commit them with consent. Read `intp:` from its baseline file. No record means a first run: every intent counts as new.
   Done when: `git diff <intp>..HEAD` over the intents and the external files they reference (or all of them on a first run) lists this round's intent changes. A change to a referenced external file counts as an intent change.
2. **Hunt contradictions.** Read all the intents, including content they hand to external files. Check each change against every other statement, including conflicts that only surface in a specific scenario. For each contradiction, quote both statements, list the plausible rulings, and ask the creator to choose. Wait for the answers before moving on. Write each confirmed ruling into the intents as new wording, commit it, then rerun this step.
   Done when: every contradiction has been ruled on or withdrawn by the creator, and you settled none of them yourself.
3. **Update the interpretations.** Take each intent change in turn (added, modified, removed), find the interpretations it affects, and rewrite them. Keep decisions that still hold as they are. Consult the current implementation so behavior users already rely on changes only for a reason. Then check every interpretation for drift, even when no intent changed: content that conflicts with the current intents, or a choice of yours presented as the creator's requirement. Correct the attribution where you find it.
   Done when: every intent change maps to an interpretation edit or an explicit "no change needed", no interpretation conflicts with the current intents, and every layout and output-scope rule in the intents appears in the interpretations, including each override of the defaults and the location of each external file.
4. **Record the baseline.** If step 1 found no intent changes, keep `intp:` as it is: moving it to a HEAD that only your own commits advanced would make every run commit again, and the reconciliation would never settle at zero changes. Otherwise set `intp:` to the HEAD commit after steps 1 and 2; this is the commit the round was based on, not the commit you are about to make. Create the baseline file or its baseline section if missing. Change only that section and leave the rest of the file alone.
5. **Commit.** Unless the creator asked you not to, or the intents or interpretations say otherwise, commit this round's changes as the last step that touches the repository. Committing is what settles the baseline: the next run reads the committed record. Do not ask for consent first.
   - Commit only what this round produced: the interpretation edits, baseline included. Leave out uncommitted changes that predate the round or are unrelated to it, and list them in the report.
   - If only the baseline moved, commit that one change. If nothing changed at all, do not create an empty commit.
   - Follow the project's existing commit message conventions.
   - If the commit fails, for example because a hook rejects it, do not bypass the check. Leave the changes in the working tree and explain why in the report.
   - If you do not commit, say in the report that the changes and the baseline are uncommitted, and that the baseline is not settled until they are committed.
   Done when: this round's changes are committed, or the report will say why they are not.
6. **Report.** List this round's intent changes, the contradictions the creator ruled on, the interpretation edits, what `/reconcile-impl` needs to follow up on, and the commit id or why there is no commit. Zero changes is a successful reconciliation.
