---
name: idd-help
description: Explain the Intent-Driven Development (IDD) workflow and how to use the IDD skills.
disable-model-invocation: true
---

Explain IDD to the creator in their conversational language. If they asked a specific question, answer that first and keep the rest short. Draw on the reference below. To describe the current project's state, look at the project: where its intents live, and whether the `intp:` and `impl:` baselines are recorded, in their default files or wherever the interpretations moved them.

## IDD in brief

The creator states the outcomes they want; the agent builds them. The creator tries the result and updates what they said. Thinking is deferred: the creator starts with basic requirements and decides trade-offs after using a working product.

The core boundary: the agent may make decisions for the creator, but those decisions never become the creator's intent.

IDD keeps three kinds of information apart (I³):

| Layer | Answers | Rules |
| --- | --- | --- |
| **Intent** (INTN) | What did the creator actually say? | The only hard rule. Kept verbatim; the agent may index and cross-link but never rewrite. Vagueness and contradictions are allowed; the creator rules on contradictions. Every statement currently written binds; to withdraw one, the creator edits it out. |
| **Interpretation** (INTP) | How is it fitted now, and what did the agent add? | Specs, behavior cases, design decisions. An intermediate form that can be rewritten heavily. The agent marks its own choices as its own. |
| **Implementation** (IMPL) | How does the current version behave? | Checked by runs, tests, or repeatable steps, reported as verified, drifting, or unverified. |

An intent is an assertion, not a question. When the creator asks a question, the agent may list options, but only an assertion the creator states or confirms becomes an intent.

## One round

1. **Write intents.** State the outcome or constraint in your own words, by editing the intents directly, with `/add-intent`, or with `/imagine`. Any part of the product works as a starting point: behavior, look, or technology.
2. **Run `/reconcile-intp`.** The agent hunts contradictions among the intents and asks you to rule on each one, then updates the interpretations to match what changed in the intents since the last run.
3. **Run `/reconcile-impl`.** Working from the interpretations alone, the agent brings the implementation in line with them and shows verification evidence.
4. **Try the product.** Add, tighten, or withdraw intents based on what you find, then start the next round.

## The skills

| Skill | Use it when |
| --- | --- |
| `/add-intent` | You want to record an intent. The agent helps you put it into a sentence that can be recorded, by suggesting how to say it or offering options, then files your words verbatim. Before writing, it points out where your sentence conflicts with, overrides, duplicates, or tightens an existing intent, and asks whether to change the old one. |
| `/imagine` | You have not worked out what you want yet. The agent walks you through imagining the product's behavior and form, then records several of your statements as intents. Like `/add-intent`, it checks them against existing intents before writing. |
| `/reconcile-intp` | The intents changed, or you suspect the interpretations drifted from them. |
| `/reconcile-impl` | The interpretations changed, or you suspect the product drifted from them. |
| `/distill` | The interpretations have grown bloated. The agent proposes trimming them to what the intents actually need, flags any behavior that would stop being pinned, and applies only the trims you accept. |
| `/refactor` | The architecture described in the interpretations needs work. The agent audits all of it, lists every problem, and applies the improvements you pick without changing behavior: requirements and acceptance cases from your intents stay as they are. |
| `/tidy` | The interpretations themselves are messy. In one pass the agent merges duplicates, reorganizes files and sections, and fixes indexes and links, without changing the meaning of anything. It only reports content problems and names the skill to fix them. |
| `/idd-help` | You want this explanation again. |

`/distill`, `/refactor`, and `/tidy` change only the interpretations. They are not reconciliation: they leave the baselines alone and offer to commit instead of committing on their own. Run `/reconcile-impl` afterwards to bring the implementation along.

How you invoke a skill depends on your agent: `/reconcile-intp` in Claude Code, `$reconcile-intp` in Codex.

Each level records the commit it last reconciled against, so the next run looks only at what changed since then. Unless you ask otherwise, each level ends by committing the changes it made, baseline included, which settles the baseline for the next run. Either level can run on its own and still catch latent drift. Zero changes is a successful reconciliation.

## Defaults

The skills use these locations silently, without asking:

- intents: `intents/` at the project root
- interpretations: `interpretations/` at the project root
- `intp:` baseline: `index.md` in the interpretations directory
- `impl:` baseline: `index.md` at the project root

Nothing else is fixed. Put other layout rules in your intents, for example how intents and interpretations are organized, where external files such as drafts or images live, or which files reconciliation must leave alone. Your intents can also override any default. `/reconcile-intp` carries these rules into the interpretations, where `/reconcile-impl` reads them. Both levels read external files and never modify them.
