# Quickstart

Start generating images, videos, music, and speech with the [PopNow](https://popnow.ai) Python SDK. Full platform guides and live OpenAPI docs live at [popnow.ai/docs](https://popnow.ai/docs).

## 1. Generate an image

```python
from popnow import PopNow

client = PopNow()  # reads POPNOW_API_KEY

task = client.images.generate(
    model="alibaba/z-image-turbo/text-to-image",
    prompt="A small red fox curled up in a teacup, soft morning light",
)
print(task.state, task.cost_usd, "USD", task.urls[0])
client.files.download(task.assets[0], "fox.png")
```

## 2. Image-to-video

Pass a public HTTPS URL, a `popnow://` URI, or a `pathlib.Path` (uploaded automatically):

```python
import pathlib
from popnow import PopNow

client = PopNow()
task = client.videos.generate(
    model="alibaba/wan-3.0/image-to-video",
    image_url=pathlib.Path("photo.jpg"),
    prompt="Waves roll in slowly, the camera drifts toward the lighthouse",
    resolution="480p",
    duration_seconds=5,
    timeout=1800,
)
client.files.download(task.assets[0], "clip.mp4")
```

## 3. Music, speech, and transcription

```python
song = client.audio.music(
    model="suno/v6/text-to-audio",
    prompt="Upbeat lo-fi beat for a cooking video",
    instrumental=True,
)
voice = client.audio.speech(
    model="google/gemini-3.8-flash-tts/text-to-speech",
    text="Welcome back!",
    voice_id="Kore",
)
transcript = client.audio.transcribe(
    model="xai/grok-stt/speech-to-text",
    audio_url="https://example.com/interview.mp3",
).text
```

## 4. Quote before running (low-level task API)

Quote a request in USD without creating a task or holding funds, then pin `expected_cost_usd` and an explicit `idempotency_key`:

```python
from popnow import PopNow, new_idempotency_key

client = PopNow()
body = {
    "model": "alibaba/wan-3.0/image-to-video",
    "input": {
        "image_url": "https://media.popnow.ai/movie/lighthouse.webp",
        "resolution": "720p",
        "duration_seconds": 5,
    },
}

quote = client.jobs.quote(**body)
print("Max USD:", quote.max_charge_usd, "Expected USD:", quote.expected_charge_usd)

created = client.jobs.create(
    **body,
    idempotency_key=new_idempotency_key(),
    quote_id=quote.quote_id,
    expected_cost_usd=quote.max_charge_usd,
    callback_url="https://your-app.example.com/hooks/popnow",
)
task = client.jobs.wait(created, timeout=1800)
if task.is_succeeded:
    print(task.cost_usd, task.urls)
```

## 5. Uploads, Asset Library, and Async

```python
uploaded = client.files.upload("reference.png")  # popnow://f/fil_...
asset = client.assets.save_upload(uploaded.file_id, name="Product shot")  # popnow://a/ast_...
for item in client.assets.iter(kind="image", sort="recent"):
    print(item.name, item.uri)
```

Use `AsyncPopNow` for concurrent `asyncio` workloads:

```python
import asyncio
from popnow import AsyncPopNow


async def main() -> None:
    async with AsyncPopNow() as client:
        balance = await client.account.balance()
        task = await client.images.generate(
            model="alibaba/z-image-turbo/text-to-image",
            prompt="A paper boat on a calm lake",
        )
        print(balance.available_usd, task.cost_usd, task.urls)


asyncio.run(main())
```
