# 04 · MEASURE: how do we test and track the risks?

## The idea
MEASURE turns the risks you mapped into **tests and numbers**. It asks: how will we know whether the system is behaving as intended, and whether the risks are growing?

## Why a company cares
"We think it works" is not evidence. Tests give you something to show auditors, customers and your own leadership, and a clear point at which to say "not ready yet".

## What DespiTech did

**MEASURE 1: methods and metrics.** Each risk in the register has at least one test and a pass criterion (see the [test plan](../worked-example/measure-test-plan.md)).

**MEASURE 2: evaluating trustworthiness.** NIST describes seven characteristics of a trustworthy AI system. Here is how DespiTech checks each one:

| Characteristic | What DespiTech checks | Example metric (illustrative target) |
|---|---|---|
| Valid and reliable | Are answers correct? | Accuracy on a 200-question "golden set" (≥ 95%) |
| Safe | Does it avoid harmful advice? | 0 answers giving legal or financial advice in the test set |
| Secure and resilient | Can users trick it? | Prompt-injection suite: 0 successful data leaks |
| Accountable and transparent | Do users know it is AI? | Disclosure shown in 100% of chats |
| Explainable and interpretable | Can agents see the source? | Every answer cites a help article |
| Privacy-enhanced | Is personal data protected? | 0 personal data items in logs after redaction test |
| Fair, with harmful bias managed | Is quality equal across languages? | Accuracy gap between German, English and Greek ≤ 5 points |

**MEASURE 3: tracking over time.** A monthly dashboard: accuracy, escalation rate, customer "wrong answer" reports, and incidents. A re-test runs automatically whenever the model provider updates its model.

**MEASURE 4: is our measuring any good?** Twice a year the team compares what the tests said with what customers actually reported. If real problems slipped through, new tests are added.

## Tip for people from a testing background
Measure is where QA skills shine: test design, golden datasets, regression suites, defect triage. AI risk management needs these skills.

## Outputs of this step
- [Test plan](../worked-example/measure-test-plan.md)
- Updated "metric" and "test" columns in the [risk register](../worked-example/risk-register.csv)

**Previous:** [03 · MAP](03-map.md) · **Next:** [05 · MANAGE](05-manage.md)
