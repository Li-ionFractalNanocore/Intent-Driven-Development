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
- **Conflict** means the new sentence and an existing intent cannot both hold in some scenario. **Override** means the new sentence negates or replaces an existing intent. **Duplicate** means the new sentence asserts what an existing intent already says. **Tightening** means the new sentence narrows an existing intent and both still hold (for example, "in group chats, notify me only when someone names me directly" tightens "notify me only about messages meant for me").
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
4. **Collect candidates**, **check existing intents**, **confirm**, and **write**, as described in Steps.

## Rules

- Guiding is an invitation, not an interrogation. The creator does not need to think everything through up front or answer every question. Ask one open question at a time. Follow the thread the creator cares about; do not try to cover every aspect of a stage. The creator may skip any question or a whole stage, and may stop at any time; when they stop, go straight to collecting candidates.
- Do not ask about what the existing intents already settle.
- Record only the creator's words: assertion sentences they said or restated, or a wording of yours they explicitly adopted. Write verbatim. Do not summarize, expand, merge, reword, or fix typos. If something looks like a typo, mention it in the report.
- Help the creator phrase things. You may play back what you heard as a candidate, tell them how to say something so it can be recorded and ask them to restate it, or offer a few assertion sentences to choose from. If they restate in their own words, record their version. If they edit an option, record their edited sentence.
- A question or an idea that has not taken shape is never recorded as is. Help phrase it once; if the creator declines, set it aside and list it in the report.
- Before writing, list the candidates and let the creator choose which to record. Not everything said while imagining is an assertion.
## Existing intents
After collecting candidates, understand the existing intents and compare each candidate against them. Look for conflicts, overrides, and duplicates.
- For each one found, quote the existing intent and name its file, say which kind of relation it is, and ask the creator whether to change, delete, or rewrite the earlier intent. Suggest how to change it or offer options, such as: keep both and add the new sentence; replace the old intent; delete the old intent; rewrite the new sentence; for a duplicate, skip the new sentence. When one piece of input touches several existing intents, list them all in one message.
- If the new sentence only tightens an existing intent, say in one line which intent it tightens and carry on without waiting for an answer.
- If the creator declines to change anything, or does not answer, add the new sentence as usual and leave the old intent alone.
- When the creator agrees to change an old intent, write only wording the creator said or chose, verbatim. To delete one, remove the whole statement; git history keeps the old wording. This is the only case in which an existing statement may change.
- Compare only the candidates against the existing intents. Do not hunt contradictions among the existing intents themselves, and do not touch the interpretations. That is `/reconcile-intp`'s job.
- Do this check once, after collecting candidates, so it does not interrupt the imagining.

## Steps

1. **Find the intents.** Locate them as described in Layout, creating the default location if none exist. Read the intent index and the intent files to learn what is already settled and how they are categorized.
2. **Imagine together.** Walk the creator through the stages in Flow, one open question at a time. Play back candidates when it helps. Move to the next stage when the creator skips, and to step 3 when they say they are done.
3. **Collect candidates.** Extract the creator's assertion sentences verbatim, plus any wording they explicitly adopted. For questions and ideas that have not taken shape, help phrase them; set aside what the creator declines.
4. **Check existing intents.** Compare each candidate against the existing intents as described in Existing intents.
5. **Confirm.** Show the candidates and ask which ones to record. Next to each candidate, show what step 4 found: the tightening note, or the quoted existing intent with options for handling it. Let the creator choose the candidates and the handling in the same round. Record nothing the creator does not choose.
6. **Write.** For each chosen candidate, pick the intent file whose topic fits best. Append to the end of that file, or to the end of the matching section if the file has sections. Never move existing statements. If no file fits, create one. Unrelated statements may go to different files; split only at sentence boundaries and keep every word. When you create a file, add an entry to the intent index in its existing format, with a description you write yourself. If the intents have no index yet, create one listing every intent file, choose its name, and say so in the report. Apply any change to an old intent the creator agreed to.
   Done when: the diff of the intents contains only the candidates the creator chose, index entries, and changes to old intents the creator agreed to; every other existing statement is unchanged.
7. **Report.** Say which file each sentence went into and what you did not record. List the conflicts, overrides, duplicates, and tightenings you found and what the creator chose; for any conflict that was kept, suggest `/reconcile-intp` to rule on it. Offer to commit the intents, and suggest running `/reconcile-intp` once they are committed.
