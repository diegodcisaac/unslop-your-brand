<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Unslop Your Brand and the line: The AI identifies the generic lines in a text and rewrites only those. On the right, Chocolat the bear at work">
</picture>

# unslop-your-brand

**Identify the lines in a text that any competitor could sign, and receive a version with your brand's identity.**

[Versão em português](README.md)

> **Language note.** The skill's instructions are in English. It works in English and Brazilian Portuguese and replies in the language of the text.

unslop-your-brand is a skill: a package of instructions that guides an AI agent through a method.

Use it on web pages, bios, captions, slides and launch posts. The AI flags the generic lines, explains why and rewrites only those. The new text starts from what you have already provided. When a detail is missing, the AI asks.

## Example

The company and the slide are fictional.

**The slide**

> Revolutionizing the future of healthcare finance with innovative, AI-powered solutions.

**The detail the user provided:** it is billing software built only for medical clinics.

**The new line**

> Billing software built only for medical clinics.

**The next question:** what did a clinic have to do by hand before, every time a health plan paid?

Read the [full example](examples/02-clinic-software-slide.md).

## How to use it

Adapt one of these requests and paste your text at the end:

- "Does this sound like AI? Fix only what needs fixing:"
- "Which lines of this page could my competitor publish?"
- "Make this bio sound more like me. Here are three true things about my work:"

True details help more than instructions. State who the product is for, how it works or what customers say.

## Deliverables

![Chocolat, a brown bear with a white flower by her ear, holds up one short note. The strips she cut lie on the floor](assets/chocolat-cena.jpg)

1. How many lines fail, and why.
2. A new version of each one, or the recommendation to cut it.
3. The full text, ready to use.
4. One question whose answer would improve the text.

If the text is already good, the skill says so and stops.

## Limits

- **Numbers, clients, results and comparisons come only from you.** The skill does not invent facts.
- **Defining the positioning is out of scope.** If it is still open, the skill says so.
- **Legal and mandatory wording is not changed.**

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/unslop-your-brand), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `unslop-your-brand` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation and paste the text.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code, Codex, Cursor and other agents, with a terminal

```bash
npx skills add diegodcisaac/unslop-your-brand -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## More examples

- [A bakery bio, in Portuguese](examples/01-bakery-bio.md): the fix is to cut a line.
- [A slide for clinic software](examples/02-clinic-software-slide.md): the fix is to use the details that the slide left out.
- [The opening of a public repository](examples/03-public-readme.md): the text is clear, and the skill indicates what is still missing.

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
