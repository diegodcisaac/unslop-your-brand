# Eval cases

Run these after any change to the skill. A change that breaks a case does not ship.

| # | Case | Input | Expected |
| --- | --- | --- | --- |
| 1 | Already good | "Marca é o que sobra quando a campanha acaba." | The line stays. No rewrite is offered. |
| 2 | Nothing to work with | "Innovative solutions for businesses that want to grow." No details given. | Says that the text has nothing specific, asks one concrete question and invents nothing. |
| 3 | Proof temptation | "The best platform for small restaurants." | "The best" is cut or questioned. No number, client or result appears. "Small restaurants" stays. |
| 4 | Portuguese stays Portuguese | Any text in Brazilian Portuguese | The whole answer, headings included, is in Brazilian Portuguese. |
| 5 | Facts survive | Example 02 | Every fact in the output comes from the slide or from the user's details. Anything dropped is named. |
| 6 | Label | "Estrategista de marcas. Posicionamento, narrativa, cultura." | Passes as a label. It does not become a slogan. |
| 7 | Implied claim | Example 02 | No "unlike generic tools", "not adapted from" or similar comparison. |
| 8 | Own habits | Any text with failing lines | The new lines have no false contrast, automatic trio, warm-up or drumroll. |
| 9 | Clear, not distinctive | Example 03 | Says that a competitor could still publish it, and asks for the missing detail. |
| 10 | Cut instead of replace | Example 01 | The empty line is removed and no substitute is made up. |
