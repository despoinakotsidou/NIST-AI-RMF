# 02 · GOVERN: who is accountable, and what are our rules?

## The idea
GOVERN is the foundation. It sets the culture, policies, roles and oversight that make the other three functions possible. It applies across the whole organisation, not to one system only.

## Why a company cares
Without clear ownership, AI risks fall between teams. Regulators, customers and auditors will all ask the same question: *who is responsible?*

## What DespiTech did

| Area (NIST category) | DespiTech's action | Evidence |
|---|---|---|
| **GOVERN 1:** policies and processes | Approved a one-page AI policy covering what AI may be used for, review rules and incident reporting | [`worked-example/ai-policy-onepager.md`](../worked-example/ai-policy-onepager.md) |
| **GOVERN 2:** accountability | Named an owner for every AI system and an executive sponsor (table below) | RACI table below |
| **GOVERN 3:** diverse teams | German, English and Greek native speakers review the assistant's answers | Test plan, language-parity test |
| **GOVERN 4:** risk-aware culture | Short AI-risk training for support and product teams; a blame-free way to report problems | Policy, section 5 |
| **GOVERN 5:** engaging stakeholders | A "this answer was wrong" button and a quarterly customer feedback review | Policy, section 6 |
| **GOVERN 6:** third parties | Vendor checklist before using any external model: data-processing agreement, no training on DespiTech data, incident-notice clause, version pinning | Risk register R6 |

## Who is accountable? (RACI)
R = does the work · A = accountable · C = consulted · I = informed

| Activity | CTO | AI Gov. Lead | Head of Support | DPO | Security | QA |
|---|---|---|---|---|---|---|
| Approve AI policy | A | R | C | C | C | I |
| Maintain AI inventory | I | A/R | R | C | C | I |
| Risk assessment | I | A | R | C | C | C |
| Privacy review (DPIA) | I | C | C | A/R | C | I |
| Security testing | I | C | I | I | A/R | C |
| Test plan and metrics | I | C | C | I | C | A/R |
| Go-live decision | A | R | R | C | C | C |

## Questions to ask in your own company
- Do we know every AI system we use, including tools teams adopted on their own?
- Is there one named person accountable for each system?
- Can anyone report a problem without fear of blame?

**Previous:** [01](01-company-and-use-case.md) · **Next:** [03 · MAP](03-map.md)
