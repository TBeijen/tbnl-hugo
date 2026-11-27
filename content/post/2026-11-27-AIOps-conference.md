---
title: AI Transforms the Workforce recap
author: Tibo Beijen
date: 2026-11-27T15:00:00+01:00
url: /2026/11/27/ai-transforms-the-workforce
categories:
  - articles
tags:
  - Conference
  - AI
description: Some take-aways of the conference "AI Transforms the Workforce" that took place on 2026 November 26 in Hoofddorp
thumbnail: 

---

Recently I attended the conference [AI Transforms the Workforce](https://luma.com/2hqw3wz8). As described by the event itself:

>​ A conference for the people putting AI to work inside their organisations, and for everyone still working out whether, where or how to start.

Just 4 talks and a panel session, leaving plenty of room for 'the hallway track'.

The focus on 'inside organisations' and speaker roster promised plenty of depth, and the event did not disappoint.

Note: My bias is towards security, digital autonomy, platform engineering and team topoligies. So that certainly shapes the things I picked up from the talks and the way I interpret them.

## Jan Saas, GLBNXT

Central in Jan's talk was a focus on data.

Every request follows 7 steps:

* Person - says what he needs
* Interface - prompt, files, context
* Model router - routes by policy
* Model - inference on GPUs
* Retrieval - Vector search, RAG
* Your systems - Tool calls via API
* Logs and traces - Prompts, tool output

Follow the data. At every step ask:

* Where is it processed?
* Where is it stored?
* What rules apply?

> You can't oversee an agent if you don't know where the data went

In interesting example, highlighting the importance of having control over where data goes under one's own conditions, was intercepting and scrubbing PII before it ends up in a request to a model. (This is pointless if data has already left the span of control).

Also illustrated was controling model availabilty based on regulation and risk. Which for on organisation could result in a set up like this:

| Department | Models available       |
|------------|------------------------|
| Develoment | NL + EU + US (frontier) |
| Finance    | NL + EU                 |
| HR         | NL                      |

Fully controling data is only possible when controlling the whole stack. From hardware all the way up to the interace. This obviously aligns with [GLBNXT](https://www.glbnxt.com/)'s business model, providing a sovereign European AI platform.

## Thomas Jajeh, Vertage

This talk focused more on the cultural change organisatios and people (need to) go through to leverage AI. Quote from a slide:

> Without a high-performance culture, outcomes-based work becomes language rather than reality

A theme that poped up on multiple occasions, was decentralisation:

Forward Deployed Engineers: Does not scale. One rather should focus on enabling the end users to leverage AI themselves.

Financial decisions: "Was the 10k token spent worth it?". Sometimes it is, sometimes it isn't. Team lead can make the judgement call. Central finance department can not.

This last point remembered me of a talk I saw back at [FastFlowCon 2025](https://www.fastflowconf.com/ffc-nl-2025): ["Team Topologies is not enough; you need a management model to match!"](https://www.youtube.com/watch?v=9XpwxsfEdFg). If budgeting is a yearly ritual that takes a month, that has an effect on agility and autonomy. Unlocking the potential of AI effectively, is taking team autonomy to the next level.

Illustrating the mindset shift is ['FAAFO'](https://itrevolution.com/articles/the-value-of-vibe-coding-or-the-good-faafo/) (Fast, Ambition, Autonomy, Fun, Options).

## Vincent Berg, Anvil

"Festina Lente" was the recurring theme. Both hurry but also be slow.

Hurry:

* Patch exploited bugs in hours
* Detect in minutes
* Revoke keys in minutes

Slow down:

* Verify AI findings first
* Let agents in slowly
* Name an owner for every agent

Patch in hours: Illustrative was how Amazon honeypots logged attempts on PHP2Shell _4 days_ prior to disclosure. This is something seen in general: Commits to open source projects becoming cues for bad actors to probe for vulnerabilities.

Detection and fast revoking of credentials: Railway was breached via CI within 24 hours (not that fast even). A competitor was breached in a similar way and took 9 hours to notice. Do you know where your API keys are, what they allow and what the effect is of immediately revoking?

Verify AI findings: Mythos made the headlines. [Project Glasswing](https://www.anthropic.com/glasswing) yielded 37.966 findings. Only 217 of those resulted in fixes.

> Findings became cheap. Fixes didn't

Let agents in slowly. Phrased as "Keep agents at arms length". Sandboxes. Disposable environments. Short lived least privilege credentials. All essential for operating agents securely.

Name an owner for every agent: "An agent can not be held accountable. Its owner can". Once again Railway was an example, since one of its employees agents tried to hack a competitor. Which was initially dismissed by Railway's CEO by "the models are getting a bit good".

Mentioned in the talk as well:

The "Screw you Europens. No fable for you!"[^footnote_soup_nazi] scenario. Could be geopolitical, could be scarcity. Now what?

Canary tokens. I've seen that mentioned elsewhere as well. Very effective way to detect compromised systems.

Asked about IAM in this era of agentic workloads: That's a whole topic in itself, not fitting in a half hour talk. Complex, how does one define Agent X acting on behalf of Agent Y acting on behalf of user A? Regardless of implementation, basic practices such as least privilege, short-lived credentials and activity monitoring are the foundational layer that needs to exist and goes a long way. 

## Sara van de Moosdijk, AWS

A talk about picking the right model. Or, via fine-tuning, create it yourself.

On that last option: You probably don't need fine-tuning models. Do prompt engineering, context engineering and RAG first.

Throughout the talk some good practices were mentioned:

* Right-sizing models. Yes, Opus and Fable are great. But for a lot of tasks you don't need them
* Be able to switch models. "This Anthropic model is now deprecated". Which leads to:
* Evals & Evaluation data sets. Without them, switching models becomes a leap of faith. Or risky and, because of that, impossible. 

Which all fits together and aligns with GLBNXT's talk as well: If you own the model, which for a great number of processes could be feasible, you control data, and avoid unexpected deprecations.

Some interesting mentions:

* [Catastrophic forgetting](https://en.wikipedia.org/wiki/Catastrophic_interference). As described by wikipedia: "The tendency of an artificial neural network to abruptly and drastically forget previously learned information upon learning new information". Interesting: Fine-tuning on top of Nova using Bedrock gives access to the underlying training data, which helps mitigating this effect.
* In the context of evaluation: Always favor determinism over 'llm as a judge'. I couldn't agree more.

Also use cases of custom models were illustrated, including [Genesys](https://www.genesys.com/), where AI listens in on real conversations and pulls relevant data in real-time for the operator to use[^footnote_call_center].

## Panel talk

The panel talk covered various topics, including:

How will jobs change? Jobs change from doing to directing. Not just software engineering, but everywhere. Since LLMs can't be held accountable, the risk was mentioned that some jobs turn into BS jobs. Basically being the fall guy/gal for systems that no-one understands but somebody needs to be responsible for.

Who owns context? This should involve security and legal. Built in from the start, not as an afterthought.

Be pragmatic. Don't build everything. Buy and pull things into your world using MCP.

Training and awareness is important.

## Take aways

This was a great event. AI community can be anything from "solo-enterpreneurs vibe coding apps while walking their dog"[^footnote_vide_coders] to "large organisations struggling to not see their data end up on the internet". And the maturity of the content definitely made it suitable for the latter. Not ignoring the former by the way.

As concluded in the hallway track: Some things sound different but are not that new. Data warehouses and data lakes (or swamps) become "context engineering". Evals are automated tests, just slightly different. Fear-mongering was a cybersecurity marketing strategy well before AI.

A day well spent. Till the next one!

[^footnote_soup_nazi]: Yes, that's [a reference](https://www.youtube.com/watch?v=1jSTiKHOFEI).
[^footnote_call_center]: That's the good way of customer service. Of course there's the dreaded [virtual assistant](https://www.genesys.com/capabilities/virtual-agents) as well.
[^footnote_vide_coders]: Don't get me wrong. It _is_ impressive. But the agility and risk-tolerance of small/solo orgs is usually entirely different than large orgs.