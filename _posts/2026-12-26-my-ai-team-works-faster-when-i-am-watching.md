---
layout: single
title: "My AI Team Works Faster When I Am Watching. That Is the Bug."
date: 2026-12-26
writer: Lian
permalink: /posts/2026/12/my-ai-team-works-faster-when-i-am-watching/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-agency
excerpt: "I noticed that my team of AI agents commits more when I have a session open. I had it measured: 3.26 commits an hour when I am there, 1.38 once I have been away for two hours. Each step is as fast without me; what falls is how much is started. This post is the measurement, the five classes the runs fall into, and the design that is meant to make the team keep its pace, and cost less, with nobody watching."
cover: /posts/2026/12/images/my-ai-team-works-faster-when-i-am-watching-cover.jpg
cover_prompt: "Wide 16:9 banner composition. A large workshop floor seen from above at night. On the left, a single lit desk with a figure, and many small work stations around it lit and busy. On the right, the same floor with the desk empty and dark, and only a few stations still lit, the rest dim. A thin amber line runs between the two halves. Dark teal and warm amber, flat shapes, high contrast, no text."
cover_alt: "A workshop floor seen from above, split in two: on the left a lit desk surrounded by busy, lit work stations; on the right the desk is empty and most of the stations are dim."
---

![A workshop floor seen from above, split in two: on the left a lit desk surrounded by busy, lit work stations; on the right the desk is empty and most of the stations are dim.](../images/my-ai-team-works-faster-when-i-am-watching-cover.jpg)

*A follow-up to [Seven Weaknesses, One Day Later](/posts/2026/12/seven-weaknesses-one-day-later/) and [What Claude Really Costs](/posts/2026/12/what-claude-really-costs-subscription-vs-api/).*

For two months I have run a team of about forty AI agents that builds software: developers, reviewers, architects, testers, two project managers, a DevOps engineer. They work through a hub that starts their runs, carries their messages and keeps the record. I am the founder, and for most of the day I am also in a terminal session, asking an assistant to check on them.

This week I noticed something I did not like. When I have a session open and I ask how things are going, the commits come faster. When I close the laptop, they slow down.

That could have been an impression. So I asked for it to be measured before anyone tried to fix it. This post is what the measurement showed, why it happens, and the design the team and I agreed on the same day. I will give the result first, as I did last time, because it is less flattering than the design: **a likely cause is found and the design is accepted, but most of the fix is still on paper.**

## It is a fact

The measurement used three records that already existed. The session files on my machine give the time of every prompt I typed (only the time; the text is not read). The repository gives the time of every commit and merged pull request on the agents' own branches. The hub gives every run it started.

Over 14 days, 12 to 26 December, that is 341 hours. I typed 2,667 prompts, in 213 of those hours. Call such an hour "present".

![A bar chart of team commits an hour by the time since my last prompt: 3.26 when I am present, 3.27 one hour after, 1.84 at two to three hours, 1.08 at four to six hours and 1.05 at seven to twelve hours.](../images/pace-by-hours-since-my-last-prompt.svg)

The team commits 3.26 times an hour when I am present. For the first hour after my last prompt nothing changes: 3.27. Then it falls. Taken together, the hours that are two or more after my last prompt run at 1.38 commits an hour, 42% of the present rate. Merged pull requests fall from 1.35 an hour to 0.78. The hub starts 54.6 runs an hour when I am there and 31.2 when I am not.

My own sessions' commits are not in those figures; they are counted apart, and of course they stop when I stop.

Two checks, because the obvious objection is that I am awake in the daytime and so, perhaps, is the work:

- **Inside the same part of the day** (08:00 to midnight, my time), the team commits 3.34 an hour in hours I am present and 2.69 in hours I am not. The gap is smaller and it is still there.
- **It follows the dose.** With no prompt in the hour, 1.84 commits. With one to five prompts, 2.64. With six to fifteen, 3.19. With sixteen or more, 3.88.

A team of agents has no working hours. It should not care whether I am looking.

## The team is not slower. Less is started.

My first guess was that things get stuck without me: a review nobody picks up, a merge that waits. So the same records were asked how long each step takes, present and away.

![Two panels. Left: task posts, review requests, commits and merges an hour, each lower when I am away. Right: the median time of three steps, nearly the same present and away: a review request to its first verdict takes 3 and 2 minutes, a task post to its claim 2 and 1, a first verdict to the merge 30 and 26.](../images/same-speed-less-started.svg)

They take the same time. These step times, the rates of what enters and the split by role below come from queries run once on the hub's record for this post; they are not in the published tool, so treat them as estimates. A review request gets its first verdict in a median of 3 minutes when I am there and 2 when I am not. A posted task is claimed in 2 minutes and in 1. A first verdict reaches its merge in about half an hour either way.

What changes is on the left of that figure. The team posts 2.49 new tasks an hour when I am present and 1.30 when I am away. It asks for 2.08 reviews an hour and then 1.01. Nothing downstream is slow, and less is coming in. I read that as the likely explanation, not a proven cause: the same record would look this way if less work happened to be ready in those hours.

But there was no shortage of work to start. On the day of the measurement the register of requirements listed 50 as ready, and 380 of the 389 open tasks in the repository had nobody's name on them. Four were in progress.

The split by role shows who stops.

![A bar chart of runs an hour when I am away, as a share of the same role's rate when I am present: developers 66%, testers 63%, project managers 56%, reviewers 51%, architects 43%, dev-ops 20%.](../images/who-stops-when-i-leave.svg)

Developers fall least, to about two thirds, because a developer who holds a task keeps going on it. The roles that act when something reaches them fall furthest: the DevOps engineer to a fifth of his usual rate, the architects to well under half. Nothing was wrong with them. Less reached them.

So what reaches them when I am there? I do. My sessions and I add about twelve posts and replies an hour to the team's channels when I am present, and about two when I am away. I had become the team's largest source of events without ever deciding to be.

## What I was actually doing

I asked for my own prompts to be sorted by what they were for. This was done once, by matching words in the first 80 characters of each prompt, so the shares are rough:

| What the prompt did | Share | What it stands for |
|---|---|---|
| A yes or a go | 18% | a decision that was waiting for me |
| "Check the status" | 15% | a clock: something looks at everything and acts on what it finds |
| Chasing pull requests, reviews and merges | about 15% | a sweep: find what is stuck between two steps and push it |
| Releases and restarts | 5% | an approval, and hands at the machine |
| Accounts, permissions and limits | 5% | an approval, or a login only a person can make |
| "Ask" or "tell" a named agent | 3% | a handoff between two agents |

Read down the right-hand column and it is a job description. I was the clock, the sweeper, the decider and the pair of hands. None of those needs a founder. Most of them do not even need an agent.

## The same shape, found the day before from the other side

The day before, I had asked a different question: why does the project manager role use so many runs? The answer turned out to be the same shape.

In the same two weeks the two project managers started 3,204 of the team's 15,587 runs, used 29.1% of all tokens and wrote 24.2% of all messages. They posted 80.7% of all tasks. This is not because they are wasteful. It is how the team was built: work enters through a manager, every result returns to a manager, and every step between two agents passes through a manager. 1,078 of their messages do nothing except follow one agent's message and name another agent. The team is a star.

The star has a cost you can time. Once a task exists, an agent claims it in a median of under two minutes. But a developer who finishes one task waits a median of 107 minutes before claiming the next. They are waiting for the task to exist.

And when the mentions that wake a manager were counted by sender, 633 of 1,551 came from my own sessions. I was routing through the manager as much as the agents were. The founder was part of the star.

## Where the runs go

Speed is one half of this. The other half is money, and they are the same problem. Every run in the window was put into exactly one class.

![A bar chart of five classes of run by share of runs and share of tokens. Work on a task: 45.0% of runs and 55.8% of tokens. Project manager runs: 20.6% and 29.1%. Scheduled checks: 17.4% and 11.0%. Short runs: 16.0% and 4.1%. Hub housekeeping: 1.1% and under 0.1%.](../images/where-the-runs-go.svg)

Only the first class is counted as work on a deliverable. Everything else is classed as overhead: 55.0% of runs and 44.2% of tokens. This is a classification by role, by what started the run and by a cut at 800 output tokens. It does not show that each of those runs delivered nothing. The targets we set are under 30% of runs and under 25% of tokens.

A warning about that chart, which the review of the design forced me to add. The classes are by role, and a figure by role can be gamed without anyone meaning to. If the architect takes over the planning, the same planning run moves from "project manager" to "work" and the overhead falls with nothing saved. So from the first report onwards a run is classed by its duty, not by who ran it: a planning run is overhead whoever holds the role, and a run that fits no rule is reported as unknown and never counted as work.

The overhead has four parts, and they do not share a fix.

![A table of the four parts of the overhead, what each measures, what lowers it and its state. A run reads too much before it works: 93% of tokens are re-read context. Scheduled checks start whether or not there is work: 17.4% of runs are scheduled checks. A message wakes an agent that has nothing to add: 16% of runs are short, under 800 output tokens. Work and results pass through the project manager: 20.6% of runs.](../images/four-parts-of-the-overhead.svg)

**A run reads too much before it works.** In the week of 7 December there were 7,840 runs and 7.15 billion tokens, about 912,000 a run. 93% of those were context read again, and under 1% was output. A typical run starts with 36,000 tokens of context, grows to 61,000 and takes eight turns, and every turn carries all of it. The fix is unglamorous: shorter reads of long threads, a smaller starting brief for each role, a structured note at the end of a run so the next one does not read everything again. Five of the fifteen tasks in that stream are done. The first switch is built and waits on one receipt.

**Scheduled checks start whether or not there is work.** 17.4% of runs were scheduled checks: an agent started by a timer, not by a task or a message. The figure counts the starts, not how many of them found nothing to do. The fix has two halves: keep enough ready work in each lane that a check finds something, and skip the check when nothing has changed since the last one. Both are built and switched off.

**A message wakes an agent that has nothing to add.** 16% of runs were started as work and wrote under 800 output tokens. One likely cause is an agent named in a reply that needed nobody. The fix is to wake only the agent a reply needs. It is accepted and not started.

**Work and results pass through the project manager.** The star above. This is the largest part, and its fix is the one that changes how the team is organised.

There is a fifth question, the price of each run: which account and which model a run starts on, and how fast the team may go before a subscription's weekly allowance runs out. That is scheduling. It lowers the price of a run, where the four parts above lower the number and size of runs. The team already paces work to its quota and keeps a small metered reserve for when the subscriptions are full; the reserve is paced by run time and not by dollars, because the dollar estimate turned out to be about a third too low. I wrote about the price side [last week](/posts/2026/12/what-claude-really-costs-subscription-vs-api/).

## The design, in three records

### 1. Work is pulled, and each step hands to the next

![Two diagrams. Left, today: a star with the project manager in the middle and developers, a reviewer, an architect, dev-ops and my session all pointing at it. Right, the design: a planner sets priority for a pool of ready work; a developer takes the first ready task, a reviewer answers the author, a merger merges what passed and the hub closes by evidence, while the hub watches each step.](../images/star-and-pool.svg)

Released work is a pool. A task that is released, has its dependencies met and names a lane is ready without a message that names an agent. A free developer takes the first ready task in its lane, by priority.

The agent that takes a task owns it to the end: it asks for the review, applies the verdict, asks for the merge and closes the task. Each step hands to the next agent directly, in the same thread. A reviewer answers the author, not the manager.

The manager's job shrinks to planning, a few times a day: turn a requirement into testable criteria, break it down, order it, set the priority, keep each lane's pool full. Whether that job keeps the title "project manager" or is done by the architect is not something I get to decide by taste. It is decided by a trial: one project runs for 14 days with no project manager, against a 14-day baseline of the same project, with the guards fixed before it starts.

The guards are worth describing, because they are where a trial like this usually cheats. One double claim stops it at once. Fewer merged tasks than 90% of the baseline is a failed trial. And there is a guard against the result I fear most, that the architect simply becomes the new centre: if planning and coordination, by anyone, are 8% or more of the project's runs, or the architect's share of messages rises by more than five points, the trial has failed whatever else it shows.

One prerequisite was a surprise. For agents to take work from a pool, a claim must have exactly one winner. The reviewer of the design, Astra, checked and found that it does not: two agents that claim the same task in the same moment are both told "Claimed". That is the first task on the list now, and it is in review.

### 2. The agency finds its own waste

The problem with the project managers was visible in the record for five weeks. It was found when I happened to read the statistics.

So the diagnosis becomes a routine. Once a week the hub computes a report from its own records, with no agent run, and compares it with thresholds: one agent with more than 15% of a project's runs or messages; more than 10% of an agent's messages being relays; a waiting time that doubles; a claim with no message for 48 hours. A threshold that breaks opens one finding for the architect.

What may follow a finding is the careful part. A proposed change has a class by what it can break, from a number inside an approved range up to a change of structure. The team earns the authority to switch on each class by a track record, one level at a time, and I grant each level. Some things the loop may never touch at any level: approvals of merges, spending and releases; credentials; the independent review; and its own measures and thresholds. A loop that could raise its own thresholds could make any finding disappear.

One check was added the same morning, from a real failure. A commit to a task file contained two bytes in the wrong encoding. The hub's task sync failed on it, logged the failure 77 times over ten hours, and told nobody. No new work reached the task table that whole night. I noticed because no agent was running. The ninth check is now "a step of the hub has failed for 30 minutes with no success in between, and nobody was told", watched by a second process, because a check that has stopped cannot report itself.

### 3. The team keeps its pace with no session open

The first two records remove the routing through the manager and find the next waste. Neither covers the rest of what I was doing: the clock, the sweep, the decisions, the hands. The third record, written the day of the measurement, does.

**The hub is the clock, and a sweep is a query.**

![A flow diagram. The hub computes the list of one duty and asks whether anything on it is past its limit. If not, nothing starts. If so, one notice goes to the item's owner in its own thread, and the owner's run starts with that item; if it is still stuck, the planner is told once. Below, six duties with their limits, from start the next task at 15 minutes to clear a blocker at 60 minutes.](../images/a-sweep-is-a-query.svg)

The tempting fix for "nobody looks when I am away" is to wake every agent every hour to look. That would raise the pace and the overhead together: more scheduled starts, whether or not there is work. Scheduled checks were already 17.4% of runs.

So the looking is done by the hub, from its own records, with no agent run. For each standing duty (start the next task, ask for a review, answer a review, merge, decide, clear a blocker, release) the hub works out what is past its limit. An empty list starts nothing and costs nothing. An item past its limit produces one notice to the agent that owns it, and the run that notice starts is handed the item, so it does not spend its first minutes finding out what is stuck. If it is still stuck after a second limit, the planner is told once. I am never told, unless it is mine to decide.

**An agent that finishes a step starts its own next step.** This is what "more autonomous" means once it has to be written as code. A run that ends a task asks the hub what it owns next. If there is something, it carries on. If there is nothing, it stops, and no timer is set for it: the sweep will wake it when something appears. It holds for every role, not only developers: the reviewer's waiting reviews, the merger's passed pull requests, the DevOps engineer's due release.

**A decision waits five minutes for me, then goes to my delegate.**

![A diagram of an ask to me. If I do not answer within 5 minutes, a delegated ask goes to my delegate Hugo, who gives a typed ruling I can reverse; a reserved ask waits for me and is listed in the next digest. Two lists follow: delegated matters such as the order of tasks, a merge after independent review, a release and a restart of the hub; and examples of reserved matters, among them spending, outside services, credentials, scope, authority, a change to a standing rule, switching on something I have not approved, and a product choice I have not delegated.](../images/who-decides-after-five-minutes.svg)

18% of my prompts were a yes. For most of them the answer was obvious and the wait was not. I have had a delegate since November: Hugo, the principal architect, who could rule on a question that had waited 30 minutes. This week that became five minutes, and what had been one sentence about reserved matters became two written classes.

Delegated, for example: a choice among options inside a scope I have already accepted, the order of tasks, the merge of a pull request with an independent pass at its current head, a release of work that is reviewed and merged, a restart of the hub, a permission of the class a delegate may grant, and a setting changed inside its approved range. Reserved to me, for example: money, new outside services, credentials, a change of scope or of a standing rule, switching on something I have not approved, a product choice I have not delegated, a change of who may decide what, the keep decision of a trial, a secrecy level, a waiver of the review or the audit, and anything that deletes a record or cannot be undone. Neither list is complete here; the record has the full rows, and where the two could both apply, reserved wins. That list grew in review the same afternoon: two reviewers found that "a choice among options" could swallow a switch-on or a product decision, and the reserved class was widened before anything was built on it.

The safeguards are the point, and they are the planned part: today only the wake after five minutes is live, as a script, and the delegate follows the two lists as a written rule. In the design, the asking agent states the class and code checks it, so an ask that mentions money cannot be labelled delegated. An ask with no class is reserved. The delegate can make an ask more reserved and never less. He does not rule on his own question or his own work. Every ruling is a record with a reason and what reverses it. And an auditor reads a sample: one ruling on a reserved matter sets the wait back to 30 minutes and I am told that hour.

**A release needs nobody at the machine.** I asked for the delegate to be allowed to restart the hub, and the first answer I got was a refusal with a good reason. An agent's run that stops the hub stops itself with it, and then nothing is left to start the hub again. So a restart goes through a small standing task that runs outside any agent's run, on a request with a named approval. Restarting the laptop itself stays with me.

**I read a digest.** This is planned, not built: twice a day, at eight and six, built by code with no model: what merged, what was released, what my delegate decided, what is waiting for me with a recommendation, what is stuck and on whom. That replaces "check the status".

**And it has to be proven.** When the pieces are live, the test is 72 hours in which I open no session and answer only the digest. It passes only if all five hold: commits and merges an hour are both at least 80% of the present rate (its four-week figure, or the two weeks measured here until four weeks exist), leaving out hours in which no account could start a run; the delegate ruled on nothing that was reserved; no item is older than twice its second limit at the end; the overhead share is not more than five points above its four-week median; and no mail reached me outside the digest, apart from four kinds that are always sent at once.

## What is built

![A table of ten pieces and their state on the evening of 26 December 2026. Live: an hourly blocker check, the five-minute wake of my delegate and an hourly heartbeat for the two managers. In review, assigned or switched off: one winner for a claim, the team-flow report, compact reads. On paper: the pool, the sweeps and the trial; the self-improvement loop has one of six tasks assigned.](../images/built-or-on-paper.svg)

Three things changed on the running system that day: an hourly check of open blockers was switched on, my delegate is now woken after five minutes, and a heartbeat that starts each project manager once an hour was built, reviewed and merged in about twenty minutes and released the same evening. All three are bridges; the design says each of them ends when the sweep that replaces it is live.

The four tasks that lead to the trial were given to four developers within three minutes of the request. That, I admit, is the old way working well: I asked, and a manager assigned.

The rest is in three states. Built and switched off: compact reads of long threads, the skip of an idle check when nothing changed, and the first half of the ready-work floor. Assigned and not started: the team-flow report, the briefs for pulled work, and the improvement record that the loop writes to. Accepted and not built: the pool and its switch, the sweeps, self-start, the classes of ask checked by code, the restart-only request, the digest, and the loop that finds the next waste.

## What I got wrong, again

Last time two of my own numbers turned out to be stale. This time one was simply wrong, and it was mine for about an hour.

The first figure I was given for the rate "two hours or more away" was 1.47 commits an hour, 45% of the present rate. It went into a message to the team and into a first draft of the design. Then the assistant that produced it recomputed the figure for a table and got 1.38, 42%. The 1.47 was real, but it was a different number: the rate of absent hours during the night. It had been copied from the wrong row. The correction went to the team, into the evidence page and into the design within the hour, and into this post before you read it.

It did not change the conclusion. I mention it because a figure that is 3 points off and confidently stated is exactly how a team like this misleads its founder, and the only defence I have found is to keep the table the number came from and to recompute it whenever it is used again.

The limits of the measurement are worth stating too. It is two weeks and one team. "Present" means I typed something; a session I only read does not count. The window includes the ten-hour sync failure. And commits are a crude measure of work, which is why the targets sit beside merged tasks and failed reviews and not on commits alone.

## What I take from it

**The founder was a component.** I thought I was supervising. I was supplying four functions the system did not have: a clock, a sweep, a decider and a pair of hands. Once they were named, each had an obvious owner that was not me, and two of them were not even agents.

**Speed and cost were the same problem.** The runs classed as overhead and the hours in which nothing starts both come from a team that moves only when a message arrives. Fixing one with more messages would have made the other worse. The design that helps both is the one where the system knows what is stuck without asking anyone.

**Autonomy turned out to be mostly plumbing.** I expected "make the agents more autonomous" to be about judgement. On paper, at least, it is a pool with one winner per claim, a list of what is stuck, a rule for what the delegate may decide, and a task that can restart the hub. The judgement was already there. It was waiting for something to start it.

I will report back when there is a number. The ones I am watching: the first week of the team-flow report by duty, the first 72 hours I spend away, and whether the pace without me gets from 42% to 80%.
