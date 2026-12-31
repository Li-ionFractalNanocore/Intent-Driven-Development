---
name: refactor
description: Audit the system architecture described in the interpretations, list every problem, and improve it without changing behavior.
disable-model-invocation: true
---

Refactor the interpretations of Intent-Driven Development (IDD). This skill only touches the interpretations, never the implementation or the intents.

- **Intents** are the creator's own words. They are the only hard rule.
- **Interpretations** are what the agent derived from the intents: specs, behavior cases, design decisions. Each item is labeled with its source: from the intents, or the agent's own decision.
- **Implementation** is everything the interpretations call for: code, tests, docs, and other artifacts.
- **System architecture** is the architecture of the product the interpretations describe: its modules, responsibilities, interfaces, data flow, and dependencies. The structure of the interpretation documents themselves is not in scope; that is `/tidy`'s job.
- **Baseline** is the commit each reconciliation level last ran against, recorded under a `## Reconcile baseline` heading. This skill is not a reconciliation and never reads or writes it.
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents, as recorded in the interpretations, or the creator's request can override it.

## Defaults

- interpretations: `interpretations/` at the project root

## Rules

- Modify only the interpretations. Never modify the intents, the implementation, or external files. Leave every baseline section exactly as it is. Tell what came from the intents by the source labels in the interpretations; you do not need to read the intents.
- Refactoring does not change behavior:
  - requirements and acceptance cases that come from the intents keep their wording and their numbers; only links pointing at them may change;
  - requirements that are the agent's decisions keep their meaning;
  - acceptance cases that are the agent's decisions and only check internal structure may be rewritten to fit the new architecture; list each one in the report.
- If an improvement would change behavior, or would change an architecture the intents prescribe, do not apply it. Mark it in the list and suggest the creator raise it as an intent.
- Follow the layout rules and default overrides recorded in the interpretations. If a layout rule stands in the way, leave it, say so in the report, and suggest the creator change the intent behind it.
- Keep source labels: what came from the intents stays labeled as such, and agent decisions stay labeled as the agent's.
- Report problems outside this skill's job and suggest the skill that handles them by name: interpretations that conflict with or drifted from the intents, `/reconcile-intp`; implementation behind the interpretations, `/reconcile-impl`; content the intents do not need, `/distill`; messy structure of the interpretations themselves, `/tidy`.

## Steps

1. **Start clean.** If the interpretations have uncommitted changes, ask the creator to commit them, or commit them with consent.
   Done when: the interpretations have no uncommitted changes.
2. **Read.** Read all the interpretations and note which requirements and acceptance cases come from the intents.
3. **Audit.** Check the whole architecture, not just recent changes. Look for unclear or overlapping responsibilities, needless coupling, missing testable boundaries, interfaces that expose internals, and design decisions that conflict with each other or serve no requirement. List every problem: where it is, what is wrong, the proposed change, and the requirements and acceptance cases it touches. Mark items that would change behavior or an architecture the intents prescribe as not to be applied.
   Done when: the list covers all the interpretations.
4. **Apply.** Apply the items the creator picks, or all applicable items if the creator asked for that when invoking. If the creator does not answer, deliver the list and change nothing.
   Done when: requirements and acceptance cases from the intents are unchanged in wording and number, and only links pointing at them may differ.
5. **Report.** List the applied items, the items not applied and why, the rewritten structural acceptance cases, and problems outside this skill's job. Suggest running `/reconcile-impl` so the implementation follows the new architecture; the unchanged acceptance cases confirm its behavior did not change. Offer to commit the interpretations; do not commit without consent.
