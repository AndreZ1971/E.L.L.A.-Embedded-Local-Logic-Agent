# When does E.L.L.A. connect to the internet?

Version 1.7.9 (10 December 2026).

**No telemetry. No tracking. No forced cloud.**
E.L.L.A. sends no usage data, no error reports and no analytics to us or to third parties.

Connections exist only for features you use or switch on – and for the license check (on activation and then, as a rule, at most every 30 days; more often after a machine change or a revocation).

---

## Overview of all connections

### License check

| Connection        | Destination    | What is sent                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Can it be switched off?                                                                                                                                                                                                                                                                  |
| ----------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **License check** | License server | On activation: license key, a hardware fingerprint (truncated SHA-256 value, primarily of the Windows machine ID MachineGuid; only if that cannot be read: of computer name, processor name, operating system platform and MAC addresses), the number of the method used and the program version. On later checks and on release: the stored, signed license token (after a machine change and when older activations are converted, the activation data again) | In offline mode: yes — the server is never asked then (activating and releasing are blocked). Otherwise: on activation and then, as a rule, at most every 30 days (more often after a machine change or a revocation); if the server is unreachable afterwards, the license stays active |

### German voice output

| Connection   | Destination       | What is sent                  | Can it be switched off?                                                           |
| ------------ | ----------------- | ----------------------------- | --------------------------------------------------------------------------------- |
| **Edge TTS** | Microsoft servers | the text E.L.L.A. reads aloud | Yes: switch off voice output, or use offline mode – then the Windows voice speaks |

English, French and Spanish are spoken by a local voice (Kokoro) without a connection. In offline mode E.L.L.A. speaks German with the voice built into Windows; nothing is sent then.

### One-time downloads

| What                                                                      | From                                   | Size approx.             | When                                                                                               |
| ------------------------------------------------------------------------- | -------------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------- |
| Language model (default: `llama3.1:8b`)                                   | Ollama registry (`registry.ollama.ai`) | 5 GB, depending on model | after choosing the model on the first start                                                        |
| Local voice Kokoro (EN/FR/ES)                                             | Hugging Face (`huggingface.co`)        | 80 MB                    | on the first start                                                                                 |
| Model for local speech recognition (`onnx-community/whisper-medium-ONNX`) | Hugging Face (`huggingface.co`)        | 0.9 GB                   | on the first voice input; if voice input is switched on, already at start. With a progress display |

Since v1.7.1 the **memory model** `nomic-embed-text` is included in the installer and is taken over without a connection on the first start. Only if it is missing anyway does E.L.L.A. download it once from the Ollama registry (`registry.ollama.ai`, 0.3 GB) into her own Ollama.

Without internet the very first local voice input does not work, because its model is still missing; a failed download is retried on the next recording. The model is stored in the data folder (`…\ELLA\whisper-cache`).

The model for gesture control and the wake word models are included in the installer; no connection is needed for them.

### Only at your request

| Feature                                                               | Destination               | What is sent                                                | In offline mode |
| --------------------------------------------------------------------- | ------------------------- | ----------------------------------------------------------- | --------------- |
| Web search                                                            | DuckDuckGo                | the search term                                             | blocked         |
| Weather                                                               | Open-Meteo                | place or coordinates                                        | blocked         |
| Location                                                              | ip-api.com                | your internet address (IP), unencrypted – only after asking | blocked         |
| Fetching or describing a web page                                     | the address named         | the page request                                            | blocked         |
| Opening an internet address in a browser (“open file” with a browser) | the address named         | the page request                                            | blocked         |
| Browser control (if switched on)                                      | the pages you have opened | what a browser sends while browsing                         | blocked         |
| Gmail and Google Calendar (if connected)                              | Google                    | the respective request                                      | blocked         |

### Plugins (only enabled ones)

A plugin queries exactly the address you approved on the approval page and sends only the values named there. E.L.L.A. can create a plugin but can never enable it herself. In offline mode only plugins for devices in the home network work; in homework mode none do.

### Updates (only at the push of a button)

| When                               | Destination | What is sent                                                        |
| ---------------------------------- | ----------- | ------------------------------------------------------------------- |
| “Check now” under “About E.L.L.A.” | GitHub      | a query for the latest version – no data about you or your computer |
| “Download”                         | GitHub      | the request for the update files                                    |

E.L.L.A. never checks by herself. In offline mode nothing is checked or downloaded. The version from the Microsoft Store is updated through the Store.

### Cloud providers (only with your own key and your consent)

Since 1.7.9 E.L.L.A. can talk to three cloud providers, each with your own key. Local (Ollama) remains the default; the cloud is your deliberate decision. Under **Settings → LLM** you choose the provider and the model per provider.

| Provider             | Destination             | Note                                                             |
| -------------------- | ----------------------- | ---------------------------------------------------------------- |
| OpenAI               | `api.openai.com`        |                                                                  |
| Claude (Anthropic)   | `api.anthropic.com`     | the provider's own interface, key sent in the header `x-api-key` |
| Hetzner AI Inference | `inference.hetzner.com` | OpenAI-compatible interface                                      |

The mode under **Settings → LLM** decides when a cloud provider is used. The choice of mode and provider takes effect immediately, without saving; key fields are saved with “Save”.

- **Auto (local first — cloud only if Ollama is not running)** (default): local first, the cloud only as a fallback – and only if a key is stored for the chosen provider and you have consented
- **Cloud** (internally: cloud first): answers come from the chosen cloud provider, whichever it is
- **Local (Ollama)**: local only, a cloud provider is never used

What goes where:

| When                                                                      | What is sent                                                                                                                          | Destination                                                                                                              |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Chat (mode “Cloud”, or as a fallback with “Auto”)                         | your message with the history and what E.L.L.A. draws on for it: matching memories, documents she has read, pages read in the browser | the chosen provider                                                                                                      |
| Image analysis                                                            | the image or screenshot                                                                                                               | the chosen provider                                                                                                      |
| Speech recognition (only with the mode “Cloud” or if the local one fails) | the audio recording                                                                                                                   | **OpenAI only**, and only if OpenAI is the chosen provider; with Claude and Hetzner speech recognition stays local       |
| Web search through OpenAI                                                 | the search term                                                                                                                       | **OpenAI only**, and only if OpenAI is the chosen provider; with Claude and Hetzner only DuckDuckGo (also as a fallback) |
| The “Multi-Agents” page                                                   | the agents' requests (runs through the chosen cloud provider)                                                                         | the chosen provider                                                                                                      |
| Loading the model list, checking a model                                  | a query with your key                                                                                                                 | the chosen provider                                                                                                      |

**Never to the cloud:** The embeddings for memory and documents are always computed by the local model `nomic-embed-text`, with every provider.

Without a stored key and without your explicit consent nothing goes to a provider. Consent applies per provider. If you already had an OpenAI key stored before 1.7.9, you count as having consented for OpenAI, once. The emergency switch leaves consents and keys in place. Keys are shown masked in the settings and never appear in logs.

Every request to a cloud provider is counted and shown in the dashboard and in the “Cloud requests” panel, broken down by provider; older counts are treated as OpenAI. You give consent in a tile in the LLM tab. If it is missing with the mode “Cloud”, E.L.L.A. answers locally and shows a fixed notice in the chat.

**On errors:** If a provider reports an error (for example too many requests, a usage limit reached, or an outage), E.L.L.A. shows a fixed message and answers with the local model in the same turn. The provider is then paused briefly. E.L.L.A. does not show the provider's own response texts.

**Translating and summarising:** With the mode **Cloud** the text goes straight to the chosen cloud provider. With **Auto** the local model works first; if that fails and a key is stored (and consent given), the text goes to the cloud provider. With **Local (Ollama)** never. If the local model is locked because of a model deviation, there is no way out through the cloud.

**Homework mode:** There is no connection to any cloud provider – no chat, no memory evaluation, no image analysis, no web search through OpenAI, no text services, no chess, no multi-agents, no model list, no speech recognition through OpenAI. If the mode is **Cloud**, the local speech recognition model may then be downloaded from Hugging Face for the first time (not in offline mode). After the mode has ended, history and memories from it may go to the cloud provider with later requests.

**Memorising:** **Auto** also stays local first when memorising. Your sentence goes to a cloud provider for evaluation only if “Cloud” is chosen or the reply itself came from the cloud. Recognised passwords, access keys, account and card numbers and e-mail addresses are redacted before that (pattern matching, no guarantee). The chat itself is not redacted by this.

**With the history or the memories** the following can additionally go to the cloud provider: the hint about the form of the answer from text and voice, saved curiosity answers, and a reflection report shown in the conversation. The mood notes (“Colour memories”) do not go to a cloud provider. The weekly report and milestones are produced without a language model; the “Multi-Agents” page does not receive the reflection report.

**Webcam:** If a photo is to be described, it may go to the chosen cloud provider depending on the setting; the confirmation card before the capture says so.

All of E.L.L.A.'s safeguards (tool not offered, surveillance, automation, foreign content, provenance, Directive) run before anything is sent and apply to every provider alike.

---

## What offline mode blocks

The switch under **Settings → Tools → Offline Mode** blocks:

- web search, weather, location and fetching web pages
- all requests to cloud providers (OpenAI, Claude, Hetzner)
- browser control
- opening an internet address (`http://`, `https://`) with a browser through “open file” – E.L.L.A. still opens local files; from 1.7.9, with a program only common document, image, audio and video files whose content does not look like a list or a network reference
- Gmail and Google Calendar (including connecting a Google account)
- plugins for services on the internet
- the update check and the update download
- the German Microsoft voice – the Windows voice speaks instead
- the license check with the server – the server is never asked, an already active license stays active

Features in your own network (devices on the network, connections) and plugins for devices in the home network remain available.

**From 1.7.9 also blocked:**

- commands (`run_command`)
- keystrokes and clicks (`send_keys`, `click_at`, `click_element`, `drag_drop`)
- launching programs with extra arguments (`launch_app` with arguments)
- “open file” for file types that point to the network
- playlists and media files with network references (the content is checked before it is handed to the player)

In 1.7.8 these paths were not blocked.

**Disconnecting Google:** In offline mode no network call is made, so the access is not revoked at Google. The interface points this out.

**Limits (as of 1.7.9):**

- Outlook still synchronizes through its own server.
- Programs can be launched without extra arguments; a browser then loads its start page.
- Office, PDF and media files can contain network references of their own. “Open file” without a program does not check documents and images.
- A file can be swapped between the check and the launch.
- A media file in which list text only appears after the media data counts as media.
- The check also reads OneDrive placeholders and network drives under the music locations.
- A whole library with more than 2000 files, more than four folder levels or more than 2 seconds of checking is blocked; an album or track works.
- The file types skipped in folders assume the VLC default `ignore-filetypes`.

---

## Summary

E.L.L.A. works locally at its core. Connections to the outside exist only for:

1. the license check (on activation and then, as a rule, at most every 30 days; more often after a machine change or a revocation)
2. German voice output (Microsoft), except in offline mode
3. online features you use (web search, weather, location, web pages, browser, email)
4. plugins you approved
5. cloud providers (OpenAI, Claude, Hetzner) with your own key and your consent
6. updates at the push of a button
7. one-time downloads of the models
