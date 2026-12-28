# Intent-Driven Development

[简体中文](./README.md) | **English**

**Intent-Driven Development (IDD)**

> I describe only the outcome I want, and the Agent builds it. After trying it, I update my description.

Intent-Driven Development is a development method in which the creator keeps describing intent and a coding Agent fits and implements it. The creator doesn't need to think through every detail before starting. They write down the basic requirements they have in mind for now, leave the gaps for the Agent to fill in and turn into a product they can try, then defer their thinking and adjust step by step through real use.

**IDD stores the creator's original words separately from the full set of specs, test cases, and design decisions the Agent derives from them. Only the intent is a hard rule; the spec is just the current interpretation. Every development round can check these intermediate artifacts against the original words to see which parts are the creator's own requirements and which are supplementary judgments that can be overturned at any time.**

## Why IDD

When working with coding Agents, a common approach is spec-driven development (SDD) or behavior-driven development (BDD): the creator offers an idea, the Agent first generates a detailed spec or set of behavior cases, and then writes code from them.

The problem is that creators mostly give short **positive requirements**, while **negative constraints**, such as what not to do in which situations and what counts as wrong, are usually inferred by the Agent from those positive requirements. Suppose you write this intent.

> When focus mode is on, mute group chats and only notify me of messages directed at me.

To close the rule, the Agent has to write "one-on-one direct messages notify as usual", and it also has to derive a long list of exclusions: ordinary group messages don't notify, `@everyone` doesn't notify, quoted replies in groups don't notify, and even group messages that `@me` individually don't notify...

One simple positive requirement often spawns several times as many negative rules and edge cases. This causes two knock-on problems.

- **The creator can't read it all.** Faced with specs and test entries that have multiplied, people can hardly review every inferred detail, which leaves a lot of room for interpretation.
- **You don't notice it day to day.** A positive feature is obvious the moment you try it, while behavior silently blocked by a negative rule makes no noise until you hit the specific scenario.

For "mute group chats and only notify me of messages directed at me" alone, there are at least three reasonable interpretations of what happens while focus mode is on.

| Interpretation | Notification scope | Someone `@me` in a project group | `@everyone` broadcast |
| --- | --- | --- | --- |
| One-on-one DMs only | Push only for one-on-one DM conversations | No notification | No notification |
| DMs and all group mentions | DMs, plus every group message with an `@` | Notify | Notify |
| DMs and individual group mentions | DMs, plus group messages that explicitly `@me` | Notify | No notification |

All three make sense. Once the Agent picks the first one and writes it into the spec, those inferred "don't notify" rules are enforced as if the creator had laid them down personally.

If another creator wrote "Don't pop up any group chat messages while I'm screen-sharing a demo, only DMs", the first spec would likewise say "block notification pushes for all group conversations". If only the spec is kept, later developers or Agents can't tell which rule is an inviolable privacy floor and which was just a first-round approximation based on conversation type. These invisible negative inferences eventually become hard rules that lock the system in place.

IDD stores the original intent separately from the interpretation the Agent writes. **Only intent is a hard rule; specs and test cases are just interpretation.** Every round can compare against the original text and overturn any restriction that didn't come from the original meaning.

## Shaping a project with intent

Intent has no fixed format and isn't limited to traditional functional requirements. Creators can freely combine any constraints they care about, whether product behavior, visual feel, or technical requirements.

> - When focus mode is on, mute group chats and only notify me of messages directed at me.
> - The focus mode status indicator should be restrained and quiet, with no glaring red warning bar.
> - Notification filtering must be decided locally; message bodies must not be sent to the server.

Writing intent is like **driving nails** into the project. Each intent you write pins down an anchor you care about, and the gaps between the nails are left for the Agent to fit. With few nails, the Agent has a lot of freedom. As nails are added one by one, the project's outline gradually takes shape.

Many development methods ask creators to work out the details while creating and make choices in advance. That sounds ideal but doesn't match how thinking actually works: many trade-offs only become clear after the product is running and you've used it yourself, and answers extracted beforehand are often guesses. IDD supports **deferred thinking**. The first step states only the most basic requirements and lets the Agent fit a working version. You adjust the intent once problems show up in practice.

Because thinking is incremental, IDD fully accepts ambiguity in intent, and tolerates contradictions or even mistakes between intents written at different times. The goal is no longer to make the source description clear, reasonable, and flawless from the start. The goal is to ensure that **when ambiguity or error causes a problem, it gets noticed, traced to the specific original words, and corrected, so the deviation never becomes permanently baked into the system**.

## How a development round works

1. **Write down intent.** State the outcome or constraint you want in your own words, without trying to cover everything. Start from any part: functionality, visuals, or technology.
2. **Fit the current interpretation.** The Agent reads the original words, existing decisions, and the actual product, fills in the necessary details, spells out expected behavior and how it will be checked, and marks which important choices it made on its own.
3. **Implement and verify.** The Agent changes the affected parts, reproduces key scenarios, checks existing behavior, and delivers a result you can try along with verification evidence.
4. **Try it and adjust.** You use the product directly, find what doesn't feel right in real use, and add, tighten, or withdraw intent as needed.

The most direct way to tell whether a round is done is to try, yourself, something that couldn't be done before.

## From usage feedback to new intent

**Intent states a position, not a question, even if that position starts out rough.** "Mute group chats and only notify me of messages directed at me" is still vague in scope, but it already states the creator's stance, which is enough to hand to the Agent as the first nail.

Suppose the first version went with one-on-one DMs only. In the afternoon you work with focus mode on. Half an hour later you switch away and find you missed a coworker `@`-ing you in a project group to confirm an outage. So you casually ask, "Why didn't I get notified when someone `@`-ed me in the group?"

That question can be kept as feedback. You may only want to understand the current notification rules, so the Agent can't write "all group messages with an `@` must notify" on your behalf. Even if you confirm that `@me` in a project group should notify, the second and third interpretations both still hold. They differ on whether `@everyone` in an all-hands group should notify too.

Once you've worked out your trade-off through use, you can add a new nail.

> To cut out broadcast noise, in focus mode I want to be notified only for DMs and for group messages that call me out by name.

The original statement stays, and the new one narrows the notification scope. The Agent now has grounds to rewrite the spec and draw the decision boundary.

> In focus mode, the system pushes notifications only for one-on-one DMs and for group messages that explicitly `@` the current user or directly quote-reply one of their messages. `@everyone` and all other group messages are not pushed.

Even with the intent tightened a step, "direct quote replies also trigger a notification" is still a choice the Agent added on its own to close the logic, and its source should be marked. The Agent then adjusts the notification filtering logic and verifies the result with three kinds of group messages.

| With focus mode on | Expected result |
| --- | --- |
| Someone `@me` in a project group | Notify; rules out the DMs-only interpretation |
| `@everyone` broadcast | No notification; rules out the interpretation that lets all group mentions through |
| Someone directly quote-replies my message in a group | Notify; handled by the reply rule the Agent added |

The Agent can list several possible options in response to a question. Only positions the creator has explicitly stated or confirmed can be recorded as intent.

## The core model of IDD · I³

To let this kind of iteration carry across sessions, developers, and tech stacks, IDD uses I³ to separate three kinds of information.

| Layer | Question it answers | In focus mode |
| --- | --- | --- |
| **Intent** `INTN` | What exactly did the creator express? | "To cut out broadcast noise, in focus mode I want to be notified only for DMs and for group messages that call me out by name." |
| **Interpretation** `INTP` | How is it fitted right now? What extra decisions were made? | Push only DMs and group messages that explicitly `@me`; ignore `@everyone`. The Agent chose to also count direct quote replies to my messages as notifications. |
| **Implementation** `IMPL` | How does the current version behave in real scenarios? | In focus mode, `@me` and quote replies in project groups pop up a notification, while `@everyone` in the all-hands group stays silent. |

The three layers have different responsibilities.

- **Intent keeps the original text and allows ambiguity and revision.** The Agent can build indexes, categories, and links, but must not rewrite the original wording with its own summaries or inferences. The creator can add to, qualify, or even overturn earlier ideas with new intent at any time. The original words are kept, but requirements that have been withdrawn or superseded no longer constrain the product.
- **Interpretation is an intermediate state and accepts drastic rewrites.** Traditional practice often treats the spec as the source of truth, which makes people wary of changing it. IDD moves specs, behavior cases, and architecture decisions into an intermediate form that connects intent and code. When intent changes or a different fit is needed, the interpretation can be heavily rewritten or rebuilt from scratch. The Agent should mark the source of important decisions in it, and say plainly when the evidence is insufficient to decide.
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

### Why keep the option to rebuild

Natural language allows several reasonable fits. Starting from only the original "mute group chats and only notify me of messages directed at me", a fresh rebuild could land on a different filter scope. So day-to-day reconciliation should refer to the existing interpretation and actual behavior instead of guessing from scratch each time.

Because the interpretation is only an intermediate form, you can switch development methods while keeping the existing software and reorganizing the whole interpretation. You can also switch tech stacks while keeping the interpretation and fully rewriting the implementation. In both cases, check the behavior users already depend on, and be clear about which changes come from new intent and which are just things missed during migration.
