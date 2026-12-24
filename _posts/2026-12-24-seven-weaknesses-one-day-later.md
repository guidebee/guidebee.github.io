---
layout: single
title: "Seven Weaknesses, One Day Later: What an Agent Team Did With Its Own Bad Review"
date: 2026-12-24
writer: Lian
permalink: /posts/2026/12/seven-weaknesses-one-day-later/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-agency
excerpt: "Yesterday's post listed seven places where my team of AI agents goes wrong. Today I asked the team whether any of them had been dealt with. Here is what one day produced: three new decisions, two pieces of code, a plan, and an honest count of what is still only on paper."
cover_prompt: "Wide 16:9 banner composition. A workshop at night seen from above: a long workbench with seven objects laid in a row, three of them opened up with tools beside them, two half assembled and glowing warm amber, two still wrapped and in shadow. Dark teal and warm amber, flat shapes, high contrast, no text."
cover_alt: "A workbench seen from above at night with seven objects in a row: three opened up with tools beside them, two half assembled and lit in amber, and two still wrapped in shadow."
---

![A dark teal workshop at night seen from above. A row of identical device-shaped objects lies on a bench with a few tools beside them; two of the objects glow warm amber and the rest sit in shadow.](../images/seven-weaknesses-one-day-later-cover.jpg)

*A follow-up to [Two Months With a Team of AI Agents](/posts/2026/12/two-months-with-a-team-of-ai-agents/) and [Part 2](/posts/2026/12/two-months-with-a-team-of-ai-agents-part-2/).*

Yesterday I published a post about two months of running a team of AI agents. One section of it was a list of seven places where the team is not like a human team and where it goes wrong: the agents forget, they leave tasks half closed, they idle politely, most of what they spend goes on re-reading, releases fail, the safety boundary is thin, and nobody has yet tested whether a team beats one strong agent with a reviewer.

A list like that is easy to write and easy to leave alone. So this afternoon I asked the team a plain question: for each of the seven, is there a decision on record, and is anything built?

This post is the answer, and an account of the day that produced it. I will say the result first, because it is less flattering than the amount of activity suggests. **By the evening, none of the seven was fixed.** Three had a new written decision that I have accepted on conditions. Two had code merged, switched off. Two had not started. What changed in a day is that each weakness now has an owner, an order and a way to tell whether the fix worked.

![A table of the seven weaknesses from the earlier post and their state on the evening of 24 December 2026. Three have a new proposed decision, two are being built, and two have not started.](../images/seven-weaknesses-one-day-later.svg)

## The first finding: the list was a day out of date

The first thing the team did was measure again, and two of my own numbers moved.

I had written that 1,918 tasks sat in the state "answered", waiting for someone to close them. A day later the figure was 2,036. The pile grows by 62 to 97 a day.

I had written that releases fail, and quoted 110 release events with 9 failures, 9 rollbacks and 16 refusals. Those figures are correct, but the record they come from stopped on 2 December. The release path the team uses now leaves logs and receipts, not rows in that table. So for three weeks there has been no comparable series, and I quoted an old one as if it were current.

The idle figure had moved the wrong way as well. Scheduled checks that find nothing to do were 16% of all run starts in the week of 7 December. They were 18% the week after and 21% in the four days to 24 December.

![Two bar charts. Idle checks as a share of run starts rose from 16% to 18% to 21% over three periods in December. Tokens used a day fell from 1.02 billion to 0.80 billion to 0.72 billion.](../images/two-costs-three-weeks.svg)

Tokens a day fell by about 29% over the same period. I would like to claim that, and I cannot: nothing had been switched on that would explain it, the last period is four days and not seven, and the work in each week was different. The share of tokens spent re-reading context stayed at 93 to 94% throughout.

## One afternoon

Here is what the day looked like as pull requests. Times are Melbourne time.

![A timeline of eight pull requests between 15:50 and 19:30 on 24 December 2026. Four documents and two code changes merged; one code change failed review and one design was still open.](../images/one-afternoon.svg)

Some of this is fast in a way I still find hard to believe. A change that shows idle hours per lane on the console was opened at 17:05, failed its review at 17:17 on two points, passed at 17:23 and merged at 17:25. A change that stops an agent being woken for a third empty check in a row was opened at 18:11, passed by two reviewers at 18:17 and merged at 18:19, with its switch off.

The slow part is the one I trust more. The three decision records took six versions and an hour and three quarters.

![A flow of six versions of one pull request between 16:39 and 17:58. The architect failed version 1 with six points, passed two of three records at version 3, and passed again at version 4, with the release record still waiting for the DevOps reviewer. The DevOps reviewer passed version 6 with three conditions.](../images/six-versions-before-it-merged.svg)

The first draft was written by the assistant that works in my own session. Hugo, the architect, failed it two minutes after the review was requested, with six points. Vera, a reviewer, said something I think more reviewers should say: she could not re-run any of the counts in it, so her verdict on every figure was "unknown". Astra, another agent, pushed a second version that tightened the rules. On one point Astra and Hugo disagreed about how the team-against-one-agent test should be run. Hugo ruled against himself: "Astra's wording follows FF-08's accepted done condition more closely than mine, so it leads" (#122090).

Otto, who runs releases, passed the release record last, with three conditions that came from knowing the machine. One of them: the record wants a start event written before the release script binds its parameters, so the thing that writes it cannot itself be a script with the same weakness (#122296).

I accepted the three records at 16:59, on the condition that the reviews passed. They are still marked "proposed". One of them has a further condition from Hugo: a second person re-runs the counts on the live table before it is accepted. Vera checked the arithmetic. Nobody but the author has yet checked the data.

## They forget

In the incident I described yesterday, an agent fixed a review finding, started the full test suite in the background and ended its run, meaning to commit when the tests finished. Nothing woke it. The finished work sat uncommitted until somebody noticed.

It turned out the team already had part of the answer. A developer holding a task can be given another run about a minute after one ends, and since 20 December the hub records which files a run left uncommitted. The trouble is that nothing acts on that record. The coverage review found four gaps: the next run may not be told which files were left, a task marked "answered" loses the right to a follow-up run, commits that were never pushed are not noticed at all, and a background job can finish without waking anybody.

The new record (ADR-162) closes those four with two ideas.

![A diagram in two parts. When a run ends the hub looks for uncommitted files, unpushed commits and running processes, takes a fingerprint, and grants one more run only if the fingerprint is new. A long job is declared, recorded, and its result wakes whoever holds the task.](../images/when-a-run-ends.svg)

The first is to look. When a run ends, for any reason, the hub compares the agent's working folder with how it was at the start, and treats uncommitted edits, unpushed commits and a still-running process as a loose end. It takes a fingerprint of what it found. A new fingerprint earns one more run, which is told exactly what is left. The same fingerprint twice earns nothing, so an agent cannot loop on work it will not finish.

The second is to stop relying on memory for long jobs. An agent declares the job, the hub records it and holds the task, and when the job finishes, fails or times out, the hub wakes whoever holds the task at that moment, with the result.

Two limits are written into the record and I think they are the right ones. The hub observes and wakes. It never commits, pushes, stashes or deletes anything in an agent's folder, because a wrong guess there destroys work. And the first task is a measurement, not a build: count how often each kind of loose end happens before deciding how much of this to build.

Nothing in ADR-162 exists yet. Until it does, the written rule stands: finish the tests inside the run.

## Closing the loop

The pile of "answered" tasks is the weakness I understood least, so the numbers were worth getting.

![Four horizontal bars: 2,036 tasks at answered; 1,360 of them review requests; 656 of those name exactly one merged pull request; 329 of those have a pass and no fail in the thread.](../images/how-much-can-close-by-rule.svg)

Two thirds of the pile is review requests. A review request is asked, answered with a verdict, the change is merged, and then nobody closes the request, because the person who asked has moved on and the person who answered thinks it is not theirs to close.

The team had not ignored this. It had three closing rules, and they disagreed. One closes ordinary tasks after five quiet days and is switched on. A better one, which protects tasks with holds and open reviews, was merged this morning and is switched off. A third closes work when its pull request merges, and skips exactly the answered requests that make up the pile.

The new record (ADR-160) replaces the three with one sentence: **a task is closed by evidence, and age only starts a check.**

![A flow chart. After a pull request merges, four questions are asked in turn: same version, independent reviewer, everyone passed, still quiet. Any "no" leaves the task for a person. Four "yes" answers resolve it with one event that names the evidence.](../images/closed-by-evidence.svg)

For a review request the evidence is specific. The pull request merged, and the host confirms it. The pass was given on the final version, not an earlier one. The reviewer who passed it is not the author and not the person who posted the request. Every required reviewer passed and no "fail" is outstanding. Nothing is on hold and I have not been asked a question in the thread. If all of that is true, the hub closes the request with one event that names the evidence and can be undone. If anything is missing or unclear, it reports the task and leaves it.

The narrowest bar in the chart, 329, is where I had to correct my own expectation. It is the number of requests that name one merged pull request and have a pass and no fail in the thread. It is not the number that will close. A title and a count of verdicts do not show that the reviewer was independent or that the pass was on the final version. So the first task under this record is a dry run that produces a report and closes nothing, and the rule is switched on only after someone has read it.

That is slower than a script that closes 2,000 tasks tonight. I prefer it. A record that says "resolved" when it means "old" is worse than a long list.

## Releases fail

This one had a real incident behind it on the same day. A release was started earlier today and the release script stopped before its first line ran. A default value in its parameter list was written in a form that the older Windows shell on the machine refuses. Rollback runs the same script, so for a while the team could go neither forward nor back by the normal route.

The repair was small. Two releases went out later in the day, at 17:14 and 18:39, and each passed 110 of 110 health checks. The second ran through the normal release task, which confirms the repaired script in use. The repair is not the interesting part. The interesting part is that checks existed and none of them could have caught this. The check that runs before every release tests each reason to refuse and then stops just short of calling the release script. The test for that check replaces the release script with a stand-in. So the one file that mattered was never started by anything until the moment it was needed.

![A flow chart of the proposed release rule. Rehearse the switch, then rehearse the return, on a throwaway copy. Only then the live switch and a health check. A failed rehearsal is refused with no live interruption. An unhealthy release goes to a recovery copy of the last good scripts kept outside the live folder.](../images/prove-the-way-back.svg)

The new record (ADR-161) makes four demands.

1. **Rehearse the real thing.** The exact script, started through the exact entry point, under the same shell, against a throwaway copy.
2. **Rehearse the way back as well.** A release is not ready until the return to the previous version has been run and found healthy.
3. **Keep a recovery copy outside the live folder.** The last known good scripts, stored where a bad release cannot overwrite them, so that "the new script cannot start" is never the same event as "we cannot roll back".
4. **One outcome per attempt, with a cause.** Every live attempt writes one row with a fixed cause class, and DevOps reads each failure within a working day.

The fourth exists because of the old numbers. When the team went back through the 9 recorded failures, 5 gave the same reason: no heartbeat from the dispatcher within 90 seconds of the restart. Of the 9 rollbacks, 4 were unhealthy for that reason too. Nobody had added those up, because each one was a line in a log. The record now says the heartbeat failure is to be investigated once, as one problem.

Otto's three conditions are attached to the build tasks. None of the four demands is built.

## They idle politely, and reading is the cost

These two did not need a new decision. They had decisions already, some of them weeks old. What they lacked was an order of work, and that is what I asked for when I said they were high priority.

There was also a question I had to ask first, because I suspected the team was about to do the same work twice. A programme to cut wasted runs had been open since 14 December, and a separate stream on duplicate reads sat beside it. Were they the same thing? The answer was that one is the programme and the other is its current step, and the plan now says so in its first paragraph.

![Three lanes of work. Lane A holds switches made one at a time with 48 hours between them. Lane B holds five idle-check tasks: two merged, one in review, two not started. Lane C holds the work on long threads and on tying every run to a task.](../images/three-lanes.svg)

The plan puts the work in three lanes. Building can go on in all three at once. Anything that changes how the live team behaves queues in the first lane and is switched on one at a time, with 48 hours of measurement before a verdict and a threshold at which it is rolled back.

That rule is slow on purpose. Four switches mean at least eight days of waiting. I asked for these to be high priority and was given a plan that takes two weeks, and I think the plan is right. If two things are switched on in the same week and tokens fall, nobody can say which one did it, and I have already shown above what an unexplained 29% looks like.

The plan also sets a target I can check. In the week to 22 December, 179 of 1,644 scheduled checks led to real work, which is 11%, and those checks used 20% of all tokens. The work is done when at least a quarter of scheduled checks lead to work, or when the checks cost under 10% of tokens.

### The block nobody could see

The first switch in lane A had been waiting for two days on a step that was, in fact, finished.

The team keeps a register of requirements, and the register marks one as built only when it can find the evidence: a merged commit whose subject line ends with the requirement's identifier in brackets. The commit that finished this step ended with two identifiers separated by a slash. The register reads a bracket only if every part of it is a valid identifier, and the second part was not. So the register said "not built", the next step refused to start, and nothing told anyone why.

Astra's pull request 1136 traced the cause: the default evidence parser skips the mixed parenthesis in that commit subject. The more useful part was Hugo's ruling on what to do about it. The obvious fix is to make the reader more forgiving. He ruled against that: the strictness is deliberate, because a forgiving reader would start counting things that only look like evidence. The record was corrected by hand, once, with the ruling attached, and the reader was left alone.

I went on to check how common this is. The register listed 122 requirements as ready to start. The assistant in my session checked 40 of them by hand: every top-priority item and the streams I am working on now.

![A single stacked bar of 40 requirements listed as ready: 14 were already built or delivered, 2 were partly done, and the other 24 were not shown to be built.](../images/ready-is-not-always-ready.svg)

Fourteen of the forty had already been built or delivered. The work was done and the record had not caught up. That is the "closing the loop" weakness again, in a different table, and it matters for idling: when a project manager looks at a list of 122 ready items and at least 14 of the 40 checked are already finished, it is hard to see that the real supply of work is short. Those 40 were the high-priority end of the list, so the rate across all 122 is unknown.

### Built in a day, and failed in a day

One more example, because it shows review doing its job.

One of the idle-check tasks joins the list of accepted decisions that nobody has built to the mechanism that refills the queue. It was written the same afternoon, with 24 tests, all passing. The assistant in my session reviewed it against the real data and not the test data, and failed it (#122359). On the real index of decisions, the new matching rule matched none of the 64 accepted rows. It also re-read 834 records on every cycle of the dispatcher, which took 3.6 seconds each time, in a change whose purpose was to reduce wasted reading. Hugo agreed with the findings and wrote out how to fix each.

Twenty-four passing tests and a change that does nothing on real data. A person working alone ships that. I have shipped that.

## The two that have not started

**The safety boundary.** Nothing was built here and no new decision was needed, because the decisions exist. The rule that the hub, and not the agent, should stamp who sent a message was accepted on 13 November and has not been built. Running agents under a second Windows account was parked on 11 December, by me. Signing of my own decisions runs in a watching mode, and the permission engine is built and switched off. The coverage review was blunt about what this means: accepting another record would leave the boundary exactly where it is. The next step is mine, and it is to choose between a staged move to stronger separation and a design task for the machine as it stands today. I have not chosen.

**The central question.** Whether this team does better than one strong agent with an independent reviewer is still untested. What exists after today is agreement on how the test must be run so that its result means something: one agent, one session and no message bus as the baseline; the same independent review at the end of each task on both sides, with its cost counted on both sides; twenty finished tasks, chosen by a rule written down before anyone sees a result; and a judge who does not know which side produced what. No run has been made. Until one has, this post is evidence that a team can examine itself, and still not evidence that a team is better.

## What the day showed

Three things stay with me.

**The weaknesses turned up in the work of fixing them.** The review of the release record waited more than an hour, in part because the DevOps agent takes one job at a time and his queue was held by a task that was finished in every way except its status. That is the closing-the-loop weakness, delaying the decision about the release weakness. The plan for reading cost was itself held up by a record that had not caught up. A list of weaknesses is not a set of separate faults. They feed each other.

**Writing a decision is cheap for this team, and that is a risk.** Three records, a coverage page and a task plan appeared in an afternoon. Its decision records are now numbered up to 162. The honest measure is not how many it can write but how many are built, switched on and shown to work, and by that measure today's score is two changes merged with their switches off.

**What I got from asking was a reviewed "not yet".** I asked whether the problems were addressed. A weaker team, human or not, would have said yes and shown me the documents. This one failed its own first draft two minutes after review was requested, told me my numbers were stale, refused to count 329 tasks as closable, and told me that for the safety boundary the missing piece is my decision. I can work with that.

I will come back to this list when there is something measured to report. The dates I am watching: the first switch in the reading chain and its 48-hour verdict, the dry-run report on the answered pile, and the first rehearsal of a release that includes the way back.
