---
title: Tanit and pm-pics system and package map
slug: architecture-packages
description: How Tanit, pm-pics, LiteLLM and Zitadel work together, and which packages handle models, publishing, files and PostgreSQL storage.
tags: [tanit, architecture, packages, android]
category-id: [knowlede-base]
private: false
hidden: false
---

# Tanit and pm-pics system and package map

Tanit runs the agent and media tools on the user's device. In the hosted system, **Zitadel identifies the user**, **LiteLLM routes cloud model requests**, and **pm-pics serves the CMS, files and account wallet**. These are separate services: a cloud chat does not have to pass through the CMS, and publishing a page does not require a model call.

In the package maps, arrows point from **consumer to provider**. In the sequence diagrams, read from top to bottom: each arrow is a request, event or reply. Use [agent turn routing](#agent-turn-routing) to locate a tool execution. For credits, follow [pm-pics web checkout via Stripe](#stripe-credits) or [Google Play on Android](#google-play-credits) into the same wallet.

## System overview: sign in, run a model, publish

```mermaid
flowchart LR
    tanit["Tanit<br/>Desktop, CLI or Android"]
    web["pm-pics web app<br/>CMS editor and account UI"]
    idp["Zitadel<br/>OIDC identity and tokens"]
    api["pm-pics server<br/>CMS, VFS, billing and usage API"]
    gateway["LiteLLM proxy<br/>Model aliases, routing and spend"]
    tanit -->|sign in for cloud access| idp
    web -->|sign in| idp
    tanit -->|model request with Zitadel bearer| gateway
    gateway -->|inference| providers["Configured model and speech providers"]
    tanit -->|publish, manage files, read balance| api
    web -->|edit pages and view account| api
    api -->|fetch public keys to verify JWTs| idp
    api -->|management API for spend and budgets| gateway
    api -->|CMS records, purchases and spend snapshots| db[("pm-pics PostgreSQL")]
    api -->|VFS file contents| disk[("Mounted file storage")]
```

For a cloud turn, Tanit sends the prompt to LiteLLM. To show the resulting balance, pm-pics identifies the LiteLLM user by their Zitadel subject (`sub`) and associates it with the local profile. Its `ai-gateway-litellm` product reads gateway spend through the management API; `GET /api/usage/me` combines usage with purchased credits. The pm-pics server does not need to query LiteLLM's database for those spend reads.

## Package graph: from a Tanit feature to a pm-pics dependency

```mermaid
flowchart LR
    subgraph native["Tanit native packages"]
        agentpkg["llm.cpp / kbot<br/>Agent and model client"]
        cmspkg["PoolyPress client.cpp / pm-client-lib<br/>CMS client for CLI and agent tools"]
        imgpkg["image.cpp / pm-image-lib<br/>Image analysis"]
    end
    subgraph site["pm-pics web and server packages"]
        react["React web app"]
        shared["@polymech/shared<br/>Shared types and configuration"]
        routes["Node.js + @hono/zod-openapi<br/>HTTP routes and validated schemas"]
        auth["jose<br/>Verify signed tokens"]
        sql["pg<br/>SQL client for CMS and billing records"]
        jobs["pg-boss<br/>Persistent background jobs"]
        acl["@polymech/acl + LocalVFS<br/>Authorize paths and access mounted files"]
        sharpPkg["sharp<br/>Resize and process images"]
    end
    agentpkg -->|cloud inference| proxy["LiteLLM"]
    cmspkg -->|CMS requests over HTTP| routes
    react -->|web API| routes
    react --> shared
    routes --> shared
    routes -->|authentication| auth
    auth -->|signing keys| zit["Zitadel"]
    routes -->|serving and ecommerce products| sql
    routes -->|queued work| jobs
    sql --> pgdb[("PostgreSQL")]
    jobs --> pgdb
    routes -->|storage product| acl
    acl --> mounts[("Filesystem mounts")]
    routes -->|images product| sharpPkg
    sharpPkg --> vipsLib["libvips"]
    imgpkg --> vipsLib
```

PostgreSQL has two distinct consumers here: `pg` reads and writes application records; `pg-boss` persists job state. Uploaded file bytes follow the VFS mount path instead. Similarly, Tanit's native image package and the server's `sharp` package both use libvips, but they run in different processes.

## Desktop and CLI: media, search and files

The desktop app and `tanit-cli` share `pm-media`. Android assembles a separate native library and can compile selected files from a package without linking its desktop target.

```mermaid
flowchart LR
    app["Tanit desktop"] --> core["pm-media"]
    cli["tanit-cli"] --> core
    core --> image["image.cpp / pm-image-lib<br/>Thumbnail decode, quality and fingerprints"]
    core --> search["search.cpp / pm-search-lib<br/>File indexes and profile library search"]
    core --> audio["audio.cpp / pm-audio-lib<br/>Capture, playback, voice and sound triggers"]
    core --> video["video.cpp / pm-video-lib<br/>Camera capture, filters and streaming"]
    video -->|links when available| audio
    image -->|decodes with| vips["libvips"]
    image --> commons["commons.cpp / pm-commons-lib<br/>Paths, strings and shared host utilities"]
    search --> commons
    core --> commons
    cli -->|node commands when enabled| node["server.cpp / pm-server-lib<br/>Paired-peer listener and VFS routes"]
    node --> store["vfs.cpp / pm-vfs-lib<br/>Root-confined file store and path checks"]
    client["vfs.cpp / pm-vfs-client<br/>Routes URIs to local, SSH, FTP or archive backends"] --> store
    core -->|compiles transfer and sync sources from| ops["vfs.cpp / client/ops<br/>Copy, reconcile and queue transfers"]
    store -->|host build| commons
```

`server.cpp` serves requests against the file store; `vfs.cpp` owns the file operations. Neither is the CMS server. Likewise, `image.cpp` owns still-image analysis, not every image operation: resize and settings-dependent transforms remain in the host.

## Agent, documents and publishing

```mermaid
flowchart LR
    desktop["Desktop or CLI with agent enabled"] -->|compiles shared agent sources| agent["llm.cpp<br/>Agent turns, tool catalog and dispatch"]
    phone["Android pm_android_agent_stack"] -->|compiles Android subset| agent
    phone -->|links| kbot["llm.cpp / kbot<br/>Model provider client"]
    agent -->|library_search calls| search["search.cpp<br/>Scan recordings, readings and generated media"]
    agent -->|service tools use| cms["poolypress/packages/client.cpp / pm-client-lib<br/>CMS pages, files and publishing"]
    commands["tanit-cli service pages"] --> cms
    cms -->|HTTP| service["PoolyPress CMS server"]
    phone -->|links| docs["anydoc<br/>Extract document content for reading"]
    phone -->|Office tools enabled| office["office/cpp / pm-office-cpp<br/>Work with Office documents"]
    phone -->|local embeddings enabled| llama["llama / llama.cpp<br/>Run an embedding model on the device"]
    phone -->|automation enabled| xblox["xblox<br/>Execute block workflows"]
```

For example, `library_search` is defined by the agent package but implemented using the search package. It scans the profile of the host running the turn. A phone-local turn searches the phone; a paired LAN turn runs on the desktop and searches the desktop profile. This path does not list a VFS backend.

## Android: what the APK actually uses

```mermaid
flowchart TB
    ui["Kotlin / Jetpack Compose<br/>Screens, lifecycle and permissions"] -->|native calls| jni["pm_image_jni<br/>JNI entry points and callbacks"]
    ui -->|saved audio and video playback| media["AndroidX Media3"]
    ui -->|purchase sheet| play["Google Play BillingClient"]
    jni --> chat["pm_android_chat"]
    chat -->|phone-local agent| agent["pm_android_agent_stack<br/>Shared agent, tools and provider client"]
    chat -->|paired LAN chat over TLS| lan["Desktop agent server"]
    chat --> settings["pm_android_settings<br/>Profile I/O and Keystore hooks"]
    jni --> core["pm_core<br/>Resize via libvips and selected commons.cpp sources"]
    jni --> node["tanit_node_phone"]
    node -->|compiles selected sources| files["server.cpp + vfs.cpp<br/>Peer listener, file backends and transfers"]
    chat -->|links| audio["audio.cpp / pm-audio-lib<br/>PCM capture, playback and sound trigger"]
    audio -->|live noise removal| ort["ONNX Runtime / GTCRN"]
    jni -->|provides device implementation| mini["miniaudio"]
```

The APK links portable audio but leaves Android media sessions and microphone permission in Kotlin. It includes local Whisper transcription; cloud transcription uses the phone's `CloudSpeech` client, not the C++ speech clients from `audio.cpp`. Play purchases likewise stay between BillingClient and the account server, outside JNI.

## Agent turn routing

The phone shows the conversation in all three cases. What changes is whether it sends the desktop **the whole turn** or **one tool call**.

```mermaid
sequenceDiagram
    participant UI as Phone chat UI
    participant A as Phone agent
    participant L as LiteLLM
    participant D as Desktop agent server
    participant M as Desktop MCP server
    alt Phone-local cloud chat
        UI->>A: Start turn
        A->>L: Request model response
        L-->>A: Request library_search
        A->>A: Search phone profile for where=here
        A->>L: Continue turn with tool result
        L-->>A: Reply
        A-->>UI: Show reply
    else Paired LAN chat
        UI->>D: POST /v1/chat/completions over paired TLS
        Note over D: Desktop owns model selection and tool execution
        opt Desktop policy requests streamed consent
            D-->>UI: tanit.consent with reqId
            UI->>D: POST /v1/chat/consent with decision and same reqId
        end
        D->>D: Run permitted tools against desktop resources
        D-->>UI: Stream turn result
    else Phone-local turn using a desktop MCP tool
        UI->>A: Start turn
        A->>M: tools/call on configured /mcp endpoint
        M->>M: Execute requested tool on desktop
        M-->>A: Tool result
        A->>L: Continue phone-owned turn with result
        L-->>A: Reply
        A-->>UI: Show reply
    end
```

`library_search(where=here)` means the profile of the process executing the tool, not the device displaying the answer. A phone-local tool that needs user consent asks on the phone. For LAN chat, the phone relays the decision to the waiting desktop turn; denial does not authorize execution. An MCP result returns to the calling agent, not to the LAN chat consent endpoint. See the [agent server API](../api/llm_server.md) and [desktop MCP server](../cli/mcp-server.md).

## Stripe credits

A signed-in customer buys a credit pack in the pm-pics web cart. The checkout uses a Stripe **PaymentIntent**. Stripe confirms the payment; pm-pics records the order in PostgreSQL. There is no separate Stripe wallet: Tanit reads the same account balance for web and Android purchases.

```mermaid
sequenceDiagram
    participant W as pm-pics web checkout
    participant S as pm-pics ecommerce API
    participant DB as PostgreSQL
    participant P as Stripe
    participant T as Tanit
    W->>S: POST /api/stripe/create-payment-intent with cart items
    S->>DB: Create or reuse pending order with credit-pack line items
    S->>P: Create PaymentIntent with transaction reference
    S->>DB: Link order to PaymentIntent ID
    S-->>W: Return client secret and transaction ID
    W->>P: Confirm payment with Stripe.js
    P->>S: POST signed event to /api/stripe/webhook
    S->>S: Verify Stripe signature
    alt payment_intent.succeeded
        S->>DB: Mark matching order completed, attach receipt details if available
    else payment_intent.payment_failed
        S->>DB: Mark matching order failed
    end
    T->>S: GET /api/usage/me for the same account
    S->>DB: Sum eligible completed line items and read recorded spend
    S-->>T: Purchased credits, spend and remaining balance
```

**What counts:** the wallet sums `line price × quantity` for completed transactions belonging to the account. The line must link to a product page and match the configured credit class and feature (such as `litellm-credits`) on the item or page. Two packs priced at 5 therefore add 10 credits; tax and unrelated cart items do not add credits. A Stripe receipt alone is not enough: a pending, failed or unmatched order contributes nothing.

**What differs from Play:** the Stripe success webhook updates the transaction but does **not** call the LiteLLM cap update used by Play. A Stripe purchase can therefore appear in `/api/usage/me` before the gateway allows more model calls. If the purchase is missing from the wallet, check the matched transaction and its credit line; if the wallet is right but the gateway still refuses a call, compare the user's LiteLLM `max_budget` with their purchased LiteLLM credits. pm-pics provides `server/scripts/sync-litellm-credit-defaults.ts` for that separate reconciliation.

## Google Play credits

For a real consumable pack, three values matter: **purchased credits** in PostgreSQL, the **budget cap** enforced by LiteLLM, and the **remaining balance** reported by pm-pics. They are not updated by the same operation.

```mermaid
sequenceDiagram
    participant T as Tanit Android
    participant P as Google Play
    participant S as pm-pics
    participant DB as PostgreSQL
    participant L as LiteLLM
    T->>P: Open purchase sheet for credit pack
    P-->>T: Purchase update with token
    T->>S: POST /api/billing/play/verify with product ID and token
    S->>P: Verify package, product and purchase token
    P-->>S: Purchase state and account binding
    alt Payment pending
        S->>DB: Record pending purchase
        S-->>T: Pending, no credit grant
    else New paid pack for this account
        S->>DB: Record completed transaction at catalog price and mark granted
        S->>P: Consume pack
        S->>DB: Mark consumed, read purchased credit total and Zitadel subject
        S->>L: Attempt to set user budget cap to total purchased credits
        S-->>T: Verified purchase
    end
    Note over S,L: Separate spend sync, not part of purchase verification
    opt When spend sync runs
        S->>L: Read historical spend for this subject
        S->>DB: Save spend snapshot
    end
    T->>S: GET /api/usage/me
    S->>DB: Read completed credits, spend snapshot and Places usage
    S-->>T: Purchased, spent, remaining and spend freshness
```

Opening the Play sheet grants nothing. A repeated verification of an already consumed token returns the existing result without adding credits. Sandbox purchases are excluded by default.

If a purchase appears in the wallet but a model call is refused, check the **cap update** first: a missing Zitadel subject or failed gateway update leaves the purchase intact. If the purchase total is right but the displayed spend looks old, check **`lastSyncedAt`** instead. `/api/usage/me` reads the saved LiteLLM snapshot, not live spend, and marks it stale after six hours.

## Reading the build configuration

- **pm-pics:** The repository's `package.json`, `shared/package.json` and `server/package.json` identify the web, shared and server dependencies. `infrastructure/tanit/server/config/products.json` selects the products for the Tanit site. `server/src/commons/zitadel.ts` implements token verification; `server/docs/litellm.md` and `server/docs/billing-api.md` describe the gateway and wallet boundary.

- **Desktop and CLI:** `CMakePresets.json` selects features; the root `CMakeLists.txt` and each package's `CMakeLists.txt` define the targets and links. For example, `release-viewer` keeps node commands and audio enabled but disables the LLM command and MCP server.
- **Android:** `android-chat` in `CMakePresets.json` describes feature intent, not the APK link graph. Although that preset lists `PM_ANDROID_LINK_AGENT=OFF`, `android/tanit/app/build.gradle` passes `ON` to the NDK. Follow `android/tanit/app/src/main/cpp/CMakeLists.txt` for JNI, audio and the phone node, and `cmake/android-agent.cmake` for the agent's package and source selection.
- **Shared source lists:** `packages/llm.cpp/cmake/host-sources.cmake` selects agent sources by host; `packages/server.cpp/cmake/sources.cmake` does the same for the node. Those lists explain reuse that a static-library link diagram alone would miss.

For network endpoints and how the running applications connect, see the [architecture overview](architecture.md).
