---
name: unslop-your-brand
description: Audit brand and marketing text for generic, AI-sounding language ("brand slop") and rewrite only the lines that fail, without inventing proof. Use when the user pastes a hero, landing page, deck slide, launch post, bio or positioning statement and asks to make it sharper, more distinctive, less generic, less "AI-looking", or to audit/rewrite brand copy in English or Brazilian Portuguese.
license: MIT
metadata:
  version: 0.1.0
  author: Diego Isaac
---

# unslop-your-brand

Find the lines any competitor could sign. Rewrite only those. Keep every fact.

## Inputs

- The text to audit (required). If none was pasted, ask for it and stop.
- Optional: who it is for, what only this brand can claim, proof the user supplies, and the three dials below. Never invent any of these.

## The three dials

Infer from the text if not given, and state your settings in one line before the audit.

- **DISTINCTIVENESS** 1–10: distance from category language. Default 7.
- **RISK** 1–10: tension, enemy, point of view allowed. Default 5.
- **TONE**: the user's voice in their words (warm, sharp, technical, playful…). Default: preserve the input's register.

## Workflow

### 1. Inventory what only they have

Before judging, list what is specific in the input: named audience, mechanism, number, enemy, ritual, place, history, point of view. This inventory is the only raw material allowed in rewrites, plus facts the user adds. If the inventory is empty, say so — the problem is missing substance, not wording — and ask for one true, specific thing before rewriting.

### 2. Audit, line by line

First classify each line as **label** (door sign: scannable, says where the brand plays) or **claim** (takes a position). Judge labels as labels and claims as claims; a working label next to a real claim passes. Then score the whole text 0–10 for slop (0 = distinctive, 10 = any competitor could sign it) and name each failing line and its pattern. Patterns and bilingual examples: [references/slop-patterns.md](references/slop-patterns.md).

Core patterns: empty adjective · borrowed category language · list-as-headline · claim without proof · no enemy · no audience · translated corporate English · rhythm of three abstractions · memory-hook missing.

Lines that pass are listed as passing, briefly. Do not manufacture failures.

### 3. Propose direction before rewriting

One or two sentences: the angle the rewrite will take, drawn from the inventory. If RISK ≥ 7, name the enemy explicitly. Wait for steering only if the user asked to approve direction first; otherwise proceed and show your work.

### 4. Rewrite only the failing lines

For each: original → rewrite → one-line reason. Rules:

- No invented proof: no new numbers, clients, results, awards or superlatives.
- Facts survive: cutting and sharpening are allowed; changing truth is not.
- Specific beats clever: a mechanism, a number already present, a named audience or a concrete scene outranks a pun.
- One idea per line. If a line carries a list, the list becomes support, not headline.
- Preserve the user's language. Portuguese in, Brazilian Portuguese out — not translated English with Portuguese words.

### 5. Pre-flight check

Run the tests in [references/distinctiveness-test.md](references/distinctiveness-test.md) on the rewritten text and report pass/fail per test: swap test, competitor test, proof test, enemy test, memory test. If a rewrite fails a test the original passed, revert that line and say why.

## Output format

```markdown
**Slop score: X/10** — one sentence on why.
Dials: DISTINCTIVENESS n · RISK n · TONE …

**What only you have:** inventory, or "nothing specific yet — see below".

**Lines that fail**
- "…" — pattern name. Why it fails, in one line.

**Lines that pass**
- "…" — why it works, in one line.

**Direction:** one or two sentences.

**Rewrites**
- Before: …
  After: …
  Why: …

**Pre-flight:** swap ✓/✗ · competitor ✓/✗ · proof ✓/✗ · enemy ✓/✗ · memory ✓/✗
```

Keep it tight. The audit is a redline, not an essay.

## When not to use

- Legal, regulatory or safety text where exact wording matters.
- Text the user cannot change (quotes, names, mandated claims) — audit around it and mark it untouchable.
- When the user wants new strategy, not sharper language. Say so and stop; do not disguise a positioning decision as a copy edit.
