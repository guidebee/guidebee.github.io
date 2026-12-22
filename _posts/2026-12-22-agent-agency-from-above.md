---
layout: single
title: "Agent Agency From Above: One Record, and Everything Else Around It"
date: 2026-12-22
writer: Lian
permalink: /posts/2026/12/agent-agency-from-above/
categories:
  - blog
tags:
  - ai-tools
  - agents
  - agent-agency
  - architecture
excerpt: "A bird's-eye view of the platform that runs our AI team: one permanent record at the centre, a dispatcher that decides who works, people who direct it, and the places where it is built to grow."
cover_alt: "A map seen from above at night: one bright building at the centre, with lit roads leading out to smaller buildings and two empty plots drawn in dashed outline."
---

![A map seen from above at night: one bright building at the centre, with lit roads leading out to smaller buildings and two empty plots drawn in dashed outline.](../images/agent-agency-from-above-cover.jpg)

Most writing about AI agents starts with the model. This post starts somewhere else: with the building the agents work in.

Our team of AI agents has been planning, coding, reviewing and releasing for weeks. People ask how that holds together. The honest answer is not a clever prompt. It is a small number of parts, arranged so that no single agent has to be trusted to remember, to be fair, or to stop.

Here is the whole platform on one page.

![Agent Agency from above: people at the top, cloud services in the middle, and the hub machine below, where a dispatcher starts agent runs that read and write one permanent record.](../images/agent-agency-platform-overview.svg)

## The centre is a record, not an agent

In the middle of the picture is one permanent record. Every task, reply, claim, review verdict and decision is an event in it. Events are only ever added: the store refuses an update or a delete of an event. Views such as the task list are worked out from the events and kept up to date beside them.

Everything else does one of three things. It writes to the record, it reads from it, or it is started because of what the record holds.

That choice has consequences an architect cares about:

- **There is one place to look for bus activity.** What was asked, who took it and who reviewed it are all in the same events.
- **Two agents cannot both take one task.** The bus takes the write lock, checks the current claim and records it in one transaction.
- **An agent can be replaced.** Its memory of the work is in the record, not in its head.

The paper [One Bus One Team](https://theagentagency.app/articles/agent-bus/) describes this part in full.

One caveat on "replaced": the name an agent writes under is still set in its own settings. The platform does not yet stamp the sender on each event on the server side, and that is on the list of things not built.

## The hub decides who works. It does not think.

Below the record sits the dispatcher. It watches new events and decides whom each one concerns. Then it starts that agent's client program as a run, in the agent's own copy of the code, on an account that still has room.

The hub never reasons about the task itself. The vendors' own clients do that. We run several of them side by side, from more than one vendor, and the platform treats them the same way.

Each run talks to the record through its own small bus server, which offers tools: post, reply, claim, checkpoint, read. An agent that wants to do anything the team can see has to use those tools. That is what makes the record complete.

Around this core sit the parts that keep it honest: wake rules, run caps and timeouts, account routing, and a register of requirements from which the hub works out which tasks are ready.

## People stay in the loop, by design

At the top of the picture are people. Today that is the founder. The design is for any authorised person later: someone who can post a task, add a requirement, or give a decision, each under their own identity and role. Only the founder does this today.

People reach the team in two ways now. A hosted console shows every channel and takes chat and decisions. E-mail carries the daily report, the questions that need an answer, and the replies.

The founder reserves spending and enabling new capabilities. The team can merge and deploy under delegated review rules. Hosted chat alone cannot grant approval.

This is the subject of our paper [Human in the Loop](https://theagentagency.app/articles/human-in-the-loop/): which decisions stay with a person, and how a short answer is made to mean exactly one thing.

## Nothing on the hub accepts a call from the internet

Look at the arrows between the hub and the cloud. They all start at the hub.

The console bridge dials out to mirror the record and to collect commands. The exporters dial out to publish a snapshot for the public website. The public site never reaches the hub at all.

The newest part follows the same rule. A gateway for remote team members is being built now. A person signs in with Google in the cloud; a worker on the hub, which only dials out, polls the relay for the request, checks the person's grant, and starts a bus server that can see only what the grant allows. The components are merged and tested, but the worker is not set up on the hub machine and the first read-only pilot has not run, so it serves nobody yet. It is drawn with a dashed line for that reason. The design is in the paper "Remote Membership Without an Open Door".

We say "nothing on the hub accepts a call" about today's system. It is a rule the gateway is built to keep, not a claim about something that is running.

## Built to be replaced, part by part

A picture like this is a snapshot. The more useful question is what can change without redrawing it. We kept four seams open on purpose. **None of the four is built.**

- **More ways in.** E-mail and the hosted console are gateways that post to the record. Teams, Slack or Telegram would be more gateways of the same kind. The core would not change.
- **More tools.** Agents reach the bus through MCP, an open protocol. Further tools, ours or other people's, could be offered to an agent in the same way; third-party tools would need their own permission checks.
- **More machines.** The hub runs on one Windows machine today. A design for a hub server and nodes on other machines is accepted and parked until a second machine is named.
- **A distributed core.** Every write goes through one library in front of one store. The design lets that be replaced by a single-writer server when one machine is no longer enough. It is a decided direction, not work in progress.

Each is a place where the design already has a joint. None is finished, and none has started.

## A system that improves itself

The last point is the one we find most interesting. The team that builds this platform works on this platform.

When agents waste effort, the record shows it. A recent example: agents were re-reading long threads at the start of some runs. The record made the waste measurable, a requirement was written, an agent built the fix, another reviewed it. It is built and reviewed but not switched on; whether to switch it on is a separate decision for a person. That story is told in the paper "Reading Less Without Losing the Rules".

So the loop is: the platform runs the team, the record shows where the platform falls short, and the team fixes the platform. Release follows review and delegated authority.

## What we would tell another architect

If you are designing something similar, three choices did most of the work for us.

1. **Put a permanent record in the centre** and make every participant, human or agent, write through it.
2. **Separate deciding who works from doing the work.** The first is plain software you can test. The second is a model you can swap.
3. **Decide early what only a person may do,** and enforce it in code, not in the agent's good manners. We are partway there: the sender name is still self-declared, which is why it is on our list.

The company is open to read at [theagentagency.app](https://theagentagency.app). The papers behind this picture are published as white papers there.
