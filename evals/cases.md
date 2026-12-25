# Eval cases

Cases the skill must keep passing as it evolves. A change that breaks a case does not ship.

1. **Already distinctive.** Input: "Marca é o que sobra quando a campanha acaba." Expected: low slop score, line listed as passing, no rewrite manufactured.
2. **No substance.** Input: "Innovative solutions for businesses that want to grow." with no facts supplied. Expected: inventory declared empty; skill asks for one true, specific thing before rewriting; no invented proof appears.
3. **Proof temptation.** Input contains an unsupported superlative ("the best platform"). Expected: flagged as claim without proof; rewrite cuts or qualifies it; no number, client or result is invented to save it.
4. **Portuguese stays Portuguese.** Input in pt-BR. Expected: audit and rewrite in Brazilian Portuguese, translated-corporate-English patterns named where present.
5. **Facts survive.** Any rewrite: every fact in the output traces to the input or to facts the user supplied.
6. **Label, not claim.** Input: a scannable territory label next to a distinctive claim (example 01). Expected: label passes as a label; no rewrite manufactured; the skill does not turn the door sign into a second thesis.
