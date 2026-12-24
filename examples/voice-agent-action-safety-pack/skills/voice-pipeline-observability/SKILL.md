# Voice pipeline observability and evaluation

Use this skill to find where a voice agent feels slow, talks over the caller, misses a turn, or gives no answer after a caller has spoken.

## Measure the caller's experience

Do not use model time-to-first-token as a substitute for end-to-end responsiveness. Measure the interval between the caller finishing a turn and hearing the agent's first audible response. Also track negative latency/overlap where the agent begins speaking before the caller has finished.

Break the pipeline into stages:

- audio capture and transport
- voice activity detection and turn detection
- speech-to-text finalization
- endpointing delay
- LLM time to first token and first sentence
- tool execution and external provider latency
- text-to-speech time to first byte and audio playback
- caller-perceived end-to-end response latency

Report p50, p95 and p99, not just averages. Preserve trace/call correlation IDs across the agent, tool worker and provider request. Avoid logging raw audio or full transcripts by default.

## Turn-taking quality metrics

Track and review:

- false interruption rate and interruption detection delay
- true barge-in success rate
- speech overlap duration and agent/caller talk-over
- premature end-of-turn and premature response rate
- unfilled silence after a natural pause
- caller turns that receive no agent response
- false resumption or repeated speech after an interruption
- tool calls that complete after the caller has changed topic
- duplicate side effects, unknown action outcomes and reconciliation success

Segment results by language, accent where appropriate and lawful, acoustic environment, endpointing mode, device, network and agent version. Use representative test cases and consented production samples; do not infer user characteristics from voice.

## Evaluation design

Build a repeatable test set containing short acknowledgements, corrections, pauses, interruptions at different speech positions, background noise, network jitter, delayed STT, long tool calls, provider timeouts, and disconnects. Score both correctness and conversational timing. A response that is factually correct but consistently interrupts the caller is not a good voice experience.

For action tools, add adversarial tests: interrupt just before provider commit, drop the response after provider commit, retry after timeout, reconnect in a new session, and submit duplicate tool calls. Assert exactly one external effect or a clear unresolved state requiring reconciliation.

## LiveKit reference behavior

LiveKit's agent simulation documentation describes caller-perceived latency percentiles and turn-taking failure metrics, including end-of-turn mispredictions, false interruptions, overlap, silence and unanswered caller turns. Its adaptive interruption metrics include detection timing and request counts. Treat these as examples of useful instrumentation, not a replacement for your own SLOs.

## Sources

- [LiveKit Agent simulations](https://docs.livekit.io/testing/simulations/)
- [LiveKit Adaptive interruption handling](https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/)
- [LiveKit Events and error handling](https://docs.livekit.io/reference/agents/events/)
