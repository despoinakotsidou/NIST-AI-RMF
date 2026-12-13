# 01 · Meet DespiTech and Despi Assist

*DespiTech is fictional. Every detail below is invented for this exercise.*

## The company

- **Who:** a ~180-person SaaS company based in Vienna.
- **Product:** *SiteSure*, a platform that automatically tests websites for quality problems (broken links, accessibility, speed).
- **Customers:** thousands of small and mid-size businesses, mostly in German-, English- and Greek-speaking markets.
- **Problem:** support tickets keep growing, and customers wait too long for answers.

## The AI system: Despi Assist

A generative AI assistant, built on a large language model from an external provider.

| It **does** | It **does not** |
|---|---|
| Answer help questions using only DespiTech's approved help-centre articles | Give legal, financial or contract advice |
| Draft replies that a human agent reviews before sending | Issue refunds or change accounts |
| Work in German, English and Greek | Access customer accounts or billing data |
| Hand over to a human agent on request or when unsure | Make final decisions about customers |

## Why this is a good NIST example

- **Customer-facing:** mistakes are visible and can harm trust.
- **Generative:** it can produce confident but wrong answers (NIST's Generative AI Profile calls this *confabulation*).
- **Third-party model:** DespiTech depends on a supplier it does not control.
- **Personal data:** customers type names, emails and account details into the chat.
- **Multilingual:** quality might differ by language, which is a fairness question.

## Intended benefits (a first look, developed in MAP)

Faster first responses, 24/7 availability, less repetitive work for agents, more consistent answers.

## People involved

| Role | Responsibility in this project |
|---|---|
| CTO | Executive sponsor |
| AI Governance Lead | Owns the framework and the risk register |
| Head of Support | System owner of Despi Assist |
| Data Protection Officer (DPO) | Privacy review |
| Security Lead | Security testing |
| QA Lead | Test plan and measurement |

**Next:** [02 · GOVERN](02-govern.md)
