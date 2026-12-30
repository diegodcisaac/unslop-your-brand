<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Unslop Your Brand e a frase: A IA identifica as frases genéricas do texto e reescreve apenas essas. À direita, a ursa Chocolat em cena">
</picture>

# unslop-your-brand

**Identifique em um texto as frases que qualquer concorrente poderia assinar e receba uma versão com a identidade da sua marca.**

[English version](README.en.md)

> **Sobre o idioma.** As instruções da skill estão em inglês. Ela funciona em português do Brasil e em inglês e responde no idioma do texto.

A unslop-your-brand é uma skill: um pacote de instruções que orienta um agente de IA na execução de um método.

Use em páginas de site, bios, legendas, slides e posts de lançamento. A IA aponta as frases genéricas, explica o motivo e reescreve apenas essas. O texto novo parte do que você já informou. Quando falta um detalhe, ela pergunta.

## Exemplo

A empresa e o slide são fictícios. O original está em inglês.

**O slide**

> Revolucionando o futuro das finanças da saúde com soluções inovadoras, baseadas em IA.

**O detalhe que o usuário informou:** é um software de faturamento feito apenas para clínicas médicas.

**A nova frase**

> Software de faturamento feito apenas para clínicas médicas.

**A próxima pergunta:** o que a clínica precisava fazer à mão, antes, a cada pagamento de um plano de saúde?

Leia o [exemplo completo](examples/02-clinic-software-slide.md) (em inglês).

## Como usar

Adapte um destes pedidos e cole o seu texto no fim:

- "Isso está com cara de IA? Arruma só o que precisa:"
- "Quais frases desta página o meu concorrente publicaria?"
- "Deixa esta bio com a minha cara. Três coisas verdadeiras sobre o meu trabalho:"

Detalhes verdadeiros ajudam mais do que instruções. Informe para quem é o produto, como ele funciona ou o que os clientes dizem.

## Entregas

![Chocolat, uma ursa marrom com uma flor branca junto à orelha, ergue um bilhete curto. As tiras que ela cortou estão no chão](assets/chocolat-cena.jpg)

1. Quantas frases falham, e por quê.
2. Uma nova versão de cada uma, ou a recomendação de cortar.
3. O texto completo, pronto para usar.
4. Uma pergunta cuja resposta melhoraria o texto.

Se o texto já estiver bom, a skill informa e para.

## Limites

- **Números, clientes, resultados e comparações vêm apenas de você.** A skill não inventa fatos.
- **A definição do posicionamento está fora do escopo.** Se ele ainda estiver em aberto, a skill informa.
- **Textos legais e obrigatórios não são alterados.**

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `unslop-your-brand`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e cole o texto.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code, no Codex, no Cursor e em outros agentes, com terminal

```bash
npx skills add diegodcisaac/unslop-your-brand -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Mais exemplos

Os três arquivos são apresentados em inglês. O texto da padaria e a resposta da skill estão em português.

- [A bio de uma padaria, em português](examples/01-bakery-bio.md): a correção é cortar uma frase.
- [Um slide de software para clínicas](examples/02-clinic-software-slide.md): a correção é usar os detalhes que o slide omitiu.
- [A abertura de um repositório público](examples/03-public-readme.md): o texto é claro, e a skill indica o que ainda falta.

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
