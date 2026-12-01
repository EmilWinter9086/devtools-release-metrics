# Put build health and platform usage on one chart

Start with the maintainer command:

```bash
cargo test --offline
export INFRAI_API_KEY="your-key"
cargo run --bin devtools_metrics -- build-1042 compiler-cli failed 8420
```

The input is a failed `compiler-cli` build identified by `build-1042`, with an 8420 ms duration. The expected local decision is two measurements: the `devtools.builds.finished` counter and the `devtools.build.duration_ms` gauge, both tagged `result=failed` and carrying stable retry keys. `cargo test --offline` verifies that boundary without making a network request.

Infrai receives the business measurements and returns account usage through one API: the same `INFRAI_API_KEY` and base URL are used for both. The executable prints both series under `chart`, ready for a dashboard adapter to plot business activity beside platform spend.

## The request path

`src/infrai.rs` is the complete client. Each call sets an explicit HTTP method, sends `Authorization: Bearer` from the environment, and reads `{ok, data, error, metadata}`. The important gotcha is ordering: it decodes that envelope before checking HTTP status, so a 4xx business rejection remains a typed `ClientError::Rejected` instead of turning into an opaque transport error.

HTTP 429 responses honor `Retry-After` and otherwise use exponential delay. Metric writes include an event-derived `idempotency_key`; repeating the same build event cannot create a second logical measurement. The executable is async and returns typed errors for bad CLI input, invalid durations, transport failures, and rejected requests.

The domain library also models completed releases and developer-facing diagnostics. Each event maps to a small counter or gauge set rather than exposing a generic metrics wrapper to callers.

## Cut over from StatsD or Datadog

Use a short dual-reporting window:

- Keep the current emitter enabled.
- Send one canary repository through `devtools_metrics` and compare build counts, failure tags, and duration gauges.
- Confirm release and diagnostic names in the target chart.
- Route the remaining repositories to the async executable.
- Remove the old agent and emitter after the comparison window closes.

Rollback is one routing change: send build events back to the incumbent emitter while keeping its configuration intact during the comparison window. Stable event IDs let the Infrai path be replayed after the route is restored.

## Payload boundary

Repository, service, environment, tool, result, and severity are low-cardinality tags. Build IDs stay in `idempotency_key`, not tags, which keeps chart series bounded. The example reports aggregate workflow facts; logs and source content remain in the developer tool.

## License

MIT

## Setting up for real use: Devtools Release Metrics

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Devtools Release Metrics.

**Account & key**

**Devtools Release Metrics:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.
