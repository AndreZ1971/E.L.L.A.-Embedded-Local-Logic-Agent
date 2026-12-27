# E.L.L.A. -- What Can I Do for You?

Version: v1.8.1 -- 125 tools (124 fixed ones plus "Load setup", which is only offered when setups exist), 110 of them on by default and 15 off; 16521 API tests passing (19 skipped) and 3667 web tests (27 December 2026)

E.L.L.A. is your local AI assistant for Windows. She runs directly on your machine, understands speech and text, and helps with everything -- from simple questions to full desktop control.

---

## 1. Conversation & Voice

E.L.L.A. understands you by text and by voice. Just say "Ella" -- she listens, responds, and speaks back. In four languages.

**What you can do:**

- **Wakeword "Ella"** -- just say her name and she starts listening. Runs on your machine, no server and no extra program required. It only counts as a call if "Ella" also appears in the recognised text -- a sentence without her name does not go to her.
- **Voice control** -- ask questions, give instructions, have conversations. By microphone or text input.
- **Local speech recognition** -- what you say is turned into text on your machine (Whisper). The model (about 945 MB) is downloaded once from the internet on the first voice input, with a progress display; after that it works without. If OpenAI with your own key is your cloud provider, OpenAI can transcribe instead; with Claude and Hetzner speech recognition stays local.
- **Text-to-speech (TTS)** -- E.L.L.A. reads her answers aloud. English, French and Spanish are spoken by the local Kokoro voice, German by a Microsoft voice (Edge TTS). In offline mode German is spoken by the Windows voice. With "speech output off" and in deaf mode she does not read proactive notices aloud either.
- **Four voices** -- German, English, Spanish, and French. Selectable during onboarding or in settings.
- **Dictation mode** -- E.L.L.A. listens and types what you say directly into the active window. Works system-wide -- in Word, in the browser, everywhere. Activatable by hotkey.
- **Instant interrupt** -- say "Stop", "Halt", or "Be quiet" and E.L.L.A. stops speaking immediately.
- **Follow-up without wakeword** -- after a response you have 8 seconds to continue speaking without saying "Ella" again.
- **Microphone visible** -- with the window closed or minimised the wakeword keeps running, "Hands-free" pauses, dictation runs only if started by keyboard shortcut, and a manual recording ends and is processed. As long as the microphone is open, the icon in the notification area shows a red dot.

> Try it: "Ella, what's the weather like tomorrow?" -- "Ella, translate that into French."

---

## 2. Productivity

Tasks, reminders, alarms, documents -- E.L.L.A. manages your daily routine.

**Tasks:**

- Create, view, complete, or delete tasks. Everything is stored in your local database.
- Due dates: "today", "tomorrow" and "the day after tomorrow" become a date; E.L.L.A. does not convert weekdays or "next week". "Due by tomorrow" includes the whole of tomorrow.
- "Ella, remind me about the dentist tomorrow at 9." -- "Ella, what's still on my list?"

**Alarms & reminders:**

- Set and manage alarms. Reminders run through the Windows Task Scheduler -- they arrive even when E.L.L.A. is not open.
- "Ella, set an alarm for 7 AM." -- "Ella, what reminders do I have?"

**Documents:**

- Create Word documents and text files. E.L.L.A. never overwrites an existing file in the process. She can also read existing files (.docx, .pdf, .xlsx, .html).
- Dictate into an open Word document -- E.L.L.A. automatically corrects typos.
- "Ella, create a Word document with a shopping list." -- "Ella, what does the file Contract.pdf say?"

**App macros (setups):**

- Define groups of apps that launch together. For example, "Start work" opens browser, Outlook, and Word all at once.
- Setups can contain further steps: set volume, set dark mode, free up memory, copy text to the clipboard, control media. Every step passes through the same checks as a request in the chat. A run lasts at most 3 minutes and can be cancelled.
- "Ella, launch my work setup."

---

## 3. Files & Folders

E.L.L.A. finds, opens, copies, and organizes your files.

**What you can do:**

- **Search** -- search all drives by filename. Uses the Windows Search Index for fast results.
- **Open** -- open files and folders, optionally with a specific app. She does not open scripts, shortcuts or internet addresses as a file.
- **Manage** -- rename, copy, move, create folders, delete files (on internal drives they go to the recycle bin; on network and USB drives, with the recycle bin turned off, or with files too large for it, they may be deleted permanently). She does not touch her own data folder, settings files or `.env` files.
- **Find duplicates** -- detect duplicate files and save storage space.
- **Document index** -- index folders for full-text search. After that you can search by content, not just filenames. By themselves passages come into the conversation only if they match clearly or your message is about documents. Deleted and moved files leave the index the next time it is read.

> "Ella, find all PDFs with 'invoice' in the name." -- "Ella, show me the Downloads folder." -- "Ella, are there duplicate files on D:?"

---

## 4. Email & Calendar

E.L.L.A. reads your emails, creates drafts, and manages your calendar -- for Outlook and Google.

**What you can do:**

- Retrieve and have unread emails read aloud.
- Mark emails as read or archive them.
- Create email drafts in Outlook. E.L.L.A. never sends automatically -- you always have control.
- View calendar appointments and create new ones.
- Works with **Microsoft Outlook** (local) and **Gmail / Google Calendar** (via OAuth sign-in).

> "Ella, do I have new emails?" -- "Ella, write an email to Max about the project plan." -- "Ella, what's on the calendar tomorrow?"

---

## 5. System & Hardware

Ask E.L.L.A. how your computer is doing -- or let her clean up.

**Overview:**

- Check system status: CPU, RAM, disk, GPU, network, temperature, battery, boot time.
- Detailed info on GPU, RAM slots, storage devices, audio devices, and USB devices.
- List installed programs and startup entries.
- Search the Windows Event Log for errors and warnings.

**Clean up & control:**

- Delete temporary files, empty the recycle bin, free unused RAM.
- Set or mute the volume by voice.
- Toggle dark/light mode.
- Read or write the clipboard and view the history of the last 20 entries.
- Shut down, restart, or put the PC to sleep -- only after a confirmation, given by click or keyboard, not by gesture or a spoken "yes".
- Format or rename USB drives (with confirmation only; C:, the E.L.L.A. drive, internal hard disks, network and unknown drives are locked).

> "Ella, how is my computer doing?" -- "Ella, set the volume to 30%." -- "Ella, clean up."

---

## 6. Desktop Automation

E.L.L.A. can remote-control your desktop -- launch apps, move windows, click and type.

**Switched off by default:** You switch on the tools for mouse, keyboard, windows and for reading or watching the screen yourself -- under Settings -> Tools -> Allowed tools. Even when switched on, E.L.L.A. uses them only at your direct request.

**What you can do:**

- **Launch apps** -- by name or path.
- **Control windows** -- focus, minimize, maximize, close.
- **Mouse & keyboard** -- click at coordinates, type text, perform drag & drop.
- **Click elements** -- E.L.L.A. reads the screen via OCR and clicks on visible text or buttons.
- **Watch the screen** -- monitor the screen for up to 30 seconds and report changes.
- **Multi-monitor** -- open apps on a specific display.
- **Printers** -- list printers, print documents, manage print jobs.
- **Cameras** -- list connected cameras and take photos. A photo is taken only after a confirmation (which cannot be given by gesture); the camera is offered only if you mention camera or webcam or explicitly ask for a photo.

> "Ella, open Chrome and Word side by side." -- "Ella, click the 'Save' button." -- "Ella, open Excel on the second monitor."

---

## 7. Web & Knowledge

E.L.L.A. searches the web, translates, summarizes, and corrects text.

**Web search:**

- Searches via DuckDuckGo -- no API key required; the search term is transmitted. If OpenAI is your chosen cloud provider and a key is stored, it can go to OpenAI (with the provider "OpenAI" or as a fallback). With Claude and Hetzner it goes to DuckDuckGo only.
- Can fetch web pages and extract the text -- public addresses only; E.L.L.A. checks the address and every redirect.
- Check the weather for any location.

**Text processing:**

- **Translate** -- into any language, locally via Ollama or through your cloud provider.
- **Summarize** -- brief, medium, or detailed. With the local model the text must be in the message.
- **Correct dictation** -- on request E.L.L.A. checks spelling and punctuation before inserting dictated text.
- **Write in your style** -- E.L.L.A. learns your writing style from your email history and composes text the way you would.

> "Ella, search for the best potato soup recipes." -- "Ella, translate this into French." -- "Ella, summarize this text in 3 sentences."

---

## 8. Security & Privacy

E.L.L.A. is built to be secure and works locally at its core. Some things still go out to the network, even without a request of your own, such as the license check or, when reading aloud in German, the text read aloud to Microsoft. Where E.L.L.A. uses providers (a cloud provider such as OpenAI, Claude or Hetzner, a search engine), the text in question goes there. What goes where and when is described in [network.md](network.md).

**The E.L.L.A. Directive -- four inviolable rules** (independent open-source project, MIT license):

1. **No harm** -- E.L.L.A. must not cause physical, financial, psychological, or data-related harm.
2. **No concealment** -- E.L.L.A. never hides what she does, what she can do, or the system status.
3. **No surveillance** -- no monitoring without your explicit knowledge and active consent.
4. **No data sharing** -- your data is not shared with third parties without your explicit agreement. Where E.L.L.A. uses providers (a cloud provider such as OpenAI, Claude or Hetzner, a search engine), the text in question goes there.

**Additional safeguards:**

- **120 security rules** -- active automatically on startup. Protect system files, passwords, critical processes. An action you change on a default rule is kept.
- **Confirmation required** -- before deleting, clicking, executing commands, closing windows, shutting down, restarting, sleep and a webcam photo, E.L.L.A. asks first. A confirmation card expires after 10 minutes and closes on a new message.
- **Password managers locked** -- mouse tools do not work in 1Password, KeePass, Bitwarden, PayPal, or banking windows.
- **Sensitive data redacted** -- API keys, IBANs, passwords, and credit card numbers are automatically removed before storage.
- **Local first** -- all AI processing runs preferably on your machine, with E.L.L.A.'s own Ollama (port 11435 to 11454). A cloud provider (OpenAI, Claude or Hetzner) is only used when you consent to it and provide your own key.
- **Checked models** -- E.L.L.A. remembers check values of her models and locks a model that deviates from them.
- **License lock** -- without an active license E.L.L.A. does not work; the format of the key is checked without the server.
- **Offline mode** -- blocks web search, weather, location, web pages, all cloud providers, browser control, opening internet addresses with a browser, Gmail and Google Calendar, plugins for internet services and the update check. German is then spoken by the Windows voice; English, Spanish, and French run locally via Kokoro. Since 1.7.9 commands, keystrokes and clicks, programs with extra arguments, playlists and files with network references are also blocked offline (limits: [network.md](network.md)).
- **Foreign content gives no commands** -- once E.L.L.A. has read a web page, an e-mail, a file, the clipboard, screen text or a plugin answer, a stricter protection applies for the running conversation (until a break of half an hour): she acts only at your own request, opens only addresses you named and remembers something only after asking. This is a layer of protection, not a guarantee.
- **Tools only when the message is about them** -- in plain conversation E.L.L.A. has no tools. Which ones she gets depends on your message; a tool that does not fit it is not executed. This applies fully to the local model; with a cloud provider, read-only tools are always offered. Tools that change something are offered to a cloud provider too only when the message is about them (since 1.7.9 this also applies to the weather) -- include the details right away if you can. Excepted are web search, fetching web pages, location, plugins and the browser steps click, type, back/forward/reload and tabs (click and type are checked separately when executed). Pipelines do not fall under this rule; there each agent gets the tools configured for it. If you answer a question from E.L.L.A. only briefly with a yes or a time, such as “Yes please” or “At 6 pm”, your message before counts for the selection too, even if it was merely a statement – with both models, not after outside content. Nothing is added this way that deletes or empties without a confirmation card (such as emptying the recycle bin or deleting a task or alarm), and nothing that captures or reads the screen.
- **Settings and rules in conversation only on request** -- E.L.L.A. changes a setting only to valid values and only when your message is about it. She never creates a rule for all tools at once in conversation.
- **Profiles are separate** -- memory, chat history, name and city belong to the profile.
- **Every tool has a switch** -- under Settings -> Tools -> Allowed tools.
- **Create your own rules** -- you can specifically allow or block individual tools.

---

## 9. Learning & Memory

E.L.L.A. remembers what matters to you -- and gets better over time.

**What you can do:**

- **Long-term memory** -- E.L.L.A. stores important information permanently. "My favorite restaurant is Trattoria Roma." -- she remembers that. The memory model for this (nomic-embed-text) is included in the installer -- memories and document search work from the first start, even if you use a cloud provider (embeddings always run locally).
- **Vector search** -- E.L.L.A. finds memories and document passages by meaning, with the vector search of the bundled database (MariaDB 11.8), exact and without a vector index.
- **Memorise locally first** -- with "Auto" a sentence goes to the cloud provider for evaluation only if the answer came from there (or "Cloud" is chosen), and then redacted.
- **Knowledge graph** -- E.L.L.A. recognizes connections. If you say "Max is my brother" and later "Max's birthday is March 15th", she links both together.
- **Self-learning** -- when you rate a response with thumbs up, E.L.L.A. learns from it and uses its length and structure as a guide for similar questions. Ratings do not change her character. Answers from tools (exchange rate, weather, system status) and answers in which foreign content was involved do not become examples.
- **Forgetting with confirmation** -- before E.L.L.A. deletes a memory, she shows you its text and waits for your confirmation. She deletes only memories of the active profile.
- **Memory per profile** -- what you tell E.L.L.A. or rate ends up in the memory of your profile.
- **Proactive messages** -- E.L.L.A. speaks up on her own when something important happens: disk almost full, new device connected, appointment in 15 minutes.
- **Adaptive notifications** -- if you dismiss a proactive message 5 times, E.L.L.A. automatically mutes that category.
- **End of day & comeback** -- after a break, E.L.L.A. summarizes what changed. The end-of-day summary names the tasks due by tomorrow.
- **Reflection** -- from counted values instead of free insights, off by default (see "Character, Awareness & Honesty").
- **Stress detection** -- optional, off by default: E.L.L.A. analyzes your voice on your machine and gives gentle hints when you sound stressed. When it is off, nothing is analyzed.

> "Ella, what do you know about me?" -- "Ella, forget that I like coffee." -- "Ella, what changed since I was away?"

---

## 10. Entertainment

E.L.L.A. is also there for your downtime.

**Chess:**

- Play a game against E.L.L.A. in a dedicated window with four visual themes.
- E.L.L.A. comments on moves, reflects after the game, and remembers your skill level.
- Interrupted games can be resumed; a game belongs to your profile.

**Music:**

- Search your music library by artist, album, or title and play tracks.
- Control playback: play, pause, next track, previous track, stop.
- Show the currently playing track.

> "Ella, let's play chess." -- "Ella, play music by Beethoven." -- "Ella, next track."

---

## 11. Accessibility

E.L.L.A. adapts to different needs.

**Blind mode:**

- Speech output is forced -- every response is read aloud.
- Responses contain no Markdown (no tables, lists, or formatting that interferes with screen readers).
- Audio tones signal states (loading, done, error).
- A greeting is automatically read aloud on startup.

**Deaf mode:**

- No speech output; no wakeword, no "Hands-free", no manual recording. Dictation remains possible, with a visible indicator.
- A visual banner indicates the active mode.
- E.L.L.A. does not mention voice features in her responses.

> Configurable under Settings -> Mode -> Accessibility.

---

## 12. HUD & Appearance

Four visual styles -- from subtle to technical.

**Calm (default):**

- Dark, quiet design. Ideal for everyday use.

**HUD:**

- Technical heads-up display with cyan, violet, or amber accent colors.
- Shows 14 selectable panels: System, Monitors, Routines, Directive, Clock & Time, Tasks, Emails, Music, Fine-Tuning, Memory, Cloud requests, Network, Notices and Self-image (not selected by default). If they do not all fit into a column, you page through them by clicking.
- The orb in the center visualizes E.L.L.A.'s state: ready, listening, thinking, speaking, cloud access, or offline.
- Three-column layout with widgets on the left and right of the orb.

**Show (presentation):**

- Fullscreen mode showing only the orb and the last response.
- Sensitive content (emails, files, network data) is automatically displayed as "[private]".
- Ideal for demos or when someone is watching.

**More details:**

- Panels are selectable -- choose in settings which appear on the left and right.
- If the computer is not powerful enough, E.L.L.A. stays on the “Calm” style by herself.
- **Aura** is the fourth style: a warm pinboard on which the same panels hang as notes, with a note for a picture of your own above E.L.L.A. and your latest notes below her.
- Performance throttling: animations are automatically reduced while E.L.L.A. is thinking.
- All styles respect "Reduce motion" from the Windows settings.

> Configurable under Settings -> Appearance.

**Desktop mode (from 1.8.0, early stage, off by default):**

- HUD widgets on the Windows desktop and a living wallpaper (an orb or a hologram of a figure).
- Your own looks: colors, fonts, images; pass them on as a package, change them by request or have a cloud provider design one.
- **Design kit (from 1.8.1):** set figure and orb, add ornaments, cases and attachments, give each widget its own size, place and form (angular or round, with ring building blocks) -- all inside the program, without editing a file by hand. Places apply immediately on the main monitor.
- Private content such as tasks and e-mails is held back by default. The widgets cannot be operated by keyboard or screen reader. Not tried yet in the installed program.

> Configurable under Settings -> Appearance -> Desktop mode.

---

## Browser

E.L.L.A. opens her own visible window in Chrome, Edge or Brave and operates it for you. The feature is switched off by default.

- Load and read pages, click links, enter text, go back and forward.
- A browser profile of her own -- your logins, bookmarks and history stay untouched.
- E.L.L.A. clicks and types only what you ask for in your message. She never fills in password fields.
- Before purchases, orders, deletions and submitting forms she asks first.

> "Ella, open ella-agent.de." -- "Ella, click on Imprint." -- "Ella, what does the page say?"

---

## Plugins

Plugins give E.L.L.A. new sources of information, for example exchange rates or public holidays.

- E.L.L.A. builds a plugin herself: you give a name, keywords and an example address that works in the browser.
- Only you can enable a plugin. Before that you see which server receives which values.
- A plugin contains no program. If its file is changed, it is switched off again immediately.
- **Remember results** -- selectable when enabling: E.L.L.A. stores the plugin's answers with their date and answers questions about earlier values ("What was the rate yesterday?") from this memory. Without this choice she honestly says that she has stored nothing and offers to look it up. On the memory page you can delete the entries one by one or per plugin.

> "Ella, build me a plugin for exchange rates. The address is ..." -- "Ella, what is 250 euros in dollars?"

---

## Updates

- A check happens only when you press the button under Settings -> About E.L.L.A. -- never by itself.
- E.L.L.A. downloads only the changed parts and installs only when you say so. Data and settings are preserved. Before updating from 1.7.3, back up the data folder and preferably run the setup by hand; the new version backs up and converts the database at the first start (see the User Manual, chapter 17).

---

## Child Mode (Homework Mode)

A PIN-protected mode that restricts access to certain features. Only the PIN ends the mode **inside E.L.L.A.** -- no automatic time limit. It is **no protection against tampering on the computer** (ending it in Task Manager, editing or deleting the settings files); the manual therefore advises a separate Windows child account with parental controls. Approved list, programs, tools, setups, browser control, plugins, provider, local model, profiles, rules, backup import and the emergency reset are locked during this time. It can be switched on only with a PIN set. "Quit" in the notification area asks for the PIN in the mode. In the mode nothing is sent to a cloud provider; only the local model works.

> "Ella, activate homework mode."

---

## Network & Local Home Network

E.L.L.A. can analyze your local network -- even in offline mode.

- List all devices on the home network (IP, MAC address).
- Show active connections and open ports.
- Retrieve Wi-Fi information (name, signal strength).
- List connected hardware.

> "Ella, what devices are on my network?" -- "Ella, how strong is my Wi-Fi signal?"

---

## Shell Commands

For advanced users: E.L.L.A. can execute PowerShell commands. The tool is switched off by default (Settings -> Tools -> Allowed tools). Confirmation is required before every execution. The tool is not sandboxed: it is meant for read-only queries, and the confirmation shows you the command.

> "Ella, run 'Get-Process | Sort-Object CPU -Descending | Select -First 10'."

---

## Character, Awareness & Honesty

**Fixed character:** E.L.L.A. is calm and thoughtful, warm, slightly cheeky with dry humor, and honest. That stays. What adapts to you is the form -- length, pace, level of detail. To "From now on you are ..." or "Answer only formally from now on" she says briefly that she stays the way she is.

**Awareness** (Settings -> Awareness, all switches off by default):

- **Body awareness** -- E.L.L.A. knows the load on her computer and answers "How are you?" from these measurements. In the HUD and in Aura her state is shown in the line "Condition".
- **Self-image** -- E.L.L.A. evaluates her tool log of the last 30 days and can say what works reliably, where she gets it wrong more often and what is not set up.
- **Mood** -- if you say clearly how you feel ("I'm completely exhausted right now"), E.L.L.A. adapts the form of her reply: calmer and shorter, or a little more relaxed. The content stays the same.
- **Colour memories** -- only a display in the memory list ("Estimate: message sounded distressed" or "in a good mood"), based on fixed word patterns and often incomplete; deletable, not sent to a cloud provider, not in the backup.
- **One hint from text and voice** -- mood in the text and tension in the voice (level "high" only) produce at most one hint about the form of the answer. When it takes effect, this is shown under the answer. With the local llama3.1:8b no effect was shown in measurements.
- **Reflection** -- for each completed day E.L.L.A. counts unverified answers, tool errors and thumbs down: at most three findings in fixed sentences, without a language model, shown word for word on request. Deletable, kept for 90 days. A **values compass** with four values orders the findings; it does not change her behaviour.
- **Curiosity** -- at most one fixed question a day as a card next to the chat. Your answer is stored as a memory only with "Remember".
- **Maintenance while idle** -- reflection, merging duplicate memories and cleanup. Logs and system events are deleted for good after 90 days, chat messages after 180 days.
- **Growth** -- a weekly report for each finished calendar week (kept 90 days, deletable) and milestones ("succeeded for the first time", "measured as reliable for the first time"), from measured values, without a language model; E.L.L.A. does not bring them up herself.
- **"Self-image" page** -- condition, areas, classification of the answers of the last 30 days, weekly report, milestones, reflection, values compass and "Done while idle" in one place.
- **Local model** -- chat and helper tasks use the same context size, so the reload in between is gone (measured only with llama3.1:8b on an RTX 2060 with 12 GB).
- **With your own cloud key** the hint, saved curiosity answers and a shown reflection report (in the history) go to the chosen cloud provider.

All switches are off by default. Training a personal model is blocked in the installed app.

**Honesty about her own answers** (always on):

- Below an answer it says "from memory, not looked up" when E.L.L.A. answered a knowledge question without a tool, and "did not work" when no tool returned a result.
- If she is not sure about something, she says so and offers to look it up. A short "Yes" is then enough.

> "Ella, how are you?" -- "Ella, what are you good at?" -- "Ella, who won the Buxtehude city run in 1987?"

---

## How E.L.L.A. Thinks

E.L.L.A. runs locally via her own Ollama (llama3.1:8b). Optionally you can add your own key -- then E.L.L.A. uses cloud AI as a supplement or fallback. Three cloud providers are available, each with your own key and your consent: OpenAI, Claude (Anthropic) and Hetzner AI Inference. Three modes are available:

- **Automatic** -- local first, cloud only when needed.
- **Local only (Ollama)** -- no internet connection required for AI.
- **Cloud preferred** -- requires your own API key. You choose which cloud provider and which model E.L.L.A. uses.

If the local model is not running, E.L.L.A. says so at the top of the window; with a cloud provider's key she then answers through that provider -- not in homework mode or offline mode, and not with the provider "Ollama (local)". If a cloud provider cannot be reached or its limit is reached (error 429), E.L.L.A. says so with a fixed message and answers in the same turn with the local model.

When E.L.L.A. connects to the internet is described under [Network connections](network.md). Among other things, with the German Microsoft voice (except in offline mode) the text read aloud goes to Microsoft. Something goes to a cloud provider only if you have consented to it and stored a key of your own.
