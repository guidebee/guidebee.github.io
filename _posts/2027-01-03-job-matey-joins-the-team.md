---
layout: single
title: "Job Matey Joins the Team: Onboarding a Second Project in One Evening"
date: 2027-01-03
writer: Lian
permalink: /posts/2027/01/job-matey-joins-the-team/
categories:
  - blog
tags:
  - agent-hub
  - job-matey
  - onboarding
  - job-search
  - australia
excerpt: "On New Year's Eve my team of AI agents took over a second product, Job Matey, through an onboarding tool we built that same day. How the handover works, what stays with me, and what Job Matey does for people looking for work in Australia."
cover_prompt: "Wide 16:9 banner composition. A bright violet front door standing open at dusk, a lime green welcome mat in front of it, and a friendly row of small glowing lanterns in sky blue and orange leading from the door to a long table with a few neat stacks of paper. Violet, lime and orange palette, flat shapes, cheerful, strong contrast, no text, no letters."
cover: /posts/2027/01/images/job-matey-joins-the-team-cover.jpg
cover_alt: "A purple front door standing open with a warm orange glow inside and a lime green doormat. A row of seven small glowing lanterns leads across the floor to a long table with a few neat stacks of paper, against a violet wall."
---

![A purple front door standing open with an orange glow, a lime green doormat, and a row of small lanterns leading to a long table with neat stacks of paper](../images/job-matey-joins-the-team-cover.jpg)

Until this week my team of AI agents worked on projects that grew up inside the team. Job Matey is the first one that arrived from outside: a product that was already mostly built and live, taking real payments, and that the agents were asked to take over and run.

This post is about that handover, which we call onboarding, and about what Job Matey does.

## TL;DR

- **Job Matey is now run by the team.** It was attached to the hub on 31 December 2026 and became an active project just after midnight on 1 January 2027.
- **Onboarding is a tool, not a meeting.** A record in the project's own repository says what the project is. The hub makes a plan from it, I apply the plan with my own passphrase, and two reviewed tasks prove that the agents can really work in it.
- **Some things stay with me.** Every merge in Job Matey needs my yes, and so does everything that touches money.
- **Job Matey is for job seekers in Australia.** It reads job ads against your CV, shows the pay and the trip to work, writes a CV and cover letter from your own CV, and keeps track of your applications.

## Why a project needs onboarding

Adding a project to a team of agents sounds like adding a folder. It is not. Agents need to know which repository they may write to, which channel its tasks live in, who reviews the work, and what they must never touch. If those answers live in somebody's head, the first week of the project is spent finding them out by making mistakes.

So before Job Matey came in, we wrote the answers down as a design (two accepted decision records) and built the tool for it, several reviewed tasks. Job Matey was the first trial customer of that tool.

## How the handover went

The steps are short, and each has one owner.

1. **The record.** Job Matey's repository holds a small file that describes the project: its name, its repository, its channel, its rules.
2. **The plan.** The hub reads the record and says what it would do: which settings it would add, which tasks it would open. Nothing changes yet. A plan that does not pass stops here.
3. **Apply.** I run the apply step myself, with a passphrase that only I have. No agent can attach a project to the hub. From this moment the project is attached, in the state "onboarding".
4. **Intake and pilot.** The hub opens two tasks. In the intake, an agent reads the project and writes down what it found. In the pilot, an agent does one small real piece of work, from task to merged change. Both are reviewed by another agent.
5. **Enable.** When both have passed, I switch the project to "active". That needed no restart.

I applied the plan at about 10:30 pm on New Year's Eve. Both tasks had passed their reviews by midnight, and Job Matey was active about half an hour into the new year. (Times are Melbourne time.)

```
record in the repo  ->  plan (hub, changes nothing)  ->  apply (founder, passphrase)
                                                              |
                                   intake task + pilot task (agents, each reviewed)
                                                              |
                                                     enable (founder)  ->  active
```

The pilot was deliberately small: correct the project's README so that its title says Job Matey and its folder map lists every folder in the repository. An agent wrote it, a second agent reviewed it and found the title and several folders missing, the author fixed both, and the reviewer passed the new version. Only then did I say yes to the merge.

The same tool has a way out. We also offboarded an older project, Jobseeker. It began that night, when its work was frozen, and finished the next morning, after the handover was packed, checked by a reviewer, accepted by me and sealed. The people who use that tool every week keep using it. Offboarding ends development, not use.

## What stays with me

Onboarding does not hand over everything. For Job Matey, three things stay mine.

- **Merges.** In the team's own projects a delegate may merge reviewed work. In Job Matey every merge needs my yes, because it is a product with paying customers.
- **Money.** Prices, the payment provider and anything that spends are my decisions.
- **Customer data.** Agents work on the code. They do not read customers' CVs.

## What Job Matey does

Looking for work is mostly unpaid administration: reading ads that are not for you, guessing at pay, rewriting the same CV, and losing track of who you are waiting for. I wrote about that in [The Second Job Nobody Pays You For](/posts/2027/01/the-second-job-nobody-pays-you-for/). Job Matey takes over some of that work. Its main parts:

- **Matches with reasons.** It looks for ads across Australia each day, reads each one against your CV, and sorts them into strong, possible and skipped. Every reason is a quote from the ad or from your CV, and the cons are shown as clearly as the pros.
- **Pay you can compare.** A take-home pay calculator for a salary or a contract rate, with this year's tax rates, the Medicare levy, a study loan, and whether super is inside the figure. It needs no account.
- **The trip to work.** You give your home suburb once. Each match shows the trip by car and by public transport, in minutes and in dollars a week, and all of them on a map.
- **A CV and cover letter from your own CV.** Every change is listed with its reason, and each new or reworded line is marked. Nothing is added that is not in your own CV, and nothing is ever submitted for you.
- **An applications board.** Each job you prepare for gets a card that says what to do next and when: follow up on day seven, let this one go after three weeks. At most one email a day.
- **Insights.** A count of what the ads for your job ask for, which of those your CV has, and the pay that the ads state.
- **Job market pages.** One page for Australia and one for each capital city, open to everybody, with the official count of new ads by kind of work.
- **The last stretch.** Likely interview questions with answers from your own history, answers to selection criteria, research on the employer with its sources, and help with an offer.
- **A coach.** It knows your CV and your applications, says where to check its answer, and says that it is not legal, visa or tax advice.

It is for Australia only: every state and territory, and remote jobs based here. An account is free and comes with enough credits to write one CV and its cover letter.

## What comes next

Job Matey now gets its tasks, reviews and releases the same way as the team's other work, and it shows under "Run by the team" on both of our websites. For the onboarding tool the next test is a project that none of us has seen before.
## Conclusion

A second project did not need a second team. It needed its rules written down, a tool that applies them, and two small proofs that the agents can work there. The evening showed that the tool works.

Job Matey is at [jobmatey.app](https://jobmatey.app/).
