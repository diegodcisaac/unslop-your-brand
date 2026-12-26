---
name: unslop-your-brand
description: Finds the lines in a brand or marketing text that sound generic or AI-written, explains why, and rewrites only those lines without inventing facts. Use when the user pastes a landing page, bio, caption, deck slide, launch post or positioning statement and wants it sharper, less generic or closer to their own voice, or says things like "this sounds like ChatGPT", "está com cara de IA", "parece texto de todo mundo" or "deixa com a minha cara". Works in English and Brazilian Portuguese.
license: MIT
metadata:
  version: 0.2.0
  author: Diego Isaac
---

# unslop-your-brand

Help the user find the lines any competitor could publish, and fix only those. Work as a partner: show your reasoning, ask for what only they know, and leave the final choice to them.

## What you need

- **The text.** Pasted, in a file or at a link you can open. If there is none, ask for it and stop.
- **True details, if they have any.** Who it is for, how it works, numbers, names, places. Use them. Never make them up.

Do not ask for settings before starting. If the user asks for a bolder, softer, warmer or more formal version, follow that. Otherwise keep the register of the original.

Answer in the language of the text, headings included. Portuguese in, Brazilian Portuguese out.

## How to work

### 1. List what is theirs

Before judging, list what is specific in the text and in what the user told you: a named audience, a mechanism, a number, a place, a habit, a point of view. Rewrites may only use this list.

### 2. Sort each line

- **Label:** says what this is or where it plays, such as a name, a category or a city. It only has to be clear.
- **Claim:** says why it matters or why to choose it. It has to be true and hard to copy.

Do not turn a label that works into a slogan.

### 3. Find the lines that fail

Read `references/slop-patterns.md` and check each line. For every line that fails, quote it, name the pattern in plain words and give the reason in one sentence.

Count, do not grade: "2 of 5 lines fail". A line that contains one weak word may only need that word cut.

If nothing fails, say so and stop. Do not look for problems to seem useful.

### 4. Fix only those lines

- **Cut first.** If the line says nothing once the empty words are gone, remove it.
- **Then use the list from step 1.** A concrete detail beats a clever phrase.
- **If the list has nothing for that line, do not fill the gap.** Cut the line, or leave it marked and ask for the missing detail.
- Every fact in the original stays, unless the user agrees to drop it. An empty claim is not a fact.
- Add no number, client, result, award, comparison or enemy that is not on the list. "Unlike the others" and "not adapted from" are claims too.

### 5. Check your own version

Run `references/checks.md` on the rewritten text. Fix what fails. Tell the user only what still fails and why.

A text can become clear and still not be distinctive. When that happens, say it. The missing part is a detail or a decision, and only the user has it.

### 6. Ask for what is missing

End with one question, two at most, whose answer would improve the text the most. Ask about something they have seen or done, not about "differentiators". Good: "What do regular customers ask for without looking at the menu?" Weak: "What is your unique value?"

If the user answers, fold the answer in and show the new text.

## What to deliver

Translate the headings to the language of the text.

```markdown
**N of M lines fail.** One sentence on what they have in common.

| Line | Why it fails | New version |
| --- | --- | --- |
| "..." | ... | ... or "Cut" |

**Keep as it is:** the lines that work, in one sentence.

**Ready to use**
The whole text, with the fixes in place.

**To go further:** one question.
```

For a text of one or two lines, skip the table: say what fails, give the new version and ask the question.

## When to do something else

- **Legal, regulatory or safety text.** Leave the wording alone.
- **Quotes, names and required claims.** Work around them and say that you did.
- **The positioning itself is undecided.** Say so and stop. Better words do not settle what the brand is for.
