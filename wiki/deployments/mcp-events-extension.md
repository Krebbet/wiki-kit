# MCP Events extension (`io.modelcontextprotocol/events`)

The official MCP Events extension (SEP-3415 Final; extension in Beta) adds typed, filterable, resumable event subscriptions to MCP so unattended agents can be woken by upstream activity (messages, pushes, payments, incidents). It fills gaps in existing MCP notifications, which carry no payload, need a live stream, and cannot resume after a disconnect. The page describes a design; it gives no benchmarks, latency or adoption numbers. It is the concrete form of the "triggers and event-driven updates" item that the 2026 roadmap in [[deployments/mcp-infrastructure]] listed as on the horizon.

## What it adds

Existing notifications (`notifications/resources/updated`, the `list_changed` family) fail this use case in three ways:

- **No parameters or payload.** They cannot say "a P1 incident was created for service X".
- **Live connection required.** They arrive only on an open `subscriptions/listen` stream.
- **No resumption.** There is no cursor, so events during a disconnect are lost and the client cannot tell it missed any.

Events adds subscription arguments, a payload schema, durable cursors, and three delivery modes. Good fits are reacting to upstream activity, unattended background agents, and filtered streams ("P1 incidents for service X"). For a long-running operation the client started itself, use Tasks instead. The spec leaves the reaction policy to the agent runtime (for example, starting a new agent turn).

## Subscription, cursor and resumption mechanics

1. **Negotiate.** The server advertises `io.modelcontextprotocol/events` in its `server/discover` capabilities. The client declares the same identifier in its per-request capabilities. Clients must not send `events/*` to a server that has not advertised it.
2. **Discover.** `events/list` returns each event type with `name`, `inputSchema` (subscription arguments), `payloadSchema` and supported `delivery` modes.
3. **Subscribe.** The client sends an event name plus arguments, using a listed delivery mode. A `null` cursor means start from now.
4. **Deliver.** Each occurrence is `{eventId, name, timestamp, data, cursor}`. The client persists the cursor durably after each delivery.
5. **Resume.** After a restart or disconnect the client resubscribes with its stored cursor. If the server cannot serve from that position it returns `truncated: true`, and the client should re-read authoritative state through tools.

**Delivery modes** are webhook, push and poll. None is mandatory, and an event type lists any non-empty subset. SDKs typically prefer webhook (if the client has a callback endpoint), then push, then poll, and a client can override per subscription. Poll and push are ordered within a subscription. Webhook ordering is best-effort, so use `timestamp`.

**Guarantees.**
- Cursors are opaque, server-defined positions. Delivery is at-least-once only when the upstream is durable and the client resumes from its last cursor.
- Replay is optional per event type. `cursor: null` means no addressable history, so gaps are unrecoverable.
- `maxAgeMs` bounds replay for a stale cursor (a host offline for a week can ask for only the last few minutes).
- `eventId` is stable per upstream event, so clients deduplicate within a subscription.

**Server guidance.** Use the upstream system's stable event ID as `eventId` and encode the upstream position in the cursor. Evolve schemas additively and publish breaking changes under a new event name.

## Security model

- **Payloads are untrusted.** They come from external systems and can carry prompt injection. Treat them like tool results and sanitize or sandbox them before they reach a model.
- **Minimal payloads.** Servers send enough to triage (sender, subject, ID) and clients fetch full content with tools.
- **Authorization at every step.** It is checked at subscribe time and re-checked at delivery, and the subscription is terminated on revocation. Receiving an event never authorizes action, and follow-up tool calls go through normal MCP authorization.
- **Webhook hardening.** Deliveries carry Standard Webhooks HMAC signatures. Callback URLs must be https, the server verifies an endpoint before delivering, and it validates destination IPs against SSRF.
- **Opt-in.** Both client and server must opt in explicitly.

The design relies on minimal payloads and authorization separation, not on content filtering, which is consistent with [[security/prompt-injection-impossibility]].

## Status and caveats

- **Beta, not final.** SEP-3415 is Final, but the extension itself is Beta. Maintained by the Tasks and Events Working Group. The full spec lives in the ext-events repository.
- **Spec-revision requirement.** It requires MCP protocol revision `2026-07-28` or later. Servers and clients on older revisions cannot use it.
- **Uneven client support.** The source points to a client matrix, which was not captured. Check it before depending on the extension.
- **At-least-once depends on upstream durability.** Event types without replay lose events during gaps.
- **Capture limits.** The source is a rendered web page, and some code samples and tabs were dropped.

## Source

- Raw: `raw/research/weekly-2026-12-20/04-mcp-events-extension.md`
- Original: https://modelcontextprotocol.io/extensions/events

## Related

- [[deployments/mcp-infrastructure]] — the 2026 roadmap listed triggers and event-driven updates as on the horizon; this extension is the shipped form.
- [[deployments/cursor-cloud-agents]] — product-level analogue: agents woken by PR, Slack or schedule triggers.
- [[patterns/agent-communication-protocols]] — adds an async, push and resumable pattern to the MCP side of the protocol taxonomy.
- [[patterns/agent-plugins-spec]] — another thin extension layered over MCP.
- [[security/prompt-injection-impossibility]] — event payloads are an injection channel handled by minimization and authorization.
- [[security/memory-poisoning-mpbench]] — another untrusted-input-into-agent channel.
- [[conflicts/auto-mode-prompt-injection-defense]] — "receiving an event never authorizes action" is another authorization-separation layer.
- [[governance/aaif]] — MCP's neutral stewardship; Events is a working-group product.
