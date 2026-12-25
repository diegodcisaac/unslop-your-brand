![unslop-your-brand](assets/banner.png)

# unslop-your-brand

Your AI wrote your landing page. It sounds like everyone else's.

`unslop-your-brand` is an agent skill that finds the generic claims, the empty adjectives and the borrowed category language in your hero, deck slide or launch post — then rewrites each failing line into something only you could say.

It audits before it rewrites. If your text is already distinctive, it tells you so and stops.

## Before / after

**Before** (a real opening line from a public repository, audited in [example 02](examples/02-public-launch.md)):

> A collection of AI agent skills focused on marketing tasks. Built for technical marketers and founders who want AI coding agents to help with conversion optimization, copywriting, SEO, analytics, and growth engineering.

**After:**

> Marketing skills your coding agent can actually run — conversion, copy, SEO, analytics and growth, as skills it loads when the task shows up.

Same facts. No new claims invented. The list stopped being the headline.

## Install

```bash
npx skills add diegodcisaac/unslop-your-brand
```

Works with Claude Code, Codex, Cursor and any agent that reads the Agent Skills format. You can also copy `skills/unslop-your-brand/SKILL.md` into your project, or paste it into a chat.

## Use

```text
/unslop-your-brand this hero: [paste text]
Audit this deck slide for brand slop and rewrite only the lines that fail: [paste]
Minha landing está com cara de IA. Audita e reescreve sem inventar prova: [cole o texto]
```

You get back:

1. A **slop score** from 0 (distinctive) to 10 (any competitor could sign it).
2. The **exact lines that fail**, each named by pattern — empty adjective, borrowed category language, list-as-headline, claim without proof, no enemy, no memory hook.
3. A **sharper version of each failing line**, using only facts already in your text or facts you provide.
4. A **pre-flight check**: swap test, competitor test, proof test.

## The three dials

Tell the skill where to set them, or it infers and says so:

- **DISTINCTIVENESS** — how far from category language the rewrite may go.
- **RISK** — how much tension, enemy and point of view it may add.
- **TONE** — warm, sharp, technical, playful. Your voice, not the model's default.

## Hard rules

- **No invented proof.** Numbers, clients, results and superlatives only enter a rewrite if they were in the input or you supplied them.
- **Facts survive.** A rewrite may cut and sharpen; it may not change what is true.
- **Audit first.** Direction is proposed before lines are rewritten, so you can steer early.
- **Already good is a valid result.** The skill does not manufacture problems to look useful.

## Examples, actually run

- [01 — Self-audit](examples/01-self-audit.md): the author's own positioning, audited in public — including the first run's overreach and the correction it produced in the skill.
- [02 — Public launch text](examples/02-public-launch.md): a real repository opening, source cited, audited respectfully.
- [03 — AI deck slide](examples/03-ai-deck-slide.md): a synthetic slide, labelled as synthetic, with the facts given up front.

Each example records the input, the date and the full output. No mock-ups dressed as results.

## Em português

Funciona em português brasileiro do mesmo jeito: cole o texto e peça a auditoria. A skill conhece os vícios locais — "soluções inovadoras", "experiência única", "feito para você", tradução literal do inglês corporativo — e reescreve preservando a sua voz, sem inventar prova.

## Author

Built by [Diego Isaac](https://www.diegoisaac.com.br), brand strategist. Brand is what remains when the campaign ends — this skill is for the words that remain.

## License

MIT. See [LICENSE](LICENSE).
