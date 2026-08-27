# Agent Note: Patient retry for slow origins and Cloudflare 524 timeouts

Status: implemented

English | [中文](2026-08-26-patient-retry-for-slow-origins-and-524-timeouts.zh.md)

## Problem

A deployment routed through a gateway such as Cloudflare sees two distinct failure classes from an unreliable origin. A transport drop (`TRANSPORT`) recovers after one retry. But an origin that is slow enough to exhaust the gateway window answers HTTP 524 ("a timeout occurred"): Cloudflare reached the origin, the origin produced no response before the gateway's window closed, and the gateway serves the error page as HTML. The adapter classified 524 as `SERVER` because it is a 5xx, and the default retry budget of five attempts with a 10-second delay cap (~15 seconds total) exhausted before a slow origin could recover. The turn then died with "DeepSeek API error (HTTP 524)" even though the origin was merely briefly slow.

A second blocker surfaced after the budget was raised: the gateway serves 524 with a `Retry-After` of 120 seconds. `dsh-llm-retry` treated a provider delay beyond `maxDelayMs` as a veto in normal mode — it delegated instead of retrying — so the configured budget never ran at all and the turn failed on the first attempt.

## Decision

Three changes together make the default retry patient enough to outlast a slow origin and label the failure class correctly.

`httpErrorCode` classifies a Cloudflare 524 as the canonical `TIMEOUT` code instead of `SERVER`. 524 is literally an origin timeout — the gateway connected but the origin produced no response in time — so it belongs to the timeout class, not the generic server-fault class. `TIMEOUT` was already in `DEFAULT_RETRYABLE_CODES`, so the classification is the whole behavioral surface: the failure is retried with the same backoff and surfaces the accurate label.

The shared bounded normal default becomes twenty retries after the first request, with backoff from 500 ms up to a 60-second cap (~14 minutes total). A five-attempt budget with a 10-second cap could not span a gateway-level origin timeout; the patient default can. `initialDelayMs` stays 500 ms so a single transient blip still recovers immediately; the exponential growth reaches the 60-second cap and stays there for the remaining attempts. Providers that need a tighter or looser budget keep the per-route `retryPolicy` override.

A provider `Retry-After` beyond `maxDelayMs` is now capped at the policy maximum and retried, in both modes, instead of making normal mode delegate. `maxDelayMs` is the harness's own patience cap; an over-cap provider instruction (the gateway's generic 524 directive) must not silence the configured retry budget. The retry waits the full cap and attempts again, so a 524 with `Retry-After: 120` under a 60-second cap retries every 60 seconds.

`CONTENT_FILTER` joins the shared default retryable set. A model response stopped by the provider's content filter produces no committed durable content, so a retry is safe: the replayed request re-runs the same prompt, and the filter may pass on a subsequent attempt. `mapFinishReason` maps the `content_filter` wire finish to the canonical `CONTENT_FILTER` code instead of the generic uppercased fallback.

## Alternatives considered

- **Retry the 524 as `SERVER`.** It already did — the failure was never a classification miss. The problem was the budget, not the code, so this alone changes nothing.
- **A dedicated 524-only backoff.** The retry policy routes on the canonical code, never on status or provider text, and no per-code backoff exists; a code-level fix would mislabel the failure class to smuggle in a schedule. The timeout class is the honest routing surface.
- **Synthesizing a `Retry-After` for 524.** That would fabricate a provider instruction the gateway never sent and couples the adapter to retry timing.
- **Dropping the 524 `Retry-After` in the adapter.** The adapter would have to decide which headers are meaningful, and the retry policy is the layer that owns patience.
- **Keeping the tight default and documenting a settings override.** The deployment that hit 524 runs the shipped default; a patient default is the only change that helps without per-route configuration.
- **Honoring an over-cap `Retry-After` as a veto.** That is the prior behavior and it is why the first fix did not help; a generic gateway directive must not disable the operator's chosen budget.

## Consequences

Every provider route using the omission default now spends up to twenty attempts (~14 minutes) before a persistent failure surfaces, instead of five (~15 seconds). A genuinely dead endpoint fails slower in exchange for resilience against transient origin slowdowns; providers that must fail fast configure their own `retryPolicy`. A 524 now records and reports as `TIMEOUT`, so diagnostics and user-configured `retryableCodes` that treat timeouts specially apply to gateway origin timeouts too. An over-cap `Retry-After` no longer ends recovery: the harness waits its own cap and retries, which can mean more attempts against a provider whose instruction exceeded the configured patience. The retry contract (durable `llm/retry` events, closed-step recovery, provider-route policy capture) is unchanged.

## Testing

`tests/retry-policy.spec.ts` and `tests/service.spec.ts` pin the new twenty-retry / 60-second default; `tests/adapter.spec.ts` pins `httpErrorCode(524)` as `TIMEOUT` while other 5xx stay `SERVER`. `tests/transport-recovery.spec.ts` drives the assembled agent loop over the real adapter against the mock server's `origin_timeout_524` behavior (an HTML 524 page, matching Cloudflare's non-JSON body): the loop schedules one `TIMEOUT` retry and the retried request completes the turn. `tests/retry.spec.ts` pins the over-cap `Retry-After` cap: a provider delay beyond `maxDelayMs` schedules a retry at the cap in both normal and always mode. The shipped Web composition snapshot pins the new default and the `REASONING_PASSBACK` member of the retryable set.
