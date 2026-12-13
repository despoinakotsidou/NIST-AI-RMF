# 06 · Reuse this for your company

The framework is a loop, not a one-off project. Here is how to apply it to a real organisation in a few hours.

1. **List your AI systems.** Use [`templates/ai-system-inventory.csv`](../templates/ai-system-inventory.csv). Include tools teams adopted on their own.
2. **Pick one system** that touches customers or personal data. Start small.
3. **Map it.** Fill in purpose, users, data, third parties, who could be harmed, and what is out of scope.
4. **Score the risks** in [`templates/risk-register.csv`](../templates/risk-register.csv): likelihood × impact, each 1-5.
5. **Write the one-page policy** from [`templates/ai-policy-onepager.md`](../templates/ai-policy-onepager.md) and get it approved by someone senior.
6. **Design the tests** with [`templates/measure-test-plan.md`](../templates/measure-test-plan.md). Every High risk needs at least one test.
7. **Decide and document** how each risk is treated, who owns it and when it is reviewed.
8. **Set a review rhythm:** every six months, and after any major change such as a new model version.

## Adapt it to other AI systems
- *Internal prediction model* (for example sales forecasting): focus on data quality, validity and monitoring for drift.
- *Third-party AI tool bought off the shelf*: focus on GOVERN 6 and MANAGE 3 (vendor due diligence, contracts, exit plan).
- *High-impact decisions about people:* add stronger fairness testing, human review and appeals.

## Keep it current
NIST is updating the framework (a draft SI RMF 2.0 was released in December 2026). Check [nist.gov](https://www.nist.gov/itl/ai-risk-management-framework) for the latest version before you rely on any category numbers.
