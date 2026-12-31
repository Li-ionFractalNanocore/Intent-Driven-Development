---
name: distill
description: Propose trimming the interpretations down to what the intents actually need, and apply the trims the creator accepts.
disable-model-invocation: true
---

Distill the interpretations of Intent-Driven Development (IDD). This skill only touches the interpretations.

- **Intents** are the creator's own words. They are the only hard rule.
- **Interpretations** are what the agent derived from the intents: specs, behavior cases, design decisions. Each item is labeled with its source: from the intents, or the agent's own decision.
- **Implementation** is everything the interpretations call for: code, tests, docs, and other artifacts.
- **External files** are material the creator keeps for use as-is, such as a draft or an image. The intents say where they live, and the interpretations record it.
- **Baseline** is the commit each reconciliation level last ran against, recorded under a `## Reconcile baseline` heading. This skill is not a reconciliation and never reads or writes it.
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents, as recorded in the interpretations, or the creator's request can override either of them.

## Defaults

- intents: `intents/` at the project root
- interpretations: `interpretations/` at the project root

## Rules

- Modify only the interpretations. Never modify the intents, the implementation, or external files. Leave every baseline section exactly as it is.
- Follow the layout rules and default overrides recorded in the interpretations. If a layout rule stands in the way of a trim, leave it, say so in the report, and suggest the creator change the intent behind it.
- Propose first. Change only the items the creator accepts. If the creator does not answer, change nothing.
- What the intents actually need, and must stay:
  - every requirement and acceptance case that comes from the intents;
  - every layout and output-scope rule from the intents, including where external files live;
  - agent decisions the implementation needs to close its logic;
  - agent decisions the implementation already relies on, whose removal would leave that behavior unanchored, so it could change on the next run.
- What you may propose to cut or shorten:
  - statements repeated in several places;
  - derived rules that serve no intent, especially negative rules ("never do X when Y") the agent inferred to close a spec;
  - agent decisions whose intent basis is gone;
  - explanations and history the implementation does not use;
  - detail beyond what the implementation needs.
- After the trims, the interpretations must still be self-contained: the implementation can be brought in line with them without reading the intents.
- Keep source labels: what came from the intents stays labeled as such, and agent decisions stay labeled as the agent's.
- Report problems outside this skill's job and suggest the skill that handles them by name: interpretations that conflict with or drifted from the intents, `/reconcile-intp`; implementation behind the interpretations, `/reconcile-impl`; architecture problems in what the interpretations describe, `/refactor`; messy structure of the interpretations themselves, `/tidy`.

## Steps

1. **Start clean.** If the interpretations have uncommitted changes, ask the creator to commit them, or commit them with consent.
   Done when: the interpretations have no uncommitted changes.
2. **Read.** Read all the interpretations, all the intents, and the external files the intents reference. Look at the current implementation to see which agent decisions it already relies on.
3. **Propose.** List each proposed trim: where it is, the current text, what to delete or shorten it to, and why the intents do not need it. When an item removes an agent decision the implementation currently follows, mark that this behavior will no longer be pinned.
   Done when: every item has a location, a reason, and, where it applies, the release mark.
4. **Apply.** Wait for the creator to choose. Apply only the accepted items.
   Done when: the interpretations' diff contains only accepted items, and the interpretations are still self-contained.
5. **Report.** List the applied and declined items and the problems found outside this skill's job. If any behavior was released, say the implementation stays as it is for now and `/reconcile-impl` can bring it in line. Offer to commit the interpretations; do not commit without consent.
