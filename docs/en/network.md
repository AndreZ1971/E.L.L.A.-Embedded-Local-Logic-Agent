# When does E.L.L.A. connect to the internet?

Version 1.7.8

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

### OpenAI (only with your own key)

| When                                                                          | What is sent                                                                                                                          |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Chat (setting “OpenAI”, or as a fallback with “Auto”)                         | your message with the history and what E.L.L.A. draws on for it: matching memories, documents she has read, pages read in the browser |
| Image analysis                                                                | the image or screenshot                                                                                                               |
| Speech recognition (only with the setting “OpenAI” or if the local one fails) | the audio recording                                                                                                                   |
| Web search as a fallback                                                      | the search term                                                                                                                       |
| The “Multi-Agents” page                                                       | the agents' requests (runs only through OpenAI)                                                                                       |
| Loading the model list, checking a model                                      | a query with your key                                                                                                                 |

Every request to OpenAI is counted and shown in the dashboard and in the “Cloud requests” panel. The setting under **Settings → LLM** decides when OpenAI is used:

- **Auto** (default): local first, OpenAI only as a fallback – and only if a key is stored
- **OpenAI**: answers come from OpenAI
- **Ollama (local)**: local only, OpenAI is never used

Without a stored key there is no connection to OpenAI.

**Translating and summarising:** With the setting **OpenAI** the text goes straight to OpenAI. With **Auto** the local model works first; if that fails and a key is stored, the text goes to OpenAI. With **Ollama (local)** never. If the local model is locked because of a model deviation, there is no way out through OpenAI.

**Homework mode:** There is no connection to OpenAI with any provider – no chat, no memory evaluation, no image analysis, no web search through OpenAI, no text services, no chess, no multi-agents, no model list, no speech recognition through OpenAI. If the provider is set to **OpenAI**, the local speech recognition model may then be downloaded from Hugging Face for the first time (not in offline mode). After the mode has ended, history and memories from it may go to OpenAI with later requests.

**Memorising:** **Auto** also stays local first when memorising. Your sentence goes to OpenAI for evaluation only if OpenAI is the chosen provider or the reply itself came from OpenAI. Recognised passwords, access keys, account and card numbers and e-mail addresses are redacted before that (pattern matching, no guarantee). The chat itself is not redacted by this.

**With the history or the memories** the following can additionally go to OpenAI: the hint about the form of the answer from text and voice, saved curiosity answers, and a reflection report shown in the conversation. The mood notes (“Colour memories”) do not go to OpenAI. The weekly report and milestones are produced without a language model; the “Multi-Agents” page does not receive the reflection report.

**Webcam:** If a photo is to be described, it may go to OpenAI depending on the setting; the confirmation card before the capture says so.

---

## What offline mode blocks

The switch under **Settings → Tools → Offline Mode** blocks:

- web search, weather, location and fetching web pages
- all requests to OpenAI
- browser control
- opening an internet address (`http://`, `https://`) with a browser through “open file” – E.L.L.A. still opens local files, also with a program
- Gmail and Google Calendar (including connecting a Google account)
- plugins for services on the internet
- the update check and the update download
- the German Microsoft voice – the Windows voice speaks instead
- the license check with the server – the server is never asked, an already active license stays active

Features in your own network (devices on the network, connections) and plugins for devices in the home network remain available.

**Not blocked** are commands through the `run_command` tool (off by default). Read from the source code, not reproduced: programs started with freely chosen arguments as well as keystrokes and clicks (all off by default), music playlists with internet streams, local files that load content themselves, and links you click can also reach an internet address.

---

## Summary

E.L.L.A. works locally at its core. Connections to the outside exist only for:

1. the license check (on activation and then, as a rule, at most every 30 days; more often after a machine change or a revocation)
2. German voice output (Microsoft), except in offline mode
3. online features you use (web search, weather, location, web pages, browser, email)
4. plugins you approved
5. OpenAI with your own key
6. updates at the push of a button
7. one-time downloads of the models
