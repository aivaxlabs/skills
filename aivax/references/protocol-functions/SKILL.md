---
name: aivax-protocol-functions
description: Define and serve AIVAX protocol functions — server-side tools backed by an HTTP callback or an AIVAX specialist. Load when the agent must define a protocol function, serve its callback or function source, or debug a protocol function call.
---

# Protocol Functions

A protocol function is a server-side tool: the model sees its name, description, and JSON argument schema; AIVAX executes the hidden callback and attaches the textual result to the conversation. HTTP callbacks are served by your app; the `aivax://query-collection` specialist searches a collection internally without an HTTP callback.

An HTTP protocol function has two contracts: the model contract (public name, description, schema that guide the tool call) and the callback contract (hidden URL and headers AIVAX uses after the model calls it). Your service must validate the nonce and arguments and apply its own authorization.

## Operating Files

- `situations/define-protocol-function.md`: write the model contract (name, description, schema, inline vs. source).
- `situations/serve-protocol-callback.md`: implement the callback endpoint (nonce, arguments, authorization, result text).

## When To Use Protocol Functions

Use this sub-skill when the agent must:

- Expose one or a few stable HTTP actions owned by your app (check an order, open a ticket, validate a coupon, register a lead), or expose a collection via the `query-collection` specialist.
- Write the function name, description, and `contentFormat` schema for inline `protocolFunctions` or a `protocolFunctionSources` listing endpoint.
- Implement or debug the callback that receives `function.name`, `function.content` (arguments), and `context`, and returns the result text.
- Decide between protocol functions, MCP, built-in tools, workers, or raw `tools`.

Web search, code execution, and memory are built-in tools, not protocol functions (see `references/text-inference/situations/inference-with-tools.md`). The collection specialist is an AIVAX-maintained protocol function, not a built-in tool. For event-time policy or message rewriting, load `references/gateway-workers/`.

## Rule of Thumb

| Need | Prefer |
| --- | --- |
| One or a few stable HTTP callbacks owned by your app, or a collection specialist | Protocol functions |
| A larger tool catalog, standardized discovery, or an existing MCP server | MCP (`references/ai-gateways/situations/attach-skills-and-tools.md`) |
| Web search, URL reading, code execution, image generation, memory, or HTTP request tools maintained by AIVAX | Built-in tools (`references/text-inference/situations/inference-with-tools.md`) |
| Event-time policy, message rewriting, dynamic tool injection, or blocking a tool call before execution | Workers (`references/gateway-workers/`) |
| Provider-native tool definitions that your own client will execute | Raw `tools` in an OpenAI-compatible request |

## HTTP Callback Contract Summary

- The callback receives the function name, the model-supplied arguments in `function.content`, and a `context` object (`externalUserId`, `metadata`, `callSource`, `conversationToken`, `moment`).
- The `X-Request-Nonce` header carries the account hook-key proof when configured; it is not a `context` field. Validate it before trusting the body.
- `context.externalUserId` can be null; `context.metadata` holds caller-supplied string pairs (never secrets); `context.conversationToken` correlates calls but is not a unique callback ID or a dedup guarantee.
- Successful responses are textual and written for the model: data, warnings, and the next step. On recoverable errors (not found, bad field), return OK with a short human description and a workaround, not a raw stack trace.

## Validation

- The model calls the function for the right triggers and skips it for negative cases.
- For HTTP callbacks, the service validates nonce, arguments, and user/tenant authorization before acting.
- Write operations have duplicate-operation controls; `conversationToken` alone is not proof an operation has not run.
- The result text is scoped, textual, and secret-free.
- The trace ID is preserved.

## Limits

- Function definitions consume reasoning tokens; keep the catalog to the smallest set that solves the use case.
- Sourced functions are cached for 10 minutes per account and source URL; a non-success listing response fails inference preparation.
- Function names must be valid JavaScript identifiers with at least three characters; names must stay unique across inline, sourced, MCP, built-in, and raw tools.

## Escalation

- The function must be attached to a gateway: load `references/ai-gateways/situations/attach-skills-and-tools.md`.
- The policy belongs at event time rather than call time: load `references/gateway-workers/`.
- The catalog is large or already MCP-shaped: expose MCP instead of multiplying protocol functions.
- The call hits rate-limit or transient failures: load `references/resilience/`.
