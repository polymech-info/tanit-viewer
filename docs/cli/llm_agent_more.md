# LLM agent — serve as an OpenAI-compatible daemon

Companion for [`llm agent`](cli.md#llm-agent). `--serve` exposes the same chat-preset / tools / MCP / skills pipeline over HTTP.

`--serve` is a flag on `llm agent`, so the CLI overlay stem stays `llm_agent`. Route details live in [llm_server.md](../api/llm_server.md).

## Start

```sh
tanit-cli llm agent --serve --serve-api-key test
```

Default bind: `http://127.0.0.1:8090`. Stop with Ctrl+C.

| Flag / env | Role |
|---|---|
| `--serve-api-key` | HTTP bearer for protected `/v1/*` routes |
| `TANIT_SERVE_API_KEY` | Same bearer when the flag is omitted. The flag wins when both are set |
| `--api-key` | Upstream LLM provider key for the agent turn |
| `--host` / `--port` | Bind address. Default `127.0.0.1:8090` |

The listen line prints `auth=on` when a serve key is set. Loopback is not a credential. An empty serve key leaves protected routes at **401**.

## Discovery

```sh
curl http://127.0.0.1:8090/health
curl http://127.0.0.1:8090/v1/models
```

`GET /health` and direct HTTP `GET /v1/models` stay open. Each models row is a saved chat preset. `id` is the preset name. No presets yields one row, `id: "default"`.

## Chat

```sh
curl http://127.0.0.1:8090/v1/chat/completions \
  -H "Authorization: Bearer test" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"Tanit\",\"messages\":[{\"role\":\"user\",\"content\":\"Say hi.\"}]}"
```

`model` is a chat preset name from `/v1/models`. `POST /v1/chat/completions` is the agent surface: Tanit owns the tool loop. `POST /v1/responses` is Open Responses.

`x-api-key` and `api-key` headers carry the same serve key as `Authorization: Bearer`.

## OpenAI SDK

```js
import OpenAI from 'openai';

const client = new OpenAI({
  apiKey: 'test',
  baseURL: 'http://127.0.0.1:8090/v1',
});

const models = await client.models.list();
const chat = await client.chat.completions.create({
  model: 'Tanit',
  messages: [{ role: 'user', content: 'Say hi.' }],
});
```

`baseURL` includes `/v1`. The official client then calls `/v1/models` and `/v1/chat/completions`.

## Cherry Studio

Add an **OpenAI-API-compatible** provider:

| Field | Value |
|---|---|
| API Host | `http://127.0.0.1:8090/v1` |
| API Key | the `--serve-api-key` value |
| Model | a preset `id` from `/v1/models`, for example `Tanit` |

Sync models reads `GET /v1/models`. Enable the provider after the models are added.
