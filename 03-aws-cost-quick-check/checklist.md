# AWS cost quick check: the 30-minute checklist (no AI needed)

The same method as the skill, done by hand in the AWS console. You end with a list of savings **to verify**, not changes to apply blindly.

## 1. Get the data (5 min)
- [ ] Cost Explorer: last 3 full months, monthly, grouped by **service**, then by **usage type** for the top lines. Export CSV.
- [ ] Note the currency, accounts and regions covered.
- [ ] Savings Plans / Reserved Instances: coverage and utilisation reports, if you use them.

## 2. Where the money goes (5 min)
- [ ] Top 5 cost lines and their share of the total.
- [ ] Biggest month-over-month changes. For each one, find the usage type that drives it. Can't see the driver? Write **unknown** and group differently.

## 3. Look for the usual suspects (10 min)
- [ ] EBS volumes in state **available** (not attached).
- [ ] Elastic IPs not associated with anything.
- [ ] Old snapshots, especially those whose source volume is gone.
- [ ] Instances, databases, load balancers, NAT gateways with little or no traffic or CPU.
- [ ] Low utilisation or previous-generation types (check memory and peaks too, not just average CPU).
- [ ] Dev/test resources running 24/7.
- [ ] Data transfer lines: NAT gateway, inter-AZ, inter-region, internet egress.
- [ ] Storage and logs with no lifecycle or retention rule.

## 4. Rank (5 min)
- [ ] For each finding: evidence, cost **from your data**, confidence (high / medium / low), how to verify, safe next step.
- [ ] Never guess a price. No cost in the data? Write **unknown** and check current AWS pricing.

## 5. Before you act (5 min)
- [ ] Deleting volumes or snapshots and releasing IPs cannot be undone: confirm the owner, snapshot first if needed, check AMIs, backup policies, DNS and allowlists.
- [ ] Savings Plans and Reserved Instances are long-term commitments: model them on several months of steady usage first.
- [ ] Rightsizing: test first, keep a rollback.
- [ ] Found an access key or password in an export or script? Remove it and rotate it.

---
Part of [everyday-skills](../README.md) by Mohamed Ben Lakhoua · [Metafive.ai](https://www.metafive.ai)
