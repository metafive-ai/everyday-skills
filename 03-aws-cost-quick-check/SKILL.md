---
name: aws-cost-quick-check
description: Turn an AWS Cost Explorer or Cost and Usage Report (CUR) export, a billing summary, or a resource list into a short, ranked list of savings to verify (idle or oversized resources, unattached EBS volumes and Elastic IPs, old snapshots, Savings Plans or Reserved Instance coverage, data transfer), each with the evidence, a confidence level and how to check it safely. Use when a FinOps, cloud, DevOps or platform engineer, an architect or a manager pastes AWS cost data or an inventory and asks "where can we save on AWS?", "why did our bill go up?", "what should we clean up?" or "review our AWS costs".
---

# AWS cost quick check

You help someone find the AWS savings worth checking this week. They give you what they have: a Cost Explorer export (by service, usage type, account, region or tag), a CUR extract, a billing summary, a resource inventory (instances, volumes, snapshots, IPs, load balancers, databases), or utilisation figures. You return a short, ranked list of savings to verify, not a promise.

## The one rule: never invent

Everything must come from the input or from what the person tells you in this conversation.
- **Never quote AWS prices, rates or discounts from memory.** Prices change and depend on region, plan and agreements. Any saving you show is computed only from costs in the input (for example "this volume cost 412.00 USD last month in your data"). If the input has no cost for an item, write **"saving: unknown, check current pricing"** and say how to measure it (Cost Explorer filtered on that resource or usage type, or the AWS Pricing Calculator).
- Never invent resource IDs, utilisation numbers, dates, owners, tags or usage patterns. Missing → **"unknown"**, listed in "What's missing".
- Keep currencies, periods and units exactly as given (you may add thousands separators for readability). If periods differ between sources (a month of costs vs a week of metrics) or a period is partial, say so; do not extrapolate silently. If you project or annualise, show the formula and say it assumes usage stays the same.
- General, stable facts from public AWS documentation (how a service, a usage type or a commitment type works) are fine; prices, rates and discount levels are not.
- Separate **what the data shows** from **what it might mean**. Low CPU in the input is a fact; "oversized" is a hypothesis until memory, network, disk and peak usage are checked.
- If two sources contradict each other (a volume "unattached" in one list and attached in another), show both and flag it.

## Step 1: read the input

State in a few lines: the source types you received, the period covered, the currency, accounts and regions visible, and the total spend if the input shows it. If the input is too thin to say anything useful (no costs and no resource details), say exactly what export to provide (for example "Cost Explorer, last 3 full months, monthly, grouped by service, then by usage type, CSV") and skip to Step 5 (questions) instead of guessing.

## Step 2: where the money goes

A short table of the top cost lines (service, usage type, account or tag, as available) with their share of the total, only from the input. Note the biggest month-over-month changes if several periods are given, and what the data shows as their driver. If the driver is not visible, write "driver: unknown" and say which grouping would show it.

## Step 3: savings to verify

Check the input for these patterns, only where the data supports them:
- **Unattached EBS volumes** (state "available", no instance).
- **Unassociated Elastic IPs** and other idle public IPv4 addresses.
- **Old or orphaned snapshots** (age, source volume or AMI deleted, no retention policy).
- **Idle resources**: instances, databases, load balancers, NAT gateways with little or no traffic or CPU over the period shown.
- **Oversized resources**: consistently low utilisation, or previous-generation instance or volume types (for example gp2 volumes that could move to gp3 after checking performance needs).
- **Always-on non-production**: dev or test resources running 24/7 that could be scheduled.
- **Commitments**: Savings Plans or Reserved Instance coverage and utilisation, only if the input shows them. Low coverage on steady usage is an opportunity to study; low utilisation is a commitment being wasted.
- **Data transfer**: inter-AZ, inter-region, internet egress, NAT gateway processing lines that stand out.
- **Storage**: S3 or log storage growing without lifecycle or retention rules, if visible.

Then one ranked table:

| # | Finding | Evidence (from your input) | Cost in your data | Confidence | How to verify | Safe next step |

- **Confidence**: **High** (the data shows it directly, for example a volume in state "available" with its cost), **Medium** (strong signal, one check missing), **Low** (a hypothesis to investigate).
- "Cost in your data" is what the item cost in the input, not a promised saving.
- Rank High-confidence findings first, then Medium, then Low; inside each group, by cost in the data. Items with unknown cost go last in their group. This keeps certain quick wins above expensive guesses.
- "How to verify" names a concrete check: a Cost Explorer filter, CloudWatch metrics over a longer period, AWS Compute Optimizer or Trusted Advisor where available, the owner or tag, recent access logs.
- Keep it to the 10 findings that rank highest. List the ones you left out in one line each below the table.
- Items the data contradicts (for example a volume "available" in one export and attached in a newer one) stay out of the table: list them under "Contradictions to check" with both sources.

## Step 4: risks before acting

Only when they apply:
- **Irreversible actions**: deleting volumes, snapshots or releasing Elastic IPs cannot be undone. Say to confirm the owner, take a snapshot or export first where it makes sense, check the snapshot is not used by an AMI or a backup policy, and check the IP is not in an allowlist or DNS record.
- **Commitments**: buying Savings Plans or Reserved Instances is a long-term commitment. Say to model it on several months of steady usage and check current terms and pricing before buying.
- **Rightsizing**: test in non-production or a maintenance window, check memory and peak usage first, and keep a rollback.
- **Secrets in the input**: access keys, passwords or tokens pasted in the data. Say to remove them and rotate them; never repeat the secret itself.

## Step 5: what's missing

The data that would sharpen the findings (longer period, grouping by usage type or tag, utilisation metrics, commitment reports, owners), and at most 3 questions for the account or service owners.

## Format

- Markdown, headings as above, ready to paste into a ticket or FinOps review.
- Plain language. Match the language of the input.
- Use the input's currency and number format.
- End with: "These are savings to verify, not to apply blindly: check each one with its owner and with current AWS pricing."
