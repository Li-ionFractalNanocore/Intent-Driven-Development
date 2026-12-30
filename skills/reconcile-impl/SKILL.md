---
name: reconcile-impl
description: IDD level-2 reconciliation. Bring the implementation in line with the interpretations and show verification evidence.
disable-model-invocation: true
---

Level-2 reconciliation of Intent-Driven Development (IDD). This skill works from the interpretations alone. Do not consult the intents.

- **Interpretations** are the current specs, behavior cases, and design decisions. The implementation follows them.
- **Implementation** is everything the interpretations call for: code, tests, docs, and other artifacts.
- **External files** are material the creator keeps for use as-is, such as a draft or an image. The interpretations say which ones exist and where they live.
- **Baseline** is the commit each reconciliation level last ran against, recorded under a `## Reconcile baseline` heading as a `- key: commit` line. This skill reads and writes only the `impl:` line.
- **Defaults** are the locations below. Use them silently, without asking the creator. The interpretations or the creator's request can override any of them.

## Defaults

- interpretations: `interpretations/` at the project root
- `impl:` baseline: `index.md` at the project root

## Layout

The skill fixes nothing beyond the defaults. Look for the interpretations in the default location; if they are not there, ask the creator. Take the `impl:` baseline location, every other location, the external files, and the scope of reconcile outputs from the interpretations, falling back to the defaults where they are silent. Files they exclude from reconcile outputs stay untouched.

## Rules

- Read the external files the interpretations name, and never modify them.
- Change only what drifts from the interpretations.
- If an interpretation is self-contradictory or infeasible, or its acceptance criteria look questionable, leave that item alone, flag it in the report, and suggest the creator run `/reconcile-intp`.
- When the round switches tech stack or rebuilds the implementation, check the behavior users already rely on against the interpretations' acceptance cases. In the report, separate changes that come from interpretation changes from things missed in the migration.

## Steps

1. **Scope the round.** If the interpretations have uncommitted changes, ask the creator to commit them, or commit them with consent. Read `impl:` from its baseline file. No record means a first run: every interpretation counts as new.
   Done when: `git diff <impl>..HEAD` over the interpretations and the external files they name (or all of them on a first run) lists this round's changes, ignoring edits to baseline lines.
2. **Audit the implementation.** Compare the implementation against this round's changes and the interpretations related to them. Also audit acceptance cases that did not change: code edits, dependency upgrades, and earlier misses cause drift with no interpretation change.
   Done when: every acceptance case has a verdict of "matches", "drifts", or "cannot verify".
3. **Fix the drift.** Change only the parts that drift. Hold off on flagged interpretations.
4. **Verify.** Reproduce the key scenarios with tests, runs, or repeatable manual steps, and confirm existing behavior still works.
   Done when: every affected acceptance case has verification evidence.
5. **Record the baseline.** If step 1 found no changes to the interpretations or their external files, keep `impl:` as it is: moving it to a HEAD that only your own commits advanced would make every run commit again, and the reconciliation would never settle at zero changes. Otherwise set `impl:` to the HEAD commit this round was based on, not the commit you are about to make. Create the baseline file or its baseline section if missing. Change only that section and leave the rest of the file alone.
6. **Commit.** Unless the creator asked you not to, or the interpretations say otherwise, commit this round's changes as the last step that touches the repository. Committing is what settles the baseline: the next run reads the committed record. Do not ask for consent first.
   - Commit only what this round produced: the changes to reconcile outputs, baseline included. Leave out uncommitted changes that predate the round or are unrelated to it, and list them in the report.
   - If only the baseline moved, commit that one change. If nothing changed at all, do not create an empty commit.
   - Follow the project's existing commit message conventions.
   - If the commit fails, for example because a hook rejects it, do not bypass the check. Leave the changes in the working tree and explain why in the report.
   - If you do not commit, say in the report that the changes and the baseline are uncommitted, and that the baseline is not settled until they are committed.
   Done when: this round's changes are committed, or the report will say why they are not.
7. **Report.** List what is verified, what still drifts, what is unverified, the interpretations you flagged, and the commit id or why there is no commit. Zero changes is a successful reconciliation.
