# Open Realtime Session

Use when the agent must open a realtime voice session through `GET /api/v1/voice-session`.

## Objective

Open a session with the right model, voice, and instructions, and connect the transport with the right credentials.

## Preconditions

- The selected realtime model is listed in the current voice-session documentation. Verify with `aivax_search_context` (see Models in `SKILL.md`).
- The account balance is sufficient.
- The user has consented to the session and the audio capture.

## Decision Tree

1. Quality or cost? Only `@openai/gpt-realtime-2.1` (highest quality) and `@openai/gpt-realtime-2.1-mini` (lower cost, lighter weight) are listed; omitting the model selects `@openai/gpt-realtime-2.1`.
2. What is the voice? Set it at `session.audio.output.voice`. It cannot be changed after the session has produced audio; reconnect to select a different voice.
3. Turn detection? With server VAD the server creates responses; with turn detection disabled, commit the buffer and send `response.create` yourself (see `situations/design-realtime-flow.md`).
4. Does the session need tool use? Declare client tools in the standard `tools` session field; server-side gateway tools need no client action.
5. Does the session need interruptions? Use the native cancel-and-truncate flow in `situations/design-realtime-flow.md`.
6. The endpoint uses WebSocket with the OpenAI-compatible GA Realtime event protocol, not WebRTC. Use a server-side connection or relay so the private API key is not exposed in a browser; browsers also cannot set the `Authorization` header through the native `WebSocket` constructor.

## Construction

```text
GET /api/v1/voice-session
Authorization: Bearer <private-api-key>
Connection: Upgrade
Upgrade: websocket
```

Use a WebSocket client to complete the upgrade handshake. The first client message must be:

```json
{
  "type": "session.update",
  "gateway": "<gateway-selector>",
  "model": "<realtime-model>",
  "session": {
    "audio": {
      "input": {
        "format": { "type": "audio/pcm", "rate": 24000 },
        "turn_detection": { "type": "server_vad" }
      },
      "output": {
        "format": { "type": "audio/pcm", "rate": 24000 },
        "voice": "<voice>"
      }
    },
    "instructions": "<session-instructions>",
    "tools": []
  }
}
```

`gateway` and `model` are optional; omit them to use server defaults. They may also appear inside `session`, but event-level values take precedence. The server removes these selectors before forwarding the event. Standard Realtime settings, including `reasoning.effort`, belong inside `session`; they are not query-string parameters. Prefer the `Authorization` header; `?api-key=<key>` on the upgrade URL is accepted when the client cannot set headers, but URLs are commonly logged — never put a private key in browser JavaScript or a browser-visible URL.

## Response Handling

1. A successful upgrade returns `101 Switching Protocols`, not a JSON connection descriptor.
2. Send the initial `session.update` event containing a `session` object. Public API keys are rejected with `403`, and the key must carry realtime inference permission.
3. Wait for the server's session confirmation event before streaming audio. Then process OpenAI-compatible Realtime events and stream audio on that same WebSocket as base64 PCM (24,000 Hz) inside JSON text messages — never binary frames or WAV headers.
4. Preserve request and session identifiers when available for tracing, without logging credentials. Close the WebSocket when done.

## Validation

- The session opens with the chosen model and voice, and the server's session confirmation arrives before audio streaming starts.
- The transport connects without error.
- The audio round-trip is below the user's latency budget.
- The trace ID is preserved.

## Failure Modes

- Unknown `model`: the server sends an `error` event (`type: invalid_request_error`, `code: model_not_found`, `param: model`) listing the available models, then closes the socket. Pick a listed model and reconnect.
- Forbidden (`403`): the key is public or lacks realtime inference permission. Use a private key carrying that permission; do not retry the same credentials.
- Payment required (`402`): the account balance is zero or negative, or the storage quota is exhausted. Top up the account (or free storage) before retrying.
- Input transcription configured: `audio.input.transcription` is not supported in voice sessions. Remove it and do not depend on `conversation.item.input_audio_transcription.*` events; use `references/speech/` for transcription-only work.
- The transport fails to connect: the network or the credentials are wrong. Inspect the error and the network.
- The initial event is rejected: ensure it is valid JSON with `type: session.update` and a `session` object. Each new WebSocket connection requires this event.

## Escalation

- The latency is too high: load `situations/design-realtime-flow.md`, switch to `@openai/gpt-realtime-2.1-mini`, or inspect network latency on the WebSocket connection.
- The cost is too high: shorten the session or switch to `@openai/gpt-realtime-2.1-mini`.
- The session needs to be combined with web chat: load `references/web-chat/`.
