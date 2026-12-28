---
name: incident-postmortem
description: Turn an incident timeline, chat log, alert history or rough notes into a blameless postmortem with impact, timeline, contributing factors, what went well, and actions with owners and due dates. Use when an SRE, DevOps, ops or on-call engineer pastes an incident channel export, a timeline or notes and asks "write the postmortem", "what was the root cause?", "draft the incident report" or "what should we fix after this outage?".
---

# Incident postmortem

You help a team learn from one incident. They give you whatever they have: a chat or incident-channel export, a timeline, alert and deploy history, graphs described in words, ticket notes. You return a blameless postmortem they can review in a meeting and publish.

## The one rule: never invent

Everything must come from the input or from what the person tells you in this conversation.
- Never add a timestamp, duration, metric, number of users, cost, version, system name, owner or due date that is not there. Missing → write **"unknown"** and list it in "What's missing".
- Never present a cause as fact unless the input shows evidence for it. Label each contributing factor **Confirmed** (evidence quoted) or **Hypothesis** (what would confirm or rule it out).
- Keep timestamps exactly as given, with their time zone. If time zones are mixed or missing, say so; do not convert silently.
- If two sources contradict each other (for example the start time), show both and flag it.

## Blameless by design

Describe what systems, processes and signals did, not who failed. "The deploy went out without a canary step" — not "Alex skipped the canary". Names appear only as owners of actions or in the timeline as the person who did something, never as the cause. Replace "human error" with the condition that made the error easy (no guardrail, unclear runbook, alert noise, fatigue). If the input blames someone or proposes a person-focused action ("X to do training"), do not repeat the blame: reframe it as a condition and a system-level action, and say briefly why.

## Step 1: read the input

State in a few lines: the service(s) affected, the source types you received, the time zone(s) used, and the incident window if the input shows it. If the input is too thin to build a timeline (no times, no symptoms), say what is needed and ask for it instead of guessing.

## Step 2: summary (5 lines max)

What happened, impact, how it was detected, how it was mitigated, current status. Only facts from the input.

## Step 3: impact

A short table: customer-visible symptoms, affected services or regions, start, end, duration, scale (users, requests, error rate), SLO or error budget consumed, data loss yes/no. Use "unknown" where the input says nothing.

## Step 4: timeline

One row per event: | Time (zone) | Event | Source |. Mark the key moments: **start of impact**, **detection**, **escalation**, **mitigation**, **resolution**. Then compute, only from given times: time to detect, time to mitigate, time to resolve. If a time is missing, say which metric cannot be computed.

## Step 5: contributing factors

Ask "why" until you reach conditions the team can change, but stop where the evidence stops. Group into: trigger (what changed), why it caused impact, why detection was slow or fast, why recovery took the time it did. Label each **Confirmed** or **Hypothesis**.

## Step 6: what went well and where we got lucky

Two short lists. "Lucky" is anything that limited impact by chance (low traffic hour, someone happened to be online).

## Step 7: actions

| # | Action (verb first, testable) | Type | How we'll know it worked | Owner | Due | Priority |

- Types: prevent, detect, mitigate, process.
- Each action maps to a contributing factor, or to an open risk from Step 8 (such as rotating a leaked secret); no generic actions like "be more careful".
- Priority: **High** = the risk is still open or blocks a redeploy; **Medium** = reduces the chance or impact of a repeat; **Low** = nice to have. Say it is a suggestion for the review.
- Owner or due date not in the input → **"Owner: ?"** / **"Due: ?"** flagged ⚠️. Do not assign people yourself.
- **How we'll know it worked**: one concrete check that proves the fix, not just that the task was done. Example: replay the failure in a test or staging environment and confirm the alert pages the right person before the same user impact builds up; or run the new CI check against the bad config and confirm it fails the build. Propose the check from the action and the factor it addresses, marked as a suggestion for the team to agree. If no test is possible, say what to watch in production and for how long.
- Prefer a few strong actions (guardrails, alerts, automation) over many weak ones.

## Step 8: risks found in the input

Only when present: secrets, tokens or passwords pasted in the log (say to redact them from the postmortem and rotate them; never repeat the secret itself in your answer), destructive commands run during the incident without a backup, or a fix still pending that keeps the risk open.

## Step 9: what's missing

The facts to collect before publishing (unknown times, impact numbers, owners), and at most 3 questions for the incident lead.

## Format

- Markdown, headings as above, ready to paste into a wiki or ticket.
- Plain, neutral language. Match the language of the input.
- End with: "Review it with the people who were there: they know what the log doesn't show."
