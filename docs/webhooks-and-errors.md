# Webhooks & Error Handling

Verify incoming [PopNow](https://popnow.ai) webhook callbacks and handle typed SDK exceptions cleanly. See [popnow.ai/docs](https://popnow.ai/docs) for full API schemas.

## Verifying webhooks

Always verify the raw request bytes before parsing JSON:

```python
import os
from popnow import WebhookVerificationError, webhooks


def handle_callback(raw_body: bytes, headers: dict[str, str]) -> int:
    try:
        event = webhooks.verify_task_callback(
            raw_body,
            headers,
            os.environ["POPNOW_WEBHOOK_SECRET"],
        )
    except WebhookVerificationError:
        return 401
    task = webhooks.task_from_event(event)
    print(task.task_id, task.state)
    return 200
```

- **Task callbacks** (`callback_url`) are signed as `base64(HMAC-SHA256(secret, "<taskId>.<timestamp>.<sha256_hex(raw_body)>"))` with a 5-minute replay window.
- **Account webhook endpoints** use the Standard Webhooks format: call `webhooks.verify_endpoint_event(raw_body, headers, "whsec_...")`.

## Exception reference

Every API error response carries `{"code", "msg", "request_id"}` and maps to a typed subclass of `APIError` exposing `code`, `status_code`, `message`, `request_id`, and optional `reason`.

| Exception | Business `code` |
| --- | --- |
| `BadRequestError` | `400`, `40003`, `40004` |
| `AuthenticationError` | `401` |
| `InsufficientBalanceError` (`PaymentRequiredError`) | `40201` |
| `SpendCapExceededError` (`PaymentRequiredError`) | `40202` |
| `PermissionDeniedError` | `403`, `40301`, `40302`, `40303`, `40310` |
| `NotFoundError` | `404` |
| `ConflictError` / `QuoteMismatchError` | `409` / `40901` |
| `PayloadTooLargeError` | `413` |
| `RateLimitError` | `429` (check `err.retry_after`) |
| `InternalServerError` | `500` |
| `ServiceUnavailableError` / `ModelUnavailableError` | `503`, `50302` / `50301` |
| `APIConnectionError` / `APITimeoutError` | No HTTP response received |
| `TaskFailedError` | Task reached `failed` or `expired` (`err.error_code`) |
| `WaitTimeoutError` | Local wait budget elapsed while task continues running |
| `WebhookVerificationError` | Invalid webhook signature or stale timestamp |

## Handling errors and retries

```python
from popnow import APIError, InsufficientBalanceError, RateLimitError

try:
    client.jobs.create(
        model="kling/3.0/text-to-video",
        input={"prompt": "A koi pond in the rain"},
    )
except InsufficientBalanceError:
    print("Add USD funds at https://popnow.ai/api/console/billing")
except RateLimitError as err:
    print("Retry after", err.retry_after, "seconds")
except APIError as err:
    print(err.code, err.message, err.request_id, err.reason)
```

Reuse the same `idempotency_key` across retries of one piece of work (`new_idempotency_key()`); keys are deduplicated for 24 hours so retries never double-charge.
