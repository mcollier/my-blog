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

Azure Functions has two binding options for Python agent scenarios: the [Agent binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings) and the [Hosted Skill binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-bindings). You can also use the Microsoft Agent Framework SDK directly when you need full control of the agent lifecycle; that's separate from the two bindings.

- **Agent binding:** An input binding that gives a Python function a configured agent as a typed parameter. I’d use it when the function is in charge and I want SDK access.
- **Hosted Skill binding:** A higher-level, skill-oriented API. It’s different from a file-based `SKILL.md` skill. The name makes that easy to mix up.

I like the extra control I get with the Agent binding, including custom local tool calls and middleware options. I still need to try more scenarios with both before I know where each one fits best.

## Agent binding code samples

<!-- TODO: Add code samples for the Agent binding only. Do not include Hosted Skill binding samples. -->

### Middleware

<!-- TODO: Add an Agent binding middleware sample. -->

### Custom local Python tool

<!-- TODO: Add an Agent binding sample with a custom local Python tool. -->

## The froyo demo

For the talk, I used a frozen-yogurt order triage demo. A message lands on the `froyo-orders` queue, and `prepare_order()` checks it first. If the order is malformed, the function skips the model and sends it to `orders-review`.

If the order checks out, the function calls the `froyo-order-triage` agent. The agent can use a skill, a Python tool, and an MCP inventory server. Then the function routes the result to `orders-ready` or `orders-review`.

That’s the basic split: the function handles validation and routing; the agent handles the fuzzy triage. The function owns the workflow, and the agent owns the reasoning.

## Still figuring it out

When I gave the talk, both bindings were Python-only previews, and their names and configuration could still change before GA.

I like the Agent binding when I want SDK access and more control. The Hosted Skill binding gives me a higher-level, skill-oriented option. I need more than the froyo demo to get a good feel for the tradeoffs.
