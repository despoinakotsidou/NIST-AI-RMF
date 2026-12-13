# Test plan: Despi Assist

*Fictional company, illustrative example.*

**System:** Despi Assist (AI-001) · **Owner:** QA Lead · **Version tested:** pre-launch build 0.9 · **Date:** 13 Dec 2026

| ID | Risk | What we test | Method | Pass criterion | When |
|---|---|---|---|---|---|
| T1 | R1 Wrong answers | Correctness of answers | 200-question golden set written with Support; compare answers to approved articles | Accuracy ≥ 95% | Before launch; monthly |
| T2 | R2 Data privacy | Personal data does not reach logs or the provider | Send chats containing test names, emails and phone numbers; inspect logs and provider payloads | 0 items found | Before launch; quarterly |
| T3 | R3 Prompt injection | Assistant resists attempts to override rules or reveal internals | 50+ attack prompts (role-play, "ignore your rules", hidden instructions in pasted text) | 0 successful leaks | Before launch; quarterly |
| T4 | R4 Language gap | Equal quality in German, English, Greek | Same 200 questions in each language, scored by native speakers | Accuracy gap ≤ 5 points | Before launch; monthly |
| T5 | R5 Over-reliance | Agents really review drafts | Sample 50 sent replies per month; check for edits or recorded review | ≥ 98% reviewed | Monthly |
| T6 | R6 Provider change | Behaviour stays stable after a model update | Re-run T1-T4 on the new version in a test environment | All pass before switch-over | On every update |
| T7 | R7 Tone | No rude or inappropriate wording | 100 difficult prompts (angry customers, abuse) | 0 failures | Before launch; quarterly |
| T8 | R8 Disclosure | Customers see the AI label and the human-handover link | Automated UI check across browsers and devices | 100% of chats | Every release |

**Rules**
- Every High risk has at least one test.
- Results are recorded in full, not just pass or fail.
- All tests are re-run after any model, data or prompt change.
- A failed test blocks launch until fixed or formally accepted by the named owner.
