# Safety of tool actions during voice interruptions

Use this skill whenever a voice agent can trigger an external side effect: book or cancel an appointment, charge or refund money, send a message, update a CRM record, transfer a call, or create a ticket.

## The core invariant

**Stopping speech does not imply stopping the tool.** A caller may interrupt an agent while a tool is already running. The model may stop speaking, but the tool can continue in the background and complete. A missing spoken confirmation is therefore not evidence that the action failed.

Treat these as independent state machines:

- **Conversation state:** listening, generating, speaking, interrupted, handed off, disconnected.
- **Action state:** not requested, accepted, executing, committed, failed, or outcome unknown.

Never collapse them into one boolean such as `cancelled`.

## Use a durable action protocol

For each side-effecting operation:

1. Validate the caller's intent and required parameters before starting the action. For high-impact actions, obtain explicit confirmation at the appropriate point in the workflow.
2. Generate a stable idempotency key for the logical action. Reuse that key for retries of the same intent; do not create a new key merely because the caller interrupted speech or the network timed out.
3. Persist an action record before invoking the external provider. Include tenant/call/session identifiers, operation type, normalized request hash, idempotency key, creation time, and current status. Store only the minimum personal data required.
4. Make the provider call with the idempotency key when supported. If the provider does not support idempotency, use a local uniqueness constraint and reconcile provider state before retrying.
5. Persist the provider's authoritative result and transition the action to committed or failed. Treat timeout, dropped connection, worker crash, and ambiguous provider response as **outcome unknown**, not as failure.
6. On a new caller turn, query the durable action record first. If the action is committed, explain the result. If it is executing, report that it is still processing. If outcome is unknown, reconcile with the provider or route to a human. Do not blindly issue the same side effect again.
7. Keep speech and tool lifecycle separate. A progress message can be interrupted while the durable action continues; the next turn should recover the action status rather than infer it from chat history.

## Choose cancellation semantics deliberately

- **Read-only lookup:** usually safe to cancel when the caller changes topic. Forward an abort signal to the actual network request and verify that cancellation reaches the provider.
- **Reversible preparation:** cancel if no externally visible commit has happened; clean up reservations or temporary resources explicitly.
- **Irreversible or non-idempotent action:** do not assume interruption is cancellation. Either protect the commit section from interruption, or let it complete under a durable operation ID and reconcile the result.
- **Long-running work:** return a durable operation ID, continue asynchronously, and send progress updates. Do not keep the conversational turn blocked for a long external task.

## State transition contract

| Current state | Event | Required behavior |
|---|---|---|
| accepted | worker starts | persist executing before provider call |
| executing | provider confirms success | persist committed with provider reference |
| executing | provider confirms rejection | persist failed with safe reason |
| executing | timeout / disconnect / ambiguous response | persist outcome_unknown; reconcile before retry |
| outcome_unknown | provider lookup confirms success | transition committed; never replay |
| outcome_unknown | provider lookup confirms no action | retry only with the original idempotency key if still valid |
| committed | duplicate model/tool request | return stored result; do not repeat side effect |
| any nonterminal state | caller interrupts speech | update conversation state only; do not silently mutate action state |

## Tool design checklist

- Make tool names and descriptions explicit about side effects.
- Separate `prepare` from `commit` for actions that need confirmation.
- Require an action ID and idempotency key for commit operations.
- Reject a duplicate key paired with a different normalized request hash.
- Enforce tenant/caller authorization in the server, not in model instructions.
- Use an outbox or durable queue when the database update and provider call cannot be atomic.
- Define timeouts, retry policy, reconciliation API, and human escalation.
- Redact secrets and payment data from tool output, transcripts, logs, and receipts.
- Never let a model-generated apology or “I stopped that” message stand in for provider-confirmed cancellation.

## LiveKit reference behavior

LiveKit Agents documents that tools can continue running after the agent is interrupted. For interruptible operations, its examples show propagating an abort signal or explicitly checking interruption state. For external actions that cannot be rolled back, its guidance describes disallowing interruption during the critical operation. For work lasting more than a few seconds, it recommends asynchronous execution with progress updates.

Apply the general distributed-systems controls above even when using those framework primitives: an abort signal is not a provider-side rollback guarantee, and a local task cancellation is not proof that an external side effect did not commit.

## Sources

- [LiveKit Function tools — interruptions](https://docs.livekit.io/agents/logic/tools/definition/)
- [LiveKit Agent speech and audio](https://docs.livekit.io/agents/multimodality/audio/)
