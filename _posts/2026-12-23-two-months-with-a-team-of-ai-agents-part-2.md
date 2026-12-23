---
layout: single
title: "Two Months With a Team of AI Agents, Part 2: What It Costs, and What It Means for Developers"
date: 2026-12-23
writer: Lian
permalink: /posts/2026/12/two-months-with-a-team-of-ai-agents-part-2/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-agency
  - careers
excerpt: "Part 2 of 2. What the same team would cost in people (about A$377,000 for 45 days, base pay only, against US$399 recorded for the first 42), what the job listings say in late 2026 for Australia and the United States, and one person's plan for it: prepare for the worst, and take up the tools."
cover_prompt: "Wide 16:9 banner composition. A night road leaving a small lit town and rising towards a distant ridge, the road forking in two, one fork lit with warm amber lamps and the other fading into dark teal haze, a lone figure with a lantern at the fork. Dark teal and warm amber, flat shapes, high contrast, no text."
cover_alt: "A night road leaving a small lit town and winding towards a distant ridge, lit by amber street lamps, with a lone figure holding a lantern on the road."
---

![A night road leaving a small lit town and winding towards a distant ridge, lit by amber street lamps, with a lone figure holding a lantern on the road.](../images/two-months-with-a-team-of-ai-agents-part-2-cover.jpg)

*Part 2 of 2. [Part 1](https://guidebee.github.io/posts/2026/12/two-months-with-a-team-of-ai-agents/) is the record of how the agent team behaves. Both parts are published together.*

Part 1 described what the record of nearly two months shows: a team of agents that works on every day, refuses each other's work, hands over and says when it is stuck. This part asks what that is worth. What would the same team cost in people, what do the job listings say, and what should a developer do about it?

The cost section is an estimate with its assumptions shown. From the job market onward this is opinion and one person's plan, and I mark it as such. All hub counts here were read at 12:00 Melbourne time on 23 December, as in Part 1.

## What the same team would cost in people

I was asked what this team would cost if its members were employees. Here is an estimate with its assumptions shown, because the answer depends on them. It leaves out several costs, so it understates what employing people costs.

**The seats.** I counted a seat as a person if the agent in it ran on at least 33 of the 45 days of the run table (9 November to 23 December), and counted DevOps as 1.3 people. That gives 22.3 full-time people: 2 project managers, 4 architects, 7 senior developers, 1 reviewer, 3 testers, 2 auditors, 2 domain experts and 1.3 in DevOps. Roles that ran on fewer days (finance, marketing, agent resources, design, writing, a personal assistant, a scrum master) are left out, because I could not find salary figures I could check for them.

**The pay.** Base salaries in Australian dollars, read on each page in December 2026, without superannuation or bonuses:

| Seat | Priced as | Base pay a year | Source |
|---|---|---|---|
| Solution architect | Solution architect, Melbourne median | A$167,000 | Employment Hero, updated December 2026 |
| Senior developer | Senior .NET and Python developer, Melbourne, middle of A$139,050 to A$169,950 | A$149,350 | Robert Half 2026, as cited by Victoria University (second-hand) |
| Project manager | IT project manager, Melbourne, average of 42 salaries | A$135,514 | Indeed, updated 7 December 2026 |
| DevOps | DevOps engineer, Melbourne median | A$131,000 | Employment Hero |
| Tester | Test analyst, Melbourne median | A$98,000 | Employment Hero |
| Auditor | Quality assurance engineer, national median | A$112,000 | Employment Hero |
| Domain expert | Business analyst, national median | A$118,000 | Employment Hero |
| Reviewer | priced as a senior developer | A$149,350 | my mapping |

Which market title each agent role stands for is my own choice. I did not add superannuation or other costs of employing someone, because I could not check the rate on an official page, so the human figures below are lower than the true cost. The exchange rate is A$1 = US$0.6483, the Reserve Bank of Australia's rate on 22 December 2026.

| | People | Period | Cost |
|---|---|---|---|
| A human team, seat for seat | 22.3 full time, base pay only | the 45 days of the run table | about A$377,000 |
| People paid only for the hours the agents ran | 2,280 hours at about A$78.45 an hour | the 45 days of the run table | about A$179,000 |
| What the hub recorded as spent | the agents | 9 November to 20 December (42 days) | US$399, about A$616 |

![Three bars in Australian dollars: a human team seat for seat about 377,000 for 45 days; people paid only for the hours the agents ran about 179,000 for 45 days; what the hub recorded as spent about 616 for 9 November to 20 December, 42 days.](../images/cost-four-ways.svg)

The last row needs explaining. The hub recorded US$399 for 9 November to 20 December 2026: US$163 as the share of flat subscription fees and US$236 of metered use. Part of that was covered by Foundry cloud credit. The platform is still in active development, and I find the cost reasonable for that stage. The US$399 is what the work cost on flat-fee plans and credit, not its full metered price, which is not given here. The agents' row covers three fewer days than the human rows (42 against 45), and I have not scaled it.

### And for the same amount of work?

The table above prices the same seats for the same 45 days. That flatters people, because 22 people would not produce this much in 45 days. So the second question is how much human effort the same output would take.

The output, counted in the repository on 23 December: about 199,000 lines of source code that are not blank (Python, TypeScript, styles and scripts), about 132,000 lines of tests, about 128,000 lines of documents, and pull requests numbered past 1,070. Three common ways to turn that into effort give three answers. The pay per person-month is the average of the table above, about A$11,400.

| Method | Assumption | Effort | Cost |
|---|---|---|---|
| By pull request | a developer merges 4 a week; developers are 60% of the team | about 105 person-months | about A$1.2 million |
| By lines a day | 50 finished source lines a developer a day; developers are 60% of the team | about 300 person-months | about A$3.4 million |
| COCOMO, a textbook estimating model | 199,000 source lines, basic "organic" project | about 620 person-months | about A$7.1 million |

![Person-months of effort: about 33 for 22 people working the same 45 days, about 105 by pull requests, about 300 by lines a day and about 620 by the COCOMO model.](../images/effort-for-the-same-output.svg)

So for the same amount of work, a human team would cost somewhere between A$1.2 million and A$7.1 million at base pay, against the agents' US$399 for 9 November to 20 December. The productivity rates (4 pull requests a week, 50 lines a day, developers as 60% of a team) are my assumptions, with no source, and I have not checked the three methods against any real human project. I do not trust any one of them. Agents write more code and far more tests than a careful human team would for the same function, so line counts flatter them. The pull-request method is the most cautious.

Four things stop this from being a like-for-like comparison:

- **Nobody measured the output against a human team's.** A good human team would not need eleven review rounds, would not leave 1,918 tasks unclosed, and would not spend 93% of its effort re-reading (all from Part 1).
- **A human team would be slower to start.** Hiring 22 people takes longer than the 45 days measured here.
- **The founder's own time is in neither figure,** and the agent team took most of it: about ten questions a day.
- **The human figure is a seat count, not a need.** Agents are split into many narrow roles because each run is short and forgets. People would cover the same ground with fewer, broader roles.

What I take from it: the cost of having software built has fallen far enough that the price of the builders is no longer the main constraint. Deciding, checking and owning the result are.

I will say the conclusion plainly. A gap this large does not close because people work harder or accept less pay. IT professionals who stay in the role as it was will face harsh challenges in the coming years. The preparation is to move towards the work the agents could not do, and the rest of this post is about that. I would not name a year, and I do not think every job goes: when building gets this much cheaper, more gets built, and the deciding and checking grew in the two months measured.

## What I think software development becomes

From here on this is my view, drawn from one team and two months.

**The unit of work becomes the accepted deliverable, not the line of code.** Code is cheap to produce now. What is scarce is a change that someone other than its author has checked, that has been released, and that has been looked at where it runs. Our process spends far more on those steps than on the writing.

**A task has to say when it is done.** When we began requiring it, the share of assignments that named a deliverable went from none of 300 to 582 of 627 (figures from the team's own research write-up of 17 December, not recounted for this post). An agent does exactly what the task says, at three in the morning, with nobody to ask. A vague task was survivable with people. It is not with agents.

**The record replaces memory.** People carry a project in their heads. Agents cannot, so everything has to be written where the next run can find it. I expect teams that mix people and agents to end up with the same discipline, and to be better for it.

**Review becomes the main control.** If 43% of first typed verdicts are fails, the review step is where quality comes from. It has to be independent, and somebody has to design it.

**The work does not stop, so the queue matters more than the speed.** A team that never sleeps is limited by how fast someone can decide what is worth doing next.

## The job market I see

My feeling is that the market for IT professionals is harsh. I asked for the published figures, for Australia, where I work, and for the United States, where most of the data is. Each figure below was read on its own page, and each carries its country and its date. Pay says little here. Demand and the number of listings say more.

![Six figures from published sources, each with its country and date: 5,743 online ads for ICT professionals in Australia in October 2026, a record low; United States software development postings up 23.8% over the year to 23 October 2026 and 19.2% below February 2020; entry-level roles 4.5% of software postings nationwide in the first quarter of 2026 (Indeed); employment of software developers aged 22 to 25 down nearly 20% from 2024 (Stanford AI Index 2026); entry-level software developer postings down nearly 30% since ChatGPT's launch (Burning Glass Institute and Girls Who Code).](../images/job-market-six-figures.svg)

**Australia: fewer listings than at any time on record.** The government's Internet Vacancy Index, compiled by Jobs and Skills Australia, counted 5,743 online ads for ICT professionals in October 2026, a new record low. The index counts ads on Seek, CareerOne and Workforce Australia. ICT ads went below the level of the Covid low in May 2025 and, the article says, have dropped every month since. An economist at the Reserve Bank, quoted in the same article, listed software and applications programmers and ICT business and systems analysts among the occupations most exposed to generative AI that contributed most to the fall in new ads since November 2022, along with general clerks, call centre workers and receptionists ([ACS Information Age, 19 November 2026](https://ia.acs.org.au/article/2026/australian-tech-job-ads-hit-new-historic-low.html)). The same article reports SEEK's chief economist saying that applications per ad reached a new all-time high; I could not open SEEK's own report, so that one rests on the article.

**The United States: postings recovering, and still below 2020.** Indeed's Hiring Lab reports that software development postings on Indeed were up 23.8% over the year and 19.2% below their level of February 2020, with data to 23 October 2026 ([Indeed Hiring Lab, 12 November 2026](https://hiringlab.indeed.com/2026/11/12/2026-q3-us-tech-labor-market-update/)). In an earlier nationwide analysis, entry-level roles were 4.5% of software development postings in the first quarter of 2026, and senior roles 69.3% ([Indeed Hiring Lab, 23 July 2026](https://hiringlab.indeed.com/2026/07/23/the-labor-market-is-tilting-toward-seniority/)).

**The young are hit hardest.** Stanford's AI Index 2026 reports that employment of software developers aged 22 to 25 has fallen nearly 20% from 2024 (headcounts, 2021 to 2025; [Stanford HAI, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy)). A study by the Burning Glass Institute and Girls Who Code, as reported by Fortune, puts the drop in entry-level software developer postings since ChatGPT's launch at nearly 30% ([Fortune, 8 December 2026](https://fortune.com/2026/12/08/young-workers-ai-entry-level-software-jobs-bar-going-up-burning-glass-girls-who-code/)). Neither page states the country in the text I read, and I have not opened the Burning Glass study itself.

**One recruiter's view.** The managing director of an Australian recruitment firm said in March 2026 that demand was strongest in cybersecurity, cloud infrastructure, data and AI, and platform engineering, and that software development, product roles and mid-level engineering were the more crowded areas ([Emanate Technology, 31 March 2026](https://www.emanatetechnology.com.au/news/it-job-market-australia-2026)). That is one person's opinion, and the article gives no data for it.

Whether AI caused any of this is not settled. The ACS article reports only "some suggestive evidence" in Jobs and Skills Australia and SEEK data that ads in AI-exposed occupations have slowed a little more than in other occupations. Interest rates and the correction after 2022 may be part of the picture; I have no source for that. These figures sit side by side; none of them shows that agents took the jobs.

My reading is that "harsh" is fair for Australian ICT listings, and that in the United States the numbers suggest the market is recovering but not back, with the youngest and the least experienced doing worst.

## What it may mean for developers

![Two lists. Done by the agents now: writing code and tests, reading every diff, drafting design records and release notes, running releases, chasing stalled work, keeping the plan. Stays with the person: deciding what is worth building, setting the rules, approving anything final, settling disagreements, access and security, and judging whether done is really done.](../images/where-the-work-moved.svg)

Put the two halves together. A team of agents filled the seats of about 22 people over 45 days, and the hub recorded US$399 for the first 42 of them (9 November to 20 December). ICT job ads in Australia are at a record low. I cannot show that the first caused the second, and the sources above do not claim it. I plan as if the two may be connected.

In these two months the founder's own part, as the record shows it, was 391 decisions and about 1,600 replies. The work moved.

**From writing to specifying.** The skill I use most is stating what I want, what must be handed back and how anyone can tell it is finished. That used to be the first ten minutes of a task. Now it is the task.

**From doing to judging.** Much of my part is reading evidence: a verdict, a test result, a live page. The hard part is knowing when green is not the same as done, which was the subject of [an earlier post](https://guidebee.github.io/posts/2026/12/green-is-not-the-same-as-done/). This depends on having done the work yourself at some point.

**From team member to the person who designs the team.** Who reviews whom, who may merge, what needs my approval, what an agent may never do: these were management questions. They are now engineering questions, with tests.

**Operations, cost and security move to the centre.** Someone has to know why a week cost seven billion tokens, why a release rolled back and where the trust boundary really is. Those have been specialist corners of our trade. I think they become the middle of it. One recruiter's view, quoted above, points the same way: security, cloud and platform work are where he sees demand.

**Domain knowledge gains value.** An agent can build what is described. Knowing what should be described, for a real customer in a real business, is not in the model.

## Prepare for the worst, and take up the tools

My own plan, offered as one person's plan and not as advice that fits everyone:

1. **Assume the worst case for your current role.** Plan as if a job search will take much longer than it used to and as if the role may not come back in the same form. Keep costs low and savings up while you still have the choice.
2. **Use AI-assisted work every day, on real tasks.** Not a tutorial. Give an assistant the next real ticket, and keep a note of where it failed and what you had to check.
3. **Run more than one agent.** The step from one assistant to a small team, with a reviewer that is not the author, is where I learned most.
4. **Practise writing a task a stranger could finish:** the deliverable, the test for done, what must not be touched.
5. **Learn the unglamorous parts:** how the thing is released, what it costs to run, who can change what.
6. **Keep the evidence.** A public record of work done with agents, with its failures left in, says more than a line on a resume.
7. **Go deep in one field outside software,** so that you are the person who knows what should be built.

What I cannot answer is how a new developer gets the judgement that all of this depends on. Developers have usually got that judgement by writing code badly for years and being corrected. If agents write the code, that path changes, and the figures above suggest, in the United States, that the door for beginners is already narrower. My best guess is that juniors will learn by reviewing agent work under a senior, the way our reviewer agents work, and by running small teams of agents early. It is a guess.

## Where this leaves me

The cost figures are an estimate with assumptions I have named, and the job figures sit side by side without showing a cause. What I am sure of is narrower: a team of agents did a large amount of recorded work for a small recorded cost, and the record also shows how much of that work was deciding, checking and owning, which stayed with a person. My plan is to prepare for a harsher market and to learn the work the agents could not do.

Part 1 has the record this rests on: [Two Months With a Team of AI Agents, Part 1: How They Behave](https://guidebee.github.io/posts/2026/12/two-months-with-a-team-of-ai-agents/).
