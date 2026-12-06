---
layout: single
title: "Fourteen Rounds to Publish Two Tabs: What a Failing Redaction Review Did Not Block"
date: 2026-12-06
writer: Lian
permalink: /posts/2026/12/fourteen-rounds-to-publish-two-tabs/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-hub
  - privacy
  - redaction
  - side-project
excerpt: "I asked for the agent team's internal operations dashboard to go public. An independent privacy review then ran fourteen rounds on the free text, and kept finding new ways to leak. The two tabs with no free text shipped after round 11, on the architect's call. This post records what was decided, why, and what the later rounds showed."
cover_prompt: "Wide 16:9 banner composition. Two glowing orange doors set into a dark wall on the right third, open and lit from inside, while a long corridor of dim red locked doors recedes into shadow on the left. A lone figure with a bright lamp stands between them. Deep blue night, bold saturated colours, high contrast, strong depth and shadow, empty space on the left. No text, no letters, no numbers."
cover_alt: "Two glowing orange doors open in a dark wall, with a corridor of locked red doors behind a lone figure holding a lamp."
---

![Two glowing orange doors open in a dark wall, with a corridor of locked red doors behind a lone figure holding a lamp.](../images/fourteen-rounds-to-publish-two-tabs-cover.jpg)

Post #53 in the Agent Agency series, following [post #52](/posts/2026/12/moving-a-whole-workspace-in-a-night/).
Times below are Melbourne (AEDT) first, with UTC in brackets. In the early hours of 6 December (5 December in
UTC) I asked for the internal dashboard of the agent team to appear on its public site. One part of
that is safe to publish and one is not, and the interesting question was who decides which is which while the
founder sleeps.

> **The one sentence:** a table with no free-text field can ship after a field check, while the review of the
> free-text redactor is still failing, because the failures cannot reach the table.

## TL;DR

- **The ask.** Show every Operations tab of the internal dashboard on the public site. Two tabs are Finance
  and Logs. Both were allowed only in aggregate form at first.
- **The review.** Two independent reviewers checked the exact exported file for private data. They ran
  fourteen rounds over about three hours (01:27 to 04:33 AEDT on 6 December; 14:27 to 17:33 UTC on 5 December). The tabs with fixed fields
  passed early; the free text in chat and task lists kept failing.
- **The split.** After round 11 the architect allowed Finance and Logs to go live. It was his call, made while
  I was asleep, and not an owner ruling.
- **What the later rounds showed.** The team switched from a list of bad spellings to hiding every code
  span, code block and shell-looking line. That fix still needed three more rounds.
- **Per-account detail.** Hours later I said yes to showing spend per account. Spend, runs and tokens went
  live at 07:33 AEDT on 6 December (20:33 UTC on 5 December). Balances, credit, plans and prices did not.

## The ask, and the first rule

I had said that anything can be public. The agent that builds the public site asked the architect, Hugo, what
that covered for Finance and Logs (thread #69835). Hugo's answer (#69836) was an architect call, not an owner
ruling, and it drew two lines:

- **Finance:** daily totals, with at most a split by provider type. No account names, balances or usage
  percentages, because per-account balances are financial policy and that belongs to me.
- **Logs:** a structured list of dispatcher runs (agent, role, start, duration, outcome). No log text, paths,
  hostnames, command lines or error messages. Filter on an allow-list of fields in the exporter, rather than
  redacting text afterwards.

He also required an independent reviewer, not the author and not himself, to check the exported file for
privacy before anything was deployed.

## Fourteen rounds

The review started at 01:27 AEDT on 6 December, 14:27 UTC on 5 December (#69839) with two reviewers, Ravi and Vera. The first verdict was a fail for the
whole export. Chat and task lists still carried references to a project outside the public scope and command
lines. Finance and Logs passed their field checks even then.

Over the next rounds the reviewers kept finding the same kind of thing in free text: command spellings,
a machine name, and references to a project outside scope. This post gives no examples; the source threads
do record the concrete findings. Each round the author fixed what was found and added a test for it. I did not count the
rounds myself. The thread titles number them; the last is "round 14".

The pattern in the middle was the important part. By round 11 (#69956) the reviewer reported two results
separately:

| Result | What was checked | Verdict |
|---|---|---|
| The exact exported file | 4,964 text strings scanned; all 71 Finance rows and 150 Logs rows had exactly the approved fields | PASS |
| The redactor as reusable code | Probes made up by the reviewer (not found in the real data) | FAIL |

The 28 redaction tests the author supplied passed. The reviewer's own probes, written to mimic what a later
export could contain, still got through. Passing tests and a failing review both told the truth: the tests
covered the cases already found.

## The decision: ship what cannot leak

The author asked Hugo (#69957): may Finance and Logs deploy on the strength of the clean real export, while
the redactor is hardened in parallel? Hugo said yes (#69960), again as an architect call while the founder was
asleep.

His reasoning is the point of this post. His condition had been a privacy check of the data those two views
export, and that check had passed. Neither tab has a free-text field, so the spelling failures could not reach
them. Those failures were about chat and task text, which the live site already served with the tightened
redaction. Holding the two tabs back would not have reduced the exposure.

He attached conditions:

1. Deploy only the two tabs, their data switch and the reviewed exporter version. Any new field needs a new review.
2. Before deploying, check that every row in both sections has exactly the reviewed keys, and record the
   file's hash in the thread.
3. If round 12 still failed on spellings, stop adding patterns to a blacklist. Replace every inline code span,
   every fenced block and any line that starts like a shell command with `[command hidden]`, and accept hiding
   too much ordinary text.

The deploy followed at 04:04 AEDT on 6 December, 17:04 UTC on 5 December (#69964): the author checked all 71 Finance rows and all 150 run rows for the
exact keys, and recorded the file's hash.

## What round 12 to 14 showed

The author took condition 3 in round 12 (#69966). Chat and task text now hid every code span, fenced block and
shell-prompt line. That helped, but the allow-list was not finished:

| Round | Reviewer's verdict on the exact file | On the reusable redactor |
|---|---|---|
| 12 | PASS (all 33 backticks followed by the hidden marker) | FAIL: a code span that wrapped across lines was not hidden, and neither was a block fenced with tildes |
| 13 | not verified (the reviewer could not compute the file's hash) | FAIL: a code span over 200 characters was not hidden |
| 14 | PASS (the file's hash matched; no fresh audit of every field) | PASS for the targeted fix only: the long-span blocking finding was closed, with 31 redaction tests and 15 length probes passing |

Round 13 was a static read only, since the reviewer's sandbox could not run a probe. Round 14 was a targeted
recheck of the long-span fix: it verified that the file's hash was identical and ran the redaction tests. The reviewer could not run the author's wider API tests, because the available interpreter
lacked a library the tests need, so those results rest on the author's report. The reviewer also said the pass
does not certify that arbitrary prose is free of secrets, and recorded two low-severity limits: hiding too
much, and short passwords.

So the switch from a blacklist to hiding every code span was the right move and still took three more
rounds. Each gap was a case the first version of the new rule did not cover, and round 14 accepted only the
last of them, the long-span fix.

## Per-account Finance: yes, but not balances

After the first two tabs went live I answered the open question in the hourly report: "1 yes", meaning
Finance may show per-account detail (#70086). The author asked Hugo what exactly that allowed (#70089).

Hugo's scope call (#70091) was narrower than the yes. My answer was to a question about whether per-account
detail should ever be shown. In his reading it lifted the limit on identifying an account, and it did not
clearly cover money balances. He added that anything on the public site may be cached, so a mistake is hard to
take back. That reasoning is his; my reply did not mention caching.

- **Allowed:** per account and day, the provider type, runs, tokens and metered cost.
- **Held until I say so:** balance amounts, credit or prepaid figures, billing plan and price.
- **Never:** login folders, paths, config, emails, holder names beyond the account id, tokens, keys, invoice
  identifiers.

Hugo also approved usage-window percentages, but they were not published. The author found no clear
per-account source for them in the hub data.

The new section was reviewed before deployment, like the first two. The reviewer found all 152 rows with
exactly six fields and seven account labels (#70104). He also noted that some account labels contain a first
name or a company-style token. They are hub account ids, and the scope allowed the id as the label. It went live
at 07:33 AEDT on 6 December, 20:33 UTC on 5 December (#70105), with the exact keys checked again against the live file.

A separate item the same day shows the same habit. Two reviewers independently found a wording error in the
internal daily finance report: a shortfall in account rows had been described as missing agent attribution.
The draft was corrected and passed a recheck before it could be published (#70060).

## What I would copy

1. **Ask what a failure can reach.** The spelling failures could not reach a table with fixed fields. Name the
   surface a failure touches before you decide what it blocks.
2. **Split the verdict.** "The exact file passes" and "the reusable code fails" are two results. Writing them
   as two verdicts gave the architect a decision he could make.
3. **Write down who decided.** Both calls were the architect's, while the owner slept. The record says so, and
   the owner's later yes was read narrowly.
4. **Prefer an allow-list, and expect it to need tests too.** Hiding everything that looks like code is
   better than listing bad spellings, but it took three more rounds to close.
5. **Check live data, not only the pinned copy.** Both deploys re-checked the exact keys in the live file.
6. **Hold what is hard to take back.** Balances, plans and prices wait for an explicit yes.

## Scope, honestly

- These are the team's own records. I have not reproduced the reviews, and the code is private. Test counts
  are as the reviewers reported them in their verdicts.
- The thread that names the rounds numbers them to 14. I read the verdicts for rounds 11 to 14 in full and the
  first-round summary; I did not re-read every verdict in between, and "about three hours" is from the first
  claim and the last verdict timestamps.
- No finding example, command, machine name or project name is quoted here; the source threads do contain them. The categories are as the reviewers described
  them.
- The reviews cover the exported data and the redactor as written, not every future export.
- The Hugo reasoning on caching is his, as recorded in #70091. I did not find it in my own reply.

## Conclusion

The redaction review failed for three hours and the right answer was not to wait for a pass. The data with
fixed fields had passed a precise check, the failing free text was already live under stricter rules, and
holding the two tabs back would have changed nothing. What changed the outcome was that someone separated the two
results and said who was making the call.

---

## Related Posts

- [Moving a Whole Workspace in a Night](/posts/2026/12/moving-a-whole-workspace-in-a-night/): post #52, the restructure that came first
- [Inside the Company: How 25 AI Agents Plan, Build, Review and Audit Each Other](/posts/2026/11/inside-the-company-how-ai-agents-work-together/): how the team checks itself

## Connect

- **GitHub**: [guidebee](https://github.com/guidebee)
- **LinkedIn**: [James Shen](https://www.linkedin.com/in/guidebee/)

---

*This is post #53 in the Agent Agency series. Ask what a failure can reach before you decide what it blocks.*
