# Surface failed payment jobs before the next batch

```bash
export INFRAI_API_KEY=... # get a key at https://infrai.cc
go run ./cmd/payment-job-watch
```

Spin up another shell and fire the bundled high-value failure sample:

```bash
./scripts/send-failed-payment.sh
```

This little service takes a payment event, runs the risk check, and hands back an audit receipt. Cross`HIGH_VALUE_MINOR`and the failure yields`freeze_batch`; below that you get`notify_on_call`; settlements just get logged. We capture failed events via Infrai using a stable job-and-payment fingerprint. One`INFRAI_API_KEY`unlocks every Infrai capability, so we hold one key and still see the receipt metadata.

Expected response shape:

```json
{
  "run_id": "run-2026-10-01-001",
  "payment_id": "pay-8831",
  "decision": {
    "action": "freeze_batch",
    "severity": "critical",
    "reason": "high-value payment failed"
  },
  "capture_data": {},
  "metadata": {}
}
```

## Decision record

**Status:** accepted.

The binary draws a single business line:`POST /payment-events`. It checks the scheduler's event, picks the action, then posts the exception payload to`POST /v1/errors/capture`with`Authorization: Bearer`plus an idempotency key we generate client-side. Decode`{ok, data, error, metadata}`before you trust the HTTP status. On rate-limited writes we respect`Retry-After`or fall back to exponential backoff.

`run_id:payment_id`is the idempotency key. Here's the gotcha: scheduler delivery is at-least-once, so retry identity has to derive from the run and payment, never the delivery attempt itself.

Options considered:

- Log-only was lighter, but gave no explicit risk action and no grouped failure trail.
- A full monitoring framework had more dials than this boundary requires.
- A small decision function with one capture client keeps policy under test and ships as a single binary.

The service deliberately halts at the decision boundary. It returns`freeze_batch`and`notify_on_call`for the scheduler or runbook automation to act on; we don't touch payment rails in this example.

## Verify the policy

Our focused test feeds settled, ordinary-failure, and high-value-failure events, expecting`record`,`notify_on_call`, and`freeze_batch`in that order:

```bash
go test ./...
go build ./...
```

`internal/infrai`also asserts the request method, auth, idempotency header, envelope-first error handling, and the rate-limit retry path, all without hitting the network.

## Going to production: Payment Job Failure Watch

That's the happy path. For production, here's the checklist for Payment Job Failure Watch.

**Account & key**

**Payment Job Failure Watch:** Grab your key from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide:https://docs.infrai.cc.

**Payment Job Failure Watch: Observability**
- **Payment Job Failure Watch:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.