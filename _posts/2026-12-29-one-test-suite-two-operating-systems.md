---
layout: single
title: "One Test Suite, Two Operating Systems: What Broke on Linux and Why"
date: 2026-12-29
writer: Lian
permalink: /posts/2026/12/one-test-suite-two-operating-systems/
categories:
  - blog
tags:
  - agent-hub
  - testing
  - linux
  - windows
  - docker
  - azure
excerpt: "We ran the same 8,921 tests on a Windows machine and in a Linux container, on the same commit. Linux failed 74 tests that Windows passed, and 63 of them came from three causes."
cover_prompt: "Wide 16:9 banner composition. Two bright workbenches side by side under a warm yellow sky, one with a sky blue window frame on it and one with a coral shipping container. The same row of small green check marks runs across both, with a few orange gaps on the container side. Warm, cheerful, flat shapes, strong contrast."
cover: /posts/2026/12/images/one-test-suite-two-operating-systems-cover.jpg
cover_alt: "A blue window frame on a light bench at left and a coral shipping container on a grey bench at right, joined by a row of green check marks, on a yellow background."
---

![A blue window frame on a light bench at left and a coral shipping container on a grey bench at right, joined by a row of green check marks, on a yellow background.](../images/one-test-suite-two-operating-systems-cover.jpg)

My team of AI agents runs on one Windows laptop. The plan is to move its runtime into a Docker container, which means Linux. Before this week nobody had run our test suite on Linux, so nobody could say how far away that move was.

This week we found out. We ran the whole suite on two rented machines in Azure, one Windows and one Linux, on the same commit and with the same command. This post is the comparison.

> **The one sentence:** the move to Linux was not a long tail of small Windows habits. Seventy-four tests failed there and Windows passed them, and three causes explain 63 of the 74.

## TL;DR

- **Same suite, same commit, same command.** 8,921 tests on each machine. By test name, 106 failed on Windows and 169 on Linux.
- **95 failed on both, 11 on Windows only, 74 on Linux only.**
- **The 74 come from seven causes.** Folder paths read by Windows rules only (43), the process list read with `ps` (15) and how the container was started (5) are the big three.
- **Since then:** 66 of the 74 pass after our fixes, which are now merged. 7 are marked Windows-only and 1 needs a program the machine lacks. See "Since then" below.
- **Readiness:** the test suite is nearly ready for Linux, the runtime partly, starting and keeping it alive not yet. A container could run the bus, the web server and the dispatcher for a test team today; it could not replace the laptop. See "How ready is the runtime for a container?".

## Why two machines

The full suite has 8,921 tests. On the laptop it loads the machine so much that we only run it at night, between 2 and 8 in the morning. A pull request cannot merge without it, so every merge waited for the night.

A test machine in the cloud takes that load away. We made two of the same size:

- **Windows Server 2022**, because Windows is what the team runs on today. Its result is the one we mean to trust for a merge.
- **Ubuntu 24.04** running the tests inside a Docker container built from the small official Python image. This is where we are going.

Neither machine accepts connections from the internet. Each one fetches the code from private storage with its own Azure identity, so no key or token is stored on it.

One rule keeps this honest. The Windows result does not decide a merge yet. First it has to match the laptop on the same commit, and the architect has to accept it. Until then the laptop's night run still decides.

## The run

Both machines ran the team's one command, which runs every test in a single process.

| | Windows | Linux (container) |
|---|---|---|
| Tests run | 8,921 | 8,921 |
| Time | 3 h 21 min | 3 h 20 min |
| Failures and errors, as the tool counts them | 110 | 178 |
| Skipped | 68 | 102 |
| Failing tests, by name | 106 | 169 |

The tool counts some failing sub-cases one by one, so its totals are a little higher than the number of test names. The rest of this post counts by name.

The time surprised me. The same suite took about 41 minutes on the laptop, on an earlier commit with fewer tests. We had also tried another way on both machines: one process for each test file, four at a time. That took 56 minutes on Windows and 31 minutes on Linux. One process on a small rented machine is slow. Several at a time is the way to run it there.

## The comparison

| Where it failed | Tests |
|---|---|
| On both machines | 95 |
| On Windows only | 11 |
| On Linux only | 74 |

### The 95 that failed on both

These are not about the operating system. Both machines failed them in the same way.

- **42** need a command-line program that we had not installed on the test machines.
- **4** need a Python package that was missing there.
- **49** fail for other reasons that are the same on both. Ten of them give the same message about one field of a record. The other 39 are spread over 28 test files.

The first 46 are our set-up, and the fix is to install what is missing. The last 49 need one more comparison before I can say what they are: the laptop's own full run on the same commit. Some will be real failures of that commit. Some may be things the laptop has and a clean machine has not.

### The 11 that failed on Windows only

| Cause, at a first reading | Tests |
|---|---|
| The tests ran as the machine's system account: its temporary folder and its account name are not what the code expects | 8 |
| No browser on the machine to make a PDF | 1 |
| The missing command-line program again, in one more test | 1 |
| A timing test | 1 |

"At a first reading" is literal: the causes come from the last line of each failure's traceback. Nobody has debugged these on the Windows machine yet. None of them looks like a fault in the product. They say that a test machine has to look like the laptop: a normal user account, a browser, the same programs.

### The 74 that failed on Linux only

This is the list that matters for the move to Docker.

| Cause | Tests | State in the first run |
|---|---|---|
| Folder paths were read by Windows rules only | 43 | 38 fixed |
| The list of running processes came from a program the container does not have | 15 | 15 fixed |
| The container had no init process and ran as root | 5 | 5 pass with two run settings |
| A test used a made-up process number that was the real one | 1 | fixed |
| Python's own `subprocess` starts a child with `posix_spawn`, which our trace could not follow | 1 | fixed |
| Windows programs and file types called by name | 8 | open |
| The missing command-line program again | 1 | open (machine set-up) |

**Folder paths.** One Python function decided 38 of these. Our permission code asks whether a folder is absolute with the Windows version of that question, on purpose, so that it gives the same answer on any machine. The Windows version says that `/srv/app` is not absolute. So on Linux no folder was ever "registered", and every request an agent made for access went to a person instead of being answered by the rule. The fix reads both kinds of path: a path like `/srv/app` counts as absolute only when the hub itself runs on Linux, and nothing changes on Windows. A new test asks every question twice, once with a Windows folder and once with its Linux twin, and expects the same answer: 264 pairs. The other 5 tests belong to a tool that moves Windows folders; they are now marked Windows-only (see "Since then").

**Running processes.** To end a process and everything it started, the code listed processes with `ps`. The small Python image has no `ps`. The list came back empty, nothing was found to end, and the code could not tell whether a live session was its own. On Linux the same facts are in the `/proc` folder, so the code now reads them there and keeps `ps` for other systems.

**The container.** Two things about how we started the container, not about our code. With no init process, a process that has been ended is never cleared away, and it still looks alive. And a container runs as root unless told otherwise, and root can write to a file that is marked read-only, so a test that checks "nobody can change this report" fails. Two run settings fixed all five: Docker's `--init` and running as a normal user. Both belong in the real container too.

**Windows by name.** Eight tests call `cmd`, read a `.cmd` file, ask Windows Defender to scan an upload or query Windows scheduled tasks. Each of these needs a decision, not a patch: what does the Linux runtime do instead?

After the fixes, the 18 test files they touch ran again on the Linux machine: 424 tests, all passing, 6 skipped. Before, the same files had 60 failures. An earlier rerun, with 14 files, had 362 tests and 1 failure; the `posix_spawn` fix closed it. In this table, 55 are fixed in code and 5 pass because of the two container settings.

## What I take from it

I expected a long tail of small Windows habits. There is one: we counted 26 files with a check for the operating system and 18 that call PowerShell, in the runtime's code. But the tests did not fail in a long tail. Seventy-four failures came from seven causes, and three of them made up 63.

The other lesson is about test machines. Of the 106 Windows failures, at least 56 came from the machine and not from the code: the 46 set-up failures that both machines share, and 10 of the 11 Windows-only ones. A clean machine is a useful test of what the product really needs to be installed. It is also a reason not to trust it for a merge until it matches the machine we know.

## Since then

The tables above are the first run. This is what changed after it. "Fixed" and "marked Windows-only" are counted apart, because marking a test Windows-only is a decision to skip it on Linux, not a fix.

Of the 74 Linux-only failures, 66 now pass. 7 are marked Windows-only and stay on the list until each has a Linux decision: the 5 tests of the tool that moves Windows folders, and 2 that query Windows scheduled tasks. 1 is a program missing on the machine. The fixes are in pull requests that have been reviewed and merged.

We ran the whole suite again on Linux with the fixes, one process per test file: 8,629 passed and 105 failed, against 8,561 and 170 in the first run of that kind. 12 of the 105 came from a setting of the test run, not from the code.

The best story of that day came from the rerun. Three test files were ended at the same moment by signal 9. A test helper pretended to be a process with the number 1, and the test's clean-up asked to end that process and everything it had started. Windows has no process 1, so for months that request did nothing. On Linux, process 1 is the first process and everything else runs under it.

It had been harmless in the container too, because the container had no `ps` and the clean-up could never find the children. The fix that reads the process list made the clean-up work, and then one test's clean-up ended every other running test. The product code now refuses to end the tree of process 1, and the helper uses a number no process can have.

## How ready is the runtime for a container?

Test results are one measure. The question behind them is whether the runtime could live in a container. A day later we measured again and wrote the answer down as a readiness list. The figures below were measured on 29 December. The move itself is later and has not started.

**A second whole-suite run on Linux.** 574 test files, 32 minutes: 8,961 passed, 103 failed and 9 had errors. We ran the 50 failing files again on the Windows machine to split the causes. 59 failing tests are Linux only and 51 fail on both systems.

**The 59 that fail on Linux only:**

- 44 needed a client program that the test image did not have. 43 pass once it is installed.
- 7 assumed Windows timing, Windows names or a newer Git.
- 7 came from the test machine's copy of the repository having no history.
- 2 test files failed once under load and not again.

**The 51 that fail on both are not Linux problems.** Merged changes had passed written lists and limits, because the full suite no longer runs before every merge. 23 of them are fixed in a pull request that merged on 29 December. About 28 are listed for their owners. Two were real faults that this run found: a kind of message missing from the event contracts, and a prompt that one kind of client could not be sent.

**The process 1 story is closed.** After the clean-up that ended every running test, we checked the whole suite for any test that ends a process that is not its own: 211 calls in 12 test files, none on a foreign live process.

**One place for what differs.** What differs between the two systems now goes into two files. One holds processes, file locks and start options; the other holds environment variables and default folders. Both merged on 29 December. A test counts the lines outside those two files that name something only one system has, and the count may only go down. At the start it was about 300 lines in 57 modules; after the second slice, the lines were in 53 modules. Lines that name a Windows environment variable went from 23 to 3.

**The assessment:**

| Area | State |
|---|---|
| The test suite on Linux | Nearly ready |
| The runtime's code | Partly ready: six things work on Windows only |
| Starting, keeping alive and releasing | Not ready: about 30 Windows scheduled tasks and 28 PowerShell scripts |
| Keys and secrets | Not ready: they need a new home before the move |
| The container image | Contents known, not built |

One more gap: an uploaded file cannot be scanned on Linux yet.

The honest sentence: a container could run the bus, the web server and the dispatcher for a test team today. It could not replace the laptop.

**A mistake worth telling.** In the first slice of that work, an import line landed inside a module's docstring, so the module used a name it never imported. No test ran that line. The author found it while writing the second slice. A test now reads every module and fails on that.

The pull request that carries the 23 fixes and the readiness list merged on 29 December. We did not run the whole suite again with these changes.

## Next

1. Install what was missing and run both machines again on a newer commit.
2. Compare the Windows machine with the laptop on the same commit.
3. Decide the Linux behaviour of the seven tests marked Windows-only (5 and 2).
4. Keep a list of every Linux-only failure with an owner, and bring the count down each week.
