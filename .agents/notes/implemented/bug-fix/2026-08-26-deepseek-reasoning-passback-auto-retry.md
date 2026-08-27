# Agent Note: DeepSeek reasoning passback auto-retry

Status: implemented

English | [中文](2026-08-26-deepseek-reasoning-passback-auto-retry.zh.md)

## Problem

Thinking-mode DeepSeek requests reject the whole conversation when any historical assistant tool-call turn is replayed without `reasoning_content`: the API answers HTTP 400 with "The `reasoning_content` in the thinking mode must be passed back to the API." A turn recorded without reasoning (e.g. made while thinking was off, later replayed under a thinking-enabled request) carries no reasoning block, so `serializeAssistant` sent its `tool_calls` with no `reasoning_content`. The failure was also terminal: `httpErrorCode` mapped the 400 to `INVALID_REQUEST`, which is outside the default retryable set, so `dsh-llm-retry` let the turn fail and every later request of the session failed identically.

## Decision

Two changes together make the error self-healing.

`serializeAssistant` keeps `reasoning_content` present on every tool-call turn: a turn whose recorded content has no reasoning block serializes the field as `""` instead of omitting it. This extends the [every-reasoned-turn passback rule](2026-08-19-deepseek-reasoning-passback-every-turn.md); a reasoning-free turn that called no tool still emits no field, so a non-thinking turn is unchanged.

`httpErrorCode` classifies the specific 400 (stable provider wording naming `reasoning_content` "must be passed back") as the new canonical code `REASONING_PASSBACK`, which joins `DEFAULT_RETRYABLE_CODES`. On the retry, the loop re-serializes the conversation, so the fixed serialization puts the field on the wire and the retried request succeeds.

## Alternatives considered

- **Retrying without the serialization fix.** The 400 is deterministic in the request body: an identical replay fails identically. Retry only pays back off when the replay differs, which requires the serializer change.
- **Making `INVALID_REQUEST` retryable.** That retries every genuine 400 — bad tool schemas, unsupported parameters, malformed input — five times with backoff, none of which can succeed on replay. A distinct code keeps recovery scoped to the one fixable failure.
- **Matching the message inside `dsh-llm-retry`.** The recovery extension point would have to parse provider text to decide, which the error contract forbids: code is the routing surface, never the message.
- **A `Config` switch controlling the empty-field passback.** Same rejection as the [prior note](2026-08-19-deepseek-reasoning-passback-every-turn.md): a wrong setting fails silently at a deployment boundary.

## Consequences

`REASONING_PASSBACK` is a new public error code in `dsh-llm` and a member of the shared default retryable set. Every provider route inherits it in the default policy; only the DeepSeek adapter ever emits it, so the other routes are unaffected. Retries stay bounded (default five, with backoff) and the passback failure needs exactly one. The empty field adds no tokens and no cache-window change: it is constant at its turn's position across requests.

An already-poisoned session heals on the next request (the retry of a failing turn, or any fresh turn), because both re-serialize the history with the field present.

## Testing

`tests/serialize.spec.ts` pins the empty-passback shape for a tool-call turn with no reasoning block. `tests/adapter.spec.ts` pins `httpErrorCode` classifying the thinking-mode 400 as `REASONING_PASSBACK` while other 400s stay `INVALID_REQUEST`. `tests/retry-policy.spec.ts` pins `REASONING_PASSBACK` in the immutable default retryable set. `tests/transport-recovery.spec.ts` drives the assembled agent loop over the real adapter against the mock server: a tool-call turn recorded without reasoning is replayed into a `reasoning_passback_error` 400, the loop schedules one `REASONING_PASSBACK` retry, and the retried request carries `reasoning_content` on the tool-call turn and completes the turn. `tests/adapter.e2e.ts` covers the real API (keyless-run CI skips it).
