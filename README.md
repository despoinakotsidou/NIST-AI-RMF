# DespiTech × NIST AI RMF: a starter kit for applying AI risk management in a company

> **Fictional company, real method.** DespiTech is an invented company used to show, step by step, how a business can apply the **NIST AI Risk Management Framework (AI RMF 1.0)** to one real-world type of AI system: a generative AI customer-support assistant. This is an educational portfolio project, not legal advice and not an official NIST product.

Author: **Despoina Kotsidou** · [dkotsidou.com](https://dkotsidou.com)

## What is the NIST AI RMF, in 60 seconds?

NIST's AI Risk Management Framework is a **voluntary** framework that helps organisations manage the risks of AI systems and build trustworthiness into their design, development, use and evaluation. It is organised around four functions:

| Function | The question it answers | Where to see it here |
|---|---|---|
| **GOVERN** | Who is accountable, and what are our rules? | [docs/02-govern.md](docs/02-govern.md) |
| **MAP** | What is this system, who does it affect, what could go wrong? | [docs/03-map.md](docs/03-map.md) |
| **MEASURE** | How do we test and track those risks? | [docs/04-measure.md](docs/04-measure.md) |
| **MANAGE** | What do we do about the risks, and when things go wrong? | [docs/05-manage.md](docs/05-manage.md) |

For generative AI specifically, NIST also published the **Generative AI Profile (NIST AI 600-1, July 2024)**. This kit borrows its risk vocabulary (for example *confabulation*, *data privacy*, *information security*, *human-AI configuration*).

## The scenario

**DespiTech** is a fictional ~180-person SaaS company in Vienna. It wants to launch **Despi Assist**, an LLM-based support assistant that answers customers in German, English and Greek and drafts replies for human agents. See [docs/01-company-and-use-case.md](docs/01-company-and-use-case.md).

## Repository map

```
README.md
docs/                      The explanation, one NIST function at a time
  01-company-and-use-case.md
  02-govern.md  03-map.md  04-measure.md  05-manage.md
  06-reuse-for-your-company.md
templates/                 Blank, reusable starting points
  ai-system-inventory.csv
  risk-register.csv
  ai-policy-onepager.md
  measure-test-plan.md
worked-example/            The same templates, filled in for DespiTech
  ai-system-inventory.csv
  risk-register.csv
  ai-policy-onepager.md
  measure-test-plan.md
```

## How to use it (about 2-3 hours)

1. Read the four function docs (30 min).
2. Copy `/templates` and fill in the inventory for **your** company's AI systems (30 min).
3. Pick one system and complete the risk register (45 min).
4. Write the one-page policy and the test plan (45 min).
5. Agree owners and a review date. A framework only works if someone is accountable for it.

## Status and sources

- Based on **AI RMF 1.0** (January 2023) and **NIST AI 600-1** (July 2024).
- NIST released a **draft update, SI RMF 2.0, on 9 December 2026**, with public comments open until 8 February 2027. The four core functions are retained. The details may change when it is finalised, so always check [nist.gov](https://www.nist.gov/itl/ai-risk-management-framework) for the current version.
- All numbers, thresholds and people in the worked example are **illustrative**.
- Check legal obligations (GDPR, EU AI Act and others) with your own legal and data-protection teams.

## License

MIT, see `LICENSE`.
