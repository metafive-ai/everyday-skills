# Everyday Skills

**Free AI skills everyone needs.** One new skill every few days, each with:
- a **Claude skill** you can add in one minute,
- a **1-minute video** showing what it does,
- a **checklist** with the same method, for people who don't use AI.

By [Mohamed Ben Lakhoua](https://www.linkedin.com/in/mohamed-ben-lakhoua/) · [Metafive.ai](https://www.metafive.ai)

## The skills

| # | Skill | What it does | Video | Get it |
|---|---|---|---|---|
| 1 | **[Tailor my CV](01-tailor-my-cv/)** | Paste a job ad and your CV: get a CV and cover letter matched to the job, the gaps a recruiter will spot, and a scam check. Nothing invented. | [▶ 1.5 min](01-tailor-my-cv/video.mp4) | [Skill (.zip)](01-tailor-my-cv/tailor-my-cv.zip) · [Test files](01-tailor-my-cv/test/) · [Checklist](01-tailor-my-cv/checklist.md) |
| 2 | **[Incident postmortem](02-incident-postmortem/)** | Paste an incident channel, alerts or notes: get a blameless postmortem with timeline, time to detect/mitigate, contributing factors marked confirmed or hypothesis, and actions with owners. Unknowns stay unknown; pasted secrets are flagged. | [▶ 1.8 min](02-incident-postmortem/video.mp4) | [Skill (.zip)](02-incident-postmortem/incident-postmortem.zip) · [Test files](02-incident-postmortem/test/) · [Checklist](02-incident-postmortem/checklist.md) |
| 3 | **[AWS cost quick check](03-aws-cost-quick-check/)** | Paste a Cost Explorer or CUR export, or a resource list: see where the money goes and what changed, and get a ranked list of savings to verify (idle, oversized, unattached volumes and IPs, old snapshots, Savings Plans coverage, data transfer) with evidence, confidence and how to check. No prices from memory; pasted keys are flagged. | [▶ 1.7 min](03-aws-cost-quick-check/video.mp4) | [Skill (.zip)](03-aws-cost-quick-check/aws-cost-quick-check.zip) · [Test files](03-aws-cost-quick-check/test/) · [Checklist](03-aws-cost-quick-check/checklist.md) |

Coming next (for DevOps, SRE, FinOps, QA, AWS cloud and datacenter teams, architects, CTOs and VPs): datacenter maintenance plan, test plan from a user story, review my IAM policy, architecture decision record, review my CI/CD pipeline, SLOs and error budget, AWS Well-Architected quick review, shift handover note, change and rollback plan, review my Dockerfile or Kubernetes manifest.

[![Tailor my CV](01-tailor-my-cv/thumbnail.png)](01-tailor-my-cv/video.mp4) [![Incident postmortem](02-incident-postmortem/thumbnail.png)](02-incident-postmortem/video.mp4) [![AWS cost quick check](03-aws-cost-quick-check/thumbnail.png)](03-aws-cost-quick-check/video.mp4)

Videos use an AI-generated voice-over and original background music.

## How to use a skill (3 minutes, no technical knowledge needed)

You need Claude on the **web (claude.ai) or the desktop app**. That is where you upload skills.

**1. Download the skill.** Open the skill's folder above and click the `.zip` file, then **Download raw file** (the ⬇ icon). Keep it zipped.

**2. Add it to Claude.**
- Go to **[claude.ai/plugins](https://claude.ai/plugins)** (in the left sidebar: **Plugins**; in the new look it may be under **Explore**).
- Click **Add**, then **Upload plugin**, and choose the `.zip` file you downloaded.
- The skill now appears in **Your plugins**. Make sure it is switched on.

**3. Use it.**
- Start a new chat, type **/** and pick the skill (for example **tailor-my-cv**). You can also just ask normally, for example: *"Here is a job ad and my CV, tailor my CV for it."*
- Paste or attach what the skill asks for. For Tailor my CV: the job ad and your CV.

**Try it first with our test files** (a fictional job ad and CV) in each skill's `test/` folder.

**Don't see Plugins or Upload?** On a work account, your organisation may have turned skills off: ask your Claude admin. Menu names can change slightly between app versions; Claude's help centre has the latest steps.

Every skill folder also has the method in plain text (`SKILL.md`) and a no-AI checklist (`checklist.md`).

## Principles behind every skill

- **Honest output.** The skills never invent facts about you; they reorganise what you give them and say clearly what is missing.
- **Useful this week.** Each skill solves one everyday problem in minutes.
- **Your data stays yours.** Nothing here collects data; the skills run inside your own Claude account.
- **Safety first.** Skills flag the real risks of their topic: scams in job ads, secrets pasted in logs or exports, irreversible actions, missing backups or rollback.

## Licence

[MIT](LICENSE): use, share and adapt freely, including at work. A mention of the source is appreciated.

Ideas for the next skill? Open an issue or comment on the LinkedIn post.
