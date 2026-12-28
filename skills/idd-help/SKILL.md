---
name: idd-help
description: Explain the Intent-Driven Development (IDD) workflow and how to use the IDD skills.
disable-model-invocation: true
---
Explain IDD to the creator in their conversational language. If they asked a specific question, answer that first and keep the rest short. Draw on the reference below. To describe the current project's state, look at the project: where its intents live, and whether the interpretations' `index.md` records `intp:` and `impl:` baselines.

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

1. **Write intents.** State the outcome or constraint in your own words. Any part of the product works as a starting point: behavior, look, or technology.
2. **Run `/reconcile-intp`.** The agent hunts contradictions among the intents and asks you to rule on each one, then updates the interpretations to match what changed in the intents since the last run.
3. **Run `/reconcile-impl`.** Working from the interpretations alone, the agent brings the implementation in line with them and shows verification evidence.
4. **Try the product.** Add, tighten, or withdraw intents based on what you find, then start the next round.

## The skills

| Skill | Use it when |
| --- | --- |
| `/reconcile-intp` | The intents changed, or you suspect the interpretations drifted from them. |
| `/reconcile-impl` | The interpretations changed, or you suspect the product drifted from them. |
| `/idd-help` | You want this explanation again. |

Each level records the commit it last reconciled against (`intp:` and `impl:`) in the interpretations' `index.md`, so the next run looks only at what changed since then. Either level can run on its own and still catch latent drift. Zero changes is a successful reconciliation.

The skills assume no directory layout. Put layout rules in your intents, for example where interpretations live, where external files such as drafts or images live, or which files reconciliation must leave alone. `/reconcile-intp` carries them into the interpretations, where `/reconcile-impl` reads them. Both levels read external files and never modify them.
