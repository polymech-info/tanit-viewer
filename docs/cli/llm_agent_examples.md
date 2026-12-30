##### Examples

For bulk JSON leaf transforms (jq selector + optional sibling `--target`), see **`llm agent each`** and `llm_agent_each_examples.md`.

###### Serve

`--serve` runs the OpenAI-compatible daemon on `http://127.0.0.1:8090`. `--serve-api-key` is the HTTP bearer for `/v1/*`. `--api-key` is the upstream provider credential.

```sh
tanit-cli llm agent --serve --serve-api-key test
```

The listen line prints `auth=on`. `TANIT_SERVE_API_KEY` sets the same bearer when the flag is omitted.

```sh
curl http://127.0.0.1:8090/health
curl http://127.0.0.1:8090/v1/models
```

`GET /v1/models` lists saved chat presets. Use a preset `id` as `model`, for example `Tanit`.

```sh
curl http://127.0.0.1:8090/v1/chat/completions \
  -H "Authorization: Bearer test" \
  -H "Content-Type: application/json" \
  -d "{\"model\":\"Tanit\",\"messages\":[{\"role\":\"user\",\"content\":\"Say hi.\"}]}"
```

OpenAI SDK clients set `baseURL` to `http://127.0.0.1:8090/v1` and `apiKey` to the serve key. Cherry Studio uses an **OpenAI-API-compatible** provider with that same host, key, and a preset model id. Full HTTP surface: [llm_server.md](../api/llm_server.md).

###### GPT-Live

`--live` starts a GPT-Live WebRTC call (`gpt-live-1.2`, or `tanit-live` on the Tanit proxy). `--realtime` stays the WebSocket voice session. `--prompt` is optional and seeds the call. The session runs until Ctrl+C, `--live-seconds`, or `--live-stop`.

Live router, model, and voice come from Chat → GPT-Live. `--preset`, `--router`, and `--model` override that run. Video is negotiated at start and stays off until `--video-input` or `--live-marker`.

Same session over HTTP: `POST /v1/live/start` on `llm agent --serve` (see [llm_server.md](../api/llm_server.md)).

**Voice only** (mic + speaker; camera stays off)

```sh
tanit-cli llm agent --live
tanit-cli llm agent --preset OpenAI --live
tanit-cli llm agent --live --prompt "Walk me through the open folder."
```

**Tanit proxy**

```sh
tanit-cli llm agent --live --router tanit --model tanit-live
```

**Timed smoke**

```sh
tanit-cli llm agent --live --live-seconds 30 --live-eagerness medium
```

###### Camera

`video info` lists camera names. `--video-input` is a case-insensitive name substring, or the default camera when the name matches.

```sh
tanit-cli video info
tanit-cli llm agent --live --video-input "NexiGo"
```

Attach or drop the camera on a running call from another terminal. `off` stops capture and keeps the same session id.

```sh
tanit-cli llm agent --live-video on --video-input "NexiGo"
tanit-cli llm agent --live-video off
```

###### Screen and window

`--video-input` uses the same specs as `video image` and the app picker. `video info` prints the monitor and window list.

```text
screen:0
screen:1
screen:0:hwnd=1517682
screen:0:wintitle=Notepad*
```

**Primary work: share a monitor**

```sh
tanit-cli llm agent --live --video-input screen:0
```

**One window**

```sh
tanit-cli llm agent --live --video-input "screen:0:wintitle=Notepad*"
```

**Switch the running call to a screen**

```sh
tanit-cli llm agent --live-video on --video-input screen:0
```

###### Marker smoke

`--live-marker` opens a topmost `TANIT-LIVE` window and captures it. Ask the model to read the text. The expected string is `TANIT-LIVE-1842`.

```sh
tanit-cli llm agent --preset OpenAI --live --live-marker --video-input "screen:0:wintitle=TANIT-LIVE*"
```

###### Sound

`--input-source` is `mic` (default), `desktop` (loopback), or `mix`. `audio info` lists device names. `--input` picks the mic. `--desktop` picks the loopback device.

```sh
tanit-cli audio info
tanit-cli llm agent --live --input-source mic --input "Microphone"
tanit-cli llm agent --live --input-source desktop
tanit-cli llm agent --live --input-source mix --mic-gain 0.8 --desktop-gain 1.0
```

**Mute the microphone on a running call**

```sh
tanit-cli llm agent --live-mute on
tanit-cli llm agent --live-mute off
```

###### Status and stop

```sh
tanit-cli llm agent --live-status
tanit-cli llm agent --live-status --json
tanit-cli llm agent --live-stop
```

Status prints `session`, `model`, `video`, `device`, `offer_video`, and `answer_video`. A call with voice and `answer_video: no` did not accept the H.264 m-line.

###### Standby

`--live-idle 0` stays active. `5`–`60` enters standby after that many idle seconds. Unset uses the chat preset.

```sh
tanit-cli llm agent --live --live-idle 15
```
