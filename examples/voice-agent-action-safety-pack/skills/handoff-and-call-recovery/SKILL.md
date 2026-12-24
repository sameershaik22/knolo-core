# Voice-agent handoff, disconnect and recovery

Use this skill when a caller asks for a human, a tool fails, the voice session disconnects, or the agent cannot determine whether an external action completed.

## Handoff must preserve operational state

A handoff packet should contain only what the receiving human or agent needs:

- call/session correlation ID and tenant scope
- caller's stated goal and latest confirmed intent
- concise summary of facts, each marked as caller-provided, system-observed, or inferred
- outstanding action IDs and their durable statuses
- provider references and timestamps for committed actions
- unresolved or outcome-unknown actions, including the next reconciliation step
- consent and recording/retention state relevant to the handoff
- reason for escalation and urgency

Do not pass secrets, payment credentials, full transcripts, or unrelated customer history. Apply authorization again at the receiving system; a handoff is not an authorization grant.

## Recover after interruption or reconnect

1. Re-establish caller and tenant identity using the system's approved authentication flow. Do not trust a session ID alone as identity.
2. Load durable action records by correlation ID and caller/tenant scope.
3. Reconcile any executing or outcome-unknown action with the provider before offering a retry.
4. Reconstruct conversation context from the minimum necessary, provenance-labelled facts. Treat model-generated summaries as fallible.
5. Tell the caller what is known, what is still processing, and what cannot yet be confirmed. Do not claim cancellation or success without authoritative status.
6. If a human takes over, prevent the agent and human workflow from independently committing the same action. Share the same action ID/idempotency key or lock.
7. After a transfer or failed handoff, record whether control actually moved. A spoken “I'll transfer you” is not proof that a human leg was connected.

## Failure scenarios to test

- Caller disconnects after a booking request but before confirmation is spoken.
- Provider commits an action, but the response packet is lost.
- Transfer tool times out after the receiving leg has answered.
- A new session retries an action from a stale conversation summary.
- Two workers process the same callback or retry concurrently.
- Human operator and agent both attempt the same refund, booking, or CRM update.
- Tenant identity changes or is missing during reconnect.
- Recording consent or retention status is unavailable to the receiving workflow.

## Recovery contract

Persist action and handoff state outside the model context. Model context may be truncated, regenerated, summarized, or lost. A durable record should be the source of truth for external effects; the conversation is an interface to that record, not the transaction log.

Use explicit ownership for each active action. Define who may resume, cancel, reconcile, or escalate it. Use compare-and-set or a transaction/lease when multiple workers may race. Emit an auditable event for every state transition without storing unnecessary sensitive content.

## Sources

- [LiveKit Function tools](https://docs.livekit.io/agents/logic/tools/definition/)
- [LiveKit Events and error handling](https://docs.livekit.io/reference/agents/events/)
- [LiveKit Turns overview](https://docs.livekit.io/agents/logic/turns/)
