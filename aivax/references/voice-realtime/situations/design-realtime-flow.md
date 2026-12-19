# Design Realtime Flow

Use when the agent must design the conversation flow of a realtime voice session: turn-taking, tool use, interruptions, error handling, and session close.

## Objective

Produce a session that feels natural to the user, that handles interruptions and tool use correctly, and that closes cleanly when the user is done.

## Preconditions

- The session is open (load `situations/open-realtime-session.md`).
- The model and voice are chosen.
- The instructions for the model are drafted.

## Decision Tree

1. What is the turn-taking model? Push-to-talk is the simplest. Open-mic with voice-activity-detection is more natural but harder to implement well.
2. Does the session need tool use? Pass the tool definitions when opening the session. The model will call them as needed.
3. Does the session need interruptions? Most realtime models support them. Implement the interruption event and the model will stop speaking.
4. How long should the session last? Agree on a maximum duration and an estimated spending budget with the user before the session starts. Enforce the duration in the client and, if reliable live usage and pricing are available, close the session before the estimated budget is exhausted. Leave a margin: final charges may exceed the estimate.
5. How should the session end? On a user-initiated close, on a model-initiated close, or on a timeout.
6. What is the post-session flow? Decide whether the application needs a transcript or logs, their retention policy, and any required user consent. Handle end-user billing only if explicitly required by the application.

## Turn-Taking

- **Push-to-talk**: the user holds a button to speak. The simplest model, the worst UX.
- **Voice activity detection**: the model detects when the user is speaking and when they stop. Better UX, more complex.
- **Interruption handling**: the user can cut the model off mid-sentence. The model stops and listens. Most realtime models support this out of the box.

## Tool Use Inside Voice

- Define client-side tools when opening the session. The model will call them as needed.
- The tool result is fed back to the model as text or audio. Text is faster and cheaper.
- Client-side tool calls that have external side effects (sending email, publishing a page, deleting a resource) require explicit user approval. Confirm before dispatching. Gateway internal functions are executed server-side and their events may not be visible to the client; do not rely on client-side confirmation for them. Configure the gateway so sensitive actions require authorization before execution, or disable those functions for the session.

## Error Handling

- Network errors: the session may be temporarily disconnected. Implement a reconnect with exponential backoff.
- Audio errors: the user's microphone may be muted, the model's audio may be too loud, or the audio codec may be unsupported. Inspect the error and adjust.
- Model errors: the model may return a refusal, a content filter, or an unknown error. Surface the error to the user and offer to retry.

## Session Close

- The user says "goodbye" or pushes a close button.
- An end-of-turn event finishes a response, not the session. Keep the WebSocket open until the user or application explicitly ends the session.
- A timeout is reached.
- The agreed duration limit or estimated spending budget is reached.

Close the session cleanly. Store transcripts or logs only when required and authorized, according to the application's retention policy. Check recorded AIVAX usage; do not independently charge an end user unless the application's billing flow requires it.

## Cost Awareness

Realtime voice is priced per token, by modality. A long conversation can cost more than a chat equivalent. Agree on a maximum duration and an estimated spending budget with the user before opening a long session.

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
