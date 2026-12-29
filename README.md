<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Unslop Your Brand and the line: Your AI finds the lines any competitor could publish and fixes only those. On the right, Chocolat the bear at work">
</picture>

# unslop-your-brand

**Paste a text. See which lines sound like everyone else's, and get a version that sounds like you.**

[Em português](#em-português)

Use it on a landing page, a bio, a caption, a slide or a launch post. Your AI shows the lines any competitor could publish, says why, and rewrites only those. It uses what you already told it. When a detail is missing, it asks you.

## See it work

The company and the slide are invented.

**The slide**

> Revolutionizing the future of healthcare finance with innovative, AI-powered solutions.

**What the user added:** it is billing software built only for medical clinics.

**The new line**

> Billing software built only for medical clinics.

**The question it asks next:** what did a clinic have to do by hand before, every time a health plan paid?

[Read the full example](examples/02-clinic-software-slide.md)

## Try it

Copy one of these and paste your text at the end:

- "Does this sound like AI? Fix only what needs fixing:"
- "Which lines of this page could my competitor publish?"
- "Make this bio sound more like me. Here are three true things about my work:"

True details help more than instructions. Tell it who it is for, how it works or what customers say.

## What you get

![Chocolat, a brown bear with a white flower by her ear, holds up one short note. The strips she cut lie on the floor](assets/chocolat-cena.jpg)

1. How many lines fail, and why.
2. A new version of each one, or a suggestion to cut it.
3. The whole text, ready to use.
4. One question that would make it better.

If your text is already good, it says so and stops.

## What it does not do

- **It does not invent.** No numbers, clients, results or comparisons that you did not give.
- **It does not decide your positioning.** If that is still open, it tells you.
- **It does not touch legal or required wording.**

## Install

### In the Claude app, no terminal

1. On this page, click **Code**, then **Download ZIP**, and unzip the file.
2. Open the `skills` folder and compress the `unslop-your-brand` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the file. If your menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a chat and paste your text.

Code execution has to be on in your settings. If the menu looks different, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### With a terminal, in Claude Code, Codex, Cursor and others

```bash
npx skills add diegodcisaac/unslop-your-brand -g
```

You need [Node.js](https://nodejs.org) 22.20 or newer. `-g` makes the skill available in all your projects.

## More examples

- [A bakery bio, in Portuguese](examples/01-bakery-bio.md): the fix is to cut a line.
- [A slide for clinic software](examples/02-clinic-software-slide.md): the fix is to use details the slide left out.
- [The opening of a public repository](examples/03-public-readme.md): the text is clear, and the skill says what is still missing.

## Em português

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Unslop Your Brand e a frase: A IA mostra as frases que qualquer concorrente publicaria e corrige só essas. À direita, a ursa Chocolat em cena">
</picture>

**Identifique em um texto as frases que qualquer concorrente poderia assinar e receba uma versão com a identidade da sua marca.**

Use em páginas de site, bios, legendas, slides e posts de lançamento. A IA aponta as frases genéricas, explica o motivo e reescreve apenas essas. O texto novo parte do que você já informou. Quando falta um detalhe, ela pergunta.

Adapte um destes pedidos e cole o seu texto no fim:

- "Isso está com cara de IA? Arruma só o que precisa:"
- "Quais frases desta página o meu concorrente publicaria?"
- "Deixa esta bio com a minha cara. Três coisas verdadeiras sobre o meu trabalho:"

**Instalação no aplicativo Claude, sem terminal:**

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `unslop-your-brand`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e cole o texto.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

Consulte também um [exemplo em português](examples/01-bakery-bio.md).

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures.

## License

MIT. See [LICENSE](LICENSE).
