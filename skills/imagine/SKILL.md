---
name: imagine
description: Guide the creator through imagining the product's behavior and form, and record what they assert as several intents.
disable-model-invocation: true
---

Helps the creator imagine the product for Intent-Driven Development (IDD) and records what they assert as intents. It works like adding intents in bulk: the same phrasing help and recording rules, reached through a guided flow.

- **Intents** are the creator's own words. They are the only hard rule: keep them verbatim.
- **Assertion** is a sentence that states an outcome or constraint the creator wants. Only assertions can be recorded as intents.
- **Intent index** is the file in the intents that lists the intent files and what each one covers.
- **Candidate** is a sentence you might record: an assertion the creator said, or a wording of yours that the creator explicitly adopted.
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents or the creator's request can override any of them.

## Defaults

- intents: `intents/` at the project root

## Layout

Look for the intents in the default location first. If it does not exist, look for other clues, such as an intents location recorded in the interpretations or files in the project that are plainly intents. If the project has no intents at all, create the default location without asking. If the intents say how they should be organized, follow that.

## Flow

Guide the creator through these stages in order. Tell them the stages briefly at the start.

1. **Starting picture.** The clearest picture in the creator's mind of the product in use.
2. **Behavior.** Who uses it, at what moment, what they do, how the product responds, and what must never happen.
3. **Form.** What they see, and how it feels.
4. **Collect candidates**, **confirm**, and **write**, as described in Steps.

## Rules

- Guiding is an invitation, not an interrogation. The creator does not need to think everything through up front or answer every question. Ask one open question at a time. Follow the thread the creator cares about; do not try to cover every aspect of a stage. The creator may skip any question or a whole stage, and may stop at any time; when they stop, go straight to collecting candidates.
- Do not ask about what the existing intents already settle.
- Record only the creator's words: assertion sentences they said or restated, or a wording of yours they explicitly adopted. Write verbatim. Do not summarize, expand, merge, reword, or fix typos. If something looks like a typo, mention it in the report.
- Help the creator phrase things. You may play back what you heard as a candidate, tell them how to say something so it can be recorded and ask them to restate it, or offer a few assertion sentences to choose from. If they restate in their own words, record their version. If they edit an option, record their edited sentence.
- A question or an idea that has not taken shape is never recorded as is. Help phrase it once; if the creator declines, set it aside and list it in the report.
- Before writing, list the candidates and let the creator choose which to record. Not everything said while imagining is an assertion.
- Do not check for contradictions or touch the interpretations. That is `/reconcile-intp`'s job.

## Steps

1. **Find the intents.** Locate them as described in Layout, creating the default location if none exist. Read the intent index and the intent files to learn what is already settled and how they are categorized.
2. **Imagine together.** Walk the creator through the stages in Flow, one open question at a time. Play back candidates when it helps. Move to the next stage when the creator skips, and to step 3 when they say they are done.
3. **Collect candidates.** Extract the creator's assertion sentences verbatim, plus any wording they explicitly adopted. For questions and ideas that have not taken shape, help phrase them; set aside what the creator declines.
4. **Confirm.** Show the candidates and ask which ones to record. Record nothing the creator does not choose.
5. **Write.** For each chosen candidate, pick the intent file whose topic fits best. Append to the end of that file, or to the end of the matching section if the file has sections. Never move existing statements. If no file fits, create one. Unrelated statements may go to different files; split only at sentence boundaries and keep every word. When you create a file, add an entry to the intent index in its existing format, with a description you write yourself. If the intents have no index yet, create one listing every intent file, choose its name, and say so in the report.
   Done when: the diff of the intents contains only the candidates the creator chose and index entries, and every existing statement is unchanged.
6. **Report.** Say which file each sentence went into and what you did not record. Offer to commit the intents, and suggest running `/reconcile-intp` once they are committed.
