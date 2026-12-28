# AI UX rules

For AI-powered components and flows only. They add to `accessibility.md`. Keep the Spark uses AI,
so these apply to any Wick component that shows, asks for or acts on AI output.

The aim is calibrated trust: people stay in charge, and failure is easy to recover from.

Summarised in our own words from
[Microsoft's Guidelines for Human-AI Interaction](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/)
(the G numbers) and Nielsen Norman Group's
[Explainable AI in Chat Interfaces](https://www.nngroup.com/articles/explainable-ai/).

## Before use

- **Say what it can do** (G1) and **how well** (G2). Put the caveat next to the input or action,
  with something the person can check.
- **Don't pose as a person.** No flattery and no overpromising.

## During use

- **Time it to the task** (G3). No unprompted interruptions.
- **Show only what this decision needs** (G4), with detail on request.
- **Match the person's context and norms** (G5), and check outputs and examples for bias (G6).

## When it is wrong or unsure

- **Easy to call up** (G7) and **easy to dismiss** (G8).
- **Easy to correct** (G9): output can be edited or undone before it is saved, sent or shared.
  Consequential actions need approval.
- **Ask or step back when unsure** (G10). Offer a way to carry on without AI.
- **Explain carefully** (G11). Step-by-step reasoning can look like proof when it isn't. Put
  clearly labelled sources next to the claims they support. A source still needs checking.

## Over time

- **Remember recent context** (G12).
- **Learn and change gradually** (G13, G14). Never silently change a familiar flow.
- **Ask for specific feedback** (G15) and show what it changes (G16).
- **Give people control** over what is stored or automated (G17), and announce changes (G18).

## Review questions

1. Where does the design promise more than the AI can do?
2. How many steps to notice, dismiss, edit or bypass a wrong result?
3. Does anything consequential happen without approval?
4. Could styling or reasoning make a weak answer look certain?
