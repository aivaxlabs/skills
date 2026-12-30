---
name: aivax-voice-realtime
description: Open and operate realtime bidirectional voice sessions on AIVAX. Load when the user wants a streaming, two-way voice interaction with low latency — for example, an in-app voice assistant, a phone-style conversation flow, or a voice-driven tool use scenario.
---

# Voice Realtime

This sub-skill owns realtime bidirectional voice sessions on AIVAX. The endpoint is `GET /api/v1/voice-session`. The discipline is opening a session with the right model, voice, and instructions, and then managing the lifecycle (connect, send audio, receive audio, handle interruptions, close).

## Operating Files

- `situations/open-realtime-session.md`: open a realtime voice session and pick the model and voice.
- `situations/design-realtime-flow.md`: design the conversation flow, tool use, and interruption handling.

## When To Use Voice Realtime

Use this sub-skill when the user wants:

- A two-way voice conversation with a model.
- Low-latency responses suitable for interactive use.
- Tool use inside a voice conversation (e.g. "look up my order").
- Realtime interruptions (the user can cut the model off mid-sentence).
- Assistant speech transcripts (`response.output_audio_transcript.*`) alongside the spoken reply. Caller input transcription is not supported in a voice session; use `references/speech/` for transcription-only work.

Do not use this sub-skill for:

- One-way TTS or STT (load `references/speech/`).
- Audio inside a chat completion (load `references/multimodal/situations/audio-input.md`).
- Web chat with audio upload (load `references/web-chat/`).

## Endpoint

`GET /api/v1/voice-session` upgrades an authenticated connection to WebSocket (`101 Switching Protocols`), using the OpenAI-compatible GA Realtime event protocol. It does not return a JSON session descriptor or separate connection credentials. A private API key carrying realtime inference permission and a positive account balance are required; public keys are rejected with `403`, and an insufficient balance returns `402`. Prefer the `Authorization: Bearer` header; `?api-key=<key>` is also accepted for clients that cannot set headers, but URLs are commonly logged, so keep the key server-side either way.

The first client message must be a JSON `session.update` event containing a `session` object. Optional `gateway` and `model` selectors may be supplied at the event level or inside `session`; event-level selectors take precedence and are removed before forwarding. If omitted, server defaults apply. Configure standard realtime fields such as `audio.output.voice`, `reasoning.effort`, `instructions`, and `tools` inside `session`, not in URL query parameters.

## Models

Only two realtime models are listed: `@openai/gpt-realtime-2.1` for the highest-quality conversations and `@openai/gpt-realtime-2.1-mini` for lower-cost, lighter-weight workloads. Send the model name in `session.update`, at the event level or inside `session`. If the endpoint returns `model_not_found`, use the supported names in the error message. Omitting the model uses `@openai/gpt-realtime-2.1`. Realtime model names do not accept an inline `#routing` suffix. Use `aivax_search_context` to check the current voice-session documentation before picking a model, and choose the voice at `session.audio.output.voice`; a voice cannot be changed after the session has produced audio — reconnect to select a different one.

## Session Lifecycle

1. Connect to `GET /api/v1/voice-session` using a WebSocket upgrade authenticated with a private API key. Keep that key server-side.
2. Send `session.update` as the first client message, with a `session` object and the desired selectors and settings.
3. Wait for the server's session confirmation event before treating the configuration as active, then stream audio as JSON text messages: base64-encoded raw mono signed 16-bit little-endian PCM at 24,000 Hz in `input_audio_buffer.append` events. Do not send binary frames or WAV/RIFF headers.
4. Receive and process session, response, and audio events on the same WebSocket, routing by `type`. Decode `response.output_audio.delta` values as the same PCM format for playback.
5. Handle tool calls, interruptions, and errors through the native Realtime events. End-of-turn is not a session-close signal.
6. Close the WebSocket when the user ends the session. A new connection must send its own initial `session.update`.

## Cost Awareness

Realtime voice is billed at the selected model's per-token rates by modality (text, audio, and image; input and output; cached input is priced separately), and does not use the standalone text-to-speech or audio-transcription request quotas. A long conversation can cost more than a chat equivalent. Set a cost cap with the user before opening a long session and check the published realtime pricing.

## Validation

- The session opens with the chosen model and voice, and the server's session confirmation arrives before audio streaming starts.
- The audio round-trip is below the user's latency budget.
- Tool calls inside the session are dispatched and re-fed correctly.
- The trace ID is preserved.
- The session closes cleanly and the cost is within the user's cap.

## Limits

- Model access, balance, and inference limits follow the account plan; long sessions can hit them.
- Input transcription is not supported: do not configure `audio.input.transcription` or depend on `conversation.item.input_audio_transcription.*` events.
- This endpoint does not issue a separate session token or offer a WebRTC negotiation flow, and a session cannot be resumed after disconnect — reconnect and send a new `session.update`.

## Escalation

- The latency is too high: switch to `@openai/gpt-realtime-2.1-mini`, or inspect network latency on the WebSocket connection.
- The cost is too high: shorten the session or switch to `@openai/gpt-realtime-2.1-mini`.
- The user wants a one-way TTS or STT: load `references/speech/`.
- The user wants to combine voice with web chat: load `references/web-chat/`.
