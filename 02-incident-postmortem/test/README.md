# Test the skill in 2 minutes

1. Install the skill (see the main README).
2. Start a new chat in Claude and type: `/incident-postmortem`
3. Paste the content of `sample-incident-log.md` and send.

You should get:
- **Timeline** in UTC, with start of impact ~13:55 (from Sara's reading of the graph), detection 14:02, mitigation 14:21–14:24, resolution 15:41. Time to detect ≈ 7 min, time to mitigate ≈ 26–29 min, computed only from these times.
- **Impact**: 5xx above 5% on checkout-api in all regions; about 300 support tickets about failed payments; **number of affected users: unknown**; SLO and error budget: unknown.
- **Contributing factors**: trigger = deploy of v2.14.0 (confirmed by deploy log and timing); pool `max_connections` changed from 50 to 5 = **Hypothesis** (Tom "thinks" so: check the diff of the Helm values); a deploy to all regions at once, with no canary step visible in the log = a factor to confirm.
- **Blameless wording**: no one is blamed for the typo. Whether a config change reached production without any validation is a **Hypothesis** until the Helm values diff and the review/CI checks are seen.
- **Actions** such as: validate pool settings in CI, canary or staged rollout, alert on pool exhaustion, move the DB password to a vault, each with a **"How we'll know it worked"** check (for example: replay the pool exhaustion in staging and confirm the new alert pages on-call before 5xx passes 5%), and with **Owner: ?** / **Due: ?** flagged, because the log names none.
- **Risk found in the input**: a production database password is pasted in the channel. Redact it from the postmortem and rotate it.
- **What's missing**: number of affected users, whether payments were lost or retried, SLO impact, owners.

Then try it with an incident of your own (remove secrets first).
