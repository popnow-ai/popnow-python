# API Reference

Complete Python SDK reference for `popnow` (v0.3.0). For the live OpenAPI schema and endpoint details, visit **[popnow.ai/docs](https://popnow.ai/docs)** and **[popnow.ai](https://popnow.ai)**.

## Clients

### `PopNow` and `AsyncPopNow`

```python
PopNow(
    api_key: str | None = None,          # defaults to $POPNOW_API_KEY
    base_url: str = "https://api.popnow.ai",
    timeout: float = 60.0,               # seconds or httpx.Timeout
    max_retries: int = 2,
    language: str | None = None,         # Accept-Language header
    http_client: httpx.Client | None = None,
)
```

Both clients support context managers (`with PopNow() as client:` and `async with AsyncPopNow() as client:`).

## Resources

### `client.models`

| Method | Description |
| --- | --- |
| `list(modality=..., provider=..., task=..., search=..., include_schema=False, include_examples=False)` | List every model available to this API key with USD pricing (`model.usd`). |
| `get(model)` | Return one `Model` including its `input_schema`. |

### `client.images`, `client.videos`, `client.audio`

| Method | Description |
| --- | --- |
| `images.generate(model=..., prompt=..., timeout=900.0, **params)` | Text-to-image generation; waits for completion and returns `Task`. |
| `images.edit(model=..., prompt=..., image_url=..., image_urls=..., timeout=900.0, **params)` | Image editing; accepts HTTPS URLs, `popnow://` URIs, or local `Path` objects. |
| `videos.generate(model=..., prompt=..., image_url=..., video_url=..., duration_seconds=..., resolution=..., aspect_ratio=..., timeout=900.0, **params)` | Text-to-video, image-to-video, or video-extend depending on `model`. |
| `audio.music(model=..., prompt=..., timeout=900.0, **params)` | Text-to-audio music generation. |
| `audio.speech(model=..., text=..., voice_id=..., timeout=900.0, **params)` | Text-to-speech synthesis. |
| `audio.transcribe(model=..., audio_url=..., timeout=900.0, **params)` | Speech-to-text transcription (`task.text`). |

### `client.jobs`

| Method | Description |
| --- | --- |
| `quote(model=..., input=..., callback_url=...)` | Price a request in USD (`max_charge_usd`, `expected_charge_usd`, `quote_id`) without creating a task. |
| `create(model=..., input=..., callback_url=..., idempotency_key=..., quote_id=..., expected_cost_usd=..., retention_seconds=..., wait=...)` | Create an asynchronous task; returns `TaskCreated`. |
| `create_and_wait(model=..., input=..., timeout=900.0, **create_kwargs)` | Create with server-side wait, then poll until terminal. |
| `get(task_id)` | Read one task record created by this key. |
| `wait(task, timeout=900.0, poll_interval=2.0, max_poll_interval=15.0)` | Poll with exponential backoff until terminal. |
| `list(from_date=..., to_date=..., state=..., model=..., limit=..., cursor=...)` | Return one page of task history, newest first. |
| `iter(...)` | Iterate every matching task across pages. |
| `retry(task_id, idempotency_key=...)` | Create a new task from a `failed` or `expired` task. |
| `purge(task_id)` | Permanently delete a finished task's outputs and prompt while keeping billing records. |
| `download_url(task_id, key=...)` | Mint a short-lived signed download URL for an output asset. |

### `client.files`

| Method | Description |
| --- | --- |
| `upload(file, content_type=..., timeout=600.0)` | Upload a local file path, bytes, or binary stream and return an `UploadedFile` (`popnow://f/...`). |
| `create_upload_url(content_type=..., bytes=...)` | Request a presigned upload ticket. |
| `commit(file_id)` | Finalize a presigned upload (idempotent). |
| `import_lora(url, token=...)` | Import a `.safetensors` LoRA from Hugging Face or HTTPS URL. |
| `download(target, dest, timeout=600.0)` | Stream a signed output URL to a local file or directory. |

### `client.assets`

| Method | Description |
| --- | --- |
| `save_upload(file_id, name=..., idempotency_key=...)` | Save a committed upload into the Asset Library (`popnow://a/...`). |
| `save_task_output(task_id, index=..., key=..., name=..., idempotency_key=...)` | Save a succeeded task output to the library. |
| `save_url(url, name=..., idempotency_key=...)` | Download a public URL once and save it to the library. |
| `list(...)` / `iter(...)` | List or iterate saved assets with optional filters (`kind`, `source`, `q`, `favorite`, `sort`). |
| `get(asset_id)` / `update(asset_id, name=..., favorite=...)` / `delete(asset_id)` | Inspect, update metadata, or remove a saved asset. |
| `list_characters(...)` / `get_character(entity_id)` | List or fetch named character image sets. |
| `usage()` | Return storage plan usage and limits. |

### `client.account`

| Method | Description |
| --- | --- |
| `balance()` | Return available, held, and total USD balance (`available_usd`, `held_usd`, `balance_usd`). |
| `usage(from_date=..., to_date=...)` | Return calls and settled USD spend for the calling key over `[from_date, to_date)`. |
