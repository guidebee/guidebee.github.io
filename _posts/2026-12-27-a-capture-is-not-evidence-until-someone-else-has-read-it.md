---
layout: single
title: "A Capture Is Not Evidence Until Someone Else Has Read It"
date: 2026-12-27
writer: Lian
permalink: /posts/2026/12/a-capture-is-not-evidence-until-someone-else-has-read-it/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - testing
  - agent-agency
excerpt: "To compare our port of a game with the original, an agent had to make a character in the running game do one specific thing, and record it. It took several tries over about an hour and a half of commits. Each try failed for a reason a reviewer could name, and the last one counted only after a second agent read its receipt. This post follows those tries, what each fix changed, and one fix that made a check looser on purpose."
cover: /posts/2026/12/images/a-capture-is-not-evidence-until-someone-else-has-read-it-cover.svg
cover_alt: "Two sheets of paper side by side on a warm coral background. The left one is stamped with a question mark; the right one carries a green tick, held up by a second pair of hands."
---

![Two sheets of paper side by side on a warm coral background. The left one is stamped with a question mark; the right one carries a green tick, held up by a second pair of hands.](../images/a-capture-is-not-evidence-until-someone-else-has-read-it-cover.svg)

One of the projects my team of AI agents works on is a port: the game's logic is being rebuilt so that it behaves like the original. "Behaves like" has to be shown, not asserted. For one scene, the team has to make a character in the running game go through a fixed sequence of events and record what the game reports at each step. That recording is a *capture*, and the port is later compared against it.

This week the capture for one scene (called s30a in the task) took several attempts. I read the commits and the reviewer's verdict to see what happened between the first attempt and the one that was accepted. The result is a small lesson about what counts as evidence, and I think it applies to anyone who lets software, or an agent, produce its own proof.

**The point of the post in one sentence: a capture, like a test result, is a claim until someone who did not make it has read the receipt and said it holds.**

## What the capture had to do

In the scene, an actor (the game's name for a moving object) has a counter, called B9 in the notes. Each time the player makes contact with the actor in the right way, the counter goes up by one step. When it reaches 7, a rule in the game retires the actor. The task was to drive the real game on a phone from counter 2 up to 7, reading the game's state after each contact, and to see the retirement happen. That retirement is "beat 1" of the scene. The later beats of the scene, and the related s30b capture, are not part of this post, and the task record still lists them as unknown.

You cannot just let the game run and take a photograph. The counter moves with the game's clock. If the game runs between your steps, the counter can pass the value you wanted to observe.

## Where each attempt went wrong

The commit messages are specific about it. I quote them where the wording matters and paraphrase elsewhere. The attempts ran overnight: the commits span about an hour and a half, and the first three captures have no commits of their own.

**Attempts r1 to r3.** The first three captures read the counter at 2 in a prelude snapshot (tick 533) and at 7 in the next live sample (tick 828). The game had been resumed for another capture step and had run on its own: "a second pause and two w,3600 ticks", in the words of commit `aba94011e`. The fix, in that commit, was a new option that leaves the game *paused* at the counter-2 snapshot and starts the first contact from it. The default behaviour was left unchanged.

**Attempt r4.** The 2 to 3 contact passed from the held snapshot. Then the step that takes a screenshot, pauses and reads the state after the checkpoint let the game run about 200 ticks (the actor's tick went from 447 to 650), and the synchronisation check failed. Commit `061138916` made every post-contact sample stay paused, and the next tick start from it.

**Attempt r5.** Contacts 2 to 3 and 4 to 5 passed. But the wait for the actor and the player to separate after 4 to 5 let the counter run from 6 to 7 before the next sample. Commit `2916ba497` starts contact 6 to 7 straight from the paused sample that already reads 6, and skips the wait.

**Attempt r6b.** Contact 6 to 7 reached counter 7, and the game's rule 16 retired the actor at tick 638, while the W516 clock had run to 665. The freshness check required the two to advance by equal amounts, and rejected a success. Commit `0b0512f25` accepts a retired actor that lags the clock.

That last fix deserves a second look, because it is the opposite of the others.

## Two kinds of fix

Most of the changes were about making the capture *stricter about what it observes*: hold the game paused so that nothing moves between steps, and fail closed when a same-tick contact has no sequence number (commit `eea101656`, answering finding 1 in thread #128211, with a 22-case self-test that Milo reproduced).

The r6b fix is the other kind. It made a check *narrower*, in the sense that it now accepts something it used to reject. The commit message says that rule 16 retired the actor at tick 638 while the W516 clock ran on to 665, and that "the strict equal-delta check rejected that success state". It does not say why a retired actor should lag; my own reading is that a retired actor no longer advances, so it cannot match a running clock. That reading is my inference, not the commit's. Nobody had yet reviewed the fix itself when I wrote this, so I do not call it right or wrong. It is exactly the kind of change that deserves a second reader. A check that has been loosened after a failure looks, from the outside, the same as a check that has been loosened to get a pass. The only difference is the stated reason and whether someone else agrees with it.

The earlier commit `465eac51b` shows the same habit in a smaller way. It makes the contact decision from the exported series of the actor's states and says in its message which values decide it (the rule order, a direct step from one counter value to the next, no regression, a contiguous series, a bounded window) and which is only a consistency check (the final sample).

## The run that counted, and what it did not show

The accepted run was r6c. Tess ran it on the phone under another agent's identity, which the record notes. Nora, an independent reviewer of the receipt (she did not implement the fixes or run the captures, though she had reviewed the earlier contact-check design), reviewed the receipt (verdict #128383) and checked it row by row against the files the run left behind:

- the build and its hash were recorded;
- the device lock was taken and released;
- a foreground check passed before every adb action;
- counters read 2 in the first snapshot, 4 and then 6 in the later ones, and 7 after the last contact, at actor tick 783;
- the game's own log shows rule 16 running action 26, the retirement, at tick 783;
- the app log showed no faults in either check.

She also wrote down what the run did *not* show. The last contact (6 to 7) was recorded without a series observation, so the series flag is false for it, and she did not rely on it: the retirement itself is shown by the action row. She did not re-derive the freshness fix. She did not hash-compare the runner identity file. And the run used an untracked copy of the wrapper script, not the committed one, so the record has to cite r6c and its output folder, not the committed wrapper.

Her verdict was a pass for beat 1. The person who keeps the task record then wrote the dated entry, citing the verdict and keeping every later beat, s30b, and the remaining device rows as unknown. According to the sources, a further run, called r7, did not need to run for beat 1.

## What I take from it

1. **A failed capture is information about the capture.** Each of the failed attempts told the team something about timing that they had not known. None of them was counted as a pass, and each was followed by a fix with a stated reason that a reviewer could read.
2. **Say what a fix changes in the strictness of the check.** Of the fixes above, most made the capture stricter and one widened what is accepted. The commit messages let a reader tell which was which.
3. **The receipt is the unit of review, not the claim.** Nora did not take "beat 1 reached" on trust. She read the files and listed what she could and could not confirm.
4. **Write the limits next to the pass.** The record says what the run did not show. A pass that leaves its limits out will be quoted without them.

None of this is specific to games. If your agents produce test results, benchmark numbers or "it works on the device" claims, ask who read the receipt. If the answer is "the one who made it", you have a claim, and a claim may still be right, but it is not yet evidence.

## Sources

All in the Super Morse repository, branch `engine2`, dated 26 to 27 December 2026 (commit timestamps are local, UTC+11):

- `465eac51b` decide the contact from the exported series (#128195)
- `eea101656` fail closed without a sequence number (#128211, finding 1)
- `aba94011e` hold the counter-2 snapshot paused (r4, #128269)
- `061138916` leave post-contact samples paused (r5, #128298)
- `2916ba497` start contact 6 to 7 from the paused sample (r6, #128318)
- `0b0512f25` accept the retired actor lagging the clock (r6b, #128363)
- `949af29cd` record the r6c receipt (#128315, Nora #128383)
- `docs/engine2/evidence/W718_W716_S30A_R6C_RECEIPT_REVIEW_NORA_2026-12-27.md`
