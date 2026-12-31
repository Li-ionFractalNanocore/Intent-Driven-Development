# Intent-Driven Development

[简体中文](./README.md) | **English**

**Intent-Driven Development (IDD)**

> When implementing costs less than imagining, why insist on thinking everything through before implementing?

Let's run a thought experiment: when the cost of making software approaches zero, how would we create products?

You probably wouldn't start by writing an exhaustive requirements document, you wouldn't answer twenty follow-up questions about edge cases before you'd even seen the interface, and you certainly wouldn't sign off on hundreds of acceptance cases word by word. You'd start from the clearest picture in your mind—perhaps a core rule, perhaps a visual feel—turn it into something that runs right away, use it yourself for a few minutes, and then decide where to go next, or simply scrap it and start over.

We didn't dare work this way before because writing code was expensive and changing it was even more expensive, so people could only insure their expensive implementations by "thinking it through beforehand". Today, coding Agents have made "build it and try it" cheaper than "figure it out in your head", yet mainstream collaboration is still stuck in the habits of the old era: before work starts, a barrage of questions forces the creator to commit, or a long spec document is generated for the creator to review item by item. But many trade-offs only become clear after the product is running and you've used it yourself, and answers extracted beforehand are often pure guesswork.

Intent-Driven Development (IDD) aims to restore creation to what it should be:

- You don't need to think everything through in advance.
- You don't need to answer every question the Agent asks.
- You don't need to review every spec the Agent generates.
- You can start creating from any part.
- You can decide what you really want after trying it.
- You can overturn earlier designs at any time.

The creator only keeps describing the outcomes they want, leaves the remaining gaps for the Agent to fit and implement, and defers thinking and adjusts step by step through real use. Thinking doesn't have to be finished before you start; the experience itself is part of thinking.

## The supreme authority of intent

This immediately raises a practical question: if the creator doesn't think every detail through in advance, doesn't answer every follow-up question, doesn't review every spec, and pushes forward on a few rough ideas alone, why won't the project spin completely out of control after a few iterations?

Many development methods rush to pin down details because they treat "ambiguity" as a defect that must be eliminated up front. But in IDD, **ambiguity is design space the creator grants the Agent.** Writing intent is like **driving nails** into the project: each intent you write pins down an anchor you care about, and the gaps between the nails are all left for the Agent to fit. With few nails, the Agent has plenty of room to improvise; as nails are added one by one, the project's outline gradually takes shape. The Agent should know how to use this space to build the product, without forcing the creator to eliminate all ambiguity before work begins.

What really keeps letting go from turning into losing control is IDD's most central boundary:

> AI can make decisions for you, but those decisions don't become your intent.

This boundary draws the line between the responsibilities of humans and AI, and it explains where all of IDD's core mechanisms come from:

- **Why the creator's original words must be kept**—the Agent can organize indexes and links, but must not replace the original expression with its own summaries, expansions, or inferences.
- **Why the Agent is allowed to improvise**—what it fills into the gaps is only a temporary fit for now, and it won't turn around and hold the creator hostage.
- **Why specs can be overturned at any time**—the only real hard rule is intent; the specs, cases, and design decisions the Agent expands are all just the current interpretation.
- **Why the user's questions aren't turned directly into requirements**—a casual question is only usage feedback; only an assertion the creator explicitly states or confirms can become intent.
- **Why two levels of reconciliation are needed**—every round can check the interpretation against the original words and test the implementation against the interpretation, clearing out decisions that stray from the original meaning at any time.

## Intent is a long-term asset

Once intent is separated from specs and code, the scale by which we judge software assets changes with it.

Traditional software engineering puts a great deal of effort into protecting existing implementations—carefully maintaining old code, accommodating old architecture, patching old specs—because reimplementing is very expensive. In the future, though, a creator and their product may go through dozens of model generations, several tech stack changes, and countless software rebuilds.

Over such a long journey, what is worth accumulating? The answer is intent.

> Today's AI can be replaced by tomorrow's AI, and today's implementation by tomorrow's implementation, but your past ten years of thinking about your product should be fully inheritable.

Toward all the intermediate artifacts that connect intent to the final product, IDD's stance is clear:

- Code can be rewritten.
- Architecture can be rebuilt.
- Specs can be overturned.
- Even the entire development method can be replaced.

Creators don't have to accept past designs forever because of past technical limits. As long as the intent remains, the next, stronger generation of models can grow a better implementation in new technical soil.

## Intent is the genome of software

If a particular implementation is only the form the software takes in today's technical environment, then the intents the creator writes down are the genes that shape that software.

> Each intent shapes the software, and each is also a gene that can be inherited.

When intents are preserved in their independent, pure original form, software is no longer a set of isolated code repositories; it gains the ability to combine and evolve:

- Different software can share common genes.
- The same genes can produce different traits.
- Multiple genes can combine into new product features.
- Good genes accumulated by one product can be inherited by another.
- Creators can own their own software gene pool.

At this point, IDD is no longer just about a development workflow but about how software is created, accumulated, and evolved. And for intent to truly become genes untainted by temporary compromises, engineering must first see clearly the most hidden reef in everyday development: how specs lock the system in place without anyone noticing.

## Why specs quietly lock the system in place

When working with coding Agents, a common approach is spec-driven development (SDD) or behavior-driven development (BDD): the creator offers an idea, the Agent first generates a detailed spec or set of behavior cases, and then writes code from them.

The problem is that creators mostly give short **positive requirements**, while **negative constraints**, such as what not to do in which situations and what counts as wrong, are usually inferred by the Agent from those positive requirements. Suppose you write this intent:

> When focus mode is on, mute group chats and only notify me of messages directed at me.

To close the rule, the Agent has to write "one-on-one direct messages notify as usual", and it also has to derive a long list of exclusions: ordinary group messages don't notify, `@everyone` doesn't notify, quoted replies in groups don't notify, and even group messages that `@me` individually don't notify...

One simple positive requirement often spawns several times as many negative rules and edge cases. This causes two knock-on problems:

- **The creator can't read it all.** Faced with specs and test entries that have multiplied, people can hardly review every inferred detail, which leaves a lot of room for interpretation.
- **You don't notice it day to day.** A positive feature is obvious the moment you try it, while behavior silently blocked by a negative rule makes no noise until you hit the specific scenario.

For "mute group chats and only notify me of messages directed at me" alone, there are at least three reasonable interpretations of what happens while focus mode is on.

| Interpretation | Notification scope | Someone `@me` in a project group | `@everyone` broadcast |
| --- | --- | --- | --- |
| One-on-one DMs only | Push only for one-on-one DM conversations | No notification | No notification |
| DMs and all group mentions | DMs, plus every group message with an `@` | Notify | Notify |
| DMs and individual group mentions | DMs, plus group messages that explicitly `@me` | Notify | No notification |

All three make sense. Once the Agent picks the first one and writes it into the spec, those inferred "don't notify" rules are enforced as if the creator had laid them down personally.

If another creator wrote "Don't pop up any group chat messages while I'm screen-sharing a demo, only DMs", the first spec would likewise say "block notification pushes for all group conversations". If only the spec is kept, later developers or Agents can't tell which rule is an inviolable privacy floor and which was just a first-round approximation based on conversation type. These invisible negative inferences eventually become false hard rules that lock the system in place.

IDD stores the original intent separately from the interpretation the Agent writes. Every round can compare against the original text and overturn any restriction that didn't come from the original meaning.

## Why an interpretation layer is still needed

Since the only real hard rule is intent, and the creator doesn't have to read every spec in advance, a natural follow-up question is: why not drop the middle layer altogether and generate code straight from intent?

Because on the way from vague intent to precisely running code, **the act of "interpretation" objectively cannot be skipped—you can't eliminate it, you can only choose whether it stays explicit in documents or gets buried implicitly deep in the code.**

IDD keeps the interpretation layer and defines it as an **implementation-independent intermediate form**. Without this layer, the dozens of negative constraints and default assumptions the Agent fills in for you don't disappear; they get hard-coded straight into thousands of lines of code. Code only shows "how the program runs"; it doesn't mark "which part is the creator's original meaning and which is closing logic the AI pieced together on the spot". Pulling these decisions out into implementation-independent interpretation amounts to leaving an **itemized bill, face up on the table,** for the decisions AI made on your behalf. Precisely because it is no longer a supreme contract that locks the system the moment it is signed, the creator can safely skip it day to day and go straight to trying the product; and once something feels off and they want to trace or overturn it, opening the bill pinpoints the spot, without searching for a needle in the haystack of the code's black box.

More importantly, while AI's abilities are still far from perfect, this intermediate form offers a pragmatic compromise—**vertically, it is the anchor of the current implementation; horizontally, it is the anchor of the next interpretation**:

- **Vertically, it anchors the implementation and separates semantics from engineering.** Original intent may be vague, and may even contradict itself across different periods, but code cannot contradict itself, and engineering verification needs clear criteria even more. Before any code is touched, the interpretation layer converges the semantics, exposes conflicts in the intent, and gives clear, self-contained acceptance criteria, so the downstream implementation doesn't have to guess at the original words while writing code, and when something goes wrong it can tell whether "the understanding was off" or "the code has a bug". Because interpretation is independent of any specific implementation, a rewrite on a new tech stack can directly reuse behavior details that have already been refined.
- **Horizontally, it anchors evolution and avoids violent swings.** A vague intent allows many reasonable approaches. Without an interpretation layer carrying over the previous round's decisions, every time a part is changed in a new session or the model is swapped, the Agent guesses the gaps all over again, and behavior that used to work well suddenly changes. With a horizontal anchor, **when you want to start over, you can throw away the interpretation and begin from scratch at any time; when you don't want the churn, the parts unaffected by new intent carry on steadily, so not every change sets off violent swings.**

## How a development round works

Intent has no fixed format and isn't limited to traditional functional requirements. Creators can freely combine any constraints they care about, whether product behavior, visual feel, or technical requirements:

> - When focus mode is on, mute group chats and only notify me of messages directed at me.
> - The focus mode status indicator should be restrained and quiet, with no glaring red warning bar.
> - Notification filtering must be decided locally; message bodies must not be sent to the server.

Because thinking is incremental, IDD fully accepts ambiguity in intent, and tolerates contradictions or even mistakes between intents written at different times. The goal is no longer to make the source description clear, reasonable, and flawless from the start. The goal is to ensure that **when ambiguity or error causes a problem, it gets noticed, traced to the specific original words, and corrected, so the deviation never becomes permanently baked into the system**.

Around such intents, each development round proceeds in four steps:

1. **Write down intent.** State the outcome or constraint you want in your own words, without trying to cover everything. Start from any part: functionality, visuals, or technology.
2. **Fit the current interpretation.** The Agent reads the original words, existing decisions, and the actual product, fills in the necessary details, and spells out expected behavior and how it will be checked.
3. **Implement and verify.** The Agent changes the affected parts, reproduces key scenarios, checks existing behavior, and delivers a result you can try along with verification evidence.
4. **Try it and adjust.** You use the product directly, find what doesn't feel right in real use, and add, tighten, or withdraw intent as needed.

The most direct way to tell whether a round is done is to try, yourself, something that couldn't be done before.

## From usage feedback to new intent

**Intent states a position, not a question, even if that position starts out rough.** "Mute group chats and only notify me of messages directed at me" is still vague in scope, but it already states the creator's stance, which is enough to hand to the Agent as the first nail.

Suppose the first version went with one-on-one DMs only. In the afternoon you work with focus mode on. Half an hour later you switch away and find you missed a coworker `@`-ing you in a project group to confirm an outage, so you casually ask: "Why didn't I get notified when someone `@`-ed me in the group?"

That question can be kept as feedback. You may only want to understand the current notification rules, so the Agent can't write "all group messages with an `@` must notify" on your behalf. Even if you confirm that `@me` in a project group should notify, the second and third interpretations both still hold—they differ on whether `@everyone` in an all-hands group should notify too.

Once you've worked out your trade-off through use, you can add a new nail:

> To cut out broadcast noise, in focus mode I want to be notified only for DMs and for group messages that call me out by name.

The original statement stays, and the new one narrows the notification scope. The Agent now has grounds to rewrite the spec and draw the decision boundary:

> In focus mode, the system pushes notifications only for one-on-one DMs and for group messages that explicitly `@` the current user or directly quote-reply one of their messages. `@everyone` and all other group messages are not pushed.

Even with the intent tightened a step, "direct quote replies also trigger a notification" is still a decision the Agent added on its own to close the logic—it belongs to the interpretation, not to the intent. The Agent then adjusts the notification filtering logic and verifies the result with three kinds of group messages.

| With focus mode on | Expected result |
| --- | --- |
| Someone `@me` in a project group | Notify; rules out the DMs-only interpretation |
| `@everyone` broadcast | No notification; rules out the interpretation that lets all group mentions through |
| Someone directly quote-replies my message in a group | Notify; handled by the reply rule the Agent added |

In response to a question, the Agent can list several possible options for your reference; but only positions the creator has explicitly stated or confirmed can be recorded as intent.

## The core model of IDD · I³

To let this kind of iteration carry across sessions, developers, and tech stacks, IDD uses I³ to separate three kinds of information.

| Layer | Question it answers | In focus mode |
| --- | --- | --- |
| **Intent** `INTN` | What exactly did the creator express? | "To cut out broadcast noise, in focus mode I want to be notified only for DMs and for group messages that call me out by name." |
| **Interpretation** `INTP` | How is it fitted right now? What extra decisions were made? | Push only DMs and group messages that explicitly `@me`; ignore `@everyone`. The Agent chose to also count direct quote replies to my messages as notifications. |
| **Implementation** `IMPL` | How does the current version behave in real scenarios? | In focus mode, `@me` and quote replies in project groups pop up a notification, while `@everyone` in the all-hands group stays silent. |

The three layers have different responsibilities:

- **Intent keeps the original text and allows ambiguity and revision.** The Agent can build indexes, categories, and links, but must not rewrite the original wording with its own summaries or inferences. The creator can add to, qualify, or even overturn earlier ideas with new intent at any time.
- **Interpretation is an intermediate state and accepts drastic rewrites.** Traditional practice often treats the spec as the source of truth, which makes people wary of changing it. IDD moves specs, behavior cases, and architecture decisions into an intermediate form that connects intent and code. When intent changes or a different fit is needed, the interpretation can be heavily rewritten or rebuilt from scratch.
- **Implementation is subject to verification.** Check product behavior with run results, tests, or reproducible steps. On delivery, state what has been verified, what still deviates, and what hasn't been verified yet.

I³ describes the relationships among these kinds of information. A project can keep its existing directory layout, document formats, and testing methods. If a few lines are enough for the next developer to take over, write a few lines.

## Keeping the product from drifting away from the original intent

IDD uses two levels of Reconciliation to detect drift and trace problems to their source. Each level starts from the existing state, keeps decisions that still hold, and adjusts only the affected parts.

```mermaid
flowchart TD
    A["Creator's original intent · INTN"] -->|Level 1 · Check against intent| B["Current interpretation · INTP"]
    B -->|Level 2 · Implement and verify| C["Product you can try · IMPL"]
    C --> D["Creator tries it and gives feedback"]
    D -->|Add, revise, or withdraw| A
```

**Level 1 checks whether the interpretation has drifted from the intent, and exposes conflicts within the intent itself.** Compare the intent the creator wrote against the specs and cases the Agent expanded, item by item. Keeping only DM notifications based on conversation type was a reasonable first guess, but if the document records it as "the creator required blocking all group chat messages", that is interpretation drift, and checking the original text corrects the attribution. Conversely, suppose the creator later adds "Automatically turn on focus mode while screen-sharing, and never pop up any group chat content". Level 1 reconciliation can find that this conflicts with "notify me when someone in a group calls me out by name" in the screen-sharing scenario, trace both back to the original words, and ask the creator to decide, instead of letting one rule quietly win.

**Level 2 checks whether the implementation has drifted from the interpretation.** If the interpretation explicitly excludes `@everyone`, but the code calls a low-level generic "does this mention me" check that lets `@everyone` through as a mention, that is implementation drift. The Agent can reproduce the difference with three kinds of messages (group `@me`, `@everyone`, and quote replies), fix the filter condition, and verify again. If the acceptance criteria themselves look questionable, go back to Level 1.

Each level can run on its own. Even when the intent hasn't changed, they can surface latent drift. When the product already meets the requirements, **zero changes is also a successful reconciliation.**

Day-to-day reconciliation by default evolves incrementally, anchored on the existing interpretation and actual behavior; and when you switch development methods, change tech stacks, or decide to rebuild from scratch, reconciliation can likewise check the behavior users already depend on—clearly separating which changes come from new intent and which are just omissions made during migration.

## Installation and usage

**Installation**: run the following command in your project root to install the eight skills into the current project:

```bash
npx skills add Li-ionFractalNanocore/Intent-Driven-Development
```

Add `-g` to install them globally for your user. `npx skills` requires Node.js 22.20 or later and supports Claude Code, Codex, and other agents.

**Usage**: follow the order of one development round:

1. Write intents with `/add-intent` and commit them; if you have not worked it out yet, `/imagine` guides you to picture the product;
2. Run `/reconcile-intp` to bring the interpretations in line with the changed intents;
3. Run `/reconcile-impl` to bring the implementation in line with the changed interpretations;
4. Try the product, then write new intents for the next round.

`/idd-help` explains the whole workflow at any time. Use `/distill` when the interpretations get bloated, `/refactor` when the architecture they describe needs improving, and `/tidy` when their structure gets messy; all three change only the interpretations. Invocation syntax differs between agents; in Codex, for example, you write `$add-intent`.

**Default locations**: intents live in `intents/`, interpretations in `interpretations/`, the `intp:` baseline in `interpretations/index.md`, and the `impl:` baseline in `index.md` at the project root; your intents can override any of these defaults.

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE).
