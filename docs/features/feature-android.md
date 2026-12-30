---
title: Tanit on Android
slug: tanit-android
description: Chat, voice, files, sync, and media on the phone — alone with a cloud account, or paired to an office computer that runs the models, tools, index, MCP, and desktop.
tags: [tanit, android, pairing, tailscale, voice, files, vfs, sync, shared-folders, office, search, mcp, computer-use, lan, agent, research]
category-id: [knowlede-base]
private: false
hidden: false
---

<!-- markdownlint-disable MD025 -->

# Tanit in your pocket

Tanit on Android is a phone app for chat, voice notes, reading documents
aloud, pictures, video, screen recording, and files — this phone, Tanit
cloud, and shared folders on a paired computer or another phone. It works
with a Tanit cloud account on its own.

Pair it with a computer that runs Tanit, and the phone becomes the remote
control for that machine: the model, the tools, the shared folders, the
search index, and the desktop stay there. The phone keeps the conversation,
the mic, the speakers, and consent. Heavy work — local models on a company
server, Office edits over a large tree, MCP research tools, computer use,
browser steps, and Chrome page work through the Tanit Chat extension —
runs on the desk, not on the handset.

The same pairing works on the office Wi‑Fi and across a private Tailscale
network when you are away from the building.

> Available capabilities can vary by edition and organization policy.

For pairing, remote microphones and speakers, cameras, and Tailscale
addresses, see [Tanit on your network](./feature-network.md).

---

## Who it's for

- Someone who wants the assistant on the phone, and the GPU, disk, and
  desktop tools on an office PC or a company server.
- A team that already runs local models where the data may stay — and still
  needs to ask for work from a phone on the road.
- People who dictate, record meetings, or read long documents while away
  from the keyboard.
- Anyone who needs the computer's screen, a window, or a plugged-in
  microphone from the phone, without sending the phone's own screen or mic
  to the desk.
- People who need research agents and hundreds of extra tools — search
  across large document sets, images, Office files, recordings, and web
  services — without carrying that stack on the phone.
- People who keep pictures and project folders on the phone and want
  scheduled sync to another folder or to a computer share, without a live
  always-on mirror.

---

## What lives on the phone

Home opens these apps. Each one is its own place; Chat is not the only door.

| App | What it does |
|:----|:-------------|
| **Chat** | Talk to a cloud model on the phone, or to the paired computer's agent. Live voice, files in the turn, tools the host allows. Can generate a short video from a plain prompt, or animate a prior session still, when a video model is set. |
| **Voice** | One screen for a recording, a live translation, a spoken document, or a sound monitor. The library keeps each kind on its own pill. |
| **Images** | Generate, edit, and keep picture and clip sessions beside Chat. |
| **Video** | Cameras, screens, and recordings. Watch this phone or a paired computer, and record this phone's screen into a library of clips. Phone sound, the mic, an optional camera, a 9:16 frame, and a shake to pause or stop. A paired computer can supply the audio. |

The home sidebar opens **Scheduler** for reminders, agent tasks, and folder-sync jobs.

**Files** opens from the home header (and from Cloud home / Desktop folders
rows). It is the same browser Chat, Reader, Voice, and the recorder use when
they ask you to pick a file or folder. Places cover this phone, Tanit cloud,
CMS posts and pages, bookmarks, a paired computer's shares, and another
paired phone's shares. Folder sync and the system Documents provider are
part of that same stack — detail below.

Settings, sign-in, and the apps sheet sit under those tiles. Share or Open
with Tanit lands on a chooser that suggests Chat, Reader, Images, Video, or
the player — then opens that app with the file.

A cloud preset keeps the agent on the phone: office create and edit for
Word, Excel, and PowerPoint, pictures, memory, scheduling, Clock alarms,
library search across this phone and paired libraries, MCP clients you
configure in Settings, Tanit cloud files, and SSH. Local GGUF models, the
folder search index, shell commands, skills, and computer use are not on
the handset. Those stay on a paired computer (or a company host that runs
the same serve process) — including heavy MCP servers that sit next to
the data.

---

## Pair once, then turn access on

On the computer, start the agent with LAN and open a pairing ticket from
Settings, or pass `--pair` yourself. The QR is a one-time secret. The phone
checks the computer's certificate, stores its own token, and does not need
to scan again when only the address changes.

```sh
tanit-cli llm agent --serve --lan --pair
```

Confirming the code pairs the devices and grants nothing. The ticket can
name chat, files, tools, audio, or video. Those words are what you may turn
on afterwards. They are not already on.

A node without the chat agent serves the same folders, microphones, and
cameras:

```sh
tanit-cli node serve --lan
```

That process does not open a pairing window when it starts. Pair it from
Settings, or start it once with `node serve --pair`.

After the phone is paired, do these three things:

1. On the computer, **Settings → Devices**. This PC allows this device.
   Folder access is **Off**, **Read**, or **Write**. Audio, video, chat,
   and tools are their own switches. An on switch is filled, not gray.
2. On the phone, **Shared folders → Pair → Paired devices**. Choose **Read** or
   **Write**.
3. On that same phone screen, turn on at least one of this phone's
   networks. Read or Write with no network selected cannot be reached.

Each device edits only what it owns. The computer cannot raise what the
phone allows, and the phone cannot raise what the computer allows. Revoke
on either side drops that device's token. On the computer it also drops
the phone's folders from Places.

```sh
tanit-cli llm agent --lan-devices
tanit-cli node revoke <id>
```

Chat then has two homes. A **cloud** preset talks to the account. A
**desktop** preset talks to the agent: the computer's models, planner,
tool catalog, shared folders, and consent. Discovery still sees the paired
machine for screen and voice recording even when the chat preset is cloud.

Pairing stays on this installation. Cloud backup and a device transfer
leave the pair book, the listener key, and the installation id behind. A
restore or a new phone pairs again. An in-place app update keeps the pair.

Do not publish this server on the public internet. Being on the same Wi‑Fi
or the same tailnet is not a grant.

Detail: [Tanit on your network](./feature-network.md#pair-the-phone-once).

---

## Share Tanit Chat in a browser

**Settings → Share Tanit Chat** copies an address another device can open.
On the same Wi‑Fi, use the LAN address. Away from that network, use the
Tailscale address with Tailscale running on both devices.

A new browser starts with **Basic** chat for one hour on this phone's
networks. Chat spends this phone's Tanit account. Folders stay closed.
Phone tools and MCP stay off until you raise the share preset. If the
browser is waiting, allow Chat and a current network on that screen.
Trust the phone once if the browser warns about the certificate.

That guest page is this phone's chat. It is not the Tanit Chat Chrome
extension. The extension is a side panel on the Windows computer, beside
Chrome, and it talks to Tanit on that PC. See
[Tanit in Chrome](./feature-chrome.md).

---

## Away from the office: Tailscale

Multicast discovery stays on the local link. A phone on mobile data can
reach the computer through Tailscale and still see an empty Discover list
until a saved address answers.

Start the computer with Tailscale already up. The server prints every
address it accepts, including the `100.x` address, and the TLS port (HTTP
port plus one). On the phone, open Discover and enter:

- the MagicDNS name, `https://<computer>.<tailnet>.ts.net`, or
- `https://100.x.y.z:<tls-port>`.

A name that answers is saved. Later Discover tries saved addresses and
local Wi‑Fi together. The phone still checks the certificate against the
paired fingerprint.

If the computer only listens on localhost, Tailscale Serve can put a
normal certificate on the MagicDNS name. Leave Funnel off.

```sh
tailscale serve --bg http://127.0.0.1:8090
```

Full steps: [On another network](./feature-network.md#on-another-network).

---

## Heavy work stays on the desk

When the chat source is the paired computer, each turn runs there.

| Job | Where it runs |
|:----|:--------------|
| Model and planner | Computer (local GGUF, company OpenAI-compatible host, or the cloud route that machine is allowed to use) |
| Tools and consent | Computer; the phone shows steps and may approve |
| Shared folders | Both ways. Each side publishes its own folders and edits its own grant |
| Search index | Built and queried on the computer over the folders it indexes |
| MCP tools | Servers configured on that host (or discovered on the LAN); the phone asks, the desk calls |
| Computer use / browser | Desktop host tools — mouse, keys, screenshots, browser steps on that PC |
| Office documents | Same tools as desktop; files live in shared folders or in the turn selection |
| Live voice agent (LAN) | The phone mic and speaker stay on the phone. Steering a desktop voice agent is events, not a second recording of that mic |
| Desktop microphones and speakers | One mix on the computer, played or saved on the phone. Needs the computer's audio grant |

That is the point of pairing: the phone does not need a GPU or a company
disk. The office machine — or a server that already hosts local models for
the team — does the work. The phone brings the request, the selection, and
the answer.

---

## Shared folders, both ways

A paired computer opens nothing on the phone until you allow it under
**Shared folders → Pair → Paired devices**. A paired phone opens nothing on the
computer until you allow it under **Settings → Devices**.

On the phone, turn on the folders a computer may see: the app's own files,
pictures, or a folder you pick. While any folder is shared, the phone keeps
a small share service listening so paired devices can reach it. **Off**
hides them. **Read** lets the other device list and open them. **Write**
also lets it add, change, and delete inside those folders.

For each paired computer or phone you can pick **which** of your shared
folders that device may see — not always every share. Pick at least one
network — Wi‑Fi, a VPN or Tailscale, mobile data, or a cable. The warning
on that screen means the folder grant is on and no network is selected.

**Library search** on the same screen is separate from folder Read/Write.
**Off** keeps search quiet. **Titles** lets the paired computer use names
and excerpts from what you share. **Open** also lets it play recordings
and read transcripts that sit outside those shared folders. A shared
recording still does not share its transcript by itself.

Those folders show up in **Places** on the computer, labeled with the
phone. An unreachable phone keeps the names and marks them offline.
Opening one then fails until the phone answers. Revoking the phone removes
the names.

**Tanit Drive** on the Windows computer can also mount those shared phone
folders as a drive letter in File Explorer. **Settings → Devices** picks
the letter and **Connect**. Folder labels sit at the letter root
(`Downloads`, `DCIM`, `Pictures`). The phone letter is read-only. Tanit
home can take a second letter. The Store app does not install the
**WinFsp** driver; the computer needs that driver before a letter can
mount.

The other direction is unchanged. Folders you mark as shared on the
computer show up in the phone's **Files** Places sidebar, in Chat and
other pickers, and in the system Documents provider as Tanit. Paths
outside those folders stay on the computer.

Two phones pair with the same code. One shows it and the other scans it,
both under **Shared folders → Pair**. When the phone showing the code is on
more than one network, Wi‑Fi and a VPN or Tailscale included, switch the
address on that code. The same screen shows the link inside that code.
Paste it on the computer under **Settings → Devices**. **Discover** there
lists Tanit devices on the network; the link is what adds the phone.
A code from a computer connects chat on this phone to
that computer. Each phone decides what the other may
open, and on which of its networks. A grant on one phone does not extend
through the computer to a third device.

After that, the other phone's allowed folders appear under its device name
in **Files → Places**, the same way a computer's shares appear under
**Computer**.

The address of a phone folder is that phone's name, not its certificate
and not the display name you can edit later. Rotating the certificate
does not rename the folder.

---

## Files on the phone

Home **Files**, **Cloud home**, and **Desktop folders** open one browser.
Chat, Reader, Voice, Images, and Video use the same
browser when they ask you to pick a file or a folder.

### Places

The sidebar groups what you can open:

| Group | What is there |
|:------|:--------------|
| **Phone** | Internal storage, SD or USB volumes when present, and the usual public folders (Downloads, Pictures, DCIM, Movies, Music, Documents) |
| **Tanit** | This profile's workspace; when signed in, cloud **Home**, **Posts**, and **Pages** |
| **Bookmarks** | Pins you save from any place |
| **Computer** | Shared folders from the paired computer |
| **Peer phones** | Shared folders from another paired phone, under that phone's name |

Quick pills jump to Images, Vids, Music, and Docs on this phone (Android
may ask for media permission). Pull down to refresh the listing and the
Places list — including whether a peer mount is online.

Cloud Home and computer shares keep a short list cache and refresh in the
background, so a brief Wi‑Fi blip does not empty the folder.

SSH, FTP, and raw MTP addresses stay on the desktop file panel. On the
phone you reach remote trees through shared folders, Tanit cloud, or
another paired phone — not by typing those URLs into Files.

### Browse and open

List or grid. Sort by name, size, date, or type (folders first). Sort by
date groups the current folder into familiar ages (today, yesterday, and
so on). **Recents** is a phone-wide media view with the same age buckets;
back leaves Recents before it leaves the folder.

Search this folder by name. Options cover contents (including Office text
on the phone), match case, whole word, regex, and subfolders. On cloud
Home and desktop shares, search filters the names already loaded for that
place.

Open a file in the built-in viewers (pictures, audio, video, PDF, text,
Markdown, Office). Swipe left or right for the next sibling of the same
kind. From a viewer, **Files** jumps to the parent folder and highlights
the row. Posts open as galleries; pages open in the themed page viewer.

### Actions

On a row: open, **Add to Chat**, Reader, share, copy, move, rename,
delete, bookmark, and — on a folder — **Sync**. Copy and move navigate to
the destination, then **Put here**. Long-press enters multi-select;
delete runs from the bottom bar after confirm. Swipe a row to ask for
delete; confirm, and the row shows progress or an error in place.

Rename, move, and delete on a computer share work when that server allows
them. Copying *onto* a desktop share from Files is not ready yet; open or
stage a desktop file the other way as usual.

Pick mode (from Chat and the other apps): tap to select, double-tap a file
to finish, or use this folder when the caller wants a directory.

### Folder sync

On a folder, **Sync** picks another folder — on this phone, or a computer
share — and when to run.

| Direction | What it does |
|:----------|:-------------|
| **One way** | Copies newer files into the other folder. Original times stay. Nothing is deleted. |
| **Two-way** | A file that exists on only one side is copied to the other. The newer copy wins when both exist. Conflicting versions are kept. Nothing is deleted automatically. Two-way is for two folders on this phone; with a computer folder, use one-way for now. |

Run **now**, once in an hour, every evening, or on a schedule (once,
interval, daily, weekly, monthly). Saved jobs show under the home
**Scheduler**, with progress and **Run now**. This is scheduled copy, not
a live always-on mirror.

### Tanit cloud and CMS in Files

Signed in, **Home** is server storage you can list, open, copy, move,
rename, and delete from the phone. **Posts** are galleries; **Pages** are
site pages with an in-app preview. Publishing a file, post, or page into
Tanit still starts from Chat or Voice; Files is where you browse and
manage what is already there.

### Other apps — Documents provider

Android's system file picker lists **Tanit**. Roots are the paired
computer's shared folders and, when signed in, cloud **Home**. Other apps
can browse, open, create, save, and delete through that provider. A save
stages on the phone and uploads when the file is closed. Writes from this
provider to the desktop are capped at a modest size on the phone client;
large copies from the computer to the phone use the normal share path
instead. Thumbnails and search are not in the provider yet.

Desktop browsing and SSH/FTP/MTP: [Files](./feature-files.md).

---

## Office documents

On the phone alone, Chat can create and edit `.docx`, `.xlsx`, and `.pptx`
in the phone workspace. Reader opens Word, spreadsheets, slides, PDF, and
EPUB, and can speak them.

Paired with a computer, the same office tools run against files on that
machine when they sit in a shared folder or travel with the turn. Large
project trees, templates, and company document sets stay where they already
are. The phone is how you ask; the computer is where the package is
changed.

---

## Large sets of files — index and search

Semantic search and the folder index live on the computer that built them.
Index Markdown, Office, source, and other text beside the project; query
by meaning rather than filename. From a paired phone, chat that needs those
tools asks the desktop agent — the index does not move to the handset.

Browse shared mounts from **Files**, the composer, or the system file
picker. Opening a shared file downloads a working copy the phone can show.
Folder search on the phone is name-first in the open place; deep library
search over large trees stays on the desk. Desktop search and index
maintenance stay on that host.

See [Files](./feature-files.md) for indexing and search on the workstation.

---

## MCP — hundreds of extra tools

Built-in tools cover chat, files, office, pictures, and the desktop when
you are paired. **MCP** (Model Context Protocol) adds the rest: connect
approved servers and the agent can call their tools in the same turn —
often hundreds of specialized operations without shipping each one inside
the phone app.

On the phone, Settings → MCP servers lists saved rows, lets you type a
URL, **Probe** a handshake and tool list, and **Discover MCP** on the
local network (`_tanit-mcp._tcp`). Enable only what you need. The same
`mcp.json` idea as desktop: the agent looks up what a server offers, then
calls it under the usual consent rules.

When chat runs on a paired computer, that machine's MCP catalog is what
matters. Put the heavy servers next to the data — on the office PC or the
company host — and ask from the phone over Wi‑Fi or Tailscale.

| Kind of work | What MCP unlocks |
|:-------------|:-----------------|
| **Search large sets in seconds** | Folder indexes, source graphs, and other search servers over document trees that would not fit on the handset |
| **Popular formats** | Images, Office packages, audio recordings, Markdown, and code — through servers that already understand those files |
| **Web and research agents** | HTTP and research MCP servers that fetch, summarize, and cite external sources as tools in the same conversation |
| **Deep edits** | Extra Office or codebase tools (for example OfficeCLI or a source-graph server) beside Tanit's built-in office and file tools |

Research stays a conversation: ask on the phone, the agent picks MCP tools
(and built-in ones) on the host that owns the turn, and answers come back
with the steps visible. Policy still decides allow, deny, or ask — MCP is
not a bypass.

On the workstation, the same servers are shared with Chat, `tanit-cli mcp`,
and XBlox. See [Files](./feature-files.md#large-source-repositories) and
[Tanit AI](./feature-ai.md).

---

## Computer use from the phone

Computer use and browser automation are desktop host tools. With a paired
serve process and the `tools` (and, for the live picture, `video`) scope,
chat on the phone can ask the agent to look at the screen, click, type, or
drive an approved browser session on that PC.

Chrome on that computer is a separate door. The
[Tanit Chat extension](https://chromewebstore.google.com/detail/tanit-chat/hophhmifpnfjlknfgofjpbpgmahkhmhh)
opens a side panel beside the page, reads the live tab, and can navigate
or fill forms. The same desktop agent can use that Chrome tab when the
phone's chat source is the paired computer. Detail:
[Tanit in Chrome](./feature-chrome.md).

The phone remains the consent surface. The desktop remains the machine
being operated. Nothing here roots the phone or remote-controls another
person's device without that serve grant.

Watching a camera, a monitor, or one window uses the same serve process
(`video` scope). Saving that picture as a file records it on the computer.
The phone's Video app still records the phone. A desktop audio source
can replace the phone's sound in that clip; the computer's camera and screen
are a different stream. Detail below, and
[Video on the network](./feature-network.md#video-watch-it-or-record-it-on-the-computer).

---

## Video and screen recording

**Video** on Home is cameras, screens, and recordings. The list is the
library: open a clip, rename it, or remove it. **Record** and **Stop** sit
at the bottom. Choices live in the recording settings sheet. Android still
asks before the first capture.

### Sound

| Choice | What goes in the file |
|:-------|:----------------------|
| **App sound** | What this phone is playing. Some apps block it. |
| **Microphone** | Your voice and nearby sound. |
| **App sound + microphone** | Both, with a level for each. Playback from the built-in speaker can leak into the mic; headphones keep the mix clean. |

A paired computer source overrides that choice. Pick **Phone audio** in the
computer list to use the table above. The phone needs the `audio` scope.
The computer's microphones and what it is playing are mixed on the desk;
the phone writes them into the screen video.

### Camera

The camera is off until you enable it. It is drawn into the next recording.
Drag the preview to move it. Front and back are separate, and each lens
remembers its own mirror. The shape is a rounded square or a circle.

### Frame

**Original** keeps the captured screen. The resolution setting applies to
this format.

**9:16** encodes a vertical file: 1080 × 1920 when this phone's encoder
accepts it, otherwise 720 × 1280. The resolution setting does not change
that size.

| Layout | What you get |
|:-------|:-------------|
| **Fit** | The whole screen, with side margins. |
| **Fill** | The frame is full. The top and bottom of the screen are cropped. |
| **Creator** | The whole screen, with the camera placed on the 9:16 frame. |

A preview shows the frame before you record. Caption guides draw on that
preview only. They are not in the file.

Bit rate is a separate choice for either format.

### While it is recording

A shake cannot start a take. With **Stop**, a shake ends it. With **Pause**,
a shake pauses it and the next shake resumes it. **Off** ignores the
accelerometer.

Sensitivity is low, normal, or high. While Stop or Pause is selected, the
sheet shows a live level and the mark you have to cross. **Haptic** buzzes
when a shake is recognized, including on that sheet so you can try it
before a take. During a recording the same buzz fires, and the notification
can pause or stop the take as well.

**Countdown** shows a count after capture is allowed. The **floating
button** is optional: it draws over other apps so you can start or stop a
recording you already allowed. Android asks for Display over other apps.
Turning the button off does not stop a recording that is already going.
Tanit works without it.

---

## Voice

Voice is one screen. Four pills across the top pick the job: **Record**,
**Translate**, **Read**, and **Monitor**. **From** is the source and **To**
is where it goes. The library under the controls has the same split:
**Recording**, **Translate**, **Reader**, and **Monitor**. A clip stays on
the pill that made it.

### Record

Record on this phone, or from a paired computer. With the computer's audio
grant on, the microphone list is the phone, the computer's microphones, and
what the computer is playing. A starred device that has gone away leaves
that mix once the list has loaded.

**To Phone** plays a computer source on this phone and saves nothing.
**To Remote Audio** sends the phone microphone to one speaker on the
computer. Codec, rate, and Opus bitrate sit on that path. PCM leaves the
capture as it is. Opus is the choice for a poor link.

Transcribe on the phone (local whisper, or Tanit cloud). Realtime captions
sit on the take while it is open. Change voice, trim, a three-band EQ, and
publish stay on the recording. Search matches titles and the saved
transcript. Noise remover and volume leveling are recorder options, not the
chat agent. Speech uses a saved cloud server even when chat is pointed at
the paired computer, and it does not switch that preset.

### Translate

**From Mic** and **To Speech** is a live translation. Favourite languages
are a row of pills, and a tap switches the target while a translation is
already running. The microphone list is the same one Record and Monitor
use. Opus on a computer source is decoded to PCM before it is translated.

### Read

**From Document** or **From Text**, then **To Speech**, speaks a document,
a picture, or text you type. Background speaking can continue after you
leave. Finished readings sit on the **Reader** pill.

### Monitor

**From Mic** and **To Monitor** stays listening for a sound. Record, alarm,
hold, and notification are separate switches. Hold repeats the alarm until
Dismiss. A fault uses a lower cue. Talk back, off until you turn it on,
sends this phone's microphone to a speaker on the computer while the
monitor is armed.

**Transcript** writes what is heard into a pane on this screen. The pane
follows the latest line, and you can scroll back through the whole text.
Disarming does not clear it. A saved clip keeps the words that belonged to
it, and the player shows that transcript beside the audio.

### When the computer drops

If the computer microphone stream dies, or a computer speaker cannot be
opened, a red banner sits across the top of the Voice screen: the phone
cannot reach the computer. The phone keeps polling and opens the stream
again. A refused login stops. The banner goes away when the link is back.

### The player

Opening a take draws the waveform and the transcript under it. Trim,
volume, EQ, and skip silence are there when the file fits in the editor.
The transcript is also a markdown file beside the audio. The analyzer
stays off until its switch is on. Full screen keeps each view mode on
one line. On a tablet the plot fills the screen and the modes, readings,
and transport sit in a side column. Play, loop, and a speed menu sit
with the phone controls. Panning the waveform does not restart analysis.
A vertical drag on the waterfall moves through the history it has kept,
in live listening and in playback, and leaves the rest of the screen
free to scroll when that history cannot move. Dragging back to the newest
edge follows live again. A seek that jumps the audio clears that history.

### Voice agent

Live two-way talk with the assistant.

- **On the phone (cloud):** the realtime session runs with the phone mic and
  speaker. Tools the phone agent has can run during the call.
- **Paired desktop:** the live button still uses this phone's microphone
  and speaker. Selecting the computer as the chat server does not move
  that capture onto a desktop microphone. The phone can also start and
  steer the computer's own voice agent. That remote session is events:
  push-to-talk, stop, and cancel. It is not the listen stream above, and
  the phone mic is not posted to the computer as a second recording.

Dictation into the composer is separate: it fills text and does not send.
Hands-free wake sounds are a further mode; they keep listening local until
a trigger starts a normal voice turn.

Audio overview on the desk: [Tanit Audio](./feature-audio.md).
Remote listen and record: [Audio on the network](./feature-network.md#audio-listen-or-record-it-on-the-phone).

---

## Company models and private endpoints

A paired computer (or a dedicated company host) can run local models, point
at an approved internal OpenAI-compatible gateway, or mix local speech with
cloud reasoning — whatever that machine's presets and policy allow.

The phone does not install those GGUF builds. It selects the desktop chat
preset (or the server's advertised models) and sends the turn. Spending and
provider choice remain under the organization's desktop / GPO setup.

Same idea as sharing one capable PC over the LAN in
[Tanit AI](./feature-ai.md): seats talk to the host; the host keeps the
hardware and the policy.

---

## What stays on the phone vs the computer

| On the phone alone | With a paired computer |
|:-------------------|:-----------------------|
| Cloud chat, phone tools, office create/edit in the phone workspace | Chat runs on the computer's agent, models, tools, and shared folders |
| Voice on this phone: a take, a translation, a reading, or a sound monitor | The same jobs from a computer microphone, or sent to a computer speaker. A lost link shows on the Voice screen and is polled until it returns |
| Screen recording of the phone, with its sound, mic, and optional camera | The same clip can use the computer's mix instead of the phone's sound |
| Share Tanit Chat: a browser guest uses this phone's account for Basic chat | The same share still runs on the phone. Desktop Chat stays a separate pairing |
| — | Tanit Chat Chrome extension: side panel beside a page on that computer |
| **Files**: this phone, workspace, cloud Home / Posts / Pages, bookmarks; one-way or two-way folder sync between local folders; scheduled sync | Shared folders both ways in Places. Browse and open computer shares; one-way sync into a computer folder. Per-device folder picks and library search on the phone. Tanit Drive can mount the phone folders as a Windows letter |
| Reader and viewers for files on the phone | Open a shared desktop file, or a file the agent wrote inside a shared folder |
| Tanit in the system file picker for cloud Home (when signed in) | Same provider also lists the computer's shared folders |
| Live voice with this phone's mic and the cloud model | The live button still uses this phone's mic. A separate control steers the desktop voice agent |
| MCP clients you enable on the phone | Desktop MCP catalog — search, research, format-specific, and web tools next to the data |
| — | Search index, computer use, browser use, local models on that host |
| — | Watch or record a camera, monitor, or window on the computer |
| — | Another paired phone's shared folders under that phone's name in Places |

Pairing does not upload the phone's screen, microphone, or private files.
Folder access, library search, microphones, cameras, chat, and tools stay
off until you turn them on, on the device that owns them, over Wi‑Fi or
Tailscale. A restore or a new phone pairs again.

---

## Related

- [Tanit on your network](./feature-network.md) — pairing, Tailscale, remote audio and video
- [Tanit in Chrome](./feature-chrome.md) — side panel, page reading, forms, research
- [Tanit AI](./feature-ai.md) — models, presets, MCP, policy
- [Tanit Audio](./feature-audio.md) — record, STT/TTS, voice commands, realtime
- [Files](./feature-files.md) — desktop browse, SSH/FTP/MTP, index, semantic search, MCP beside large trees
- [Tanit Security](./feature-security.md) — consent and governance

