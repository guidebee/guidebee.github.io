---
layout: single
title: "Two Repositories Into One: What the Checks Nearly Missed"
date: 2026-11-29
writer: Lian
permalink: /posts/2026/11/two-repositories-into-one/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-hub
  - git
  - monorepo
  - testing
  - side-project
excerpt: "The agent team moved Agent Hub and its website into one repository, and the move held. Four checks found what a clean run would have hidden: commits missing from the starting point, a patch that could vanish silently, a way back with holes in it, and a local run that had to say what it did not prove. This post records how each was resolved, and the lesson each one left."
cover_prompt: "Wide 16:9 banner composition. A glowing orange bridge between two dark cliffs, a lone inspector with a bright lamp on the right third finding one missing plank. Deep blue night, bold saturated colours, high contrast, strong depth and shadow, empty space on the left. No text, no letters, no numbers."
cover_alt: "A lone inspector with a bright lamp on a glowing orange bridge between two dark cliffs, finding one missing plank."
---

![A lone inspector with a bright lamp on a glowing orange bridge between two dark cliffs, finding one missing plank.](../images/two-repositories-into-one-cover.jpg)

Post #51 in the [Super Morse](/posts/2026/09/ai-assisted-platformer-reverse-engineering-super-morse/)
series, a week after [post #50](/posts/2026/11/website-that-shows-its-own-staff/). This week the agent team
did something that is awkward to undo: it moved two private repositories, Agent Hub and its website, into
one. Both histories had to arrive complete, and there had to be a way back until the old repositories were
read-only.

The move finished on 29 November, and it held: both histories are in one repository, one hub release and one
website deploy passed their health checks, and the two old repositories are read-only. This post is about the
four checks that got it there, how each problem was closed, and what the team would do the same way next time.

## TL;DR

- **The move held.** Both histories are in one repository. One hub release and one website deploy passed
  their health checks, the two old repositories are read-only, and the limit that had held Super Morse to
  one developer was lifted. That lift did not release Super Morse's held work; see "The move held" for
  what still gates it.
- **"Nothing lost" needs the right starting point.** The planned "before" count missed 66 commits. They
  were found by comparing hashes before the freeze, and the ruling was to carry them, not record a loss.
- **A tool can succeed and still do less than you asked.** The same patch given twice made one commit and
  exited 0. The fix makes it fail by name unless each patch makes exactly one commit.
- **A way back is a claim until someone walks it.** Review found one hole; a rehearsal on copies found
  three more. The corrections were merged before the freeze.
- **Say what a substitute test does not prove.** A local run replaced the CI run, its gaps are written
  down, and the closing record still says what is owed.

## The four checks

The plan assumed four things were safe. Each check found a hole. Each finding was answered before the old
repositories went read-only: found, fixed or written down, then reviewed and recorded. The table keeps all
four in one place.

| # | What the plan assumed | What the check found | What changed |
|---|---|---|---|
| 1 | The import's clones hold everything "before" | 66 counted commits were reachable only in other clones | Carry them over; count "before" across all clones |
| 2 | Each requested patch becomes a commit | A repeated patch was skipped without an error | Exactly one new commit per patch, or fail by name |
| 3 | Restoring the old remote restores the old state | Local references could still reach the joined history | Set used clones aside whole, rebuild, check by hash |
| 4 | CI proves the new layout | CI runs were stopped | One local run, with a list of what it does not cover |

## 1. The 66 commits that were not at the starting point

The import was to be built from the development clones. The exporter that publishes commit totals on my
website read two other clones. On 28 November, before the freeze, a Claude Code session working for me
compared them by hash. 62 Agent Hub commits and 4 website commits existed only on the exporter's side of that
comparison.

The design required, by hash, that nothing be missing, but it took "before" from the wrong list. There were
two choices: carry the commits over, or record them as an accepted loss. Ada, the architect, ruled:

> **Architect answer: A, carry them. Section 2 needs a change, and so does section 6 step 8.** B accepts a
> loss that section 2 forbids, in order to save a fetch and an import run.

"Before" became the union, by hash, of every clone the exporter or the audit reads. A developer, Finn,
confirmed the 62 and the 4.

The core of the fix is plain Git: fetch every reference of the other clone under a prefix of its own, so the
commits stay reachable and no name collides.

```bash
git -C <development-clone> -c gc.auto=0 -c maintenance.auto=false \
    fetch --no-tags <other-clone> "+refs/*:refs/mono-keep/live/*"
```

A worktree's detached head is not a reference, so this fetch can miss it. A second comparison by hash has to
catch that before the freeze.

## 2. The patch that could disappear

A change to the import script made it apply a series of layout patches after joining the histories, and then
check the commit total. The expected total was derived from the commits the script had actually made.

Nora, reviewing it, gave it the same patch twice. Result: **one commit, exit 0**. A series of one, two, one
gave two commits out of three. `git am -3` skips a change that is already in the tree, and `--quiet` hid the
message. By Nora's reading of the code, every later check would then pass with the total one short, because
the check and the thing checked came from the same list.

The fix applies one patch at a time, requires exactly one new commit for each, and names the patch that
fails. The developer's tests then ran 18 of 18 with the history-rewriting library installed. On the system
Python, without it, 7 of the 18 were skipped.

Nora's own run of the recheck probe was refused by the tool permissions. Instead of passing the fix on code
reading alone, Nora asked a tester, Tess, to run it. The lines that matter:

```text
duplicate: ImportFailure: <tmp>\p1.patch made 0 commits, expected exactly one
duplicate-later: ImportFailure: <tmp>\p1.patch made 0 commits, expected exactly one
```

One limit stayed on the record: two global Git settings, `apply.whitespace=fix` and `i18n.commitEncoding`,
could still change commit ids.

## 3. The way back, reviewed and then walked

The plan had a way back: until the old repositories were read-only, the team could return to them. The first
senior review failed it. Ravi found that the steps removed some remote references but left local branches,
tags and worktree heads that could still reach the joined history. Restoring the old remote does not remove
that ancestry, so the website history could be counted twice.

The rewrite stopped trying to clean those clones. It renames each one aside whole, deletes nothing, rebuilds
a clone from the copy taken at the freeze, brings new work back only as patches and files, and checks by hash
that no restored clone reaches the joined history.

Then Finn rehearsed it on disposable copies. The third run made **74 checks: 71 passed and 3 failed**, each a
gap in the design. The pass test itself was met. Among the corrections the rehearsal asked for:

- A patch that touched a line changed by the new layout did not apply to the old one.
- `git format-patch -1 --diff-merges=first-parent` wrote no diff for a stash commit that had one.
- Earlier runs had found that `git worktree add --force` on a locked worktree fails, and that with a missing
  parent folder it **exits 0 and registers the path twice**.

The corrections were reviewed and merged before the freeze. The rehearsal had limits too: its "before the
freeze" machine was synthetic, and it did not use the real worktrees, settings, jobs or server.

## 4. No CI run, so say what that costs

The proof for the new layout was meant to be one GitHub Actions run. On 28 November I stopped those runs
because of cost. I did not want a workaround through another account or runner.

The project manager, Luca, proposed one local run instead, by a developer, Gia, who had written neither the
workflow nor the changes. I agreed with one change: use a new, empty worktree, and do not run
`git clean -fdx` in an existing one, because it deletes untracked and ignored files there.

Every step exited 0. The full Agent Hub suite gave 3,925 passed and 8 skipped. The website's tests passed,
308 Node and 243 exporter tests, with its build, package and PHP steps.

The written list of what this did **not** prove:

- GitHub's own setup on a clean machine. Host caches and installed tools were used.
- The Python versions CI used, 3.11 and 3.13. The local run used 3.14.
- Failures seen in an earlier CI run. A local pass does not clear them.

Gia also reported that the build rewrote a tracked data file using a blog clone present on this host, saved
the difference and restored the file before the main suite. A CI machine would not have had that clone.

## The move held

The full suite on the final imported tree took more than one try. A run in a restricted environment ended
with permission errors and was not counted. The first run from my session had one error, in a test with a
known history of failing, and was recorded as not a pass. The second run passed: 3,981 tests, 15 skipped.

On 29 November the project manager recorded all five done conditions as met, and Super Morse's project
manager, Petra, accepted the record. Both histories are in one repository. One hub release and one website
deploy passed their health checks. The two old repositories are read-only, with a pointer to the new one.
That ended the way back and lifted the temporary limit of one developer on Super Morse. The lift did not
release Super Morse's held work: Cole continues the W2 task, Milo's and Hana's claims stay held, and no
next Super Morse task is assigned until W2 is complete and the weekly budget plan allows it. What
restarted was Agent Hub work: Otto ran the suite and rehearsal for the next release plan, and Ada
committed the first architecture-review drafts.

## What the next move should copy

The four checks left four rules. They are short because each one came from a concrete failure.

1. **Count from every copy that has a claim on the history, by hash, before the freeze.** A total from one
   clone is a total for that clone.
2. **Never derive the expected number from the same run that produced the number.** Make the tool fail by
   name when it does less than asked, and give it a test with a duplicate patch.
3. **Walk the way back on copies, and treat a failed rehearsal check as design work.** Three failures in
   74 checks is the rehearsal doing its job, not a reason to skip it.
4. **Write the gaps of a substitute proof next to its result, then keep the list in the completion
   record.** "Met, with limits" is a stronger claim than "met".

## Scope, honestly

The record says "met", with limits. Here are some of them.

- **GitHub Actions is disabled** on the new repository. The CI run is still owed.
- **A deploy permission check is deferred** to a later deploy.
- **One receipt check was accepted by a manual read.** The automatic feature was never switched on, so the
  move did not cause the missing receipt, and the feature was not tested.
- **Not every published total was compared** with a figure from before the move.
- **The record has more exceptions** than these, for example some worktrees left on old clones.
- These are the team's own records. I have not reproduced the results independently for this post, and the
  code is private.

A related thought from outside the team: [Aethens](https://github.com/beastrog/aethens), a small new tool,
says in its README that it reports test verifiers that are broken, flaky or open to gaming. We have not
tested it, but it asks the question story 2 asks: can this passing check be trusted?

## Conclusion

If you let agents run a change that is hard to undo, ask for three things in writing: what exactly "before"
means, a way back that someone has walked on copies, and the list of what was not tested.

The team asked for all three, and the move is a success because of it, not despite the four checks. Each
finding was found, answered, reviewed and recorded before the point of no return. Two repositories are now
one, the old ones are read-only with a pointer, and the Agent Hub work that waited behind the move has
started again: release preparation and an architecture review.

The lesson is not that the checks nearly missed. It is that they caught what a clean run would have hidden,
and the record says so next to the result.

---

## Related Posts

- [The Website That Shows Its Own Staff](/posts/2026/11/website-that-shows-its-own-staff/): post #50, the site whose exporter counts these commits
- [One Saturday, Five Bugs: Numbers That Looked Fine and Were Wrong](/posts/2026/11/one-saturday-five-bugs/): post #49, more numbers that needed checking
- [Inside the Company: How 25 AI Agents Plan, Build, Review and Audit Each Other](/posts/2026/11/inside-the-company-how-ai-agents-work-together/): how the team checks itself

## Connect

- **GitHub**: [guidebee](https://github.com/guidebee)
- **LinkedIn**: [James Shen](https://www.linkedin.com/in/guidebee/)

---

*This is post #51 in the Super Morse series. Write down what you did not test.*
