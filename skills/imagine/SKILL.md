---
name: imagine
description: Guide the creator to imagine what the product looks like, and record their own words as intents.
disable-model-invocation: true
---
Helps the creator imagine the product for Intent-Driven Development (IDD) and records what they assert as intents.
- **Intents** are the creator's own words. They are the only hard rule: keep them verbatim.
- **Intent index** is the file in the intents that lists the intent files and what each one covers.
- **Candidate** is a sentence you might record: an assertion the creator said, or a rewording of yours that the creator explicitly adopted.
- **Defaults** are the locations below. Use them silently, without asking the creator. The project's intents or the creator's request can override any of them.
## Defaults
- intents: `intents/` at the project root
## Layout
Look for the intents in the default location first. If it does not exist, look for other clues, such as an intents location recorded in the interpretations or files in the project that are plainly intents. If the project has no intents at all, create the default location without asking. If the intents say how they should be organized, follow that.
## Rules
- Guiding is an invitation, not an interrogation. The creator does not need to think everything through up front or answer every question. Ask one open question at a time, such as who uses the product, a moment of use, what they see, how it feels, or what must never happen. Follow the thread the creator cares about; do not try to cover every aspect. The creator may skip any question or stop at any time.
- Do not ask about what the existing intents already settle. If there are no intents yet, start from the clearest picture in the creator's mind.
- Record only the creator's words. Take their assertion sentences verbatim: do not summarize, expand, merge, reword, or fix typos. If something looks like a typo, mention it in the report.
- You may play back what you heard as a candidate statement to help the creator think. Your wording is recorded only if the creator explicitly adopts it. If they restate it in their own words, record their version.
- An intent is an assertion. Do not record questions or ideas that have not taken shape; for a question, offer a few options and point out that the creator can state one as an intent.
- Before writing, list the candidates and let the creator choose which to record. Not everything said while imagining is an assertion.
- Do not check for contradictions or touch the interpretations. That is `/reconcile-intp`'s job.
## Steps
1. **Find the intents.** Locate them as described in Layout, creating the default location if none exist. Read the intent index and the intent files to learn what is already settled and how they are categorized.
2. **Imagine together.** Ask one open question at a time and follow where the creator goes. Play back candidate statements when it helps. Move on as soon as the creator skips or says they are done.
3. **Collect candidates.** Extract the creator's assertion sentences verbatim, plus any rewording they explicitly adopted. Set aside questions and ideas that have not taken shape.
4. **Confirm.** Show the candidates and ask which ones to record. Record nothing the creator does not choose.
5. **Write.** For each chosen candidate, pick the intent file whose topic fits best. Append to the end of that file, or to the end of the matching section if the file has sections. Never move existing statements. If no file fits, create one. Unrelated statements may go to different files; split only at sentence boundaries and keep every word. When you create a file, add an entry to the intent index in its existing format, with a description you write yourself. If the intents have no index yet, create one listing every intent file, choose its name, and say so in the report.
   Done when: the diff of the intents contains only the candidates the creator chose and index entries, and every existing statement is unchanged.
6. **Report.** Say which file each piece of text went into and what you did not record, with options for any questions. Offer to commit the intents, and suggest running `/reconcile-intp` once they are committed.
