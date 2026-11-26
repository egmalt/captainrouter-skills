---
name: captainrouter
description: Connect code or agents to CaptainRouter, an OpenAI-compatible API for GPT text and image models (base URL https://captainrouter.net/v1, key in CAPTAINROUTER_API_KEY). Use when calling CaptainRouter, choosing a CaptainRouter model, writing OpenAI SDK or curl code against it, generating images through it, or handling its errors.
---

# CaptainRouter

CaptainRouter is an OpenAI-compatible API. Use any OpenAI SDK, change only the base URL and the key.

- Base URL: `https://captainrouter.net/v1`
- Auth: `Authorization: Bearer $CAPTAINROUTER_API_KEY`
- Key: read from the env var `CAPTAINROUTER_API_KEY`. Never hardcode it. Keys are issued in the dashboard: https://captainrouter.com/app/
- Balance is shared by all keys of the account and is topped up in the dashboard.

## Models

Text (Chat Completions and Responses): `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-astra`, `gpt-6-sol`, `gpt-6-luna`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`.
Images: `gpt-image-2.5`.

`luna` is the cheapest tier. The list can change: get the current one with `GET /v1/models`.

```bash
curl --fail-with-body https://captainrouter.net/v1/models \
  -H "Authorization: Bearer $CAPTAINROUTER_API_KEY"
```

## Endpoints

`POST /v1/chat/completions` and `POST /v1/responses` (both with streaming), `GET /v1/models`, `POST /v1/images/generations`, `POST /v1/images/edits`.

## Required: thread-id header

Send a `thread-id` header on every Chat Completions and Responses request: one unique value (for example a UUID) per conversation, the same for all its messages and retries. Give every subagent, side chat and branch its own value. Sharing one value between different chats causes errors.

The API does not store conversations: send the full history every time (`messages` or `input`). `previous_response_id` is not supported and `store: true` does not enable storage.

## Python

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["CAPTAINROUTER_API_KEY"],
    base_url="https://captainrouter.net/v1",
)

resp = client.chat.completions.create(
    model="gpt-6-luna",
    messages=[{"role": "user", "content": "Say hello in one sentence"}],
    extra_headers={"thread-id": "UNIQUE_THREAD_ID_FOR_EACH_CHAT"},
)
print(resp.choices[0].message.content)

# Streaming
stream = client.chat.completions.create(
    model="gpt-6-luna",
    messages=[{"role": "user", "content": "Count to five"}],
    stream=True,
    stream_options={"include_usage": True},
    extra_headers={"thread-id": "UNIQUE_THREAD_ID_FOR_EACH_CHAT"},
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

## JavaScript

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.CAPTAINROUTER_API_KEY,
  baseURL: "https://captainrouter.net/v1",
});
const headers = { "thread-id": "UNIQUE_THREAD_ID_FOR_EACH_CHAT" };

const resp = await client.chat.completions.create(
  { model: "gpt-6-luna", messages: [{ role: "user", content: "Say hello in one sentence" }] },
  { headers },
);
console.log(resp.choices[0].message.content);

const stream = await client.chat.completions.create(
  { model: "gpt-6-luna", messages: [{ role: "user", content: "Count to five" }], stream: true },
  { headers },
);
for await (const chunk of stream) process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
```

## curl

```bash
curl https://captainrouter.net/v1/chat/completions \
  -H "Authorization: Bearer $CAPTAINROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -H "thread-id: UNIQUE_THREAD_ID_FOR_EACH_CHAT" \
  -d '{"model": "gpt-6-luna", "stream": true,
       "messages": [{"role": "user", "content": "Say hello in one sentence"}]}'
```

In a stream an error can arrive after HTTP 200. With Responses streaming, handle `response.failed` and `response.incomplete`.

## Images

Model `gpt-image-2.5`. The result is base64 in `data[0].b64_json`. Set `max_retries=0`: every generated image is billed, retries create extra ones.

```python
import base64
from pathlib import Path

client = OpenAI(api_key=os.environ["CAPTAINROUTER_API_KEY"],
                base_url="https://captainrouter.net/v1",
                timeout=300.0, max_retries=0)
result = client.images.generate(
    model="gpt-image-2.5",
    prompt="A small red sailboat on a calm blue lake, watercolor",
    output_format="png",
    extra_body={"aspect_ratio": "16:9"},
)
Path("sailboat.png").write_bytes(base64.b64decode(result.data[0].b64_json))
```

```bash
curl https://captainrouter.net/v1/images/generations \
  -H "Authorization: Bearer $CAPTAINROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "gpt-image-2.5", "prompt": "Lighthouse logo, flat illustration", "output_format": "png"}'
```

Notes: `size` sets only the aspect ratio (1:3 to 3:1), images are about 1.57 MP; `aspect_ratio` (`W:H`, non-OpenAI, pass via `extra_body`) takes priority over `size`; `quality`, `style` and `input_fidelity` are ignored; `background` is `auto`, `opaque` or `transparent` (transparent needs png or webp); `output_format` is png, jpeg or webp. Edits go to `client.images.edit(model="gpt-image-2.5", image=file, prompt=...)`, mask optional.

## Errors

| Code | Action |
|---|---|
| 400 | Read `error.message` and `error.param`, fix the request. |
| 401 / 403 | Check the key, its limit and expiry. |
| 402 | Balance is exhausted. Top up at https://captainrouter.com/app/. Do not retry. |
| 404 | Check the endpoint, model and ids. |
| 413 | Make the request smaller. |
| 429 | Lower concurrency and wait for the `Retry-After` header. |
| 501 | Remove the unsupported feature named in the error. Retrying unchanged will not help. |
| other 5xx | Retry with bounded exponential backoff. |

A retry after a timeout is a new, possibly billed execution. Keep the same `thread-id` and resend the full context.

## X-Client-Request-ID

Optionally send your own request id in `X-Client-Request-ID`. The request log in the dashboard shows it and can be searched by it, which helps match your app logs to billed requests.

## Usage

Every response ends with a `usage` object (`prompt_tokens`/`completion_tokens` in Chat Completions, `input_tokens`/`output_tokens` in Responses and images). In Chat Completions streams, pass `stream_options: {"include_usage": true}` to get it in the last chunk. Spend by key, day and model is in the dashboard.
