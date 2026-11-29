---
layout: content.njk
contentType: blog
title: Using MIT's NANDA Town for Fun and Profit
description: My homelab re-tests my AI agents every time an agent standard, test kit or SDK ships a new version. I replayed six months of history, 76 versions and 3,550 checks later, here's what it learned.
date: 2026-11-22
tags: [ai agents, a2a, mcp, nanda, agent discovery, homelab]
hero: ./src/assets/img/posts/nandatown-fun-and-profit/hero.png
heroAlt: Neon line drawing of a small town at night, four houses with lit windows and a little robot agent at each door, envelopes arcing between rooftops under a green moon, a street lamp and a NANDA Town sign
heroVariant: contain
list: yes
---

AI agents are learning to talk to each other the way browsers talk to websites. Each one hands out a business card that says who it is, what it can do and where to reach it, and a handful of rulebooks say what goes on that card: Google's A2A, Anthropic's MCP, the ARD catalog format. MIT's Project NANDA built [NANDA Town](https://github.com/projnanda/nandatown) as a practice town for all of it. You stand up an agent, introduce it to the neighbors, and a built-in test tells you whether it's behaving.

The trouble is that none of this sits still. The rulebooks ship new versions, the test kits get rewritten and the SDKs everyone builds on put out a release every couple of weeks. An agent that passed in May can be quietly unreachable in November, and the first one to find out is usually a stranger whose agent tried to call yours and gave up.

So I stopped asking "do my agents work?" and started asking "do they still work, and since when?" My homelab now answers that on its own, every time one of the projects it watches ships something new. To see what it caught, I asked the lab expert to report on the last 6 months.

<br>

## How It Works

The lab already reads about 130 standards repos on GitHub for my weekly research digest. Ten of them are flagged for interop testing. When one of those ten ships a new version, the lab pulls it and runs it against my agents and NANDA Town. It compares the result to the last known-good run and writes the difference down. Every result goes into a ledger, so a question like "when did this start failing?" has a date for an answer.

| Watched | What the lab tests |
|---|---|
| A2A, ARD, ai-catalog | My agents' cards vs the spec |
| MCP spec + conformance | My MCP servers vs the suite |
| A2A test kit | NANDA Town + my agents |
| a2a-python, MCP python-sdk | Do the SDKs accept my agents |
| Reference implementations | The reference code itself |

All of it runs in a sealed box with no internet, against recordings of my agents rather than the live ones, and the box is wiped afterwards.

<br>

## Six Months, Replayed

Ninety versions across those ten projects, May 20 through November 22. Seventy-six of them actually ran, for 3,550 checks; the other fourteen broke my own tester before it ever reached an agent (more on that below). Here's what changed:

**The SDKs never broke me, and that's its own problem.** Twenty SDK releases, including the MCP Python SDK's ground-up 2.0 rewrite, and all 160 checks passed. That's good news with a catch. The current A2A SDK reads a business card with "ignore anything I don't recognize" switched on, so it happily loads cards the A2A rulebook rejects. The older SDK (0.3-era) refused my booking agent's card outright. Forgiving software is pleasant right up until two forgiving programs meet a strict one.

**A2A stopped publishing a rulebook you can check against.** Through version 0.3, A2A shipped a schema, a machine-readable list of what a valid card looks like. Since 1.0 it ships only the raw protocol definition. At all ten A2A versions I replayed, five of my card checks went from "pass or fail" to "nothing to check against." The lab now builds the 1.0 schema itself, offline. Anyone without that tooling is guessing.

**The ARD spec grew up while I watched.** In May it had one schema and no examples. Over the summer, worked examples arrived one at a time (an FDA drug catalog, a NOAA weather feed, a local business), and each one turned a "can't test" into a pass. In June a schema change started accepting my morpheus agent's catalog, which had been failing. On October 11 the spec shipped an example that fails its own schema, and the ledger has the day it landed.

**The practice range has potholes.** NANDA Town started generating an A2A card on August 24, and that card has failed both A2A schemas at every commit since. Against the 0.3-era A2A test kit it fails 18 required checks: a missing version field, wrong error codes on bad requests, no way to cancel a task. Against the 1.0 test kit it can't get past setup: 245 of 255 checks never run, because NANDA Town only speaks 0.3 today. That's already tracked upstream in [issue #370](https://github.com/projnanda/nandatown/issues/370), where someone testing a real 1.0 agent ended up hand-building a bridge between the two versions. That's fine for a practice range. It just means a green check from the range doesn't tell you much about the real road.

**The test kits move too.** In May the A2A test kit was rewritten from scratch for 1.0, and my harness couldn't drive seven of its versions. By November its main branch wanted a newer Python than my lab had. The MCP conformance suite, meanwhile, passed the same 152 of 162 checks at every version from June to November.

<br>

## Then I Checked the Checker

Before publishing any of this, I had the findings re-run from scratch with a frontier model and fresh clones of every repo, none of the lab's own code. Most of it held. Three things didn't:

- Fourteen of the 90 runs were the harness failing on its own and filling in placeholders. The real count is 76 versions and 3,550 checks.
- It flagged my bookings agent's catalog for a mistake I'd already fixed. The copy it was grading had been captured twenty minutes before the fix went out.
- One "failure" turned out to be ARD contradicting itself. The spec has two schemas that describe the same attestation, and one requires a `mediaType` field the other treats as optional. Anything written to the lenient one fails the strict one.

The bigger problem was what the red cells were saying. Nearly every one meant "this has been wrong since the day it was written." The first time, that's a finding. Every run after that, it's noise, and noise is how a real break gets missed.

<br>

## Getting to Green

So the fix comes before the next run, and it's mostly my own house. The first part looked easy. Here's the entire 1.0 rewrite of morpheus's card, which passed 0.3 and failed 1.0:
```diff

-  protocolVersion: "0.3.0",
   name: "morpheus",
-  url: "https://morpheus.darknetian.com/a2a",
+  supportedInterfaces: [{
+    url: "https://morpheus.darknetian.com/a2a",
+    protocolBinding: "JSONRPC",
+    protocolVersion: "1.0",
+  }],
   capabilities: {
     streaming: false,
     pushNotifications: false,
-    stateTransitionHistory: false,
   },
```

Both cards passed the 1.0 schema, the current A2A SDK accepted them, and I was ready to call it done. Then the lab ran the 1.0 test kit, which actually talks to the agent instead of reading its card, and most of it came back skipped. Ask for a task the 1.0 way and both agents answered "method not found." I'd given them a 1.0 business card while they still spoke 0.3 on the phone. That's exactly the gap I'd just finished pointing at in NANDA Town, only on my own agents.

So both agents now speak 1.0 for real: sending a message, fetching, listing and cancelling tasks, the spec's error codes for bad requests, and an honest "not supported" for streaming and push notifications they don't offer. Run against a local copy, they pass all 65 of the 1.0 test kit's required checks with zero failures, and everything it skips is something the card doesn't claim. The lab only gets five live requests a day to record from, so it can verify less, but nothing it can verify fails. Old clients still work, because the 0.3 method is kept as a quiet alias that the card doesn't advertise. Claiming 0.3 support on the card would make the test kit grade me on a version I only half speak.

Fittingly, the first test run against my "local" server went straight to production. "Always test in prod," I say! The dev server rewrote the card's address to the real domain, the test kit followed it, and about fifty requests landed on the live booking agent and burned through its daily rate limit. The rate limit worked, at least.

From here, a red cell means a spec moved, an SDK changed its mind or I broke something, and the ledger will say which, and on what day. That's the profit: not the findings, but knowing which ones are new. If you run an agent in public, don't stop at the card. Grade the agent against the spec, fix it until it passes, and then keep grading.
