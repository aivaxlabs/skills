# Design Realtime Flow

Use when the agent must design the conversation flow of a realtime voice session: turn-taking, tool use, interruptions, error handling, and session close.

## Objective

Produce a session that feels natural to the user, that handles interruptions and tool use correctly, and that closes cleanly when the user is done.

## Preconditions

- The session is open (load `situations/open-realtime-session.md`).
- The model and voice are chosen.
- The instructions for the model are drafted.

## Decision Tree

1. What is the turn-taking model? With server VAD (`turn_detection.type: server_vad`) the server detects speech boundaries and creates responses. With turn detection disabled, drive the turn explicitly: `input_audio_buffer.append` → `input_audio_buffer.commit` → `response.create`; use `input_audio_buffer.clear` to discard buffered audio.
2. Does the session need tool use? Declare client tools in the `tools` session field when opening the session. Only client-defined tools are returned to the client; tools AIVAX runs server-side need no client action.
3. Does the session need interruptions? Use the native flow: on `input_audio_buffer.speech_started`, stop or duck playback, send `response.cancel` if a response is still generating, then send `conversation.item.truncate` with the assistant item id and the audio duration actually played.
4. How long should the session last? Agree on a maximum duration and an estimated spending budget with the user before the session starts. Enforce the duration in the client and, if reliable live usage and pricing are available, close the session before the estimated budget is exhausted. Leave a margin: final charges may exceed the estimate.
5. How should the session end? On a user-initiated close, on a model-initiated close, or on a timeout.
6. What is the post-session flow? The session provides the assistant's spoken transcript (`response.output_audio_transcript.*`), but not a transcription of the caller's input. Decide whether the application needs transcripts or logs, their retention policy, and any required user consent. Handle end-user billing only if explicitly required by the application.

## Turn-Taking

- **Server VAD**: the server reports `input_audio_buffer.speech_started` / `speech_stopped` and creates responses according to the session configuration.
- **Explicit turns**: with turn detection disabled, append audio, send `input_audio_buffer.commit`, then `response.create`. Send `input_audio_buffer.clear` to discard buffered audio that should not become a turn.
- **Interruption handling**: the user can cut the model off mid-sentence. On the confirmed `speech_started` event, stop or duck local playback, send `response.cancel` (idempotently — the response may already have finished), and send `conversation.item.truncate` with the assistant item identifier and the amount of audio actually played. Track played duration per item in the client; do not assume every received chunk reached the speaker.

## Tool Use Inside Voice

- Define client-side tools in the standard `tools` session field when opening the session. The model will call them as needed.
- Handle `response.function_call_arguments.done` using its `response_id`, `call_id`, `name`, and JSON-encoded `arguments`; validate the arguments and enforce timeouts.
- Add one native `function_call_output` conversation item per `call_id`, then send a single `response.create` after the originating `response.done` arrives and every call from that response has an output. Return a useful error result when execution fails instead of leaving the call unanswered.
- Client-side tool calls that have external side effects (sending email, publishing a page, deleting a resource) require explicit user approval. Confirm before dispatching. Gateway internal functions are executed server-side and their events may not be visible to the client; do not rely on client-side confirmation for them. Configure the gateway so sensitive actions require authorization before execution, or disable those functions for the session.

## Error Handling

- Network errors: a disconnect ends the session and it cannot be resumed. Reconnect with bounded retry and backoff, then send a new `session.update` and rebuild any application context. Do not automatically retry authentication or configuration errors.
- Audio errors: the user's microphone may be muted, the model's audio may be too loud, or the audio codec may be unsupported. Inspect the error and adjust.
- Model errors: the model may return a refusal, a content filter, or an unknown error. Surface the error to the user and offer to retry.

## Session Close

- The user says "goodbye" or pushes a close button.
- An end-of-turn event finishes a response, not the session. Keep the WebSocket open until the user or application explicitly ends the session.
- A timeout is reached.
- The agreed duration limit or estimated spending budget is reached.

Stop microphone capture and local playback, let any required tool-result exchange finish or cancel it explicitly, then close the WebSocket with a normal close code. Store transcripts or logs only when required and authorized, according to the application's retention policy. Check recorded AIVAX usage; do not independently charge an end user unless the application's billing flow requires it.

## Cost Awareness

Realtime voice is billed at the selected model's per-token rates by modality and does not use the standalone text-to-speech or audio-transcription request quotas. A long conversation can cost more than a chat equivalent. Agree on a maximum duration and an estimated spending budget with the user before opening a long session.

## Validation

- The session opens and closes cleanly.
- The audio round-trip is below the user's latency budget.
- Tool calls inside the session are dispatched and re-fed correctly.
- Interruptions are handled gracefully.
- The session respects the configured duration limit, and final recorded usage is checked against the agreed budget; do not promise an exact spending cap.
- Transcripts or logs are stored only when required and authorized.

## Escalation

- The session is consistently slow: load `references/observability/situations/diagnose-degradation.md`.
- The session is consistently expensive: load `references/cost-monitoring/situations/investigate-cost-spike.md`.
- The session needs to be combined with web chat: load `references/web-chat/`.
- The session needs to be persisted: load `references/observability/situations/audit-conversation.md`.
