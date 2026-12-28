# Incident postmortem: the 30-minute checklist (no AI needed)

The same method as the skill, done by hand. Do it within 5 working days, while memories and logs are fresh.

## 1. Gather the evidence (5 min)
- [ ] Incident channel or chat export, alert history, deploy/change log, dashboards, ticket.
- [ ] Write down the **time zone** of every source.

## 2. Summary and impact (5 min)
- [ ] 5 lines: what happened, impact, detection, mitigation, status.
- [ ] Impact table: symptoms, services/regions, start, end, duration, scale, SLO/error budget used, data loss.
- [ ] Don't know a number? Write **unknown**. Never estimate silently.

## 3. Timeline (5 min)
- [ ] One line per event: time (zone) · what happened · source.
- [ ] Mark start of impact, detection, escalation, mitigation, resolution.
- [ ] Compute time to detect / mitigate / resolve only from real timestamps.
- [ ] Two sources disagree? Keep both and flag it.

## 4. Contributing factors (5 min)
- [ ] Trigger → why it caused impact → why detection took that long → why recovery took that long.
- [ ] Mark each one **Confirmed** (with evidence) or **Hypothesis** (and how to check).
- [ ] Blameless: describe conditions, not culprits. "Human error" is never the answer: what made the error easy?

## 5. What went well / where we got lucky (2 min)

## 6. Actions (5 min)
- [ ] Verb first, testable, linked to a factor.
- [ ] Type: prevent · detect · mitigate · process.
- [ ] For each action, **how we'll know it worked**: a check that proves the fix (e.g. replay the failure in test and confirm the right person gets paged before the same impact builds up).
- [ ] Owner and due date agreed in the review. Unknown? Write **?** and get it assigned.
- [ ] No "be more careful".

## 7. Before you publish (3 min)
- [ ] Remove any secrets or tokens pasted in logs, and rotate them.
- [ ] List what's still unknown.
- [ ] Review with the people who were there.

---
Part of [everyday-skills](../README.md) by Mohamed Ben Lakhoua · [Metafive.ai](https://www.metafive.ai)
