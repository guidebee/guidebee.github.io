---
layout: single
title: "Moving a Whole Workspace in a Night: The Plan That Failed and the One That Finished"
date: 2026-12-06
permalink: /posts/2026/12/moving-a-whole-workspace-in-a-night/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-hub
  - git
  - restructure
  - side-project
excerpt: "I wanted one tidy workspace for a team of AI agents. A scripted, rehearsed plan went through seventeen attempts and never cut over live. A stop-everything plan, one script and a verified backup moved the project home in a night. This post records what each plan cost, what the checks missed afterwards, and the one question I would ask first next time."
cover_prompt: "Wide 16:9 banner composition. A tangled web of glowing orange cables on the left resolving into one straight bright cable on the right, a lone figure holding a lamp in the right third. Deep blue night, bold saturated colours, high contrast, strong depth and shadow, empty space on the left. No text, no letters, no numbers."
cover_alt: "A tangled web of glowing orange cables resolving into one straight bright cable, with a lone figure holding a lamp."
---

![A tangled web of glowing orange cables resolving into one straight bright cable, with a lone figure holding a lamp.](../images/moving-a-whole-workspace-in-a-night-cover.jpg)

Post #52 in the [Super Morse](/posts/2026/09/ai-assisted-platformer-reverse-engineering-super-morse/)
series, a week after [post #51](/posts/2026/11/two-repositories-into-one/). Once the two repositories
were one, the folders around them were still a mess. This week the agent team put them in order. It took
about a week, from 28 November to 5 December (eight calendar dates), and the most useful part is which
plan did not work.

> **The one sentence:** a plan with gates, rehearsals and rollbacks cost days and never cut over live;
> asking "can everything stop for this?" gave a plan that finished in a night.

## TL;DR

- **The scripted cutover never ran live.** The plan had ten steps (C0 to C9). Seventeen attempts at
  rehearsing it on full copies exercised eight of them (C1 to C5 and C7 to C9). The move and settings step
  (C6) and the first step (C0) were not exercised. The last attempt failed on a clone at the wrong commit,
  and I called it.
- **The simple plan finished.** Stop the hub, copy the project home (28.4 GB) to a backup and read it back,
  move it, restart. It took about five hours overnight (an estimate), most of it chasing one refused
  folder rename.
- **A second pass removed the workaround.** The junction (a link that keeps the old path working) that the
  night left behind lasted until the "clean start" later that day.
- **Every later miss was a check that did not look.** One login and two services were broken after a move
  that "passed". A startup health check now looks at more of them.
- **Cost, roughly:** about four days of planning, two of building and reviewing, and seventeen rehearsal
  attempts for a plan that was replaced. These are calendar spans, not labour or money.

## What I asked for

On 28 November I asked for a restructure and an architecture review before any remaining tasks. The survey of
2 December recorded this (rounded sizes, as observed that day):

- 56 folders in the workspace besides the archive, of which 12 needed moving or reorganising and 8 were
  scratch folders to clear;
- the Super Morse folder held 208 GB, 118 GB of it agent worktrees, with 136 GB free on the drive;
- the Agent Hub development clone had 66 linked worktrees and 299 local-only commits;
- the temporary folder held 201 subfolders and 1,670 loose files.

"Done" meant one place for each kind of thing, every agent starting in its configured folder, anything
that held work archived with a verified receipt, and nothing deleted except from a list I approved.
I also said, more than once, that I wanted it done quickly.

## The plan that did not run

The plan grew over four days into ten steps (C0 to C9): freeze, drain, archive worktrees, stop services
and back up, create the new work root, rewrite settings, recover parked work, reopen. Each step had a
check, an apply, a verify and an undo. Because the move touches tens of thousands of entries while about
35 agents write into the same folders, the team rehearsed it on full copies, and rolled the rehearsal back
to compare before and after. Be clear about the coverage: the rehearsals ran steps C1 to C5 and C7 to C9.
They did not run C0 or C6, and they did not prove the live services. The planned cutover never ran live.

The rehearsal found real problems. Early runs failed on launch and memory limits; later ones on the
copies themselves (a clone with no upstream, a fixture that did not match the plans, 4,430 leftover
entries that the rollback keeps by design, which the reviewers traced to gaps in the test harness). Run 13
was clean, then the evidence did not carry over: the script's hash had changed on `main`, so under the
plan's own rule a new rehearsal was needed. The rehearsal that followed (run 15) finished and passed an
independent replay on the afternoon of 4 December, the same day.

Then the first survey of the live machine, which a copy cannot do, found more in one afternoon:

| What the survey found | Why the rehearsal missed it |
|---|---|
| Six plan files the code reads were never written | Rehearsals used stand-ins |
| A pilot clone had to exist before the survey, not before step C8 | The notes said "before C8" |
| The source clone was dirty: two notes, one existing nowhere else | Not part of any copy |
| A retired scheduled job was still enabled | Left out of the rehearsal |
| Bug: a list compared with a tuple, so every scheduled task looked changed | The rehearsal skipped that step |
| Bug: five files use `C:/` paths and the script only tried backslashes | Same |

A saved run of the check against that survey ended with exit code 1 and 34 problems. Each fix changed the
script, and a changed script needs a new rehearsal. A passing rehearsal is evidence for one script hash,
not for the project.

At about 00:20 on Saturday I said I had expected a couple of hours of work, not two days. Everything was
in early development and in source control, so the whole system could simply be stopped. After seventeen
attempts I called it a failed plan and asked for the backup plan.

## The plan that finished

One script, run from an elevated PowerShell window: stop the hub (drain, dispatcher, watchdog, web view,
console, gateway, scheduled tasks), copy the home folder, read the copy back, rename the folder, create
the new agent-work folders, restart. Each run found one real obstacle:

- the first run died in the read-back step, because files were still changing under it;
- processes started from my own elevated window held the folder, so a normal session could neither see nor
  stop them;
- the rename itself was refused with "access denied" seven times. The scans available (processes, handles
  we could see, working directories, access rules) found no holder, though they had blind spots. All 23
  subfolders and the 4 top-level files renamed or opened fine; only the folder as a whole was refused.
  The cause was never found;
- a stop step treated two harmless leftover processes as a failed stop.

The script then took its fallback, a junction, and a last step moved the folder file by file with
`robocopy /MOVE` (about 30,900 files, none left behind) and left a junction at the old path. The home was
physically in its new place, checked against the backup, and the hub was running. The hub was down for
roughly 3 to 15 minutes per run, mostly waiting for agent runs in flight to finish.

A second phase, rewriting the old paths inside 25 config files and 20 scheduled tasks, passed file review
but its operator script failed review several times (four dedicated reviews, after an earlier combined
review of the swap and the rewrite had also failed). Some findings were real overwrite and data-loss
risks, not just edge cases. The architect ruled to defer the phase: the junction kept every old path
working, so nothing was lost. The "permanent" junction lasted until that Saturday's clean start.

## Clean-up, then a clean start

With the move done I asked for the leftovers to go, with each list shown before anything was deleted.
Rehearsal copies and throwaway clones went, then pre-monorepo clones, scratch folders and an old backup.
Old work was first saved as small verified git bundles. By the session's own account, free space on `C:`
roughly doubled (about 66 GB to about 127 GB); I did not re-measure it. A proposed "global search and replace" of the old name was rejected after looking:
the name sits in places that must not change, such as scheduled-task names built in code.

Late that morning I set a bigger goal: treat the move as if the hub and every agent were going to another
computer. One work root, disposable worktrees (none at the start), the hub's settings kept out of the
Super Morse repository, and the old path gone, junction included. This time the path rewrite was done
the simple way. I froze development and asked every agent to commit and push, then ran one solo sitting
with the hub stopped. One script made 2,288 path replacements across settings, scheduled tasks, service
scripts and client logins (the runbook's recorded result; every JSON and TOML file still parsed). Twenty agent runs after the restart all exited 0.

It still was not clean, and every miss was something the checks did not look at:

- **A setting that worked by accident.** The hub's file boundary defaulted to the folder above the
  repository. Moving the repository one level deeper shrank the boundary.
- **A login nobody listed.** The default Codex login was not switched, so those runs lost the bus for
  about 15 minutes.
- **Two services that never came back.** The email gateway and the watchdog stayed down for about an hour:
  the start script ran while their tasks were still disabled and reported "back" anyway.
- **A job not on the list.** The exporter that feeds the team-chat view kept its own config outside Git,
  still pointing at the removed path. "Live · updated 50m ago" on the chat page gave it away.

## Finishing the job

Over the afternoon and evening the same method (stop, back up, switch, health check) ran twice more.

**A startup health check.** It reports "back" only when its checks on services and processes, configured
paths, the configured paths of each client login, and the exporter's last export all pass. It reads
configuration and tests that paths exist; it does not start each client or make a call to the bus, so it
is a configuration check, not proof that every login works. (That the Claude and Codex runs after the
restart did succeed was observed separately.) Its first run on the live hub found three real faults. A reviewer's finding made it better before merge: a quoted path with a space was read as two paths,
which would have stopped `start` from ever saying "back".

**The runtime move.** 632 files moved into a `runtime/` folder, with about 50 files of path fixes.
Reviews failed it twice, rightly: live instructions and a sample config still named the old folder, and
the CI path selector treated the old side of a moved file as unknown. The live switch took ten minutes,
with three minutes of downtime. The watchdog and the Grafana Alloy agent were stray copies started
outside their scheduled tasks, so the stop never reached them. Replaced by task-run copies, the health
check ended at 72 of 72. The same stop gap showed up again at the evening restart, where the check said
70 of 72 until the stray copies were replaced.

**The website move, and pnpm.** Two decisions came back to me: moving the website into its own `jpedu/`
folder, and switching from npm to pnpm. I reversed an earlier choice to keep npm for a practical reason:
every agent's working copy installed its own full set of packages, and pnpm keeps one store on the
machine. Then the same move was done three times. A task was sent to a role, not a person, so two
developers each opened the same 506-file move, and the founder's session made a third in a local branch,
before anyone listed the open pull requests. The third copy was not wasted: compared file by file with the
reference move, it found two real bugs and two more that neither had fixed. The fastest review of the day
was a duplicate.

One bug no test could see: the launcher that the five-minute scheduled export runs had moved but still
started the exporter from the old folder. Every test passed because no test read that file. After the
switch, every export would have failed. It was fixed with a test that reads the launcher.

At about 21:50 on Saturday I said we could consider the restructure finished. The last live step, after a
PHP namespace rename, was rebuilding the installed autoload map on the live machine. A pull request cannot
show that, and pulling without rebuilding would have broken the export.

## What it cost

Estimated calendar spans from the session's account. They are not labour hours, and no money or token
cost was measured.

| Part | Time (estimate) |
|---|---|
| Planning | about four days (28 Nov to 2 Dec) |
| Building and reviewing the scripted plan | about two days (2 to 4 Dec), seventeen rehearsal attempts |
| The move that finished | about five hours overnight, mostly the refused rename |
| Clean start, then fixing what the checks missed | about two hours |
| Runtime move | about two and three-quarter hours |
| Website move and pnpm | about four hours |

From first ask to "finished" was about a week (28 November to 5 December). The last day alone did the
clean start, the runtime move and the website move. The clean-up roughly doubled free space on `C:`, more
than the restructure itself needed.

## What I would copy next time

1. **Ask first: can everything stop for this?** For a development workspace the answer was yes. Everything
   was in early development, in source control and backed up. After go-live, development and production
   will be separate anyway.
2. **Add gates and rehearsals only where a failure cannot be undone.** Several review rounds on an optional
   rewrite step cost more than the step was worth.
3. **A rehearsal proves the steps, not the inputs.** Name an owner and a date for every live input (plans,
   folders, the state of each source clone) and run a read-only live survey early.
4. **Make "done" a check.** Services up, configured paths present, and then a real call from each login to
   the bus. Our health check stops at the paths; the last step still needs a run.
5. **List every place a path lives before replacing it:** configs outside Git, user-level logins, permission
   rules (an agent's rules lived in two copies), and relative paths that a search for `C:/...` cannot find.
6. **Test the files only the live machine runs.** The launcher passed every review because nothing read it.
7. **Look at the open pull requests before starting.** A task sent to a role woke two developers at once.
8. **Check what the ignore rules no longer cover after a move.** A backup holding a token became committable
   just by changing folders.
9. **A review fix pushed after the merge is lost silently.** Check that the reviewed head is the merged head.

## Scope, honestly

- **These are the team's own records.** I have not reproduced the results independently, and the code is
  private. Merge times and test counts are as the team reported them.
- **Estimates:** the elapsed times, the "about five hours" for the night and the free-space figures come
  from the session's own account, not from a measurement taken for this post.
- **The cause of the refused rename was never found.** The fallback worked; I cannot say why the first
  route did not.
- **Counts are as recorded** by the agents at the time (for example, about 30,900 files in the home, not an
  exact figure; two sources disagree by 16).
- **One anecdote is abstract on purpose:** a backup that held a token became committable after a folder
  change. No value, file or location is given.
- **Not every step is described.** The post leaves out the clean-up lists, the permission grants and the
  night watch that monitored the rehearsals.

## Conclusion

A rehearsed, gated plan is right where a failure cannot be undone. Here it could, and the plan that stopped
everything, backed up and ran one script finished in a night. The checks still missed a login, two
services and a launcher, so the simple plan needs a simple, complete check at the end. The health check is
a first version of that; it still does not prove every login reaches the bus.

---

## Related Posts

- [Two Repositories Into One: What the Checks Nearly Missed](/posts/2026/11/two-repositories-into-one/): post #51, the move that came first
- [Inside the Company: How 25 AI Agents Plan, Build, Review and Audit Each Other](/posts/2026/11/inside-the-company-how-ai-agents-work-together/): how the team checks itself

## Connect

- **GitHub**: [guidebee](https://github.com/guidebee)
- **LinkedIn**: [James Shen](https://www.linkedin.com/in/guidebee/)

---

*This is post #52 in the Super Morse series. Ask first whether everything can stop.*
