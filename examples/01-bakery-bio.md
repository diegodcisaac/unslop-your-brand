# Example 01: a bakery bio, in Portuguese

Run on 2026-12-25 with `SKILL.md` 0.2.0. The bakery and its text are invented for this example.

**What it shows:** sometimes the fix is to cut a line and keep the rest.

## Input

> Padaria do Largo. Pão de fermentação natural desde 1987.
> Fornadas às 6h, às 11h e às 17h.
> Mais do que pães, criamos experiências únicas para toda a família.

## Output

**1 de 3 linhas falha.** As duas primeiras já dizem o que só esta padaria pode dizer.

| Linha | Por que falha | Nova versão |
| --- | --- | --- |
| "Mais do que pães, criamos experiências únicas para toda a família." | Contraste falso, adjetivo vazio e um público que é todo mundo. Sem essas partes, não sobra nada. | Cortar |

**Manter como está:** a primeira linha diz o que é e desde quando. A segunda diz a hora de ir.

**Pronto para usar**

> Padaria do Largo. Pão de fermentação natural desde 1987.
> Fornadas às 6h, às 11h e às 17h.

**Para ir além:** o que o cliente antigo pede sem olhar a vitrine? Essa resposta pode ser a terceira linha.
