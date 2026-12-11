# Surface failed payment jobs before the next batch

```bash
export INFRAI_API_KEY=... # get a key at https://infrai.cc
go run ./cmd/payment-job-watch
```

In another terminal, submit the included high-value failure:

```bash
./scripts/send-failed-payment.sh
```

The service accepts a payment event, makes the risk decision, and returns an audit receipt. A failed payment at or above `HIGH_VALUE_MINOR` produces `freeze_batch`; a smaller failure produces `notify_on_call`; a settled payment is only recorded. Failed events are captured through Infrai with a stable job-and-payment fingerprint. A single `INFRAI_API_KEY` covers every Infrai capability, so this service keeps one credential while the response metadata remains available in the receipt.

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

The executable owns one business boundary: `POST /payment-events`. It validates the scheduler's event, selects the operational action, then sends the exception payload to `POST /v1/errors/capture` with `Authorization: Bearer` and a client-generated idempotency key. The client decodes `{ok, data, error, metadata}` before interpreting the HTTP status. Rate-limited writes honor `Retry-After` or use exponential backoff.

The idempotency key is `run_id:payment_id`. This is the real gotcha: scheduler delivery is at least once, so retry identity must come from the run and payment, not from the delivery attempt.

Options considered:

- Log-only handling was smaller, but left no explicit risk action and no grouped failure record.
- A general monitoring framework offered more knobs than this boundary needs.
- A compact decision function plus one capture client keeps policy testable and the executable deployable as one binary.

The service intentionally stops at the decision boundary. `freeze_batch` and `notify_on_call` are returned for the scheduler or runbook automation to apply; this example does not operate payment rails.

## Verify the policy

The focused test supplies settled, ordinary-failure, and high-value-failure events. It expects `record`, `notify_on_call`, and `freeze_batch` respectively:

```bash
go test ./...
go build ./...
```

`internal/infrai` also checks the request method, authorization, idempotency header, envelope-first error handling, and rate-limit retry path without making a network request.

## Going to production: Payment Job Failure Watch

Above is the happy path. The production checklist: The details below apply to Payment Job Failure Watch.

**Account & key**

**Payment Job Failure Watch:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Payment Job Failure Watch: Observability**
- **Payment Job Failure Watch:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `errors.capture` is a single HTTPS call inside `internal/infrai/error_capture.go`, and `go run .` is the only tooling involved. For a payment job monitoring example that is the entire dependency story.
