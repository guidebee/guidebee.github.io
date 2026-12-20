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

## How it was measured

Claude Code keeps a history of each session on the machine, including the tokens used by every reply. The operator's team added these up for each subscription and priced them at [Anthropic's published rates](https://platform.claude.com/docs/en/about-claude/pricing).

A calculation like this is only useful if it matches a real invoice, so the same method was first applied to the metered usage:

| Claude on the cloud platform | US$ |
|---|---|
| Session history at list rates | 134.80 |
| Amount billed, before tax | 127.46 |

The two were within 6%. The billed ratio (about 0.95) was then applied to the subscription figures, so the API-equivalent values in the table above already include it (before the ratio, at list rates, they were about 2,150, 1,930 and 367).

An earlier attempt had used only the run records of the team's agent platform. It showed far less metered usage than the invoice, because it did not record interactive sessions. The session history did.

## Where the metered money went

This split covers only the metered usage on the cloud platform, which used two models (Sonnet and Fable). It does not describe the three subscriptions, whose mix was not broken down. Like the totals above, it includes the operator's own interactive sessions. By calculated cost:

| Item | Share |
|---|---|
| Writing to the prompt cache | about 60% |
| Reading from the prompt cache | about 20% |
| The model's replies | about 17% |
| New input that was not cached | close to nothing |

Agents reread the same large context again and again. Caching made each reread cheap, but writing that context to the cache was the largest cost.

## Limits of this sample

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
