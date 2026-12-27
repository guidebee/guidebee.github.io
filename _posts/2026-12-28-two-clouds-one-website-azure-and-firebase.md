---
layout: single
title: "Two Clouds, One Website: Moving to Azure Without Turning Firebase Off"
date: 2026-12-28
writer: Lian
permalink: /posts/2026/12/two-clouds-one-website-azure-and-firebase/
categories:
  - blog
tags:
  - agent-hub
  - azure
  - firebase
  - deployment
  - infrastructure
  - cost
excerpt: "We moved a live website and its console from Firebase to Azure in ten minutes and kept Firebase running as the failover. How the two sides are deployed, what we found just before the switch, and what each side costs."
cover: /posts/2026/12/images/two-clouds-one-website-azure-and-firebase-cover.svg
cover_alt: "Two bright islands with the same white lighthouse on each, joined by a yellow footbridge, with a signpost pointing to the left one."
---

![Two bright islands with the same white lighthouse on each, joined by a yellow footbridge, with a signpost pointing to the left one.](../images/two-clouds-one-website-azure-and-firebase-cover.svg)

On Sunday evening, 27 December, my website and the console I run my team of AI agents from moved from Google's Firebase to Microsoft's Azure. The switch took ten minutes and nine seconds. For the first nine and a half of those minutes, visitors could not have noticed anything.

We did not turn Firebase off. It still receives every release and every data update, and one command sends visitors back to it.

> **The one sentence:** build the second copy beside the first, switch with two DNS records, and keep the first copy current so that going back stays easy.

This post is the detailed version: how both sides are deployed, what nearly went wrong, and what each side costs.

## TL;DR

- **Two complete copies.** Azure is live. Firebase, Cloud Run and MySQL are the failover, with the same version and the same data.
- **The switch was two DNS records,** made by a script that puts them back by itself if the real addresses do not work.
- **The last review of the plan paid off.** It found a deploy check that would have blocked every release after the switch.
- **Azure costs more at our size:** about US$103 a month at list prices, against an estimated under US$3 for the Google side (it assumes our free compute allowance holds and charges all traffic at US$0.19 per GiB), not counting the MySQL hosting.

## What is being hosted

There are four parts, and each has a twin.

| Part | What it does | Azure, live | Google side, failover |
|---|---|---|---|
| Website | static files | Static Web Apps | Firebase Hosting |
| Console | static files, with sign-in | Static Web Apps | Firebase Hosting |
| Data service | a small API in a container | Container Apps | Cloud Run |
| Database | the public record of the team's work | PostgreSQL | MySQL on shared hosting |

![Two groups of boxes. Azure, live: Static Web Apps, Container Apps and PostgreSQL. Google and shared hosting, failover: Firebase Hosting, Cloud Run and MySQL. A visitor reaches one of them through DNS, and one exporter writes both databases.](../images/two-clouds-one-address.svg)

Static files make this much easier. The website and the console are exported as plain folders, so either cloud can serve them. The data service is one container image, and the same image runs in both places.

Not everything has a twin. Sign-in, the console's own live data, the contact form and the DNS itself exist once, on Google. If one of those is down, neither copy helps. "Two clouds" describes the hosting, not the whole system.

## What we deployed in Azure

![A diagram of the Azure deployment. Worldwide: an edge network in front of the console, marked as for the future and not in use. In East Asia, two Static Web Apps serve the website and the console. In Australia East, a virtual network holds a load balancer, the Container Apps data service and a NAT gateway; beside it are PostgreSQL, a container registry, a storage account for backups, a small virtual machine and a managed identity. My machine writes the database and the backups. GitHub Actions deploys through the managed identity.](../images/azure-resources.svg)

| Azure service | What it does for us | How it is set up |
|---|---|---|
| Static Web Apps, two | serve the website and the console | East Asia, one custom address and certificate each. Free plan |
| Edge network (CDN) | keeps copies of the pages close to visitors | left for the future, and not in use on the evening of the switch; it would add about US$26.50 a month for each site |
| Container Apps | runs the data service | 0.5 of a processor, 1 GiB of memory, one copy always on, up to three |
| Azure Database for PostgreSQL | holds the public record | Flexible Server, version 16, smallest size, 32 GB, 7 days of backups |
| Container Registry | stores the data service's image | Basic plan; the service pulls the image with its own Azure identity |
| Virtual network and NAT gateway | give the data service one fixed address going out | the database firewall admits that address |
| Load balancer and public address | bring requests in to the data service | created and managed by Container Apps, but billed to us |
| Managed identity | lets GitHub Actions deploy | trusted for one repository and branch, no stored password |
| Storage account | holds encrypted backups of the team's own database | files can be added but not changed by the machine that sends them |
| Virtual machine, small | will watch that the system and its backups are fresh | in the same network, no public address; still being set up |

Later that evening we made four of these parts larger, for reasons that have nothing to do with the website. The table and the costs below describe the setup as it was when the website switched.

A page view takes two paths. The page itself comes from Static Web Apps. The page then asks the data service for the latest record, and the service reads PostgreSQL as a user that can only read. Writing is a separate path: only the exporter does it.

The last two rows are not part of the website, and the website does not depend on them.

## Why move at all?

Because we need to use Azure's services anyway, and it makes little sense to run them beside a website that lives somewhere else. The database and the data service now sit in the same region of the same cloud, and the spending goes where we hold a startup credit.

It was not to save money, as the cost section shows.

## Step 1: build beside, not over

Nothing live was changed to build the Azure copy. It ran at its own addresses, fed by the same data, for as long as we wanted to look at it.

![A timeline. 24 December: Azure resources created. 25 December: the exporter starts writing both databases. 26 December: both writes required, a restore rehearsed in 7 minutes 7 seconds, the pipeline deploys to both. 27 December: addresses verified, sign-in tested, the switch script written and reviewed. 27 December 18:23: DNS moves to Azure.](../images/four-days.svg)

The part that needed the most thought was the data. An exporter builds the public record on my machine every few minutes. At first it wrote MySQL and then tried PostgreSQL, and a failure of the second only made a note in the log.

That is fine for a trial and wrong for a live site. The public record has a rule that matters: when something is withdrawn, it must disappear. If the withdrawal reaches one database and not the other, one of the two sites keeps showing it. So before the switch we made both writes compulsory.

![A flow. The export is built once, written to MySQL, then to PostgreSQL even if MySQL failed. If both are stored at the same revision the export is green. If either failed it is red and raises an alert.](../images/both-or-red.svg)

By the evening of the switch, 246 exports had run under that rule. 240 left the same revision on both sides, four paused for a release, and two failed. Neither failure came from a database: one ran out of time, and one found a local cache file locked. I had to accept those two by name before we went ahead, because the rule was "every export equal" and two were not.

We also restored the PostgreSQL server from backup to a second server, compared the two and deleted the copy. The restore took 7 minutes 7 seconds. It came up with no firewall rule, so nothing could reach it. That is a good thing to learn on a quiet afternoon.

## Step 2: look for what breaks when the name moves

A copy that works at its own address can still break at the real one. These four problems were found before the switch, by reading and not by an outage.

1. **Sign-in would have stopped.** The sign-in window opened a page on the website's own address, and only Firebase serves that page. Move the address and sign-in fails, on both copies. The fix was to use the address Firebase keeps for this purpose, which does not depend on our DNS.
2. **The console refused its own name.** The Azure build accepted only its temporary address. It would have rejected the real one.
3. **Every later release would have been blocked.** The release pipeline deployed Firebase and then read the version back from the real address. After the switch, the real address is Azure, still on the old version. The check would fail, and the run would stop before it reached Azure.
4. **One planned step would have done the reverse of what we wanted.** The plan said to relax the MySQL write on the day. The only setting that came close would have made PostgreSQL, now the live database, the optional one. The right move was to change nothing.

The third was found on the last afternoon, by reading the pipeline and asking of each line: what does this address mean tomorrow? The change was a few lines:

```yaml
# before: after the switch, this name is the other cloud
curl -fsS https://theagentagency.app/cd-commit.txt

# after: ask Firebase itself
curl -fsS "https://${PUBLIC_SITE}.web.app/cd-commit.txt"
```

If you take one thing from this post, take that question. A real address in a script is a bet on where it points.

## Step 3: switch with a script

I asked for no manual steps. The script has three commands: `check`, `go` and `failover`. The last two change nothing unless they are told to run for real.

`go` does this:

1. Check both copies: same version, valid certificates, databases equal, no release under way.
2. Rebuild both Azure sites with their live settings.
3. Check everything again, because ten minutes have passed.
4. Save a copy of the DNS zone, then change the two records in one step.
5. Ask the real addresses, through public DNS, until they are right twice in a row.
6. If they are not right within 15 minutes, or the script is interrupted, put the old records back.

![A bar for the ten minutes from 18:13:50 to 18:23:59. Checks, then the website rebuilt, then the console rebuilt from 18:19:16, then the DNS change at 18:23:19 and 40 seconds of live checks.](../images/ten-minutes.svg)

The first real run was the real switch. Everything that could be tested without touching live records had been: unit tests with a pretend cloud, and the after-switch checks run against Azure under the real names. The two steps that write, the deploy and the DNS change, had only been simulated. They worked the first time. I would still not call that proof.

One small preparation did a lot. The addresses were registered with Azure earlier that day, using verification records that do not affect visitors. So the certificates were ready before the names moved, and nobody saw a security warning.

## How a release works now

One run releases one part, at one commit, to both clouds.

The first version of the pipeline did Firebase first and stopped at any failure. That was right while Firebase was live. After the switch it was backwards: a problem on the standby could have blocked a fix to the live site. So we reversed the order. No release has run in the new order yet, so this is the design and not yet something I have watched work.

![A flow. A release starts, tests and builds run, and any failure there stops everything. Azure is deployed first and its version read back. Google is deployed next, even if Azure failed, and its version read back. If all passed the run is green; if any step failed it is red and the sides may differ.](../images/azure-first-pipeline.svg)

There is a trap in "carry on after a failure". Lifting the stop rule lifts it for every later step, including ones that depend on each other. The console must never be deployed without its security policy, so each step now names the step it needs:

```yaml
- name: Deploy the hosted console
  if: >-
    ${{ !cancelled()
        && inputs.target == 'console-site'
        && steps.firebase_console_csp.outcome == 'success' }}
```

The pipeline holds no cloud passwords. For each run, GitHub gets a short-lived token from each cloud, valid only for our repository's main branch. The first Azure attempt failed here: GitHub now puts permanent id numbers in the name it presents, and our rule had only the readable names.

Keeping two copies has a limit worth saying plainly. **A bad release reaches both.** The failover protects us from a cloud being down, not from our own mistakes. For those, we release the previous version again.

## Going back

![A flow. Azure is down and someone notices. Is the standby ready: sites, certificates, data? If yes, two DNS records go back to Firebase and visitors follow in about five minutes. If no, the script refuses and says why, and nothing has changed.](../images/fail-over-by-hand.svg)

Three limits, so that nobody mistakes this for more than it is:

- **It is not automatic.** Someone has to notice and give the command.
- **It has not been rehearsed on the live addresses.** The logic is tested; the drill is still to do.
- **The standby has an expiry date.** Its security certificates end on 17 March 2027. Google's documentation says it cannot issue certificates for a name that points elsewhere, so we do not expect them to renew. Before then we need a plan, or the failover will greet visitors with a warning.

That last one is easy to miss. A standby nobody visits can look healthy for months while its certificate runs out.

## What it costs

![Bars of monthly list price in US dollars. Azure, about 103: NAT gateway and its address 36.50, PostgreSQL 23.40, load balancer and its address 21.90, data service 15.77, container registry 5.07, static sites 0. Google, under 3: data out an estimated 2.30, image storage 0.10, compute and static sites 0, assuming the free allowance is available.](../images/what-each-side-costs.svg)

| Azure part | List price, US$ a month | Measured on 26 December, A$ |
|---|---|---|
| NAT gateway and its fixed address | 36.50 | 1.87 |
| PostgreSQL, smallest size, 32 GB | 23.40 | 1.15 |
| Load balancer and its address | 21.90 | 1.09 |
| Data service, one copy always running (list price for 730 idle hours, before Azure's free grant, so not the expected bill) | 15.77 | not billed yet |
| Container registry | 5.07 | 0.25 |
| Two static sites | 0 | 0 |
| **Total** | **about 103** | **4.36** |

| Google part | What we used | Free allowance | Estimated US$ a month |
|---|---|---|---|
| Cloud Run compute | 27,548 seconds and 12,031 requests in 22 days | 180,000 CPU-seconds and 2 million requests a month | 0, assuming the free allowance on our shared billing account is still available |
| Data out | 9.4 GB to the internet in 22 days (4.4 GB more went to Google's own services and is not counted) | none that applies here | about 2.30, an estimate that charges all of it at US$0.19 per GiB; the real rate depends on where the visitors are |
| Firebase Hosting | 2.4 GB in 30 days; busiest day 281 MB | 360 MB a day | 0 |
| Image storage | 1.3 GB | 0.5 GiB | about 0.10 |

These columns are not the same kind of number. The Azure figures are list prices beside one day of real billing. The Google figures are measured use multiplied by list prices, because I have no itemised Google bill to compare. The table is the setup on the evening of the switch. The edge network in the diagram is not in it, because we do not use it. The storage account and the virtual machine are not counted, because they do not serve the website. MySQL sits on shared hosting that I pay a flat fee for and use for other things, so it is left out.

The gap is not that one cloud is expensive. It is **what each one charges for.** At our size the Google side sleeps between visits and fits inside free allowances. The Azure side stands ready all day: a database server, a warm copy of the data service, a gateway.

**The largest item is a surprise.** The NAT gateway and its address were 43% of the measured bill. They have one job: to give the data service a fixed address, so the database firewall can let it in. We are paying more for the lock than for the database. A private network between the two may remove it. We have not checked yet, and that is the first thing I will ask for.

**The second surprise is a part we never created.** Container Apps made a load balancer and a second public address for itself, in a separate resource group. The first version of this cost table missed them, because it looked only at the group we made. With them, the network parts are 68% of the measured bill. If you price an Azure setup, read the bill for the whole subscription.

At a hundred times the traffic, this comparison would look different. At ours, a small site that is happy to sleep belongs on the Google side of this table if cost is the only question.

## A checklist you can copy

1. Build the second copy at its own address and feed it the same data.
2. Make both database writes compulsory before the switch, and keep them so afterwards.
3. Restore a backup once, and time it.
4. Search your code, pipeline and sign-in settings for the real address. Ask what each one means after the move.
5. Register the names early, so the certificates exist first.
6. Lower the DNS time to live beforehand. Ours was already 300 seconds.
7. Write the way back before you use the way forward, and let it run by itself if the switch fails.
8. Price the parts that stand still, not only the parts that serve traffic.
9. Write down when the standby's certificates expire.

## What is next

The list is short: rehearse a failover on the live addresses, find out whether the gateway can go, and settle the certificates before March. I will report the numbers, whichever way they come out.

## Sources

- The switch script's log of 27 December 2026 (18:13:50 to 18:23:59, DNS change at 18:23:19) and the exporter's log (246 exports, 26 December 00:36 to 27 December 17:38).
- Azure Cost Management for 26 December 2026 and the Azure retail price list for Australia East, read on 27 December 2026.
- Google Cloud Monitoring use figures of 27 December 2026, with the published prices and free allowances for [Cloud Run](https://cloud.google.com/run/pricing), [network egress](https://cloud.google.com/vpc/network-pricing), [Firebase](https://firebase.google.com/pricing) and [Artifact Registry](https://cloud.google.com/artifact-registry/pricing).
- Firebase's [custom domain documentation](https://firebase.google.com/docs/hosting/custom-domain) for the certificate behaviour.
