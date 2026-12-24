# Knolo Open-Source Challenge submission

**Lane 3 — reusable open-source Knowledge Pack with locally verified receipt evidence.**

This pack covers four practical voice-agent engineering areas: turn-taking and barge-in, interrupted tool-action safety, pipeline observability, and handoff/recovery. Its distinctive focus is the boundary between conversational interruption and durable external side effects.

## Reproduce

```bash
npm ci
npm run build --workspace @knolo/core
npm run build --workspace @knolo/box
npm run build --workspace @knolo/mcp
node examples/voice-agent-action-safety-pack/build.mjs
node examples/voice-agent-action-safety-pack/verify.mjs
```

The verifier performs a real local MCP query and receipt export, verify, cite, and tamper-rejection check. The generated `verification/` directory must be committed after the scripts have run successfully. Do not treat this source-only branch as a completed pack submission.

A receipt proves integrity/replay against a pinned image. It does not prove that a technical claim is true.
