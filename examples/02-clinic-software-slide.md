# Example 02: a deck slide for clinic software

Run on 2026-12-25 with `SKILL.md` 0.2.0. The company and the slide are invented for this example.

**What it shows:** when the user has true details, the rewrite uses them and adds nothing else.

## Input

> Revolutionizing the future of healthcare finance with innovative, AI-powered solutions.
> Our seamless platform empowers clinics to unlock efficiency, optimize workflows and deliver exceptional experiences, end to end.

Details from the user:

- Billing software built only for medical clinics.
- It reconciles health-plan payments automatically.
- Support answers in Portuguese and is staffed by accountants.

## Output

**2 of 2 lines fail.** Neither says what the product is, and the details you gave me are not on the slide.

| Line | Why it fails | New version |
| --- | --- | --- |
| "Revolutionizing the future of healthcare finance with innovative, AI-powered solutions." | A claim with no proof, and "solutions" hides the product. | Billing software built only for medical clinics. |
| "Our seamless platform empowers clinics to unlock efficiency, optimize workflows and deliver exceptional experiences, end to end." | Borrowed verbs and an automatic trio. No line of work is named. | It reconciles health-plan payments automatically. Support is in Portuguese, from accountants. |

**Cut, please confirm:** "AI-powered". It was on the slide and not in your details. If it is true, tell me what the AI does and I will put it back.

**Ready to use**

> Billing software built only for medical clinics.
> It reconciles health-plan payments automatically. Support is in Portuguese, from accountants.

**To go further:** what did a clinic have to do by hand before, every time a health plan paid?
