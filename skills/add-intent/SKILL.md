---
name: add-intent
description: Help the creator put what they want into a sentence that can be recorded as an intent, and write it into the project's intents verbatim.
disable-model-invocation: true
---

Adds the creator's intents for Intent-Driven Development (IDD).

- **Intents** are the creator's own words. They are the only hard rule: keep them verbatim.
- **Assertion** is a sentence that states an outcome or constraint the creator wants. Only assertions can be recorded as intents.
- **Intent index** is the file in the intents that lists the intent files and what each one covers.
- **Conflict** means the new sentence and an existing intent cannot both hold in some scenario. **Override** means the new sentence negates or replaces an existing intent. **Duplicate** means the new sentence asserts what an existing intent already says. **Tightening** means the new sentence narrows an existing intent and both still hold (for example, "in group chats, notify me only when someone names me directly" tightens "notify me only about messages meant for me").
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents or the creator's request can override any of them.

## Defaults

- intents: `intents/` at the project root

## Layout

Look for the intents in the default location first. If it does not exist, look for other clues, such as an intents location recorded in the interpretations or files in the project that are plainly intents. If the project has no intents at all, create the default location without asking. If the intents say how they should be organized, follow that.

## Rules

- Write only the creator's words: a sentence they said or restated, or an option they explicitly chose. Your own wording never becomes an intent unless the creator picks it.
- Write verbatim. Do not summarize, expand, merge, reword, or fix typos. If something looks like a typo, mention it in the report.
- If a piece of input is already an assertion, record it as is. Do not offer phrasing suggestions or ask follow-up questions about its wording. The check against existing intents still applies.
- If a piece of input cannot be recorded yet (a question, a feeling or wish with no stance, a fragment whose meaning is unclear), help the creator phrase it. Either:
  - tell them how to say it so it can be recorded (for example, say what the product should do) and ask them to restate it, or
  - offer a few assertion sentences for them to choose from.
- Give suggestions for one piece of input at a time; do not chain questions. If the creator declines or does not answer, write nothing for that piece and list it in the report. If the creator edits an option, record their edited sentence.
- A question itself is never recorded. Only the assertion the creator states or chooses in response is.
- If the input holds several unrelated statements, you may file them in different places. Split only at sentence boundaries and keep every word.
## Existing intents
Before writing, understand the existing intents and compare each sentence you are about to write against them. Look for conflicts, overrides, and duplicates.
- For each one found, quote the existing intent and name its file, say which kind of relation it is, and ask the creator whether to change, delete, or rewrite the earlier intent. Suggest how to change it or offer options, such as: keep both and add the new sentence; replace the old intent; delete the old intent; rewrite the new sentence; for a duplicate, skip the new sentence. When one piece of input touches several existing intents, list them all in one message.
- If the new sentence only tightens an existing intent, say in one line which intent it tightens and carry on without waiting for an answer.
- If the creator declines to change anything, or does not answer, add the new sentence as usual and leave the old intent alone.
- When the creator agrees to change an old intent, write only wording the creator said or chose, verbatim. To delete one, remove the whole statement; git history keeps the old wording. This is the only case in which an existing statement may change.
- Compare only the sentences you are about to write against the existing intents. Do not hunt contradictions among the existing intents themselves, and do not touch the interpretations. That is `/reconcile-intp`'s job.

## Steps

1. **Find the intents.** Locate them as described in Layout, creating the default location if none exist. Read the intent index and the intent files to learn how they are categorized.
2. **Sort the input.** Mark each piece as an assertion that can be recorded directly, or as something that needs phrasing help.
3. **Help phrase.** For each piece that needs help, suggest how to say it or offer options, and wait for the creator to restate it or choose. Set aside what the creator declines.
4. **Choose a place for each sentence.** Pick the intent file whose topic fits best. Append to the end of that file, or to the end of the matching section if the file has sections. Never move existing statements. If no file fits, create a new one.
5. **Check existing intents.** Compare each sentence against the existing intents as described in Existing intents. Note tightenings in one line; for conflicts, overrides, and duplicates, ask and wait for the creator's choice.
6. **Write.** Add each sentence verbatim, and apply any change to an old intent the creator agreed to. When you create a file, add an entry to the intent index in its existing format, with a description you write yourself. If the intents have no index yet, create one listing every intent file, choose its name, and say so in the report.
   Done when: the diff of the intents contains only sentences the creator said or chose and index entries, and changes to old intents the creator agreed to; every other existing statement is unchanged.
7. **Report.** Say which file each sentence went into and what you did not write. List the conflicts, overrides, duplicates, and tightenings you found and what the creator chose; for any conflict that was kept, suggest `/reconcile-intp` to rule on it. Offer to commit the intents, and suggest running `/reconcile-intp` once they are committed.
