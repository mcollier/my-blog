---
title: "Azure Functions Agent Binding vs. Hosted Skill Binding"
date: 2027-01-01
author: "Michael S. Collier"
tags: [azure-functions, agents]
draft: true
comments: true
---

Azure Functions has two agentic binding options. The names and the differences between them can be a little confusing, so I decided to try both and see how they work in code. I learn better by “touching” the code. And yes, I still like to write a little myself, even when agents are doing most of the code writing these days.

Here’s my experience so far, which I shared in a lightning talk at the [December Meetup for Global AI Community Columbus](https://globalai.community/e/p4mfe4xu). I’m just getting started with these bindings, and I’m looking forward to learning and using them more, and sharing feedback along the way from preview to GA.

<!--more-->

## The two options

Azure Functions has two binding options for Python agent scenarios: the [Agent binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings) and the [Hosted Skill binding](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-bindings). You can also use the Microsoft Agent Framework SDK directly when you need full control of the agent lifecycle; that's separate from the two bindings.

- **Agent binding:** Injects an SDK-specific agent into your Python function. In this demo, that’s a Microsoft Agent Framework `Agent`. I like this option when I want SDK access, including local tools and middleware.
- **Hosted Skill binding:** Injects a `HostedSkill` that your Python function can invoke. Its instructions and settings, such as the model and tools, are defined in the hosted skill’s Markdown and configuration.

Both let the function control the trigger, validation, and response. And a Hosted Skill is different from a file-based `SKILL.md` skill—the name makes that easy to mix up.

I like the extra control I get with the Agent binding, including custom local tool calls and middleware options. I still need to try more scenarios with both before I know where each one fits best.

## Start with the Microsoft quickstart

If you’re new to Agent bindings, start with Microsoft’s [Agent Framework quickstart](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework?tabs=windows). It covers the prerequisites and walks through creating and running a basic function.

For this post, I’ll use my [froyo order triage demo](https://github.com/mcollier/function-agent-binding-demo). It builds on the same ideas and adds a local Python tool, middleware, a file-based skill, and an MCP server.

The quickstart uses an HTTP trigger; my demo uses a queue trigger. The binding itself follows the same idea.

## The froyo scenario

The demo is a queue-triggered function that checks frozen-yogurt orders:

1. An order arrives on the `froyo-orders` queue.
2. The function validates and prepares messages that reach it. Orders that fail validation go straight to `orders-review`, without calling the model.
3. For valid orders, an agent checks the order using customer information, menu rules, and inventory.
4. The function checks the agent’s result and routes the order to `orders-ready` or `orders-review`.

The function owns the workflow. The agent handles the reasoning step.

## Get the demo running locally

Clone the [demo repository](https://github.com/mcollier/function-agent-binding-demo) and follow its README to configure Foundry, Azurite, and `src/local.settings.json`.

```bash
git clone https://github.com/mcollier/function-agent-binding-demo.git
cd function-agent-binding-demo/src
```

The demo’s local settings include `INVENTORY_MCP_URL`, which points to the inventory MCP server hosted by the same Function app. The README has the complete settings and run commands.

Once the app is running, you can send it an order from the README or try one of the additional [sample orders](https://github.com/mcollier/function-agent-binding-demo/blob/main/samples.md). Queue messages must be base64 encoded. Messages that can’t be decoded can end up in `froyo-orders-poison` before the function validates the order. The README shows how to send an order and inspect the output queues.

Let’s look at the pieces that make it work.

## Configure the Agent binding

The snippets below are excerpts from the demo, so they omit some imports and surrounding code. The repository has the complete, runnable app.

In [`function_app.py`](https://github.com/mcollier/function-agent-binding-demo/blob/main/src/function_app.py), the app uses `AgentFunctionApp` with a Foundry chat client factory:

```python
def create_chat_client():
    from agent_framework.foundry import FoundryChatClient
    from azure.identity.aio import DefaultAzureCredential

    return FoundryChatClient(
        project_endpoint=os.environ["FOUNDRY_PROJECT_ENDPOINT"],
        model=os.environ["FOUNDRY_MODEL"],
        credential=DefaultAzureCredential(),
    )


app = AgentFunctionApp(client_factory=create_chat_client)
```

The factory gets the Foundry project endpoint and model deployment from app settings. `DefaultAzureCredential` handles authentication.

The queue-triggered function then declares its Agent binding. Here are the decorators and handler signature; the full handler is in the demo:

```python
@app.queue_trigger(arg_name="msg", queue_name="froyo-orders", connection=STORAGE)
@app.queue_output(arg_name="ready_out", queue_name="orders-ready", connection=STORAGE)
@app.queue_output(arg_name="review_out", queue_name="orders-review", connection=STORAGE)
@app.markdown_agent(
    arg_name="order_agent",
    agent_name="froyo-order-triage",
    tools=[get_customer_profile],
)
async def triage_order(
    msg: func.QueueMessage,
    ready_out: func.Out[str],
    review_out: func.Out[str],
    order_agent: Agent,
) -> None:
```

The queue trigger and output bindings are standard Azure Functions bindings. The Agent binding adds `order_agent` to the function and loads its instructions from [`froyo-order-triage.agent.md`](https://github.com/mcollier/function-agent-binding-demo/blob/main/src/froyo-order-triage.agent.md). It also makes the local `get_customer_profile` tool available to the agent.

## Validate before calling the agent

The first part of `triage_order()` runs regular Python code:

```python
try:
    order = prepare_order(json.loads(msg.get_body().decode("utf-8")))
except (ValueError, KeyError, TypeError) as e:
    logging.warning("Malformed froyo order: %s", e)
    review_out.set(
        json.dumps(
            {
                "decision": "needs_human",
                "reasons": [f"Order failed validation: {e}"],
                "raw_message": msg.get_body().decode("utf-8", errors="replace")[:2000],
            }
        )
    )
    return
```

`prepare_order()` checks and prepares the input before it reaches the agent. It also leaves out customer and payment details the model doesn’t need. If the order can’t be prepared, the function sends it to review and returns.

## Add a custom local Python tool

The agent needs customer information to check allergies and dietary preferences. In [`customers.py`](https://github.com/mcollier/function-agent-binding-demo/blob/main/src/customers.py), I expose a Python function as a tool:

```python
@tool
def get_customer_profile(
    customer_id: Annotated[str, "Customer id from the order, for example C-1001"],
) -> dict:
    """Look up a customer's name, loyalty tier, allergies on file and dietary preferences."""
    return find_profile(customer_id)
```

The demo uses hard-coded profiles. The tool is passed to the binding through `tools=[get_customer_profile]`, and the agent instructions tell it when to use the customer ID to look up a profile.

## Add middleware to see tool calls

I wanted to see which tools the agent called during the demo. In `function_app.py`, middleware logs the tool name and arguments before the call, then a preview of the result afterward:

```python
def _preview(result: object, limit: int = 200) -> str:
    items = result if isinstance(result, (list, tuple)) else [result]
    text = " ".join(str(item) for item in items)
    return text if len(text) <= limit else text[:limit] + "…"


@function_middleware
async def log_tool_calls(context: FunctionInvocationContext, call_next) -> None:
    args = context.arguments
    if isinstance(args, BaseModel):
        args = args.model_dump()
    log.info("🔧 agent called %s(%s)", context.function.name, json.dumps(args, default=str))
    await call_next()
    log.info("   ↳ %s returned: %s", context.function.name, _preview(context.result))
```

The middleware is attached when the function calls the agent:

```python
response = await order_agent.run(
    json.dumps({"order": order, "task": "triage this froyo order"}),
    middleware=[log_tool_calls],
    options={"response_format": TriageDecision},
)
```

That `response_format` asks for a structured `TriageDecision`. The function can then validate and work with the result.

The logging is useful for a demo, but tool inputs and results can contain sensitive data. Limit or redact them before using this approach in a real application.

## Add menu rules and inventory

The demo also gives the agent two other sources of information:

- A file-based [`froyo-menu-policy` skill](https://github.com/mcollier/function-agent-binding-demo/blob/main/src/skills/froyo-menu-policy/SKILL.md) contains menu rules, including topping limits and substitution rules. This is a `SKILL.md` skill—not an Azure Functions Hosted Skill.
- An [inventory MCP server](https://github.com/mcollier/function-agent-binding-demo/blob/main/src/inventory_mcp.py), hosted by the same Function app, supplies inventory tools. The app references it through [`mcp.json`](https://github.com/mcollier/function-agent-binding-demo/blob/main/src/mcp.json).

The extension discovers skills and MCP servers from the app root and makes them available to all Agent bindings in the app. In the current preview, you can’t select a subset for an individual binding.

The agent instructions bring these pieces together: check the customer profile, apply the menu rules, and use inventory information when assessing the order.

## Check the result and route the order

After the agent runs, the function validates the response. It also checks proposed substitutions in code: if a replacement is out of stock or conflicts with an allergy on file, the decision changes to `needs_human`. If the function can’t use the agent’s response, it sends the order for human review.

Finally, the function—not the agent—chooses the output queue. `ready` and `substitute` decisions go to `orders-ready`; `needs_human` goes to `orders-review`.

This is a demo, not a production food-safety system. It’s a way to explore where agent reasoning fits alongside validation and routing code.

## Still figuring it out

When I gave the talk, both bindings were Python-only previews, and their names and configuration could still change before GA.

I like the Agent binding when I want SDK access and more control. The Hosted Skill binding gives me a higher-level, skill-oriented option. I need more than the froyo demo to get a good feel for the tradeoffs.

## References

- [Use a Microsoft Agent Framework agent in a Python function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-agent-bindings-agent-framework?tabs=windows)
- [Azure Functions Agent Binding Demo](https://github.com/mcollier/function-agent-binding-demo)
- [Azure Functions Hosted Skills](https://developer.microsoft.com/blog/azure-functions-hosted-skills/)
