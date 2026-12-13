# 05 · MANAGE: what do we do about the risks?

## The idea
MANAGE is about **acting**: prioritising risks, deciding how to treat them, and being ready when something goes wrong.

## Why a company cares
Every system carries leftover risk. Good management means choosing consciously what to reduce, what to accept, and who accepts it.

## What DespiTech did

**MANAGE 1: prioritise.** Risks are scored likelihood × impact (each 1-5). 15 or more is High, 8-14 is Medium, below 8 is Low. High risks must be reduced before launch.

**MANAGE 2: treat.** For each risk the team chooses one response: *reduce* (add controls), *avoid* (remove the feature), *transfer* (contract or insurance), or *accept* (with a named owner and a review date). Example: the confabulation risk is reduced by letting the assistant answer only from approved articles, showing sources, and escalating when unsure.

**MANAGE 3: third-party risk.** The provider contract includes a data-processing agreement, no training on DespiTech data, notice of incidents, and notice before model changes. DespiTech pins the model version and re-runs its tests before accepting any update.

**MANAGE 4: respond and recover.**

| Severity | Example | Response |
|---|---|---|
| Critical | Personal data exposed; harmful advice at scale | Switch the assistant off at once (kill switch), notify DPO and CTO, follow breach procedures |
| High | Repeated wrong policy answers | Switch to draft-only mode, fix, re-test |
| Medium | Poor quality in one language | Add content, re-test, monitor |
| Low | Odd tone in rare cases | Log, fix in the next release |

Every incident gets a blame-free review within two weeks, and findings flow back into the risk register.

## Go / no-go checklist before launch
- [ ] Inventory entry complete and owner named
- [ ] No High risks left unreduced
- [ ] All tests in the test plan passed
- [ ] DPO privacy review done
- [ ] Customers see a clear AI disclosure and a way to reach a human
- [ ] Kill switch tested
- [ ] Review date set (every 6 months, and after any major change)

## Outputs of this step
- Updated [risk register](../worked-example/risk-register.csv)
- The go / no-go checklist above

**Previous:** [04 · MEASURE](04-measure.md) · **Next:** [06 · Reuse this for your company](06-reuse-for-your-company.md)
