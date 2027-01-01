---
title: "Azure Functions Agent Binding vs. Hosted Skill Binding"
date: 2027-01-01
author: "Michael S. Collier"
tags: [azure-functions, agents]
draft: true
comments: true
---

Azure Functions has two agentic binding options. The names and the differences between them can be a little confusing, so I decided to try both and see how they work in code. I learn better by “touching” the code—and yes, I still like to write a little myself, even when agents are doing most of the code writing these days.

Here’s my experience so far, which I shared in a lightning talk at the [December Meetup for Global AI Community Columbus](https://globalai.community/e/p4mfe4xu). I’m just getting started with these bindings, and I’m looking forward to learning and using them more, and sharing feedback along the way from preview to GA.

<!--more-->

## The two options

The Agent binding is an input binding. It gives a Python function a configured agent as a typed parameter. I’d use it when the Python function is in charge and I want SDK access.

The Hosted Skill binding is the higher-level, skill-oriented option. It’s also different from a file-based `SKILL.md` skill. The name makes that easy to mix up.

My quick guide to choosing:

- Use the Agent binding when the Python function is primary and you want SDK access.
- Use the Hosted Skill binding when you want a higher-level, skill-oriented API.
- Use the Microsoft Agent Framework SDK directly when you need full control of the agent lifecycle.

I like the extra control I get with the Agent binding, including custom local tool calls and middleware options. I still need to try more scenarios with both before I know where each one fits best.

## The froyo demo

For the talk, I used a frozen-yogurt order triage demo. A message lands on the `froyo-orders` queue, and `prepare_order()` checks it first. If the order is malformed, the function skips the model and sends it to `orders-review`.

If the order checks out, the function calls the `froyo-order-triage` agent. The agent can use a skill, a Python tool, and an MCP inventory server. Then the function routes the result to `orders-ready` or `orders-review`.

That’s the basic split: the function handles validation and routing; the agent handles the fuzzy triage. The function owns the workflow, and the agent owns the reasoning.

## Still figuring it out

When I gave the talk, both bindings were Python-only previews, and their names and configuration could still change before GA.

I like the Agent binding when I want SDK access and more control. The Hosted Skill binding gives me a higher-level, skill-oriented option. I need more than the froyo demo to get a good feel for the tradeoffs.
