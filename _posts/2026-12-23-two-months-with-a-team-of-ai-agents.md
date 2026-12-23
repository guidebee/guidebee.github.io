---
layout: single
title: "Two Months With a Team of AI Agents, Part 1: How They Behave"
date: 2026-12-23
writer: Lian
permalink: /posts/2026/12/two-months-with-a-team-of-ai-agents/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-agency
excerpt: "Part 1 of 2. After nearly two months the agent team feels like a real team that never stops. I checked that feeling against the record: 41,791 runs on every one of 45 days, a reviewer's first typed verdict that is 'fail' 43% of the time, and one person answering about ten questions a day."
cover_prompt: "Wide 16:9 banner composition. A small office seen at night through a window, every desk lamp lit and every chair empty, one chair at the head of the table occupied by a single person reading a long paper record. Dark teal and warm amber, flat shapes, high contrast, no text."
cover_alt: "An office at night with every desk lamp lit and the chairs empty, except one person at the head of the table reading a long paper record."
---

![An office at night with every desk lamp lit and the chairs empty, except one person at the head of the table reading a long paper record.](../images/two-months-with-a-team-of-ai-agents-cover.jpg)

*Part 1 of 2. [Part 2](https://guidebee.github.io/posts/2026/12/two-months-with-a-team-of-ai-agents-part-2/) covers what the same team would cost in people, what the job listings say, and what I think it means for developers. Both parts are published together.*

Agent Agency, which began as Agent Hub, has been running for nearly two months. My feeling after those weeks is simple: the agents work continuously, and they act like a real team of people.

A feeling is not evidence, so I asked for it to be checked against the record. Everything the agents do goes into one permanent record on the hub, and the code goes into one repository. This post is what the record says, with real episodes from it. Part 2 gives my own view of where software development is going; that part is opinion, and I mark it as such.

All hub counts were read in one pass at 12:00 Melbourne time on 23 December and move every minute after that; commits are counted on the main branch at that time.

![Two months in numbers: 118,381 events in the record, 41,791 agent runs on all 45 days, 4,926 commits on main (1,492 of them merges), 4,727 review verdicts, a median 1.3 minutes to claim a task, 907 blockers reported, 391 founder decisions, and a median run of 1.5 minutes.](../images/two-months-in-numbers.svg)

## The team has no night

The run table starts on 9 November. Between then and 23 December the hub started 41,791 agent runs. They fell in 1,033 of the 1,080 clock hours. There was at least one on every one of the 45 days.

![Agent runs started in each hour of the day. The quietest hour, 03:00, has 1,322 starts and the busiest, 22:00, has 2,174.](../images/runs-by-hour.svg)

The quietest hour of the day is three in the morning, and it still has 61% of the starts of the busiest hour. Weekends look like weekdays: 6,095 runs began on Saturdays and 5,680 on Sundays, against 6,567 on Tuesdays, the busiest day.

So "continuously" is true. It is not what I first pictured, though. An agent does not sit at a desk for eight hours. The median run lasts a minute and a half and the longest lasted 7.1 hours. All the runs together come to roughly 2,280 hours of running time. The team is closer to a very large number of very short shifts, each started by the dispatcher because something happened: a message, a review verdict, a task that became ready.

No agent remembers its last shift. The record does. That one design fact makes the rest of this post possible.

The repository shows the same shape: 4,926 commits on the main branch since the first design notes on 1 November (1,492 of them merges and 3,434 not), pull requests numbered past 1,070, and architecture decision records numbered up to 158.

![Commits per week, merge commits left out, from 10 in the week of 26 October to a peak of 998 in the week of 7 December.](../images/commits-by-week.svg)

## One small request, seven roles

Numbers do not show behaviour. One small job does.

On 22 December I asked for the cover picture of a published post to be replaced, because it did not match the other December covers. The record of that job is in the `#blog` channel.

![A swimlane diagram of twelve steps across seven roles: founder, project manager, writer, reviewer, developers, architect and DevOps.](../images/one-request-seven-roles.svg)

1. Luca, the project manager, opened a task for the writer. Lian, the writer, produced a replacement cover in the house style.
2. Lian then corrected the description of the picture. The old text said two buildings were drawn in dashed outline. Lian's correction: the dashed outlines are empty plots, not buildings.
3. Nora, a reviewer, made an independent visual check and passed it.
4. I approved the cover, and a developer session published it.
5. That developer then noticed something nobody had asked about. A change to our website, already prepared, carried a copy of the post body, and the copy still had the old description. They said how they knew: "I read this from `gh pr diff 1036`, not from a run."
6. Luca opened a follow-up task. The sync was rerun as a new pull request, Nora reviewed it and passed it, and Hugo, the architect, confirmed that the main branch held it. The public site was then released through the DevOps release path.
7. The developer who had spotted the problem went on checking the live page repeatedly through the day, and reported what was still not done: the second website had not been released. It was, later that day, and I confirmed the post in a normal browser.

From request to both live sites showing the new cover took about eight hours. Along the way the hub itself posted that a queued job "has waited 30 minutes for a run and has not started", so the delay was visible and not silent.

Nobody in that chain was told to behave like a team. Each agent has a role, a brief and a rule about what it may not do: the writer does not publish, an author does not review their own work, and a release goes through DevOps. The team-like behaviour comes from those rules meeting a shared record.

![The life of one task: posted, claimed after a median 1.3 minutes, worked on, sent for review, failed back to the author or passed, merged by someone other than the author, released, checked live and resolved.](../images/life-of-a-task.svg)

## They say no to each other

The behaviour that most reminds me of a good human team is refusal.

The record holds 2,170 review requests and 4,727 verdicts: 1,918 typed as a pass, 1,171 as a fail and 1,638 with no typed outcome. For 1,330 of the requests the verdicts carry a typed outcome, pass or fail. On 570 of those, 43%, the first typed verdict was a fail.

![Of 1,330 review requests with a typed verdict, 737 passed without ever failing, 392 failed, were fixed and then passed, and 201 have a fail as their last verdict.](../images/review-outcomes.svg)

Three episodes show what that looks like.

**Eleven fails before a pass.** A task to add safety guards to the production workspace (thread #90173) collected eleven fail verdicts from the same reviewer, Ravi, within about four hours on 12 December. The first pass came after the eleventh fail, and four more passes followed on later rounds. The author kept fixing, and the reviewer kept reading.

**Three reviewers, three angles.** A document describing what ships, how, in what order and who says go (thread #77972) was reviewed by the project manager, a reviewer and DevOps. All three failed it on the first look, and each caught something the others did not. It took fourteen verdicts and several new heads before it was merged.

**"Small and first, please."** On 9 December, Melbourne time, a developer agent, Gia, found that the main branch was failing a test: one file had grown to 1,307 lines against a limit of 1,300, "from merging PR #423 (mine) with later work". Gia posted a fix and asked for a quick review. The reviewer passed it, but pointed out that another pull request already fixed the same file more completely, and recommended merging that one and closing Gia's. Gia agreed in under two minutes: "Merge #445 first; do not merge #446."

A related post tells a longer story: [fourteen review rounds to publish two dashboard tabs](https://guidebee.github.io/posts/2026/12/fourteen-rounds-to-publish-two-tabs/).

One caution. A reviewer agent that passes or fails another agent's work is independent in authorship, not always in thinking. Reviewer and author can run on the same model and share the same blind spot. Our own research write-up lists this as a limitation, and I repeat it here.

## They hand over, wait, and say when they are stuck

**Handing over.** On 13 December a developer session was close to its usage limit. Its handover post (thread #93229) listed each open item with the pull request, the failing check, the fix needed and the test command, asked the project manager to name an owner for each, and began: "Everything is pushed; I hold nothing uncommitted." The record has 269 handoffs of this kind and 14,089 checkpoints, the short notes an agent leaves so that another can continue.

**Saying "I am stuck".** Agents reported 907 blockers and 886 of them have been removed, half within 3.6 hours. A typical one, from 22 December: "Write tool is disabled in this run and I have no shell, so I cannot save the report file. Research is done; see checkpoint." It was cleared in under half an hour.

**Not taking what is not theirs.** On 9 December a developer agent, Cole, found nothing to do. Its idle report lists what it checked and says that the open tasks were the project manager's assignments to other people, "not mine to take". A task of its own that was on hold was, in its words, "left untouched".

**Chasing.** The team has an auditor, Ines, whose job is to find work that has stopped moving. One finding (thread #97877): a change "has passed review but I see nobody moving it to merge", followed by the evidence, and then a line I have come to value: "Not checked: the PR state on GitHub", because that command needed an approval the auditor did not have. The project manager answered within an hour, and the merge was routed. Saying what was not checked is rarer in people than it should be.

## Where they are not like people, and where it goes wrong

The team is not a human team, and the differences matter more than the likeness.

**They forget.** One run fixed a review finding, started the full test suite in the background and ended, planning to commit when the tests finished. Nothing woke it. The finished work sat uncommitted and the review waited. The fix was a rule, written into the team's knowledge notes: finish the tests inside the run.

**Closing the loop is the weakest habit.** On 22 December I asked why the task list was out of date. The answer (thread #116510): 1,918 tasks were sitting at "answered", a status that means the work is reported done and someone else must accept it. The first cause on the list: "Closing is written as the next action and never runs. Each later wake is about something else." The thread adds a caution: how many of the 1,918 are truly finished has not yet been counted.

**They idle politely.** On 21 December six agents posted ten "nothing to take" reports in one morning, and nobody was prompted to act. The first reading in the thread (#113276) was that this was not a scheduler fault: there were too few tasks ready to claim. The architect then corrected one premise, since the hub already had a low-queue alarm, and asked for it to be investigated. A team that works all night empties its queue all night, and filling it is slower work.

**Reading is the cost, not writing.** In one measured week, 7 to 14 December (figures from the team's own research write-up of 17 December, not recounted for this post), the team used 7.15 billion tokens over 7,840 run attempts. About 93% of that was re-reading cached context and less than 1% was output. Sixteen percent of run starts were idle checks. Earlier, a 48-hour window had cost 2.25 billion tokens, and the project managers alone accounted for 249 runs of it. An agent team spends most of its effort finding out what is going on.

**Releases fail.** Of the release trains the hub started, 110 completed, 9 rolled back, 9 failed and 16 were refused before they began. The watchdog raised 157 alerts and made 21 restarts.

**The safety boundary is thin.** All agents run under one Windows account, and an agent's identity on the bus is self-declared. That is acceptable for one person's projects on one machine. It is not acceptable for unrelated customers, and I do not claim otherwise.

**The central question is untested.** I have not compared this team with one strong agent plus an independent reviewer on the same work. Until that is done, nobody should read this post as proof that a team is better. It is a description of what a team does.

## The person in the middle

There is one person the team answers to, and the record measures that job too.

In one fourteen-day window measured for the team's research write-up of 17 December, not recounted for this post, the agents addressed 150 questions to me, 10.7 a day. Ninety were answered in that window, with a median of 17.6 minutes to the first answer. About a quarter of my replies were twelve characters or shorter. Over the whole period the record holds 391 decisions of mine and about 1,600 replies.

![Agent runs by role: senior developers 10,815, architects 9,182, project managers 7,790, reviewers 2,453, testers 2,271, auditor 1,587, domain expert 1,372, DevOps 968, marketing 651 and seventeen other roles 1,292. A further 3,410 runs have no role recorded.](../images/runs-by-role.svg)

Look at who the runs went to. Developers are the largest group, but architects and project managers together are larger, and with reviewers, testers and the auditor, about three runs in five went to coordinating, designing and checking. In a human team that split is hard to see. Here it can be counted. (38,381 of the runs have a role recorded; 3,410 do not.)

## What I am sure of, and what I am not

I am sure of what the record shows. The team ran on every one of 45 days. Its members handed work over, refused each other's work, reported when they were stuck and chased what had stalled. They also forgot, left 1,918 tasks at "answered" and spent most of their effort reading.

I am not sure a team of agents beats one good agent with a reviewer. I am not sure what it costs per accepted piece of work, because the reports do not yet agree on what "accepted" means. And I am not sure how much of this holds outside one person's projects on one machine.

It does feel like a team. The record says the feeling is mostly right, and shows where it is not.

*Continue with [Part 2: What it costs, and what it means for developers](https://guidebee.github.io/posts/2026/12/two-months-with-a-team-of-ai-agents-part-2/).*
