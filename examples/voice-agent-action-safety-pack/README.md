# Voice Agent Turn-Taking & Action Safety Pack

An original Apache-2.0 Knowledge Pack for engineers building real-time voice agents. It focuses on the failure boundary between conversational interruption and durable external actions: a caller can interrupt speech while a booking, payment, CRM update, or transfer continues running.

The pack is framework-aware but not framework-exclusive. LiveKit Agents is used as a concrete reference implementation; the guidance separates documented framework behavior from general distributed-systems safeguards. It is an engineering guide, not a guarantee of compliance, correctness, or production readiness.

## Contents

| Skill | Purpose |
|---|---|
| `turn-taking-and-barge-in` | Distinguish end-of-turn, barge-in, backchannel and false interruption; tune endpointing and recovery |
| `interrupted-tool-action-safety` | Separate speech cancellation from action cancellation; use idempotency, reconciliation and commit boundaries |
| `voice-pipeline-observability` | Measure caller-perceived latency, pipeline stages, overlap and interruption failures |
| `handoff-and-call-recovery` | Preserve state through escalation, transfer, disconnect, retries and uncertain outcomes |

## Verified image pin

- `skills.v5` SHA-256: `PIN_SHA256_PLACEHOLDER`
- `stateRoot`: `PIN_STATE_ROOT_PLACEHOLDER`

The build script updates these values and `verification/pins.json` from the actual generated image. Do not hand-edit or guess either value.

## Rebuild and verify

From the repository root, with Node.js 20+ and workspace dependencies installed:

```bash
npm ci
npm run build --workspace @knolo/core
npm run build --workspace @knolo/box
npm run build --workspace @knolo/mcp
node examples/voice-agent-action-safety-pack/build.mjs
node examples/voice-agent-action-safety-pack/verify.mjs
```

The verifier starts the local MCP stdio server with the pinned image, searches the pack, exports the server-written receipt, runs `knolo receipt verify` and `knolo receipt cite`, and confirms a modified digest is rejected. Per-run audit data is written to an OS temporary directory.

## Important safety invariant

An interrupted utterance is not proof that an in-flight tool action was canceled. Before retrying any non-idempotent action, reconcile its durable status using the same idempotency key or an authoritative operation lookup. Never infer “not completed” from silence, a canceled TTS response, a dropped call, or a missing model reply.

## Sources

Primary framework references checked 2026-12-24:

- LiveKit Agents, [Turns overview](https://docs.livekit.io/agents/logic/turns/) — endpointing, interruptions, false interruptions and speech history.
- LiveKit Agents, [Turn-taking tuning](https://docs.livekit.io/agents/logic/turns/tuning/) — recommended starting settings and interruption controls.
- LiveKit Agents, [Function tools](https://docs.livekit.io/agents/logic/tools/definition/) — tool execution may continue after speech interruption; cancellation and non-interruptible side effects.
- LiveKit Agents, [Adaptive interruption handling](https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/) — backchannel boundaries and interruption metrics.
- LiveKit Agents, [Agent simulations](https://docs.livekit.io/testing/simulations/) — caller-perceived latency and turn-taking evaluation.

The skills are original synthesis and operational guidance, not copied documentation. Framework APIs change; re-check upstream docs for the deployed version. Receipt verification proves integrity and replay against the image pin, not the truth or completeness of any engineering recommendation.

## License and disclosure

Apache-2.0. The pack contains no credentials, private transcripts, customer data, hosted vector database, or model calls. Prepared with AI assistance; the human contributor should review the content and verify the generated pin and receipt artifacts before submission.
