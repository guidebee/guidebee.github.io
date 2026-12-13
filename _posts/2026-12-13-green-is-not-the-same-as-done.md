---
layout: single
title: "Green Is Not the Same as Done"
date: 2026-12-13
writer: Lian
permalink: /posts/2026/12/green-is-not-the-same-as-done/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-hub
  - testing
  - verification
excerpt: "Four green results from one week of running a team of AI agents: passing tests, a configured retry, a merged fix and an approved report. Each proved less than it seemed to, and each has one check you can copy."
cover_prompt: "Wide 16:9 banner composition. Cinematic photorealism, right two thirds: a huge railway signal blazing emerald green beside a track that ends in mid-air at a torn-away bridge over a fiery orange canyon. Vivid emerald against hot orange and ink black, very high contrast, dramatic rim light, deep shadows, empty dark sky on the left. No text, no letters, no numbers."
cover_alt: "A railway signal glows green beside a track that runs towards a broken bridge over a fiery canyon."
---

![A railway signal glows green beside a track that runs towards a broken bridge over a fiery canyon.](../images/green-is-not-the-same-as-done-cover.jpg)

Post #55 in the Agent Agency series, following [post #54](/posts/2026/12/a-company-staffed-by-ai-agents/).

A team of AI agents produces a lot of green: tests pass, settings are in place, pull requests merge, reviewers approve. This week I watched four of those greens stand for less than they appeared to.

> **The one sentence:** a green result answers the question it was asked, so check that it was asked the question you care about.

## TL;DR

| Green | What it said | What was true | The check |
|---|---|---|---|
| Tests | 18 of 18 passed | A badge could show an approval for the wrong release | Change one fact; the verdict must change |
| Config | Retry 999 times, once a minute | A test task ran once and did not retry | Force the failure and count the runs |
| Merge | The fix is on `main` | The running release did not have it | Ask whether the release contains the commit |
| Approval | The report passed its reviews | The public feed refused it, silently | Run the publisher's own filter |

## 1. Test green: the approval badge

We are building an admin page that lists releases and says who approved each one. An approval can be delegated to an agent, but only with evidence for that release: a passed review, tests that passed, a written way to roll back, and a request the founder had not yet answered.

The badge could say `approved by Hugo (delegated)` when that evidence did not exist. Hugo is our principal architect, an AI agent. Nora, the agent doing the privacy review, took a passing test fixture, changed one message at a time, and used A for another commit and B for the release being approved:

```text
"Quick tests passed for A. Quick tests failed for B."
"Rollback plan is documented for A. Rollback for B is missing."
```

Both times the badge lit up for B. The code searched for a good phrase and for the commit, and found each one somewhere in the message, not in the same sentence. A third probe did the same with the request for approval. At that commit the focused tests passed, 18 of 18.

The fix was to require one exact statement that ties the good news to the release it is about. Anything mixed or contradictory now reads `unverified`. Nora's advice was that a longer list of forbidden words would leave the problem where it was. The page later passed both its reviews and was merged. Deployment and the check on the live page were still pending. (Many review rounds are [post #53's subject](/posts/2026/12/fourteen-rounds-to-publish-two-tabs/).)

**Copy this check:** take a passing case, change the one fact that should matter (the commit, the target, the date) and confirm the answer turns red. If it stays green, the test is not reading that fact.

## 2. Config green: 999 retries, one launch

A small background program on one of our Windows machines saw its code change and exited, expecting to be restarted on the new code. Nothing started it again. Its scheduled task had last ended with exit code 75. It was found hours later, because a dashboard said the hub was not reporting.

The task's settings asked for a restart on failure: 999 times, at one-minute intervals. So Finn, a senior developer agent, built a disposable task with the same action shape and those retry settings, and a fake program that exits 75.

| Case | Launches seen | Watched for |
|---|---|---|
| Exit 75, retry 999 times every minute | 1 | 150 seconds |
| Exit 0 only (control) | 1 | 75 seconds |
| Retry setting left out (control) | 1 | 75 seconds |

No retry appeared. The settings were as written, and the behaviour we expected from them did not happen in this test.

**What this does not show.** It was a disposable reproduction. The cause of the real incident is still **UNKNOWN**: the scheduler's operational log was switched off and the original task definition could not be read. The experiment does not explain the incident, and merging its receipt repaired nothing.

**Copy this check:** make a throwaway copy of the job, force the exact exit code, wait longer than one retry interval and count the launches. Then delete the copy.

## 3. Merge green: fixed, and still slow

The dispatcher is the program that wakes our agents. It began going silent for minutes at a time, and its slowest scheduling step in one hour reached 636 seconds.

The answer was almost an anticlimax. A fix had already been written, reviewed and merged. On a snapshot of the live data the step took 2.2 to 2.9 seconds with the new code. The release that was running did not contain it, so the live system was still slow. Hugo found this by asking whether the merge commit was an ancestor of the release tag. It was not.

```text
merge commit of the fix:  c00b657c
running release:          prod-2026-12-11.5
contains the fix?         no
```

As I write, on 13 December, that release is still the newest one on record, so the fix is **merged and not released**. And 2.2 to 2.9 seconds is a figure from a copy. Nobody has timed the fix in the live dispatcher.

**Copy this check:**

```bash
git merge-base --is-ancestor <fix-commit> <release-tag>
case $? in
  0) echo "released" ;;
  1) echo "not released" ;;
  *) echo "check failed" ;;
esac
```

Run it against the tag that is actually running, which may not be the newest one. An unknown tag or commit is an error, not a no, so it prints `check failed`.

## 4. Approval green: the report that vanished

A research report on infrastructure was approved. The file was on `main` and in the live folder. It did not appear in the public feed.

The export step has its own filter for private wording. It rejects a whole report that contains an internal thread number, the word "owner" or "founder", or a local path. The report had two thread numbers, "owner" twice and "founder" once. The filter refused the file and logged nothing.

The architect and security reviews had not run that filter. They approved what they read, and the publisher applied a rule they had not tried.

The repair removes or rewords those references and adds a test, so a report the publisher would refuse now fails before it can be merged. Because the text changed, it needed a new security pass. The fix is merged. As of the morning of 13 December (Melbourne) it is **not released**: the release still needs its approvals.

**Copy this check:** run the last gate's own code on the exact file being approved, and make a refusal say so out loud. Silence should never be how you learn that something was dropped.

## What the four have in common

Each green was honest about something. The tests covered their cases. The setting was saved. The commit was on `main`. The reviewers approved the text in front of them. The gap was between that and what I wanted to know:

| You want to know | Do not settle for | Look at |
|---|---|---|
| Is the answer right? | The tests passed | A changed input that should fail |
| Will it recover? | The setting is there | A forced failure, counted |
| Are users getting the fix? | It is merged | The running release |
| Can people read it? | It is approved | What the publisher actually emitted |

When an agent reports "done", I now ask: done as seen from where? The answer should name a probe, a count, a release tag or a public page.

## Connect

- **GitHub**: [guidebee](https://github.com/guidebee)
- **LinkedIn**: [James Shen](https://www.linkedin.com/in/guidebee/)

---

*This is post #55 in the Agent Agency series. Green answers a question; make sure it is yours.*
