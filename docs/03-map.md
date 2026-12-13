# 03 · MAP: what is this system, and what could go wrong?

## The idea
MAP builds the context. Before you can measure or manage risk you must understand the system's purpose, its users, its limits and who it could affect, including people who never touch it.

## Why a company cares
Most AI incidents come from using a system in a context nobody thought about. Mapping makes those contexts visible early, when fixing them is cheap.

## What DespiTech did

**MAP 1: context.** Purpose: answer support questions faster. Users: customers (public chat) and support agents (draft tool). Relevant rules: GDPR for personal data, and transparency duties under the EU AI Act (confirm with legal). 
*Out-of-scope uses*, written down on purpose: legal or contract advice, refund decisions, any use outside support.

**MAP 2: categorising the system.** Generative question-answering, low autonomy (drafts for review, answers only from approved articles). Risk level: **medium** because customers see it directly and personal data is involved.

**MAP 3: benefits and costs.**
| Benefit | Cost or risk |
|---|---|
| Faster first reply, 24/7 | Wrong answers can mislead customers |
| Less repetitive work for agents | Agents may over-trust drafts |
| Consistent wording | Provider fees and dependency |

**MAP 4: third-party components.** One external language-model provider, plus the DespiTech help-centre content. Both are listed as dependencies in the inventory.

**MAP 5: impacts on people.**
- A customer given a wrong refund policy may lose money or trust.
- Customers writing in Greek or German could get worse answers than English-speaking ones.
- Personal data typed into the chat could leak through logs.

## Outputs of this step
1. [AI system inventory](../worked-example/ai-system-inventory.csv)
2. The *first draft* of the [risk register](../worked-example/risk-register.csv)

## Questions to ask in your own company
- Who could be harmed that we have not thought about?
- What would be a misuse of this system, and have we said so in writing?
- Which parts of it do we not control?

**Previous:** [02 · GOVERN](02-govern.md) · **Next:** [04 · MEASURE](04-measure.md)
