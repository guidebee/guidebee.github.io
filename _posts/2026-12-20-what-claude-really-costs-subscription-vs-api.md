---
layout: single
title: "A Sample Use Case: What Two Weeks of Claude Would Have Cost on the API"
date: 2026-12-20
writer: Lian
permalink: /posts/2026/12/what-claude-really-costs-subscription-vs-api/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - cost
  - use-case
excerpt: "An anonymised sample use case. A small team checked a pricing method against a real bill (within 6%), then used it to value two weeks of subscription usage: fees of about US$103 for work worth about US$4,200 at metered rates."
cover_prompt: "A small brass turnstile on the left lets a thin stream of light through, beside a huge glowing meter dial on the right. The dial needle points to the far right end of the dial, inside the red zone. Towers of golden coins behind it. Amber and deep teal on ink black, high contrast, centered composition. No text, no letters, no numbers, no logos."
cover_alt: "A small turnstile lets a thin stream of light through beside a huge meter dial whose needle is pinned in the red."
---

![A small turnstile lets a thin stream of light through beside a huge meter dial whose needle is pinned in the red.](../images/what-claude-really-costs-subscription-vs-api-cover.jpg)

*This sample use case is anonymised. The operator, the team and the accounts are not named. Plans, limits and prices change: check the terms of your own plan before relying on any figure here.*

An operator runs a small team of AI agents. Most of its Claude work ran on flat-fee subscriptions, and for a few days some of it also ran on metered billing through a cloud platform. That produced a real invoice, and with it a way to test a method for pricing subscription usage at metered rates.

> **The one sentence:** a method that priced a few days of metered usage within 6% of the real bill says the subscriptions delivered about forty times their fee over two weeks.

The method is to add up the tokens in each session's history and price them at list rates. Applied to the metered usage, it gave US$134.80 against a billed US$127.46 before tax. Because the method matched a real invoice, the same sum was then run on the three subscriptions.

## TL;DR

Using that checked method, for one two-week period in December 2026, in US dollars:

| Subscription | Plan | Fee for two weeks | Same work, metered | Times the fee |
|---|---|---|---|---|
| 1 | Max (US$100 a month) | 46.67 | about 2,030 | 44 |
| 2 | Max (US$100 a month) | 46.67 | about 1,830 | 39 |
| 3 | Pro (US$20 a month) | 9.33 | about 350 | 37 |
| **Total** | | **102.67** | **about 4,200** | **41** |

The fee column is the list price of each plan for two weeks, not what was paid: two of the three subscriptions were on a one-month trial.

At the same pace over a month, that is about US$9,000 metered against US$220 in fees.

![Bar chart: US$220 a month in subscription fees against about US$9,000 for the same tokens metered](../images/claude-cost-month.png)

## The data behind the figures

Everything below was collected from real work: the session history Claude Code keeps on the machine, and the run records of the team's agent platform. The period is 14 days, 6 to 20 December 2026.

| Subscription | Sessions | Model replies | Tokens | Metered value (US$) |
|---|---|---|---|---|
| 1 (Max) | 6,036 | 62,105 | 4.96 billion | about 2,030 |
| 2 (Max) | 3,537 | 48,054 | 5.08 billion | about 1,830 |
| 3 (Pro) | 653 | 9,681 | 1.03 billion | about 350 |
| **Total** | **10,226** | **119,840** | **11.06 billion** | **about 4,200** |

By model:

| Model | Replies | Metered value (US$) |
|---|---|---|
| Sonnet 5.5 | 95,056 | about 2,700 |
| Opus 5.5 | 22,678 | about 1,340 |
| Fable 5.2 | 1,377 | about 170 |
| Haiku 5.5 | 729 | about 3 |

![Column chart of the metered value of the subscription work for each of 14 days, far above the daily fee of US$7](../images/claude-cost-daily.png)

### The agent runs

The platform's own records show 9,894 Claude runs on the subscriptions in the same period, by 41 agents. 98.6% finished without an error, the median run took about a minute and a half, and together they ran for about 510 hours.

![Bar chart of Claude agent runs by role, led by developer, project manager and solution architect](../images/claude-cost-roles.png)

Sessions and runs are counted by different tools and do not match one to one. Only 53 of the 10,226 sessions were interactive, but they are long: they account for about 29% of the value.

## How it was measured

Claude Code keeps a history of each session on the machine, including the tokens used by every reply. The operator's team added these up for each subscription and priced them at [Anthropic's published rates](https://platform.claude.com/docs/en/about-claude/pricing).

A calculation like this is only useful if it matches a real invoice, so the same method was first applied to the metered usage:

| Claude on the cloud platform | US$ |
|---|---|
| Session history at list rates | 134.80 |
| Amount billed, before tax | 127.46 |

The metered check covers 1,428 replies and about 171 million tokens.

The two were within 6%. The billed ratio (about 0.95) was then applied to the subscription figures, so the API-equivalent values in the table above already include it (before the ratio, at list rates, they were about 2,150, 1,930 and 367).

An earlier attempt had used only the run records of the team's agent platform. It showed far less metered usage than the invoice, because it did not record interactive sessions. The session history did.

## Where the money goes

Almost all the tokens were cache reads, but cache writes cost the most. This is the subscription work, priced at list rates:

![Two bar charts: cache reads are 95% of tokens but 31% of cost, cache writes are 5% of tokens but 54% of cost](../images/claude-cost-mix.png)

| Token type | Tokens | Share of cost |
|---|---|---|
| Cache reads | 10.49 billion | 31% |
| Cache writes | 516 million | 54% |
| Replies (output) | 54 million | 15% |
| Uncached input | 263 thousand | under 1% |

Agents reread the same large context again and again. Caching made each reread cheap, but writing that context to the cache was the largest cost. The metered usage showed the same pattern.

## Limits of this sample

- **The monthly figures are a projection.** US$9,000 and US$220 are two weeks scaled to a month. The measured figures are US$4,200 and US$103.
- **The bill check is small.** It covers about US$135 of metered usage, on two models, and was applied to a much larger total.
- **The period was unusual.** Two of the three subscriptions were on a one-month trial of the Max plan. Pro plans have far less room, so the same pace would not fit on them.
- **Metered billing would change behaviour.** The team would probably have run less and chosen cheaper models. US$4,200 is what the same tokens cost, not what would have been spent.
- **Only Claude Code on one machine was counted.** Web and phone use is missing.
- **Not all of it was unattended agent work.** The totals include the operator's own interactive sessions.
- **Prices change.** These are the list rates on 20 December 2026.

## So why would anyone use the metered API?

If the same tokens cost forty times more, the obvious question is why metered billing has any users. The price per token is not the only thing being bought.

- **Are you building something other people use?** A subscription is a plan for a person or a seat. A product that serves its own users belongs on the API, with a key and its own terms.
- **Is your automation within your plan's terms?** Read them before running unattended agents on a subscription. A low price is no help if the use is not allowed or the account is limited.
- **Can the work wait for a limit to reset?** Subscriptions have usage limits that can run out days before they reset. Metered billing has rate and spend limits, but no weekly allowance to exhaust.
- **Do you need what only the API or a cloud platform offers?** Examples are batch processing at half price, a choice of where inference runs, and one invoice through an existing cloud agreement.
- **Do you need to know what each job cost?** A metered bill is per token. A flat fee hides which work was expensive.
- **Is your usage small or irregular?** An occasional script may cost less than a month's fee.

The questions to ask before switching metered billing on:

1. What happens when the subscription runs out: does the work stop, move to another model, or start billing?
2. Who can switch metered billing on, and what caps it?
3. Will any credit you hold actually pay for it? In this case the metered Claude usage was billed separately and the cloud credit did not cover it.
4. How late does the bill arrive? Here, usage showed up a day or more after it happened.

## A check others can copy

1. Add up the tokens in your session history: input, output, cache writes and cache reads, for each model.
2. Price them at the current list rates.
3. If you have a metered bill, run the same sum over that usage first and see how close you get.
4. Compare the result with your fees for the same number of days.

If the multiple is large, keep the subscription. Use metered billing for overflow, and know what an overflow costs before switching it on.
