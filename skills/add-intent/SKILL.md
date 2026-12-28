---
name: add-intent
description: Write the creator's statement into the project's intents verbatim, in the place that fits it best.
disable-model-invocation: true
---

Adds the creator's intents for Intent-Driven Development (IDD).

- **Intents** are the creator's own words. They are the only hard rule: keep them verbatim.
- **Intent index** is the file in the intents that lists the intent files and what each one covers.
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents or the creator's request can override any of them.

## Defaults

- intents: `intents/` at the project root

## Layout

Look for the intents in the default location first. If it does not exist, look for other clues, such as an intents location recorded in the interpretations or files in the project that are plainly intents. If the project has no intents at all, create the default location without asking. If the intents say how they should be organized, follow that.

## Rules

- Write the creator's words verbatim. Do not summarize, expand, merge, reword, or fix typos. If something looks like a typo, mention it in the report.
- An intent is an assertion. If the creator only asks a question, write nothing: offer a few options and point out that they can state one as an intent. If the input mixes assertions and questions, write only the assertion sentences verbatim and report what you left out.
- If the input holds several unrelated statements, you may file them in different places. Split only at sentence boundaries and keep every word.
- Do not check for contradictions or touch the interpretations. That is `/reconcile-intp`'s job.

## Steps

1. **Find the intents.** Locate them as described in Layout, creating the default location if none exist. Read the intent index and the intent files to learn how they are categorized.
2. **Separate assertions from questions.** Set the questions aside and prepare options for them.
3. **Choose a place for each assertion.** Pick the intent file whose topic fits best. Append to the end of that file, or to the end of the matching section if the file has sections. Never move existing statements. If no file fits, create a new one.
4. **Write.** Add the text verbatim. When you create a file, add an entry to the intent index in its existing format, with a description you write yourself. If the intents have no index yet, create one listing every intent file, choose its name, and say so in the report.
   Done when: the diff of the intents contains only the creator's added text and index entries, and every existing statement is unchanged.
5. **Report.** Say which file each piece of text went into and what you did not write, with options for any questions. Offer to commit the intents, and suggest running `/reconcile-intp` once they are committed.
