# Turn-taking, endpointing and barge-in

Use this skill when designing or diagnosing a real-time voice agent that must know when a caller has finished speaking and when the caller intends to interrupt the agent.

## Keep the signals separate

- **End-of-turn detection** decides when the caller has finished a thought and the agent may respond.
- **Barge-in detection** decides whether caller speech should stop the agent's current utterance.
- **Backchannel speech** (for example, “mm-hm”, “right”, or “okay”) may acknowledge the agent without taking the floor.
- **False interruption** occurs when audio activity interrupts the agent but no meaningful caller turn follows.
- **Speech scheduling** determines whether already queued agent utterances should continue, pause, or be discarded.

Do not tune all of these with one silence threshold. A configuration that reduces response latency can also increase premature replies, overlapping speech, or false interruptions.

## Practical tuning sequence

1. Start with the framework's recommended turn detector and adaptive interruption mode when available. Fall back to VAD-only behavior only when the deployment and language conditions justify it.
2. Measure endpointing delay separately from STT finalization and model latency. Use a bounded minimum/maximum delay; test short pauses, long clauses, names, numbers, and corrections.
3. Tune minimum interruption duration and word requirements against real conversational backchannels. Do not assume every detected voice activity is an intentional barge-in.
4. Configure false-interruption timeout and resume behavior deliberately. Resuming after a false positive is useful for noise, but can be wrong when the caller actually changed intent and STT is delayed.
5. Test the beginning and end of agent utterances. A correction immediately after the agent starts, or a short answer just before it finishes, can be mishandled by adaptive overlap logic.
6. Treat queued speech as state. If a caller interrupts, decide whether to discard the queue, preserve a pending response, or regenerate from the latest conversation state.

## Test matrix

Run scripted and recorded (consented) cases for:

- Caller finishes a sentence with a short pause, then continues.
- Caller says a brief acknowledgement while the agent is speaking.
- Caller says “stop”, “wait”, or corrects a detail mid-sentence.
- Background noise or a second speaker triggers VAD without a useful transcript.
- Caller interrupts at the first and final second of agent speech.
- STT transcript arrives after the overlap window.
- Agent has queued multiple speech segments when interruption occurs.
- Caller changes their mind after the agent has begun speaking.

Record the expected behavior for each case; do not score a simple “speech stopped” event as a successful interruption by itself.

## LiveKit reference behavior

LiveKit Agents documents endpointing and interruption handling as separate controls. Its adaptive mode aims to distinguish intentional interruptions from backchannels; VAD mode reacts to speech activity. False interruptions can be configured to resume the agent after a timeout. Python also documents a turn-boundary cooldown for late transcripts and real corrections near the start/end of agent speech.

These are framework behaviors, not universal guarantees. Confirm option names, units (seconds vs milliseconds), defaults, and availability against the exact SDK version you deploy.

## Operational signals

Track at minimum: endpointing delay, false-interruption rate, barge-in detection delay, overlap duration, unfilled silence after caller turns, caller turns with no response, and response latency as heard by the caller. Segment metrics by language, device/network conditions, and turn type.

## Sources

- [LiveKit Turns overview](https://docs.livekit.io/agents/logic/turns/)
- [LiveKit Turn-taking tuning](https://docs.livekit.io/agents/logic/turns/tuning/)
- [LiveKit Adaptive interruption handling](https://docs.livekit.io/agents/logic/turns/adaptive-interruption-handling/)
