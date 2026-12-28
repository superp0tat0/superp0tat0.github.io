---
title: "Building a team agent for a ranking team"
layout: post
date: 2026-12-27
permalink: /team-agent
sitemap: false
noindex: true
---

I started at Reddit on the display ads ranking team, working on PCTR. As I got to know the team's work, and with my own side interest in agents, I started to notice parts of our workflow that could be improved, so I began building a team agent. At first I only meant to write a few skills to take over the repetitive steps, but over time it grew into a more complete team agent that fits what the team needs.

In this blog I want to talk about how a small team can approach a business problem on its own: the problems we ran into, and the ones we were able to solve. Because of an NDA, I won't go into the specific design or the technical details of how the agent is built.

## Why I built a team agent

I work as a machine learning engineer on an ads ranking team at Reddit. When we run an experiment, the whole process is long. It starts from building a feature or changing the model, then offline experiments, then preparing the online experiment: setting up the model servers, preparing the test lane, scaling up the volume and deploying the variant online. After the experiment runs, there is the report, the common analysis, computing the feature cost and the ROI, and writing the launch documentation. All of this used to be done by hand by the MLE.

There was another problem. We own the model, but people from other teams also make changes on it. For each of those teams, our team lead had to pair one of our MLEs with their engineer to work through the process together. One of my first projects was exactly this: pairing with someone from another team and helping them run their experiments.

This wastes a lot of resources, since a whole MLE is tied up just to guide another team member through the process. On top of that, there was no unified standard. For example, there are online logging features that need to be applied to every variant. Instead of doing it once for everyone, each person did it separately, and the communication cost was high. Analysis and feature calculation were the same, since everyone had their own way of computing things, so the numbers would differ, more or less, from one person to the next.

Drawing on what I had learned at Loblaw and BCG, I started building a team agent to solve these problems and to reduce the everyday workload of the MLE, especially the small, repetitive tasks that are both easy to get wrong and slow. Writing the report is a good example. It used to take at least a full day of paperwork after every experiment, and now it is fully automated, with the report populated automatically.

## How I designed it

The first thing I ran into was that the team's data lived in many different systems, and getting to it was not always reliable. So the first step was to set up the connectors and tools the agent needed, and to put a permission layer around them. The agent is given broad read access but very limited write access, so it cannot take high-risk actions on its own, such as changing how much traffic an experiment receives.

The next question was how to design the tools the agent is allowed to use. I started out only writing skills, but I soon hit a problem: how do I keep the model from making things up, especially when the work involves a lot of numbers? Left to decide on its own, the model would sometimes ignore the data I pointed it to and go read something else when it judged that data looked off.

My answer was to let it work only through a fixed set of scripts and tools, like a recipe. It can read the data and run the steps only through these tools, which keeps the results consistent, and without them it has no access at all. This keeps the agent inside the guidelines instead of improvising.

The last piece was making the work checkable. I added a logging layer, so every action the agent takes and every number it produces can be traced back to the instruction behind it. If someone doubts a number, they can open the log, see how it was computed, and find where it went wrong if it did. The same goes for which tools were used.

## Safety and evaluation

Two parts of this work matter more than almost anything else, and both are easy to underrate. The first is safety. The agent acts on a system many people depend on, so it needs firm limits on what it can change, and any mistake should stay small. The second is evaluation and verification. Because people act on the numbers and the actions the agent produces, there has to be a dependable way to tell whether it got something right, and to catch it when it did not.

## How it was adopted

At first people were not confident in the agent and did not reach for it on their own. So we started with the work that took the longest and that nobody enjoyed: the report after each experiment, which meant collecting data from everywhere and computing the numbers by hand. Once the agent could generate that report in one step, people had a reason to use it, and that became the way in.

From there, use of the agent spread to other parts of the work. One was cleanup, such as clearing the model servers and training pipelines left behind after each experiment. Another was onboarding people from other teams: instead of pairing an MLE with them, we let them use the agent to prepare their pipeline and tell us how it felt, and their feedback is where most of the user-experience improvements came from.

It started inside my own team, around a dozen engineers. Over time it grew from the PCTR model to the PVTR (predicted view-through rate) team, and counting the sibling teams, more than 50 engineers now use this workflow.

The impact reached past the engineers. The change did not only save the MLEs time; it was also valued by the leadership and the product managers. They no longer had to read each variant's report on its own. With one consistent format, they could see how the different variants compared and judge the results more clearly, which took a real load off them. One director said he could not live without it anymore.

## Expanding the agent

Later I added more to it, such as skills for common jobs like debugging and the kind of analysis the team does often. Each of these needs some basic context to work, for example where the logs are and what to look at, so I kept that context in one central place the agent can draw on. Over time it grows into a shared knowledge base for the team.

## How far the agent can go

The agent turned out to be very good at assisting research and making people faster, but letting it drive research on its own is a different matter. When I had it propose its own hypotheses, especially ones meant to move a top-line metric, the results were not that strong. Its hypotheses are built on existing knowledge, and the engineers, especially the MLEs, already have that knowledge. They have usually thought through the options, so what the agent suggests is often something they had already considered, or already tried and set aside.

Where a fully automatic agent did better was finding useful features across different models, rather than running a whole experiment from end to end. Efficiency is the catch. If the agent spends a lot of compute to run experiments but succeeds less often than a person, the cost becomes a real concern. This does not mean auto research cannot work. It can, but from what I have seen so far, people are not that eager to hand their own research to it. So the better order is to make the MLE's day easier first, and come back to auto research later to see how it does.

## Small agents, not one big one

Building software has become much cheaper, so for work inside a company I would rather build small agents than one big one. A small agent can sit close to how one group actually works. My team is about a dozen people and we mostly share the same use cases, but another team, like data science, can work in a completely different way.

To use what another team has built, I would not merge everything into one giant agent. Instead I would reach their piece through MCP and use only the part I need. That also keeps governance manageable, since a single huge agent is much harder to govern. A big, general agent makes more sense when you are serving a broad audience, but a team inside a company does not need that.

## Follow-ups

The next direction is to connect this with other teams. Several of them run analyses that my team could reuse, often the same ones over and over. The data science team is one example. In my meetings with them, my suggestion has been to package their analysis as an MCP skill, with version control built in.

Once it is a skill, my team's agent can call it directly. Before each release, it could run that team's analysis for the version we are shipping and put the result straight into our report. That gives a clean side-by-side comparison in one place, without anyone gathering it by hand.

On-call is another place to build on. The company already has an on-call assistant, and many of the incidents our variants raise are routine and do not really need a person to step in. A training run that fails because it ran short of GPUs and timed out just needs a retry, and an old model service should be cleaned up. By giving that assistant a service account and adding our own skills on top, it can carry out these routine actions itself. We would write a team skill for how to handle each kind of incident, let it take the low-risk ones on its own, and bring a person in only for the medium and high-risk ones.

## Who pays for it

This project also made the business side clearer to me. When you solve a real problem for a business, the efficiency gain is concrete, so people are willing to pay for it. Consumer products are harder. I saw this with [Yufy](https://superp0tat0.github.io/yufy), the photo-editing app I built. Even when something is fancy, and even when people find it fun or useful, they often treat it as a toy and will not pay. They would rather keep using a free product that is a little clunky. So for consumer software, how to make money is still a question mark for me.

Token cost works the same way. For a business tool it is not really the issue, because the efficiency it gives is worth far more than the tokens it spends. For a consumer app it matters a lot, because every extra user adds to the token cost, so the agent has to be efficient enough not to burn too much compute.

If tokens ever became as cheap as bandwidth, I think consumer agent apps could take off in a big way. For now, though, the business side is the more practical place to build.

## Adoption is the hard part

Even at a mid-size tech company like mine, where agent adoption is fast by the standards of the industry, the pace is still nowhere near how fast the models themselves are improving. The models, and the products built around them, have probably run well ahead of how quickly companies can take them in. Whoever moves first to claim that frontier stands to gain a lot, both in efficiency and in what becomes possible, and will pull ahead of other companies. But actually landing AI in real use cases is a very hard problem.

## Keep the model swappable

When a company buys a deployment from one of the big AI vendors, the solution is usually tied to that vendor's model. I would be careful about that, because the cost of models is dropping fast. A cheaper open model can now match a capable mid-tier proprietary model at a fraction of the cost, even though the very top proprietary models still lead, and providers like Fireworks AI, who serve open models, are worth considering for something you run inside a company. So I think a setup you deploy in-house, where you can swap the model out freely, will become the more popular choice over time.

If I were the company, I would rather buy the capability than buy into one vendor's stack. It is a bit like a phone on a carrier contract. The handset feels cheap up front, but you pay a premium on the plan behind it, so anyone in it for the long run is better off buying the phone outright and choosing among plans. Today's models are already good enough to build most in-house solutions on, so you do not always need the very top tier. The highest tier still has its uses, but the value for money is not as good.

## Final thoughts

Once it was built, the agent ended up being used widely across the team, and it became something we keep building on. Anything new, like the common procedures we run before a release, can be added straight onto it.
