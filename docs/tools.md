# Tanit Agent Tools

These are the path-mode LLM agent tools available in this build. They are offered to the model during `tanit-cli.exe llm agent` runs and via the embedded MCP server.

## Invocation Notes

- Tools run in the agent's sandboxed path context; the model calls them by name.
- Use `tanit-cli.exe llm info --tools` to inspect the active tool list for a given chat preset.
- Disable individual tools per-run with `--no-tools` (all) or `--disable-tools <name,...>`.
- Enable only specific tools with `--enable-tools <name,...>`.

## Tools

### File

#### file_glob

List files matching a glob or directory (e.g.

Params:
- `options` (<span data-cli="meta"><span data-cli="type">object</span></span>)
- `pattern` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Glob or path: e.g.

#### file_read

Read a UTF-8 text file.

Params:
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max lines to return.
- `offset` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  First line to return (1-based).
- `options` (<span data-cli="meta"><span data-cli="type">object</span></span>)
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  File path: absolute, or relative to the Explorer folder / selection base in-app.

#### file_search

Search file contents (grep) or file names.

Params:
- `-A` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Context lines after each match (rg -A N).
- `-B` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Context lines before each match (rg -B N).
- `-C` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Symmetric context lines (rg -C N, overrides -B / -A).
- `-i` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Case-insensitive (rg -i, default: true).
- `fuzzy` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Name mode only.
- `glob` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Filename glob filter (rg -g).
- `head_limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Cap on returned hits.
- `indexer` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">own</span> <span data-cli="choice">rg</span></span></span>)  -  rg = bundled ripgrep (recommended for large trees, code search, and any search you'd normally run with rg).
- `inputs` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Files or directories to search (rg PATH …).
- `mode` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">grep</span> <span data-cli="choice">name</span></span></span>)  -  grep = full-text search (default, rg PATTERN); name = filename match.
- `multiline` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Multiline mode: .
- `offset` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Skip first N hits (pagination).
- `output_mode` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">content</span> <span data-cli="choice">files_with_matches</span></span></span>)  -  content = hits array with path/line/text (default); files_with_matches = deduplicated file paths (rg -l).
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Single file or directory (alias for inputs[0]).
- `pattern` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Alias for 'query' (backward compat).
- `query` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Pattern to search for.
- `regex` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Treat query as a regex (default: false = literal, rg -F).
- `type` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  File type shorthand (rg -t): cpp, c, cs, go, html, java, js, json, md, py, rs, sh, swift, ts, toml, xml, yaml, …
- `whole_word` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Match whole words only (rg -w).

#### library_search

Search saved recordings, readings, and pictures or videos from a day.

Params:
- `day` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  today, yesterday, or YYYY-MM-DD.
- `device` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Only this device id or role (local, phone, desktop), from an earlier hit.
- `from` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Inclusive start day, YYYY-MM-DD.
- `include_untranscribed` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  List recordings and readings that have no saved text.
- `kind` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">any</span> <span data-cli="choice">recording</span> <span data-cli="choice">reading</span> <span data-cli="choice">picture</span> <span data-cli="choice">video</span></span></span>)  -  any (default), recording, reading, picture, or video.
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max hits.
- `query` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Words that must all appear in the title or saved text.
- `roots` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Extra folders on this host, such as a camera roll, searched with where=here.
- `to` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Inclusive end day, YYYY-MM-DD.
- `transcribe` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Reserved.
- `where` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">here</span> <span data-cli="choice">peers</span> <span data-cli="choice">all</span></span></span>)  -  here (default) is this device.

#### search_index

Index a file or folder into a temporary document index (markdown headings become chunks).

Params:
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  File or folder to index.
- `paths` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Several files or folders.

#### search_query

Search a temporary document index.

Params:
- `index` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Index id from search_index.
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max hits.
- `query` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  What to find.

#### search_detail

Return the text of one indexed passage.

Params:
- `doc_id` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  doc_id from a search_query hit.
- `index` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Index id from search_index.

---

### Image

#### image_resize

Resize, re-encode, or convert format for one or more images on disk (libvips, not AI).

Params:
- `options` (<span data-cli="meta"><span data-cli="type">object</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `output_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional.
- `output_paths` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Optional.
- `paths` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Host file paths (absolute, or relative to the current folder).

#### image_crop

Crop one or more images on disk to a pixel rectangle (libvips, not AI).

Params:
- `options` (<span data-cli="meta"><span data-cli="type">object</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `output_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional.
- `output_paths` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Optional.
- `paths` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Host file paths (absolute, or relative to the current folder).

#### image_transform

AI image edit over one or more images on disk.

Params:
- `options` (<span data-cli="meta"><span data-cli="type">object</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `output_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional exact output file path for a single input.
- `output_paths` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Optional exact output file paths for multiple inputs; length must match paths.
- `paths` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Host file paths (absolute, or relative to the current folder).

#### image_create

AI media generation on disk from a **text prompt** (and optional reference images).

Params:
- `options` (<span data-cli="meta"><span data-cli="type">object</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `out_dir` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional output directory when output_path is omitted (e.g.
- `output_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional exact output file path.

#### create_video

Generate a short video clip.

Params:
- `aspect_ratio` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">16:9</span> <span data-cli="choice">9:16</span></span></span>)  -  Output aspect ratio.
- `conditioningScale` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Provider passthrough (`conditioningScale`).
- `duration` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">4</span> <span data-cli="choice">6</span> <span data-cli="choice">8</span></span></span>)  -  Clip length in seconds.
- `enhancePrompt` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Provider passthrough (`enhancePrompt`).
- `generate_audio` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Request native audio.
- `image` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Legacy alias of start_frame.
- `last_frame` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional last-frame still (host path or data URL).
- `negativePrompt` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Provider passthrough (`negativePrompt`).
- `output` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional output path.
- `paths` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Alias of src.
- `personGeneration` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Provider passthrough (`personGeneration`).
- `prompt` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Motion / camera / lighting.
- `reference` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Single-path alias of reference_images.
- `reference_images` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Style / brand reference images (not keyframes).
- `references` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Alias of reference_images.
- `resolution` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">720p</span> <span data-cli="choice">1080p</span> <span data-cli="choice">4K</span></span></span>)  -  Output resolution (720p default).
- `src` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Keyframe stills (host paths).
- `start_frame` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional start-frame still (host path or data URL).

#### image_understand

Ask the vision model a question about one or more images on disk.

Params:
- `options` (<span data-cli="meta"><span data-cli="type">object</span></span>)
- `paths` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Host file paths (absolute, or relative to the current folder).
- `prompt` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Required.

#### image_from_camera

Capture a still image from a camera and save it as a JPEG.

On a phone the default is the back camera.

Params:
- `action` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">capture</span> <span data-cli="choice">list</span></span>, <span data-cli="default">default <span data-cli="value">&quot;capture&quot;</span></span></span>)  -  "list" - return all capture devices and their available resolutions.
- `device` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Desktop: case-insensitive substring of the webcam's friendly name (e.g.
- `facing` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">back</span> <span data-cli="choice">front</span></span></span>)  -  Phone only.
- `height` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Preferred capture height in pixels.
- `output_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Working file path (.jpg, .png, or .bmp).
- `width` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Preferred capture width in pixels.

---

### Utility

#### write_file

Create, overwrite, or append a UTF-8 text file on disk (reports, notes, .md, CSV snippets).

Params:
- `content` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Full file body in UTF-8.
- `expected_version` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional.
- `options` (<span data-cli="meta"><span data-cli="type">object</span></span>)
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Output path: absolute, or relative to the Explorer folder / selection base in-app (e.g.

#### file_compose

Compose one file from existing files, inclusive 1-based line ranges, and small literal fragments.

Params:
- `expected_version` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional.
- `output` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Destination file path.
- `overwrite` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Replace an existing output.
- `parts` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)

#### download_url

Download one http(s) URL into the current folder, or into path when set.

Params:
- `filename` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional fallback name when the server and the URL path have none.
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional destination.
- `url` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  http or https URL.

#### file_str_replace

Surgical edit of an existing UTF-8 file.

Params:
- `end_line` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional 1-based window end; must pair with start_line.
- `expected_version` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional.
- `new_string` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Replacement text.
- `old_string` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Exact text to find.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Existing UTF-8 file to edit.
- `replace_all` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Replace every match.
- `start_line` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional 1-based window start; must pair with end_line.

#### file_delete

Delete one regular file.

Params:
- `expected_version` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Regular file to delete.

#### speak

Synthesise text to speech and play it on the default speaker.

Params:
- `dst` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional output audio file path.
- `play` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">true</span></span></span>)  -  Play the audio through the default speaker (default: true).
- `text` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  The text to synthesise and play aloud.
- `text_out` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional path to write the spoken text as a UTF-8 file (transcript/caption).

#### play_file

Play an existing audio file on the default speaker.

Params:
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Audio file to play.

#### suspend_voice

End the live voice session and return to standby.

Params:

#### audio_transcribe

Record from the default microphone, transcribe with the chat STT provider, and return the text.

Params:
- `api_key` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional API key override.
- `dst` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional WAV file path for the recorded audio (16 kHz mono s16le).
- `input_device` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional capture device name (case-insensitive substring; use `audio info` to list).
- `max_duration_ms` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="default">default <span data-cli="value">30000</span></span></span>)  -  Hard cap on recording length in milliseconds (default 30 000).
- `prompt` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional short cue to speak before recording starts (one sentence is ideal, e.g.
- `provider` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">tanit</span> <span data-cli="choice">openrouter</span> <span data-cli="choice">elevenlabs</span> <span data-cli="choice">whisper</span> <span data-cli="choice">windows</span> <span data-cli="choice"></span></span></span>)  -  STT provider override.
- `silence_ms` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="default">default <span data-cli="value">1500</span></span></span>)  -  VAD: auto-stop after this many ms of silence following at least one speech burst (default 1 500).
- `text_out` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional path to write the transcript as a UTF-8 text file.

#### ask_user

Interactively ask the human user a question and wait for their reply.

Params:
- `default`  -  Optional pre-selected answer matching `kind`: `text` → string; `choice` → option label or 0-based index; `multi_choice` → array of labels or indices; `con…
- `kind` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">text</span> <span data-cli="choice">choice</span> <span data-cli="choice">multi_choice</span> <span data-cli="choice">confirm</span></span>, <span data-cli="default">default <span data-cli="value">&quot;text&quot;</span></span></span>)  -  Interaction modality.
- `multiline` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Allow multi-line input (`kind=text` only).
- `options` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Selectable labels for `choice` / `multi_choice`.
- `placeholder` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Hint text shown inside the text input when empty (e.g.
- `question` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  The prompt rendered to the user.
- `timeout_ms` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="default">default <span data-cli="value">0</span></span></span>)  -  Reserved.

#### run

Execute a shell command and return stdout/stderr.

Params:
- `command` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Shell command (PowerShell on Windows, bash/sh on Unix).
- `shell` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">auto</span> <span data-cli="choice">bash</span> <span data-cli="choice">sh</span> <span data-cli="choice">pwsh</span> <span data-cli="choice">cmd</span></span></span>)  -  Shell to use.
- `timeout_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Wall-clock ms before the process is killed.

#### run_sequence

Execute a deterministic sequence of shell commands and timed waits without spending extra LLM round-trips between steps.

Params:
- `context` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Optional initial key-value context passed to the first step.
- `steps` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Ordered list of steps to execute.

#### info_lookup

Look up Tanit's local catalog: CLI commands, in-app UI verbs (app_command), path tools, MCP tool names, apps, skills.

Params:
- `depth` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Explicit cross-resource traversal depth for cycle/depth guards.
- `detail` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">true</span></span></span>)  -  When true, include generated help / schemas for exact syntax.
- `kind` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">auto</span> <span data-cli="choice">command</span> <span data-cli="choice">app_command</span> <span data-cli="choice">tool</span> <span data-cli="choice">mcp</span> <span data-cli="choice">app</span> <span data-cli="choice">app_state</span> <span data-cli="choice">skill</span> <span data-cli="choice">resource</span> <span data-cli="choice">all</span></span>, <span data-cli="default">default <span data-cli="value">&quot;auto&quot;</span></span></span>)  -  Surface to search.
- `max_bytes` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Maximum body bytes when materializing a resource.
- `max_results` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Maximum matches to return.
- `query` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Name or keyword, e.g.

#### office_create

Create a blank .docx, .xlsx, or .pptx.

Params:
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.

#### office_view

Read a document as markdown, plain text, an outline, or word/sheet/slide stats.

Params:
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max lines when offset is set.
- `mode` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">text</span> <span data-cli="choice">markdown</span> <span data-cli="choice">outline</span> <span data-cli="choice">stats</span></span></span>)  -  markdown returns the document and, for xlsx or ods, cells.
- `offset` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  1-based line to start at.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.

#### office_get

Read one office node as JSON.

Params:
- `depth` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Child depth.
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max lines when offset is set.
- `node` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Office path.
- `offset` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  1-based line, used when node / returns the whole document.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.

#### office_query

Query a document with an office selector.

Params:
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.
- `selector` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Selector, for example paragraph[style=Heading1] or cell[value=Alice].

#### office_add

Add a paragraph, run, table, row, cell, sheet, slide, shape, or picture.

Params:
- `after` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `before` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `index` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  0-based insert position for a docx block or a pptx slide.
- `parent` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Parent office path.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.
- `props` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Properties: text, value, bold, italic, style, color, size, font, fill, preset, animation, background, transition, src, rows, cols, name, ref, x, y, w, h, title,…
- `type` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  paragraph, run, table, row, cell, sheet, slide, shape, textbox, or picture.

#### office_set

Set properties on a node, including pptx animation, transition, and background, or find and replace text.

Params:
- `find` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `node` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Office path.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.
- `props` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Properties: text, value, bold, italic, style, color, size, font, fill, preset, animation, background, transition, src, rows, cols, name, ref, x, y, w, h, title,…
- `replace` (<span data-cli="meta"><span data-cli="type">string</span></span>)

#### office_remove

Remove a paragraph, run, table, row, cell, sheet cell, slide, or shape.

Params:
- `node` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Office path of the element to remove.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.

#### office_move

Move a docx paragraph or table.

Params:
- `after` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `before` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `index` (<span data-cli="meta"><span data-cli="type">integer</span></span>)
- `node` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.

#### office_swap

Swap two docx paragraphs or two docx tables.

Params:
- `node` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `node2` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.

#### office_batch

Run several add, set, remove, view, get, or query operations, then save once.

Params:
- `commands` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  At most 100 objects, together at most 256 KiB.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.
- `stop_on_error` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Stop after the first failed command.

#### office_validate

Open the package and parse its main part.

Params:
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Filesystem path of a .docx, .docm, .xlsx, .xlsm, .pptx, .pptm, .odt, .ods, or .odp file.

#### create_command

Add a ribbon or context-menu button.

Params:
- `args` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  JSON array of strings (never a single string).
- `as_llm_tool` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Expose this command to chat as an LLM tool.
- `as_voice_command` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Allow this command after the wake phrase.
- `command` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  tanit-cli path ("audio record", "llm agent", "video record", …) validated against the live CLI grammar, or ONE program by name ("vlc", "ffmpeg").
- `create_group` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Create `group` when it does not exist.
- `cwd` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Working directory: an existing absolute folder or a palette variable such as ${CURRENT_PATH}.
- `cwd_from_selection` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  When true, sets cwd to ${CURRENT_PATH} so the command runs in the selected folder.
- `description` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional tooltip / description text for the command.
- `explorer_file_types` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  When surface is context_menu or both, limit Explorer targets.
- `group` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Ribbon group label to place the button in (matched case-insensitively).
- `icon` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Lucide icon name for the button (e.g.
- `label` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Display name shown in the ribbon button or context-menu entry.
- `selection_mode` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">aggregate</span> <span data-cli="choice">perItem</span></span></span>)  -  How a multi-file selection is applied.
- `shell` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">cmd</span> <span data-cli="choice">powershell</span> <span data-cli="choice">pwsh</span> <span data-cli="choice">bash</span> <span data-cli="choice">sh</span> <span data-cli="choice">zsh</span> <span data-cli="choice">fish</span></span></span>)  -  Last resort.
- `shell_line` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  The exact one-liner the shell runs, stored verbatim (max 2048 chars).
- `show_in_assistant_bar` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show as a button on the assistant toolbar.
- `show_in_launcher` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show in the command launcher.
- `show_parameter_dialog` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Prompt for CLI parameters before the command runs.
- `surface` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">ribbon</span> <span data-cli="choice">context_menu</span> <span data-cli="choice">both</span></span>, <span data-cli="default">default <span data-cli="value">&quot;ribbon&quot;</span></span></span>)  -  Where to surface the command.
- `tint` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Accent / tint color in #RRGGBB hex format (e.g.
- `voice_command` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Spoken phrase (≥3 letters/digits).

---

### Scheduler

#### schedule_at

Schedule a one-shot task at an exact UTC time.

Params:
- `arguments` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Arguments for execution=tool.
- `execution` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">agent</span> <span data-cli="choice">notification</span> <span data-cli="choice">tool</span></span></span>)  -  agent runs the prompt as a model turn.
- `folder_hint` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional folder context for the scheduled turn.
- `initial_state` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Optional initial memory_state JSON.
- `precision` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">best_effort</span> <span data-cli="choice">time_sensitive</span></span></span>)  -  time_sensitive is only valid for notification.
- `prompt` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  The full prompt to run at fire time.
- `run_at` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  ISO 8601 UTC datetime, e.g.
- `sound` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Play a sound for a notification reminder.
- `title` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Short human-readable name for the task.
- `tool` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Tool name for execution=tool.

#### schedule_in

Schedule a one-shot task to run after a delay.

Params:
- `arguments` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Arguments for execution=tool.
- `delay_seconds` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Seconds from now until the task fires.
- `execution` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">agent</span> <span data-cli="choice">notification</span> <span data-cli="choice">tool</span></span></span>)  -  agent runs the prompt as a model turn.
- `folder_hint` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `initial_state` (<span data-cli="meta"><span data-cli="type">object</span></span>)
- `precision` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">best_effort</span> <span data-cli="choice">time_sensitive</span></span></span>)  -  time_sensitive is only valid for notification.
- `prompt` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Prompt for an agent turn, or the reminder text for a notification.
- `sound` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Play a sound for a notification reminder.
- `title` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `tool` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Tool name for execution=tool.

#### schedule_every

Schedule a recurring task on a fixed interval.

Params:
- `arguments` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Arguments for execution=tool.
- `execution` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">agent</span> <span data-cli="choice">notification</span> <span data-cli="choice">tool</span></span></span>)  -  agent runs the prompt as a model turn.
- `folder_hint` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `initial_state` (<span data-cli="meta"><span data-cli="type">object</span></span>)
- `interval_seconds` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Seconds between ticks.
- `max_runs` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional cap on total runs; omit for unlimited.
- `precision` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">best_effort</span> <span data-cli="choice">time_sensitive</span></span></span>)  -  time_sensitive is only valid for notification.
- `prompt` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `sound` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Play a sound for a notification reminder.
- `start_at` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional ISO 8601 UTC start time.
- `time` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Daily local clock HH:MM.
- `timezone` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  IANA zone for time, for example Europe/Madrid.
- `title` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `tool` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Tool name for execution=tool.

#### schedule_cancel

Disable a saved scheduled task by its id.

Params:
- `task_id` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  The task id returned by schedule_at / schedule_in / schedule_every.

#### schedule_list

List saved scheduled tasks (id, title, schedule, execution, enabled, next_run_at, run_count).

Params:

#### clock_alarm

Hand an ordinary alarm or a countdown to the phone Clock app.

Params:
- `days` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Repeat days for kind=alarm.
- `hour` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Local hour for kind=alarm.
- `kind` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">alarm</span> <span data-cli="choice">timer</span></span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  alarm is a Clock time of day.
- `message` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Label on the Clock alarm or timer.
- `minute` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Local minute for kind=alarm.
- `seconds` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Countdown length for kind=timer.
- `vibrate` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Whether the Clock alarm vibrates.

---

### Memory

#### memory_read

Read facts for the current session.

Params:
- `scope` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Omit for the current session.
- `task_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional session or scheduled-task id.

#### memory_write

Merge a JSON object into the current session.

Params:
- `scope` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Omit for the current session.
- `state` (<span data-cli="meta"><span data-cli="type">object</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Partial object to merge.
- `tags` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Optional tags applied to every key in a global write.

#### memory_append_event

Append a structured event to the session event log.

Params:
- `event` (<span data-cli="meta"><span data-cli="type">object</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  JSON object.

#### memory_find

Rank session memory facts or items with BM25 plus available dense recall.

Params:
- `includeArtifacts` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Include artifact items.
- `includeBody` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Materialize canonical assistant final_text for an exact itemId, or for the top-ranked query result.
- `includePayload` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Materialize one canonical same-session tool_result envelope.
- `includeSecurity` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Include security-review items.
- `itemId` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Exact session-item ID (for example turn_ab12).
- `maxBytes` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Maximum UTF-8 bytes of assistant body or tool payload to return.
- `maxResults` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max items to return.
- `offset` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  UTF-8 byte offset for the body or payload slice.
- `query` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Natural-language ranked query.
- `searchPastChats` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Also search all persisted past sessions.
- `sessionId` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional exact owning session ID used to disambiguate itemId.
- `toolCallId` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Exact transcript tool-call ID exposed in turn metadata.

---

### Computer

#### app_inspect_dump

Observe a desktop app and cache a session tree for later app_inspect_find/app_click calls.

Params:
- `controls` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Advanced raw control filter: buttons,menus,editable,cells,all.
- `foreground` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Backward-compatible alias for target.foreground.
- `format` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">md</span> <span data-cli="choice">json</span></span></span>)  -  Default md.
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max elements to inspect/cache.
- `probe_cells` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Force slower visible-cell probing.
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for target.process.
- `session_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Cache key for this app tree.
- `since_revision` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Pass the previous revision from this session_id to return status:'unchanged' or a compact added/removed/changed delta instead of a full dump.
- `target` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Preferred target selector.
- `text_max_chars` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max chars per text/value field.
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for target.title.
- `view` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">actions</span> <span data-cli="choice">editable</span> <span data-cli="choice">cells</span> <span data-cli="choice">all</span> <span data-cli="choice">clickable</span></span></span>)  -  What to show.

#### app_inspect_find

Find targetable elements.

Params:
- `automation_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.automation_id.
- `class_name` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.class_name.
- `controls` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Advanced raw control filter.
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Only used for fresh inspect.
- `name` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.name.
- `nth` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional zero-based match index to return as selected.
- `probe_cells` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for target.process.
- `query` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Preferred element selector.
- `ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.ref.
- `session_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Use cached tree from app_inspect_dump.
- `target` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Optional fresh target if not using session.
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for target.title.
- `value` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.value.
- `view` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">actions</span> <span data-cli="choice">editable</span> <span data-cli="choice">cells</span> <span data-cli="choice">all</span> <span data-cli="choice">clickable</span></span></span>)  -  Backward-compatible alias for query.view.

#### app_screenshot

Capture a desktop app window, element, or explicit screen rectangle as JPEG.

Params:
- `activate` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Bring target window to foreground before capture.
- `element_index` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Element index from a prior dump/find.
- `foreground` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)
- `output_path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Destination .jpg path.
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `quality` (<span data-cli="meta"><span data-cli="type">integer</span></span>)
- `rect` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Screen rectangle x,y,w,h.
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)

#### app_click

Click a screen coordinate, a window-relative coordinate, or find an app element and click its center.

Params:
- `automation_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.automation_id.
- `button` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">left</span> <span data-cli="choice">right</span> <span data-cli="choice">middle</span></span></span>)
- `class_name` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.class_name.
- `controls` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Control filter for selector mode.
- `count` (<span data-cli="meta"><span data-cli="type">integer</span></span>)
- `foreground` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)
- `hud` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show the controlled-by overlay, target border, and pointer marker.
- `hud_label` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Overlay label.
- `name` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.name.
- `nth` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Zero-based match index for selector mode.
- `probe_cells` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `query` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Element selector for click-by-element.
- `ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.ref.
- `session_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Cached tree id from app_inspect_dump.
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `value` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Backward-compatible alias for query.value.
- `virtual` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Post mouse messages instead of moving the physical cursor.
- `x` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Screen x (absolute).
- `xw` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Window-relative x.
- `y` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Screen y (absolute).
- `yw` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Window-relative y.

#### app_drag

Press the mouse button, walk along a path, release.

Params:
- `arc` (<span data-cli="meta"><span data-cli="type">object</span></span>)  -  Draw a circular arc as the drag path.
- `button` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">left</span> <span data-cli="choice">right</span> <span data-cli="choice">middle</span></span></span>)  -  Default 'left'.
- `duration_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Total drag wall-time in ms.
- `dx` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Horizontal delta from start.
- `dy` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Vertical delta from start.
- `foreground` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Activate the foreground window first.
- `hwnd` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional HWND (as integer) to activate first.
- `pid` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional pid to activate first.
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional process-name substring.
- `steps` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Legacy hint - paths are now auto-sampled at one event per ~16 ms frame.
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional window-title substring to activate first.
- `to_x` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  End screen x.
- `to_y` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  End screen y.
- `x` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Start screen x (absolute).
- `xw` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Start window-relative x.
- `y` (<span data-cli="meta"><span data-cli="type">integer</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Start screen y (absolute).
- `yw` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Start window-relative y.

#### app_open

Launch a desktop application and optionally place its window.

Params:
- `args` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional command-line arguments as a single string.
- `cwd` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional working directory.
- `exe` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Executable name on PATH (notepad.exe, calc.exe, soffice.exe) or absolute path.
- `height` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional window height.
- `wait_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  How long to wait for the main window.
- `width` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional window width.
- `x` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional window x position (screen px).
- `y` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional window y position (screen px).

#### app_type

Type Unicode text into a targeted window.

Params:
- `foreground` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  If true, activate the current foreground window first.
- `hwnd` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional HWND (as integer) to activate first.
- `pid` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional pid to activate first.
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional process-name substring (used when no pid/title).
- `text` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  The text to type.
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional window-title substring to activate first.

#### app_hotkey

Send a hotkey combination to a targeted window.

Params:
- `foreground` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)
- `hwnd` (<span data-cli="meta"><span data-cli="type">integer</span></span>)
- `keys` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Hotkey spec like 'ctrl+s' or 'alt+f4'.
- `pid` (<span data-cli="meta"><span data-cli="type">integer</span></span>)
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)

#### app_close

Close a desktop window safely.

Params:
- `force` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  TerminateProcess if WM_CLOSE does not close the window.
- `hwnd` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Window handle (as integer) from a prior dump/find.
- `pid` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Process id (e.g.
- `process` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Process-name substring.
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Window-title substring.
- `wait_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Wait for the window to disappear.

#### app_batch

Execute a sequence of UI actions in ONE tool call — use for any multi-step gesture (drawing strokes, menu-open + item-click, activate+select-all+type, playing notes).

Params:
- `actions` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Alias for steps.
- `continue_on_error` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  If true, run remaining steps even after one fails.
- `default_delay_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Sleep added after each step that does not set delayMs.
- `hud` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show the controlled-by overlay, target border, and pointer marker.
- `hud_label` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Overlay label.
- `steps` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Array of step objects, executed in order.

---

### Browser

#### browser_read

Read the current (or tab=) in-app browser tab index (ref, role, name).

Params:
- `compact` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Summary only (omit item arrays).
- `epoch` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional page epoch from browser_read.
- `highlight` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show a brief on-page flash (corner brackets) at the target.
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Maximum index rows.
- `query` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional: BM25-rank model.zones into model.rankedZones (task / zone name).
- `ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Opaque ref from browser_read/browser_find, for example e42.
- `scope` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">set</span> <span data-cli="choice">clear</span> <span data-cli="choice">full</span></span></span>)  -  set=persist within_ref/within_selector (or ref/selector) as the session zone; clear=drop zone; full=one-shot full-page bypass.
- `selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  CSS selector alternative to ref.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.
- `viewport_only` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Filter to viewport-near elements (default true).
- `within_ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Limit index/find to descendants of this container ref.
- `within_selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Limit index/find to descendants of this CSS selector root.

#### browser_find

Find by selector or role/name only when you lack a ref from a scoped read.

Params:
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)
- `name` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional case-insensitive accessible-name substring.
- `role` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional role such as button, link, textbox.
- `scope` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">set</span> <span data-cli="choice">clear</span> <span data-cli="choice">full</span></span></span>)  -  set=persist within_ref/within_selector (or ref/selector) as the session zone; clear=drop zone; full=one-shot full-page bypass.
- `selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional CSS selector.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.
- `viewport_only` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Default true.
- `within_ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Limit index/find to descendants of this container ref.
- `within_selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Limit index/find to descendants of this CSS selector root.

#### browser_scope

Inspect or clear the session zone.

Params:
- `action` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">set</span> <span data-cli="choice">clear</span> <span data-cli="choice">status</span></span></span>)  -  Default status.
- `epoch` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional page epoch for ref on action=set; defaults to live page.
- `ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Container ref for action=set.
- `selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  CSS root for action=set.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.
- `within_selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Alias for selector on action=set.

#### browser_click

Click an element in the current (or tab=) in-app browser tab by ref (preferred) or CSS selector.

Params:
- `epoch` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional page epoch from browser_read.
- `highlight` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show a brief on-page flash (corner brackets) at the target.
- `ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Opaque ref from browser_read/browser_find, for example e42.
- `selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  CSS selector alternative to ref.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.

#### browser_type

Enter text into an input, textarea, or contenteditable element by ref or selector.

Params:
- `clear` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Replace existing text.
- `epoch` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional page epoch from browser_read.
- `highlight` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show a brief on-page flash (corner brackets) at the target.
- `ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Opaque ref from browser_read/browser_find, for example e42.
- `selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  CSS selector alternative to ref.
- `submit` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Submit the containing form afterwards.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.
- `text` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Text to enter.

#### browser_select

Select an option in a select element by ref or selector.

Params:
- `epoch` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional page epoch from browser_read.
- `highlight` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Show a brief on-page flash (corner brackets) at the target.
- `index` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Zero-based option index alternative.
- `label` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Exact option label alternative.
- `ref` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Opaque ref from browser_read/browser_find, for example e42.
- `selector` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  CSS selector alternative to ref.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.
- `value` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Option value.

#### browser_navigate

Navigate a centre browser tab: goto/back/reload, list/switch/close tabs, or open a new tab.

Params:
- `action` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">goto</span> <span data-cli="choice">back</span> <span data-cli="choice">reload</span> <span data-cli="choice">tabs</span> <span data-cli="choice">switch</span> <span data-cli="choice">new</span> <span data-cli="choice">close</span></span></span>)  -  Default goto when url is set.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.
- `url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  For goto/new: absolute http(s) URL or CMS-relative path such as /user/…

#### browser_batch

Execute a sequence of WebView actions in ONE tool call (read, find, click, type, select, wait).

Params:
- `epoch` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional page epoch from browser_read; omit to use the live page.
- `steps` (<span data-cli="meta"><span data-cli="type">array</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Ordered action-specific step objects.
- `tab` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Centre browser tab id from the open-tabs list (dock id, e.g.

---

### Service

#### service_page_create

Create a Tanit CMS page from markdown.

Params:
- `category_ids` (<span data-cli="meta"><span data-cli="type">array</span></span>)
- `description` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Meta description.
- `is_public` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)
- `markdown` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Inline markdown body.
- `owner` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `parent` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Local .md file (supports front matter).
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.
- `slug` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  URL slug (required for inline markdown unless set in front matter).
- `tags` (<span data-cli="meta"><span data-cli="type">array</span></span>)
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Page title.
- `visible` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)

#### service_page_update

Update an existing Tanit page from markdown.

Params:
- `category_ids` (<span data-cli="meta"><span data-cli="type">array</span></span>)
- `description` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `is_public` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)
- `markdown` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `new_slug` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `owner` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `page_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Page UUID.
- `parent` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.
- `slug` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Existing page slug when page_id omitted.
- `tags` (<span data-cli="meta"><span data-cli="type">array</span></span>)
- `title` (<span data-cli="meta"><span data-cli="type">string</span></span>)
- `visible` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)

#### service_page_list

List Tanit CMS pages for the logged-in user.

Params:
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.
- `user_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Owner user UUID.

#### service_page_get

Fetch a Tanit CMS page by page_id or owner/slug.

Params:
- `lang` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional page language query parameter.
- `local_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Save markdown or full page JSON to this local path.
- `owner` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Owner UUID/username for slug lookup.
- `page_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Page UUID.
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.
- `slug` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Page slug (requires owner unless page_id is owner).

#### service_files_list

List files in the Tanit VFS (remote cloud storage).

Params:
- `mount` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="default">default <span data-cli="value">&quot;home&quot;</span></span></span>)  -  VFS mount name.
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Directory inside mount.
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.

#### service_files_get

Read a file from Tanit VFS.

Params:
- `local_dir` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Download the file or folder tree into this local directory (keeps subfolders).
- `local_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Download one file to this local path instead of inline content.
- `mount` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="default">default <span data-cli="value">&quot;home&quot;</span></span></span>)  -  VFS mount name.
- `overwrite` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Re-download when the local file exists.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Remote VFS file or folder path (required).
- `pattern` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  With local_dir: glob filter, e.g.
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.

#### service_files_upload

Upload to Tanit VFS: a local file, a local folder (up to 200 files, subfolders kept), or inline text (content + remote_path).

Params:
- `conflict` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">if-newer</span> <span data-cli="choice">skip</span> <span data-cli="choice">overwrite</span></span></span>)  -  Conflict policy.
- `content` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Inline text to store instead of a local file.
- `if_newer` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Overwrite remote only when local is newer (default).
- `mount` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="default">default <span data-cli="value">&quot;home&quot;</span></span></span>)  -  VFS mount name.
- `overwrite` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Always replace the remote file.
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Local file or folder path.
- `public` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Put it under the shared public/ folder (anyone with the link can view).
- `remote_dir` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Remote directory when remote_path omitted.
- `remote_path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Exact remote path; default: filename (or folder name) under remote_dir.
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.
- `skip` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Skip when the remote file already exists.

#### service_files_delete

Delete files or folders from Tanit VFS (remote cloud storage).

Params:
- `mount` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="default">default <span data-cli="value">&quot;home&quot;</span></span></span>)  -  VFS mount name.
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Remote VFS file or folder path.
- `paths` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Several remote paths (max 50).
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.

#### service_files_link

Get a share link for a Tanit VFS file or folder: the Tanit file browser URL, plus a direct download URL for a file that works without sign-in for 15 minutes.

Params:
- `download` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Direct URL downloads instead of opening inline.
- `mount` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="default">default <span data-cli="value">&quot;home&quot;</span></span></span>)  -  VFS mount name.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Remote VFS file or folder path (required).
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.

#### service_search

Full-text search Tanit CMS (pages, posts, pictures, VFS files, places).

Params:
- `formats` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Responsive image formats, e.g.
- `limit` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Max results (default 20, server cap 50).
- `public_only` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Anonymous/global search without bearer (public content only).
- `q` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Search query (required).
- `server_url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional Tanit CMS base URL override.
- `sizes` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Responsive image widths, e.g.
- `type` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">all</span> <span data-cli="choice">pages</span> <span data-cli="choice">posts</span> <span data-cli="choice">pictures</span> <span data-cli="choice">files</span> <span data-cli="choice">places</span></span>, <span data-cli="default">default <span data-cli="value">&quot;all&quot;</span></span></span>)
- `visibility_filter` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">invisible</span> <span data-cli="choice">private</span></span></span>)  -  Authenticated-only filter for invisible or private content.

---

### Network

#### ssh_exec

Run one command on a remote host over SSH (key auth) and return exit_status, stdout, stderr.

Params:
- `accept_unknown_host` (<span data-cli="meta"><span data-cli="type">boolean</span></span>)  -  Add an unknown host key to known_hosts.
- `command` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  One non-interactive remote command, e.g.
- `host` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  SSH config alias or hostname, exactly as the user gave it.
- `port` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Optional.
- `private_key` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional absolute path to a private key.
- `timeout_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Connect and command timeout.
- `username` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional.

#### mqtt

One MQTT exchange with a broker.

Params:
- `action` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">publish</span> <span data-cli="choice">subscribe</span> <span data-cli="choice">roundtrip</span></span>, <span data-cli="tag" data-variant="required">required</span></span>)
- `client_id` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional client id.
- `host` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Broker host.
- `payload` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Message body for publish and roundtrip.
- `port` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Broker port.
- `qos` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  QoS 0-2.
- `timeout_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Default 5000.
- `topic` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  MQTT topic.

#### modbus_read

Read Modbus registers or bits from a device (Modbus TCP).

Params:
- `address` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Zero-based address.
- `area` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">holdingRegisters</span> <span data-cli="choice">inputRegisters</span> <span data-cli="choice">coils</span> <span data-cli="choice">discreteInputs</span></span></span>)  -  Default holdingRegisters.
- `count` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Number of registers (max 125) or bits (max 2000).
- `slave` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Unit id.
- `timeout_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Default 5000.
- `url` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Device endpoint: tcp:<host>:<port>[:<unit>], e.g.

#### modbus_write

Write Modbus holding registers or coils on a device (Modbus TCP).

Params:
- `address` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Zero-based address.
- `area` (<span data-cli="meta"><span data-cli="tag" data-variant="enum">one of</span> <span data-cli="choices" data-variant="enum"><span data-cli="choice">holdingRegisters</span> <span data-cli="choice">coils</span></span></span>)  -  Default holdingRegisters.
- `slave` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Unit id.
- `timeout_ms` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  Default 5000.
- `url` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Device endpoint: tcp:<host>:<port>[:<unit>], e.g.
- `value` (<span data-cli="meta"><span data-cli="type">integer</span></span>)  -  One register value (0-65535), or a coil state 0/1.
- `values` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Several consecutive values starting at address.

---

### Other

#### read

Read a document or web page and write one audio file.

Params:
- `chat_preset` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Saved chat preset for the rewrite.
- `dst` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Audio file to write.
- `language` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Spoken language passed to the rewrite.
- `path` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  Local document or http(s) URL.
- `play` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Also play the file.
- `prompt` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Optional rewrite of the whole document before speech.
- `refresh` (<span data-cli="meta"><span data-cli="type">boolean</span>, <span data-cli="default">default <span data-cli="value">false</span></span></span>)  -  Convert the document again and replace the cached pages.

#### app_command

Run a Tanit app command on the running UI instance (same verbs as the command palette).

Params:
- `command` (<span data-cli="meta"><span data-cli="type">string</span>, <span data-cli="tag" data-variant="required">required</span></span>)  -  App command id or alias.
- `extra` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  Raw pipe payload appended after command| when none of url/path/paths apply.
- `path` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  For open, edit, browse, replay.
- `paths` (<span data-cli="meta"><span data-cli="type">array</span></span>)  -  Multiple paths for open/edit/browse (semicolon-joined for the app bridge).
- `url` (<span data-cli="meta"><span data-cli="type">string</span></span>)  -  For openurl.

