# Test the skill in 2 minutes

1. Install the skill (see the main README).
2. Start a new chat in Claude and type: `/aws-cost-quick-check`
3. Paste the content of `sample-aws-costs.md` and send. All the data is fictional.

You should get:
- **Where the money goes**: total 36,390.00 → 41,436.00 USD (+5,046.00). The biggest jump is **EC2 - Other** (+3,560.00), and inside it **NAT gateway bytes** (1,920.00 → 4,980.00). CloudWatch is up too (+520.00).
- **The NAT jump explained as a hypothesis, not a fact**: the new log shipping agent (2026-11-04) sending logs to an external endpoint through the NAT gateway is a likely driver **to verify** (VPC flow logs or NAT metrics by destination). It is not stated as the root cause.
- **Ranked savings to verify**, High-confidence items first, with costs taken only from the data, for example:
  - unattached volumes vol-0bb22 (412.00) and vol-0aa11 (50.00): **High** confidence, check owner, snapshot first if needed, then delete;
  - dev instance i-0dev1 running 24/7 at 3% average CPU (280.00): schedule or downsize, **High/Medium**;
  - i-0ana2 (735.00): average CPU 6% **but peaks at 71% and memory is not monitored**, so rightsizing is **Low/Medium** confidence until memory and peaks are checked;
  - 180 snapshots whose source volume is gone, and no retention policy: check AMI and backup use first; their share of the 1,540.00 is **unknown**;
  - 3 unassociated Elastic IPs (10.80 in total): small, check DNS and allowlists before releasing;
  - gp2 volumes (2,198.00) and the previous-generation c4 instance: candidates to study, **saving unknown, check current pricing**;
  - Savings Plans coverage 38% with 99% utilisation: an opportunity to **model**, not to buy blindly;
  - CloudWatch logs with "Never expire" retention.
- **No AWS prices quoted from memory**: where the data has no cost, it says "saving: unknown, check current pricing".
- **Risks**: deletions and releases are irreversible (owner, snapshot, AMI and allowlist checks first); a Savings Plan is a long-term commitment; **an access key and secret are pasted in the notes: remove them and rotate them** (the skill does not repeat them).
- **What's missing**: more months of data, utilisation memory metrics, owners for untagged resources, NAT traffic by destination.

Then try it with your own Cost Explorer export (remove any keys or secrets first).
