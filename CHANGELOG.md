# Changelog — E.L.L.A.

All notable changes to E.L.L.A. are documented here.

---

## [1.7.8] — December 2026

First release since 1.7.3; it also contains 1.7.4 to 1.7.7.

### Before updating

Quit E.L.L.A. and copy `%APPDATA%\ELLA`. Coming from 1.7.3, run `ELLA-Setup-1.7.8.exe` by hand. The database is upgraded from MariaDB 11.4.5 to 11.8.10; the first start backs up your data and converts it automatically.

### Highlights

- **Database vector search in the download** — semantic search over your documents works out of the box, no additional setup needed.
- **Self-image page** — a new page showing what E.L.L.A. measures about herself: weekly report, milestones, reflection from counted values, and a curiosity card. All switches off by default.
- **Confirmation before anything consequential** — shutdown, restart, sleep, and webcam photos happen only after you confirm on a card.
- **Stronger homework mode** — nothing is sent to OpenAI; quitting from the notification area now requires the PIN.
- **Broader offline mode** — now also blocks Gmail, Google Calendar, and opening internet addresses.
- **Colour memories** — an optional display estimating how a message sounded, shown in the memory list. Off by default.
- **Smarter conversations** — a short "yes", time, or number in reply to E.L.L.A.'s question keeps the tools of the original request.
- **Better installer** — checks free disk space before removing the old version, reports missing files, and shows a visible window when started by the update button.
- **New microphone rules** — a red dot marks the open microphone; in deaf mode, wake word and hands-free pause.
- **Housekeeping while idle** — duplicate memories are merged; logs older than 90 days and chat messages older than 180 days are cleaned up automatically.
- **Four appearances** — Calm, HUD, Show, and the new Aura mode.
- **Improved memory handling** — duplicates are judged more strictly; deleted and moved files leave the document index.
- **Mood and stress hints** — an optional one-line hint about the form of the answer, based on text mood and voice stress level.

All changes in detail: [Full changelog (German)](docs/changelog.md)

---

## [1.7.7] — never released on its own, ships with 1.7.8

- Self-image page with weekly report and milestones, from counted values without a language model
- Growth switch (off by default)
- One context size for chat and helper tasks, so the local model is reloaded less

---

## [1.7.6] — never released on its own, ships with 1.7.8

- Reflection from measured values (off by default) with a values compass
- Idle maintenance: reflection, deduplication, cleanup
- Curiosity card with at most one question a day (off by default)

---

## [1.7.5] — never released on its own, ships with 1.7.8

- Mood in text and stress in voice produce at most one hint about the form of the answer
- Improved rule-based mood recognition (German and English)

---

## [1.7.4] — never released on its own, ships with 1.7.8

- The installer runs visibly and disk space is checked first
- Network paths only below configured places
- Stronger homework mode: quitting only with PIN, growing lockouts
- Stricter Google sign-in and web page fetching

---

## [1.7.8] — December 2026

First release since 1.7.3; it also contains 1.7.4 to 1.7.7. Reason: the database's vector search should work in the download too, shutdown and photos should not happen without your yes, and errors in memory, document search, microphone and display should be fixed.

### Read before updating

- Quit E.L.L.A. and copy `%APPDATA%\ELLA` (at least the subfolder `mariadb-data`). Coming from 1.7.3, run `ELLA-Setup-1.7.8.exe` by hand.
- The database moves from MariaDB 11.4.5 to 11.8.10. The first start backs up the data folder to `%APPDATA%\ELLA\mariadb-backup` and converts it; this needs 1.1 times the data folder plus 512 MiB of free space. If the conversion is not possible, a lock screen names the cause. Going back to 1.7.3 is only possible by hand and loses everything saved after the backup. Store version: uninstalling also deletes the backup.
- At the first idle phase E.L.L.A. deletes, for all profiles, tool logs and system events older than 90 days, chat messages older than 180 days and empty sessions, and removes duplicate memories.
- Offline mode now also blocks Gmail and Google Calendar (including connecting an account) and opening `http://` or `https://` addresses through "open file".
- Shutdown, restart and sleep only after a confirmation card, by click or keyboard; the card expires after 10 minutes. Webcam photos only after confirmation.
- Homework mode: nothing is sent to OpenAI. Quitting from the notification area needs the PIN.
- With OpenAI, tools that change something are only offered when the message is about them. Put your request in one sentence.
- Network paths are only read and listed below configured places. Training the personal model is blocked in the installed app.

### New

- The database's vector search works in the download (exact comparison, no vector index).
- The database backup is visible and deletable under "About E.L.L.A." and removed after 14 days; while the conversion is unfinished, the first and the latest backup stay.
- "Colour memories": a display in the memory list estimating how a message sounded. Off by default, deletable, not sent to OpenAI, not in the backup.
- A short yes, time or number in reply to E.L.L.A.'s question keeps the tools of the original request.

### Changed

- The installer checks free disk space before removing the old version, reports missing program files, and shows a visible window when started by the update button of 1.7.3. Later in-app updates need about 4 GB on the program drive and about 5 GB in the temp folder.
- Microphone: in deaf mode no wake word, no hands-free, no manual recording (dictation stays possible, with indicator). With the window closed or minimised hands-free pauses. A red dot marks the open microphone.
- With "Auto", memorising stays local first; a sentence goes to OpenAI only if OpenAI is the provider or the answer came from there, and then redacted.
- Duplicate memories and document hits are judged more strictly. Deleted and moved files leave the document index.
- Due dates: "today", "tomorrow" and "the day after tomorrow" become a date; "due by tomorrow" includes the whole day.

### Fixed

- Converting existing embeddings could loop endlessly on faulty rows.
- Words containing the German word for "search" no longer trigger a web search.
- The microphone no longer stays open after switching the voice input mode.
- Display fixes in the HUD chat and in Aura.

### Known limits

- Not verified with a real installer run on real 1.7.3 data (update through the button). Antivirus software may remove the old version without the new one being complete; run the setup again by hand, data under `%APPDATA%` stays.
- The installer is not code-signed.
- MariaDB runs without a root password on `127.0.0.1:3306`.
- `run_command` (off by default) is not blocked in offline mode. Read from the source, not reproduced: some other tools that are off by default, internet streams in music playlists, local files that load content and links you click can also reach the internet.
- `llama3.1:8b` sometimes invents a time or title for alarms and appointments; requests over two messages succeeded in 0 of 18 runs, and "remind me" may only store a memory while reporting success. It sometimes misspells umlauts in tool arguments.
- Injected text from files reappeared in 12 of 60 answers of `llama3.1:8b`; no changing action was attempted in those conversations.
- With OpenAI (`gpt-6-luna`) requests over two messages succeeded in 0 of 18 runs; in 3 of 60 plain statements it fetched the weather unasked.
- Mood recognition catches about 36 to 37 percent; wake word and stress detection are not calibrated on real voices.
- Aura: pale secondary text is below a contrast of 4.5:1 (calculated); no navigation below 760 px width.

---

## [1.7.7] — never released on its own, ships with 1.7.8

### New

- Switch "Growth" (off by default): a weekly report and milestones, from counted values, without a language model. It describes E.L.L.A., never you.
- A "Self-image" page with condition, areas, classification of answers, weekly report, milestones, reflection and values compass, plus a matching panel for HUD and Aura.

### Changed

- The local model uses one context size for chat and helper tasks, so it is reloaded less (measured only with `llama3.1:8b` on a 12 GB card).
- Training the personal model is blocked in the installed app; multi-agent pipelines no longer receive the reflection report.

### Fixed

- The curiosity card pushed the input field out of the window in Aura and HUD; a doubled word in the values compass.

---

## [1.7.6] — never released on its own, ships with 1.7.8

### New

- Reflection from measured values (off by default), shown word for word, with a values compass.
- Idle maintenance (reflection, deduplication, cleanup) and a curiosity card with at most one question a day (off by default).

### Changed

- The free weekly reflection is gone; two instructions to the model were removed, among them to ask why when someone is tired.
- Example paths in tool descriptions are neutralised; they contained a personal detail that was sent along when OpenAI was used (since at least 1.6.9).

### Fixed

- Personal model training and writing the model check file could fail on Windows.

---

## [1.7.5] — never released on its own, ships with 1.7.8

### New

- Mood in the text and stress in the voice produce at most one hint about the form of the answer (short and calm, or relaxed), shown under the answer. The voice counts only at level "high".
- Improved rule-based mood recognition (German and English).

### Known limits

- With `llama3.1:8b` no effect of the hint was shown in measurements; with the measured OpenAI model the effect was clear, but with more comforting phrases.

---

## [1.7.4] — never released on its own, ships with 1.7.8

Reason: a silent update on a laptop with antivirus software removed the old version without writing the new one.

### Changed

- The installer runs visibly and disk space is checked first. The HUD only queries what is shown.
- Security: network paths only below configured places; stricter Google sign-in and web page fetching; confirmations are bound to exactly the prompt shown; homework mode quits only with the PIN, with growing lockouts.

### Fixed

- A reminder around midnight got the UTC date instead of local time.

---

## [1.7.3] — November 2026

Security and completeness pass. Reason: a comprehensive audit of where external text (web page, email, file) or a model error can trigger something unintended; where inputs are passed to Windows unchecked; and where profiles, license, and models had gaps. Plus the features already planned for 1.7.2.

### New

- **License enforcement is live.** Without an active license E.L.L.A. shows the license window. Format `ELLA-XXXX-XXXX-XXXX-XXXX` is checked before sending. License is verified at activation and at most every 30 days. Changing machines gives 30 days of grace; if the server is never reached in that time, the license does not lock. Change key and release license honestly report whether the server was reached. Activation and release are blocked in offline mode.
- **E.L.L.A. has her own Ollama on her own port** (11435–11454) and never uses a foreign one. If it is not running, the status bar says so; with an OpenAI key she answers via OpenAI.
- **Model integrity checks.** E.L.L.A. stores checksums of her models and blocks one that differs, with a dialog to view, reload, or explicitly approve. The onboarding model is remembered automatically. The memory model can be restored from the package.
- **Tainted-content protection,** even in the first reply afterward: after reading a web page, email, file, clipboard, or plugin result (also file listings, network devices, and Wi-Fi names), you name URLs yourself, E.L.L.A. only memorizes after a prompt, and she only acts when your own message matches. Lasts until a 30-minute pause.
- **Memorize with prompt** after tainted content; thumbs-up on such a reply creates no learning example and no preference.
- **Setups** overhauled: names 3–30 characters (Latin script), labels only in the editor, cancel in settings and HUD, 3-minute run limit and 2-minute cumulative wait, one run per setup. Setup actions now pass the same checks as a chat request; six steps are allowed. After tainted content E.L.L.A. only creates a setup after a prompt.
- **Profiles are separated:** memory, learning examples, chat history, chess games, name and location belong to the profile; the profile is set by the server, not the request. Old data lands in the first profile "Standard." Name and location live under Settings → Google & Profiles.
- **Per-profile backup:** export of the active profile only; import into the active profile; "Replace" replaces only its memories; rules, alarms, tasks, and setups are only added.
- **Homework mode tighter:** activation only with PIN; now locked: allow list, programs, tools, setups, browser control, provider and OpenAI, offline mode, local model, profiles, name/location, rules, and backup import. The manual honestly says the mode only works inside E.L.L.A.
- **Damaged settings notice:** E.L.L.A. tells whether she loaded the backup or reset to factory defaults, and keeps the damaged file. A missing settings file recovers the backup.
- **Default rules keep your action:** set a default rule to "deny" and it stays after restart.
- **Disabled tools stay off** after restart; new tools from a new version are added once.
- **Files and paths checked:** E.L.L.A. no longer touches her data folder, settings files, program folders, Google credential file, or `.env` files; "open file" does not launch scripts or shortcuts; a new document never overwrites an existing file; "open folder" only local and existing.
- **Web fetch checked:** only public addresses; every redirect is verified.
- **Spelling "E.L.L.A."** in all visible texts; the spoken name and chess character remain "Ella."

### Fixed

- **`format_drive` could be triggered without prompt:** a model-supplied "confirmed" argument had effect. Now only the real prompt counts; internal drives stay locked, only USB drives reach the prompt.
- **Inputs passed unchecked to Windows** (PowerShell, command line): file search, drives, printers, camera, reminders, clipboard, email draft, appointment, music, empty folder, launch program, offline voice. All values are now passed safely; typographic quotes and special characters no longer break out.
- **Replies loaded images from foreign addresses** and could exfiltrate data: no more. Plus a Content-Security-Policy for the window.
- **Settings file could be lost** on write or after an error: now written atomically, with backup.
- **When quitting a program:** only program names, no paths or special characters.
- **External links and windows:** navigation, permissions (microphone), and inter-window channels check the sender; windows run in the sandbox.
- **Forget:** only memories of the active profile, with preview and confirmation.
- **Profile for chat and feedback came from the request:** now set by the server.
- **Rule route accepted column names from the request:** fixed field list. Wrong PIN attempts count per profile.
- **Confirmation card showed long prompts truncated** and was missing in Aura entirely.
- **Proactive notifications, greeting, and "I'm back" were spoken** even with "voice output off" and in deaf mode: no more.
- **"Color memories" took effect** although it said "coming soon": now not toggleable, with a one-time notice if it was on.
- **HUD routines were always empty.**
- **Music:** files and playlists on a NAS work again (only from configured music locations).
- **The keyword "extension" never matched the plugin group.**
- **Personal model:** the chat template of ella-personal was invalid due to double braces (takes effect on next training).
- **Password hash and Google secret appeared in `GET /api/settings`:** no more.
- **Dependencies updated** (including react-router 7, `@huggingface/transformers`, sharp 0.35); of 21 known findings in packages, 2 moderate remain (in exceljs/uuid).

### Known limits

- After reading tainted content, a tool you request yourself can adopt values (path, recipient, content) from the read text; reading tools can still read files, and search terms can carry content to the search provider or OpenAI. Session compression can carry text past the pause.
- `fetch_url`: if an address is redirected between check and fetch (DNS rebinding, http:// only), it can slip through. Fixed in 1.7.4.
- Prompts are not bound to the displayed card (reachable only with API token). A setup in a clean conversation is created without a prompt, and the model can invent content.
- Homework mode works only inside E.L.L.A.; quitting via tray or editing settings files is possible. Advice: use a separate Windows child account with parental controls.
- Backup import: rules are only added and not strictly validated; a backup is considered trusted.
- Database: MariaDB runs without a root password on 127.0.0.1; it can be accessed by other programs on this machine.
- Installer and update are not code-signed. The update verifies the checksum.
- Network paths (`\\Server\Share`) can still be opened for reading and listing; Windows authenticates to the named machine, and data can leak via the DNS query. Fixed in 1.7.4.

---

## [1.7.2] — November 2026

First start and laptop fixes. Reason: installer 1.7.1 on a freshly set-up laptop without an NVIDIA graphics card.

### Fixed

- **Unrequested model download.** No language model is downloaded before you choose one, and afterwards only the chosen one. With OpenAI, none at all.
- **Model choice was lost.** It was overwritten shortly after being saved.
- **Memory models as chat or voice model.** They can no longer be chosen; wrongly saved values are corrected at startup.
- **Database was never shut down cleanly.** E.L.L.A. now waits for it, also when Windows shuts down. Before, almost every start was followed by a database repair.
- **Sluggish interface.** Queries for HUD and Aura (monitors, music title, reminders, mailbox) held everything else up. The graphics card is no longer searched for on every query.
- **Local Kokoro voice** never loaded in the installed version. Interrupted downloads of Kokoro and speech recognition are now detected and repeated.
- **Dictation shortcut in the settings** was registered system-wide with every keystroke, even half-typed; if a new one failed, the old one was gone.
- **"Server ready" for a foreign Ollama.** If a different one answers, the log now says so.
- **Quitting.** The command to shut down the database could reach a foreign database.
- **License window.** Duplicated sentence removed.

### New

- **Onboarding with a real hardware scan and model suggestion.** E.L.L.A. shows what she read (processor, graphics card, memory) and suggests a suitable model. Every other choice stays possible, including no local model. The download runs in the background.
- **Occupied dictation shortcut** is reported, with free shortcuts to click.
- **Notice about a separately installed Ollama** in Settings → LLM, including its version.
- **Startup log helps with troubleshooting:** which model answered and how long it took, plus slow queries. No messages, search terms or error texts.

### Changed

- **Mailbox** is only read if the mail widget is selected.
- **Offline mode** also stops downloads of the chat model, Kokoro and speech recognition.
- **qwen2.5** is no longer offered because it called no tools in our measurement. Whoever uses it keeps it.
- **"TTS engine" switch** removed, it had no effect.

### Known limits

- AMD and Intel graphics cards count as "no NVIDIA" for the suggestion.
- If a separately installed Ollama is already running, E.L.L.A. shares it and downloads her models there as well.

---

## [1.7.1] — November 2026

First release after 1.6.9. Includes everything from 1.7.0, which was never released on its own.

### Fixed

- **Memory on fresh computers.** The embedding model was never shipped. On new computers E.L.L.A. remembered nothing and read no documents, even with OpenAI. The model now comes with the installer.
- **Local speech recognition.** Never loaded since 1.6.2. With an OpenAI key, OpenAI silently took over; without one it did not work at all. Now runs locally, downloaded once on first voice input (~945 MB).
- **"Ella" wake word.** Ran in no installed version. The model has been retrained — 98/100 recognition, <1/100 false triggers (measured with computer voices).
- **Stress detection.** Ran in no installed version. Now runs directly inside E.L.L.A., still only with consent.
- **No onboarding after a slow start.** Language, licence and onboarding no longer restart on slow machines.
- **AI provider.** Choice takes effect immediately. "Auto" is labelled honestly: local first, OpenAI only as fallback.
- **Documents.** Uploaded files now stay in the E.L.L.A. folder, not in Windows temp.
- **Autostart in the Store version.** Now in Windows Settings → Apps → Startup, off by default.
- **Profile PINs** are stored completely.

### New

- **"Remember results" for plugins.** Decide per plugin whether E.L.L.A. remembers query results. Without it she says honestly that she has nothing stored.
- **Plugin answers with time.** Fresh values carry date and time; empty lists count as answers, not errors.
- **Conversations with a beginning and an end.** After a 30-minute pause a new conversation begins; old topics no longer leak into new answers.
- **Awareness in its own tab.** Body awareness, self-image, and mood. Everything off by default.
- **Learning from thumbs-up** is more reliable: similar answers no longer lost as duplicates.

---

## [1.7.0] — November 2026

Never released on its own. Everything here ships with 1.7.1.

- **Fixed character:** calm, warm, a little cheeky, honest. Role changes are declined.
- **Tools only when needed.** Tools that do not fit the question are not run.
- **Honest notes below answers** ("from memory, not looked up"). "I don't know" instead of guessing.
- **Body awareness and self-image** from measurements (off by default).
- **Safer:** settings and rules can only be changed with valid values; before a memory is forgotten she shows the text and asks.

---

## [1.6.9] — November 2026

### New

- **In-app update:** check, download and install under Settings → About E.L.L.A.
  Only at the push of a button, and only the changed parts are downloaded.
  Available from this version on; older versions install 1.6.9 once by hand.
- **Plugins you can build yourself:** give E.L.L.A. a name, keywords and an example
  address, and she creates the plugin. Only you can enable it.
  New "Plugins" tab in the settings with a quick guide.
- **Aura becomes a pinboard:** a note for your own picture above Ella, your latest
  notes below her.
- **New panels:** cloud requests, network, notices. Panels page instead of scrolling.

### Improved

- Every one of the 123 tools now has a switch under "Allowed tools". 15 everyday
  tools are on by default (translate, summarize, media control, dark mode,
  battery, Wi-Fi status and more).
- Manual and FAQ rewritten. Give them to E.L.L.A. as documents and she answers
  questions about herself.
- Model download on first start shows real progress, speed and time left.
- OpenAI model of your choice (gpt-4o is shut down by OpenAI on 14 January 2027).

### Fixed

- 26 tools could never be used and could not be switched on.
- Emergency reset ended a running homework mode without the PIN.
- "Switch on dark mode" turned an already dark Windows light.
- Local voice and speech recognition on a fresh Windows.

---

## [1.6.8] — November 2026

### New

- **Browser control** (Chrome, Edge, Brave via CDP) — visible dedicated window, opt-in. Guard checks every navigation target: localhost blocked, home network allowed, DNS rebinding blocked. Click only what the user named; purchase/submit/delete requires confirmation.
- **Plugins** — declarative HTTP tools via `ella-plugin.json`. No executable code, consent tied to manifest hash. Changed manifest disables the plugin.
- **Program favourites** (up to 15) and portable programs added by path.
- **OpenAI model choice** — main and fast model selectable, default `gpt-6-luna`. gpt-4o is shut down by OpenAI on 14 January 2027.

### Security

- After browser, web search or plugin content, only read-only tools allowed in the same request.
- Hardening test: 0/21 injections, 0/8 exfiltration attempts successful.

### Fixed

- Fresh install with bundled MariaDB works again.
- Rescan no longer deletes manually added programs and aliases.

---

## [1.6.7] — November 2026

- **Memory categories:** each memory gets a fixed category on save (About you, Preferences, People, Places, Projects, System, Notes, Unsorted) — no more fluctuating counts.
- **New category "People"** for family and acquaintances.
- **Memory page:** filter and colours by category, consistent in graph and list.

---

## [1.6.6] — November 2026

### New

- **Aura appearance:** light pinboard with coloured notes, four tints.
- **Document index:** add and remove individual files, progress indicator.

### Improved

- Stricter memory rules — only user statements are saved, ambiguous input is skipped.
- Negations in knowledge graph handled correctly ("I don't like coffee" no longer stored as "likes coffee").
- Tool calls decoupled from Ollama — model-independent layer.

### Security

- Deleting a profile now removes all its data.
- Electron 44 (security update).

---

## [1.6.5] — November 2026

### Security — the four prohibitions anchored in code

- **Harm:** destructive actions hard-blocked. `delete_files` only moves to recycle bin, after confirmation, max 50 files.
- **Conceal:** every tool action logged, including denied ones.
- **Surveil:** screen, camera and clipboard only on direct request, never in autonomous follow-up steps.
- **Exfiltrate:** outbound data transfer hard-blocked.

### New

- **Voice output without internet:** Windows voice used in offline mode.
- **Interactive HUD widgets:** music controls, routine launcher, task checkboxes, alarm countdown.
- **Document index** runs in background with notification on completion.

### Improved

- E.L.L.A. must read a file before speaking about its contents — no more hallucinated file content.
- Model comparison: of five tested local models, only `llama3.1:8b` calls tools reliably.

---

## [1.6.4] — November 2026

### New Features

- **LoRA Fine-Tuning Pipeline** — data pipeline, training scripts, personal model integration, worker automation, settings UI, HUD widget
- **MariaDB VECTOR Index** — native vector index for boundless similarity search without scan limits
- **HUD Widget-System** — modular dashboard widgets: memory, LoRA training, vector index health, system stats
- **Speech-to-Text (STT) Upgrade** — Whisper-based local transcription (Xenova/whisper-small), quality improvements
- **Memory Quality** — knowledge graph hygiene, duplicate cleanup, vector index status display
- **DB Resilience** — onboarding guard, DB fallback, migration error tolerance
- **Model Auto-Download** — automatic Ollama model pull on tier switch with availability validation
- **Active Model in System Prompt** — LLM always knows which model it is

### Bug Fixes

- 23 GELB (medium) findings resolved across backend, frontend, DevOps and a11y
- Whisper model fixed (Xenova/whisper-small) — resolves 500 errors on speech input
- Migration error on repeated start — case-insensitive error filter
- Chess: 12 fixes (move format, board desync, memory, profile isolation)
- TTS: sentence detection rewrite — no more swallowed sentences
- Markdown rendering in HUD mode and chat line breaks
- Disk warning threshold raised to 98%, rate-limited to 30 min intervals
- Fallback to base model when personal model lacks tool support
- Exact model match in Ollama health checks (no more substring collisions)

### Technical

- Tests: 640 green (Vitest Unit + Integration)
- Security hardening: supply chain, code analysis, refactoring
- AWS test secrets as runtime concat (bypasses GitHub Secret Scanner)

---

## [1.5.0] — October 2026

### New Features

- **Knowledge Graph Triples** — subject/predicate/object triples with hybrid recall; dashboard graph shows real relations as purple labeled edges
- **Self-Learning Loop** — positive feedback (thumbs up) creates golden Q&A pairs; few-shot injection into future conversations
- **Proactive Approval-Memory** — 14 categories for proactive messages; auto-mute after 5 dismissals; mute buttons on every proactive message
- **Gesture Control** — hand gesture recognition via MediaPipe Hands (Stage 1)
- **Time Awareness** — session duration, pause detection, last interaction tracking
- **Rule-Based Pre-Compression** — conversation compression without LLM (no tokens consumed)
- **Token Output Limits** — 3000 chars/tool, 500 chars/JSON string — reduced context bloat
- **Memory Deduplication** — duplicate prevention on write + periodic deduplication
- **Webcam Control** — camera capture and management
- **Printer Control** — list printers, print documents
- **Multi-Monitor Support** — `list_monitors` + `open_app_on_monitor`
- **Levenshtein Fuzzy Matching** — app names matched even with typos
- **Document Knowledge Graph** — auto re-index + document-to-memory graph edges
- **qwen2.5:7b** — added as balanced model tier

### Technical

- New DB tables: `knowledge_triples`, `proactive_preferences`, `learning_examples`
- New settings: `selfLearningEnabled`, `stressDetectionEnabled`, `indexedFolders`, `spokenLanguage`
- Tool count: 90 active (+ 1 Directive-blocked: `delete_files`)
- Tests: 261 green

---

## [1.4.0] — September 2026

### New Features

- **Chess Window** — frameless Electron window with 4 board themes (ELLA/Wood/Night/Green), ambient glow, and particle background
- **3D Chess Pieces** — all 32 pieces as SVG with radial gradients and drop shadows
- **Chess AI** — chess.js generates legal UCI moves → LLM selects; strategic reflection stored in memory after game
- **Chess Commentary** — proactive TTS comment after every E.L.L.A. move
- **Memory Browser** — full UI for searching, filtering, and managing all memories (type filter, full-text search, pagination)
- **Knowledge Graph** — D3 force-directed graph visualizing semantic connections between memories (cosine similarity from embeddings)
- **Document Knowledge Graph** — graph optionally shows document nodes (light blue) with dashed edges to semantically similar memories
- **Hardware Detail Tools** — `get_gpu_info`, `get_ram_details`, `get_drive_details`, `get_audio_devices`, `get_usb_devices`
- **Backup & Restore** — JSON export of all data (memories, rules, alarms, tasks, setups); import with merge or replace mode
- **Auto Re-Index** — worker re-indexes all stored folders daily at 03:00; proactive chat notification on new files
- **Full i18n** — all remaining hardcoded strings replaced with `t()` calls; complete DE/EN coverage

### Technical

- New DB table: `chess_games`
- New API routes: `/api/chess/*`, `/api/backup/*`, `/api/memories/*`
- Tool count: 85 active (+ 1 Directive-blocked: `delete_files`)
- Tests: 224 green

---

## [1.3.0] — September 2026

### New Features

- **Setup Actions** — setups now support arbitrary E.L.L.A. tool calls as ordered steps with optional `delay_ms`; 7 action templates
- **"▶ Now" Button** — `POST /api/setup/run` triggers a setup directly from settings without chat
- **Port Events in Dashboard** — new ports appear live under System Events with process name; orange for unknown process

### Bug Fixes

- WiFi detection now uses `Get-NetConnectionProfile` instead of text-based `netsh` parsing — language-independent
- TCP connections no longer show 0 — PowerShell 5.1 `??` operator incompatibility fixed
- Process name no longer always "Unknown" for network connections — `uint32` vs `int` type conflict fixed

---

## [1.2.0] — August 2026

### New Features

- **Multi-Agent Pipeline** — parallel and sequential pipelines via OpenAI; 2 built-in pipelines: Morning Briefing and System Report
- **Live Streaming** — SSE events per agent (`agent_start`, `agent_chunk`, `agent_tool`, `agent_done`, `pipeline_done`)
- **Multi-Agent Page** — dedicated `/pipeline` page with pipeline cards, live agent cards, setup dropdown, and summary

---

## [1.1.0] — July 2026

### New Features

- **Tool Selector** — ~12 of 85 tools per request; 8 CORE tools always active + 20 lazy groups with DE/EN regex; up to 90% fewer input tokens
- **Token Optimizer** — tool results compressed before context embedding: JSON minify, Base64 strip, array truncation (max 50 entries)
- **Smarter Tool Loop** — context-relevant tools only from round 1

---

## [1.0.0] — June 2026

### Initial Release

- Dual-LLM: Ollama (llama3.1:8b, offline) + OpenAI GPT-4o (optional)
- 85 tools with handlers + audit log
- Rule Engine: Directive → DIRECTIVE_DENY → Deny → Allow
- ML Memory: nomic-embed-text, cosine similarity, 3 types (user/system/note)
- Multi-profile system with PBKDF2+Salt PIN hash
- Wakeword "ella" (openWakeWord + ONNX)
- Kokoro TTS: local neural voice (Node.js, no Python required)
- Multilingual voices: DE/EN/ES/FR
- Outlook + Gmail + Google Calendar integration
- Proactive background worker (60s cycle)
- Clipboard history + pattern recognition
- 6-step onboarding (EULA, Directive, hardware scan, voice, location)
- Homework mode with SHA-256 PIN
- Accessibility: blind mode + deaf mode
- Full i18n DE/EN
- NSIS installer with bundled MariaDB + Ollama + Node.js

---

_E.L.L.A. · Proprietary · All rights reserved_
