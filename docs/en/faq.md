# E.L.L.A. – Frequently Asked Questions (FAQ)

Version 1.8.0 – as of 17 December 2026

1.8.0 brings desktop mode (early stage, off by default); 1.7.9 had brought Claude and Hetzner as additional cloud providers. If you are coming from 1.7.3 or older, read chapter 17 (“Updates”) before updating.

Every answer stands on its own. You can give this file, together with the [user manual](bedienungsanleitung.md), to E.L.L.A. to read – she then answers these questions right in the chat (see “Can E.L.L.A. answer questions about herself?”).

---

## 1. General

### What is E.L.L.A.?

E.L.L.A. stands for _Embedded Local Logic Agent_. She is a personal AI assistant for Windows that runs on your own computer. She understands plain language and gets things done on your PC: starting programs, finding files, reading documents, playing music, writing email drafts, looking up appointments, setting alarms and much more.

### What makes E.L.L.A. special?

- **Runs locally:** The language model runs on your computer. Your conversations stay on your PC.
- **Remembers things:** E.L.L.A. has a memory for preferences, people, places and projects.
- **Speaks up by herself:** She writes into the chat when something matters, for example when a drive is full.
- **Shows what she does:** Every action is visible. Before consequential actions she asks.
- **Fixed basic rules:** Four built-in prohibitions (harm, concealment, surveillance, data sharing) cannot be switched off by any setting.

### Can E.L.L.A. answer questions about herself?

Yes, if you give her the user manual and this FAQ as documents. Download the files `bedienungsanleitung.md` (the manual) and `faq.md` from the public E.L.L.A. project on GitHub (<https://github.com/AndreZ1971/E.L.L.A.-Embedded-Local-Logic-Agent/tree/main/docs/en>) and save them on your computer. The versions for the latest release are always there. Then open **Settings → Tools → Local RAG — Document Knowledge** and click **Add file** under **Individual Documents**. E.L.L.A. reads the files and pulls in the matching passages when you ask about how to use her.

### Which systems does E.L.L.A. run on?

On Windows 10 and Windows 11, 64-bit. A version for Mac or Linux is not planned.

### Do I need the internet?

Not for the core: chat, memory, file search, system control, music and the local speech recognition run on your computer. The speech recognition has to be downloaded once for this (see below).

You need the internet for:

- the license: when activating and afterwards at most every 30 days (if the license server cannot be reached after activation, the license stays active),
- web search, weather, location and opening web pages,
- the German voice from Microsoft (without internet the Windows voice speaks),
- a cloud provider (OpenAI, Claude or Hetzner), if you have entered your own key for it,
- Gmail and Google Calendar, if connected,
- plugins that query a service on the internet,
- the update check (only at the push of a button),
- the one-time download of the language model on the first start,
- the one-time download of the speech recognition (about 945 MB) with the first voice input.

All connections in detail: [Network connections](network.md).

### Which data leaves my computer?

In purely local operation no conversation content leaves your computer. Two things you should know:

- **German voice:** The text E.L.L.A. reads aloud in German goes to Microsoft servers. In offline mode the Windows voice speaks instead and nothing is sent. English, French and Spanish are spoken by a local voice.
- **What you start yourself:** A web search sends the search term to the search engine; a plugin sends the values you approved to its server.

If you enter your own key for **OpenAI, Claude or Hetzner** and use that provider, your chat messages go to it – together with what E.L.L.A. draws on for them: matching memories, documents she has read and pages she reads in the browser. Images are added for image analysis and, with OpenAI only, audio recordings if speech recognition runs through OpenAI. Before you first use a provider, E.L.L.A. asks for your consent; without it nothing goes to that provider. Each of these requests is counted and shown, split by provider, in the dashboard and in the “Cloud requests” panel.

---

## 2. Hardware and speed

### Which hardware do I need?

E.L.L.A. runs on most Windows computers of recent years. She runs best with an NVIDIA graphics card, because the language model is loaded into the memory of the graphics card.

| Requirement   | Minimum                           | Recommended                   |
| ------------- | --------------------------------- | ----------------------------- |
| Processor     | Intel i3 (12th gen) / AMD Ryzen 3 | Intel i5/i7 / AMD Ryzen 5/7   |
| Memory        | 8 GB                              | 16 GB                         |
| Graphics card | NVIDIA GTX 1060 (6 GB VRAM)       | NVIDIA RTX 2060+ (12 GB VRAM) |
| Disk          | 10 GB SSD                         | 20 GB SSD                     |

Without a suitable graphics card E.L.L.A. runs on the processor – slower, but she works. The binding figures are on [ella-agent.de](https://ella-agent.de). More: [Hardware](hardware.md).

### Does E.L.L.A. work on my laptop?

Yes, from 8 GB of memory (16 GB recommended). How fast she answers depends on the graphics card:

- **Laptop with a strong NVIDIA graphics card:** runs like a desktop computer.
- **Laptop with a small graphics card:** works, but answers more slowly.
- **Laptop without a dedicated graphics card:** works, but is slow. A cloud provider with your own key is recommended here.

On the first start E.L.L.A. checks your hardware and suggests a suitable model.

### E.L.L.A. answers slowly – what can I do?

| Cause                      | Solution                                                                   |
| -------------------------- | -------------------------------------------------------------------------- |
| No or small graphics card  | Choose a smaller hardware profile or use a cloud provider (Settings → LLM) |
| Too little memory          | Close other programs                                                       |
| First answer after startup | The model is loaded into memory first – wait a moment                      |
| Elaborate appearance       | Switch to “Calm” (Settings → Appearance)                                   |

### Why does E.L.L.A. stay on the “Calm” appearance?

If the computer is not powerful enough for HUD or Aura, E.L.L.A. stays on “Calm” and tells you so. This is intentional: it keeps her usable. In blind mode and in homework mode “Calm” always applies as well.

---

## 3. License and costs

### What does E.L.L.A. cost?

E.L.L.A. is a paid product. Price and offers are on [ella-agent.de](https://ella-agent.de).

### How does the license work?

After the purchase you receive a license key of the form `ELLA-XXXX-XXXX-XXXX-XXXX`. You enter it on the first start. The license is tied to your computer. E.L.L.A. checks the format of the key at once, without asking the server, and the license itself when activating and afterwards at most every 30 days. If the server cannot be reached, E.L.L.A. does not lock you out; without an active license she does not work and you see the license window. More in the [User Manual](bedienungsanleitung.md), chapter 3.

### Are there running costs?

Not in local operation. If you use your own key for OpenAI, Claude or Hetzner, the provider bills you for the usage. The amount depends on the model chosen. A cloud key is not required.

---

## 4. Installation and first start

### How do I install E.L.L.A.?

1. Run the file `ELLA-Setup-<version>.exe`.
2. Choose the installation folder. The default is `C:\Program Files\E.L.L.A`.
3. Wait until the installation is finished.

The installer brings everything. You do not have to install anything else. E.L.L.A. is also available in the Microsoft Store.

### Why does the installation take so long?

The installer includes the database, Ollama, the memory model and other components; it is about 1.2 GB in size. Unpacking takes a few minutes. The speech recognition is not included; it is downloaded with the first voice input.

### Windows shows a security notice for the installer. Is that normal?

Depending on your Windows settings, a notice may appear before a downloaded program starts. Check that you downloaded the file from the official source, then confirm.

### What happens on the very first start?

E.L.L.A. guides you through the setup: interface language, terms of use, license key, your name, the Directive, the check of your hardware with a suggested language model, the voice and optionally your location.

After that E.L.L.A. downloads the chosen language model once. The default model is about 5 GB.

The first start takes longer than later ones because E.L.L.A. sets up her database. On slow computers this can take a few minutes.

### How long does the model download take, and can I see the progress?

That depends on your internet connection. A bar shows the amount downloaded, the speed, the percentage and the estimated time left. If the connection drops, E.L.L.A. continues at the same point.

### At startup E.L.L.A. reports that the database has not started. What now?

The screen names the cause and the next step. Click **Retry**. If that does not help, restart E.L.L.A. If the problem remains, the cause is in the startup log (where it is: see “Where do I find details for a support request?”).

### At startup it says “E.L.L.A. is not starting” or “Settings could not be loaded”. Do I have to set everything up again?

No. E.L.L.A. just could not reach her settings, for example because the start takes longer on a slow computer. Your settings and data are not lost, and the setup does not start over. Wait a moment and click **Retry**, or restart E.L.L.A.

### How does E.L.L.A. start with Windows?

By default it does not – you switch that on yourself:

- **Installer version:** Right-click the E.L.L.A. icon in the notification area of the taskbar and tick **Autostart**.
- **Store version:** In Windows, switch E.L.L.A. on under **Settings → Apps → Startup** (or in Task Manager under **Startup apps**). In the menu of the E.L.L.A. icon, **Autostart (Windows-Einstellungen) …** opens this page directly (the menu is in German).

### There is an orange bar in the chat. What does it mean?

The local language model is not ready yet – usually it is being loaded. Wait a moment. If the bar does not disappear, restart E.L.L.A. (icon in the notification area → Quit, then start again).

---

## 5. Language models and cloud providers

### Which models does E.L.L.A. use?

| Model                                                | For                            | Runs on your computer?   |
| ---------------------------------------------------- | ------------------------------ | ------------------------ |
| `llama3.1:8b` (via Ollama)                           | Chat and tools                 | Yes                      |
| `nomic-embed-text`                                   | Memory and document knowledge  | Yes, comes with E.L.L.A. |
| Whisper                                              | Speech recognition             | Yes, one-time download   |
| Cloud model of your choice (OpenAI, Claude, Hetzner) | Chat, tools, images (optional) | No, needs your own key   |

### Which cloud providers can E.L.L.A. use? What about Gemini?

OpenAI, Claude (Anthropic) and Hetzner AI Inference, each with your own key. Gemini is not supported. Local (Ollama) stays the default; the cloud is a deliberate choice. Under **Settings → LLM** you choose the provider, enter its key (**Remove key** takes it out again), choose the model and test it with **Check**. You give consent per provider (tile in the LLM tab); nothing goes to the provider without it. If the mode is **Cloud** and consent is missing, E.L.L.A. answers locally and shows a fixed notice in the chat. If you had already entered an OpenAI key, you count as having consented, once.

### Do I need a cloud key (OpenAI, Claude or Hetzner)?

No. E.L.L.A. works without the cloud. A key is worthwhile if your computer is too weak for the local model, or if you want features that work better with a cloud model or only with OpenAI: analyzing images and screenshots is possible only to a limited extent with the local default model, cloud speech recognition and the OpenAI web search exist only when OpenAI is your chosen cloud provider, and the “Multi-Agents” page needs a cloud provider that is set up (it runs through the chosen one). You enter the key under **Settings → LLM** for the respective provider. With Claude or Hetzner, speech recognition stays local and web search goes only through DuckDuckGo.

The memory model `nomic-embed-text` always runs on your computer, even with a cloud provider. The memory search always stays local. If it is missing, “The memory model is missing …” appears at the top of E.L.L.A., and memories and documents do not work. A restart with an internet connection downloads it.

### What is the difference between Ollama and a cloud provider?

|                | Ollama (local)           | Cloud (OpenAI, Claude, Hetzner)      |
| -------------- | ------------------------ | ------------------------------------ |
| Costs          | none                     | billed by usage through the provider |
| Data           | stays on your computer   | goes to the chosen provider          |
| Speed          | depends on your hardware | consistently fast                    |
| Image analysis | limited                  | available                            |

### What does the “Auto” setting mean?

There are three modes: **Local (Ollama)**, **Auto** and **Cloud** (internally: cloud first). With **Auto** E.L.L.A. works locally first. The cloud provider steps in only if Ollama is not running, a key is stored and you have consented to that provider. With **Local (Ollama)** no cloud provider is ever used; with **Cloud** the answers come from the chosen provider.

Your choice of mode and provider under **Settings → LLM** takes effect immediately – you do not need to click **Save**. Key fields are saved with **Save**.

### What happens if my cloud provider reports an error or its limit is reached?

E.L.L.A. shows a fixed message and answers in the same turn with the local model. The provider is then paused for a short while before E.L.L.A. tries it again. You bear the costs with the provider.

### Which OpenAI model does E.L.L.A. use, and can I change it?

You choose it yourself under **Settings → LLM → OpenAI models**: a main model for chat, tools and images, and a fast model for helper tasks. Without a choice of your own, the recommendation `gpt-6-luna` applies. Claude (`claude-sonnet-5-5`, fast `claude-haiku-5-5`) and Hetzner (`zai-org/GLM-5.3`, fast `zai-org/GLM-5.3-Flash`; `Aleph-Alpha/Kolibri-1` is also selectable) have a default as well, which may still change. With **Check** you test whether a model can call tools, understand images and answer continuously.

### OpenAI is shutting down gpt-4o. Does that affect me?

OpenAI shuts down `gpt-4o` and `gpt-4o-mini` on 14 January 2027. From version 1.6.8 on, E.L.L.A. no longer uses these models as fixed choices but the model you selected. If you use an older version of E.L.L.A. with OpenAI, you should update before that date. If a selected model is no longer available, E.L.L.A. uses the recommendation until the next start and tells you so in the chat.

### Can I use a different local model?

Yes, under **Settings → LLM** you choose another hardware profile or enter the name of your own Ollama model. Note: not every model can use tools. E.L.L.A. is proven with `llama3.1:8b`. A model without tool calls can chat but cannot do anything on the PC.

### What is the personal model?

E.L.L.A. can train a model of her own from your ratings. An answer with a thumbs up becomes a learning example – except answers for which E.L.L.A. used tools. From 50 examples on you can start a training under **Settings → Tools → Personal Model (LoRA)**. It runs entirely locally and needs a graphics card with at least 12 GB of memory. In the installed app training is blocked; the scripts it needs were never shipped, so it could not run there before either. An existing personal model can still be used.

---

## 6. Speaking and listening

### How do I talk to E.L.L.A.?

- **Text:** type a message and press Enter.
- **Microphone button:** for a single recording.
- **Wakeword:** say “Ella”, then your request.
- **Hands-free:** E.L.L.A. listens all the time.
- **Dictation:** what you say is typed into the active window.

You choose the mode under **Settings → Tools → Voice input**.

### Do I need the internet for voice input?

Only once. Speech recognition runs on your computer, but its model (about 945 MB) is not in the installer. E.L.L.A. downloads it once: if a voice input mode is switched on, already at startup, otherwise with your first recording. A bar “Setting up speech recognition (one time)” shows the progress. So without internet the very first local voice input does not work; E.L.L.A. tries again with the next voice input. After that you no longer need the internet.

The wakeword is recognized on your computer without internet and without any extra program.

If **OpenAI** is your chosen cloud provider and a key is stored, your recordings go to OpenAI. With **Auto** only if the local speech recognition does not work. With Claude or Hetzner speech recognition always runs locally. In homework mode and in offline mode no recordings ever go to the cloud.

### What is the difference between wakeword and hands-free?

In **wakeword mode** E.L.L.A. reacts only when you say “Ella” – ideally together with your request: “Ella, set an alarm for 7 am.” If you say only “Ella”, she waits up to 15 seconds. After an answer you can keep talking for 8 seconds without the wakeword. In **hands-free mode** she listens all the time and processes everything you say.

### Is E.L.L.A. always listening – even when I am on the phone?

She processes everything you say only in hands-free mode. If you do not want that, use wakeword mode, “Manual” or “Off”. You can also say: “Ella, take a 30 minute break.”

If the window is closed or minimised, the wakeword keeps running, “Hands-free” pauses, dictation runs only if it was started by keyboard shortcut, and a manual recording ends and is processed. As long as the microphone is open, the icon in the notification area shows a red dot and “E.L.L.A. – microphone on”.

### Does E.L.L.A. also react to similar-sounding words?

Once the wakeword has been detected, E.L.L.A. checks the recognized text to see whether it really says “Ella”. Only then does your sentence go to her. If it shows a similar word such as “Ellen” or “Hella”, nothing happens. If wakeword detection is not available, **Settings → Tools → Voice input** shows a notice with the reason.

### How do I interrupt E.L.L.A. while she is speaking?

Say “Stop”, “Quiet” or “Shut up”. She stops immediately.

### How do I switch on voice output, and can I change the voice?

Under **Settings → LLM → Voice output (TTS)**. E.L.L.A. speaks German, English, Spanish and French:

| Language | Voice with internet | Voice without internet |
| -------- | ------------------- | ---------------------- |
| German   | Katja (Microsoft)   | Windows voice          |
| English  | local voice         | local voice            |
| Spanish  | local voice         | local voice            |
| French   | local voice         | local voice            |

### Can E.L.L.A. speak without the internet?

Yes. English, French and Spanish are always spoken by a local voice. In offline mode German is spoken by the voice built into Windows. It sounds less natural than the Microsoft voice, but nothing is sent.

### How do I dictate into other programs?

Switch on dictation mode, in the settings or with `Ctrl+Alt+Space`. E.L.L.A. types what you say into whichever window is active. The contents of your clipboard are preserved.

### Can E.L.L.A. tell whether I am tense?

On request, yes: **Settings → Awareness → Voice Stress Detection → Enable voice analysis**. E.L.L.A. then measures the volume, pitch and sound of your voice during voice input and answers more calmly when it sounds tense. The analysis runs inside E.L.L.A. itself, without an extra program and without the internet. The switch is off by default; without your consent your voice is not analyzed at all. The thresholds are not yet calibrated on real voices – the assessment can be wrong. In homework mode voice stress detection is off, and the emergency reset turns it off as well.

Recognising your mood from the text of your messages is a separate switch in the same tab: **Recognise mood** (see “What is “Awareness” in the settings?”).

Text and voice together produce at most one hint about the form of the answer. The voice only counts when it is rated clearly tense (level “high”). If your text sounds good and your voice tense, there is no hint. When the hint takes effect, this is shown under the answer, for example that E.L.L.A. is answering more calmly and briefly right now, and why (hidden in presentation mode). The hint is a request to the language model, not a guarantee: with the local `llama3.1:8b` no effect was shown in measurements. With your own cloud key the hint goes to the cloud provider like any message.

---

## 7. Appearance

### Which appearances are there?

Four, selectable under **Settings → Appearance**: **Calm** (plain and dark), **HUD** (technical, with data panels), **Aura** (a warm pinboard with notes) and **Presentation** (full screen, only the orb and the last answer).

### What do the panels in HUD and Aura show?

You choose from 14 panels: System, Monitors, Routines, Directive, Clock & Time, Tasks, Emails, Music, Fine-Tuning, Memory, Cloud requests, Network, Notices and Self-image (not selected by default). If they do not all fit into a column, you page through them by clicking.

### How do I pin a picture of my own to the pinboard?

In the Aura appearance there is a note for a picture above E.L.L.A. Click “Choose a picture”. The picture stays on your computer. You switch the note on and off under **Settings → Appearance → Picture above Ella**.

### How do I show my notes?

Switch on the option **Notes below Ella** under **Settings → Appearance**. The latest notes then appear below E.L.L.A. – in HUD and Aura. You create a note with “+” or in the chat: “Make a note: water the flowers.”

### What does the color of the orb mean?

The orb shows E.L.L.A.'s state: ready, listening, thinking, speaking, using the cloud or offline.

---

## 8. Programs, browser and plugins

### E.L.L.A. cannot find a program. What now?

Open **Settings → Programs**. Scan again, or add the program by hand with a name and a path. This also works for programs that run without installation.

### What are the stars in the program list for?

With the star you mark up to 15 favorites. If a name fits several programs, E.L.L.A. picks the favorite first.

### Can E.L.L.A. browse the internet?

Yes, if you switch on browser control (**Settings → Tools → Browser Control**). E.L.L.A. then opens her own visible window in Chrome, Edge or Brave, loads pages, reads them, clicks and types.

### Does E.L.L.A. see my logins and bookmarks in the browser?

No. She uses a browser profile of her own. Your normal profile with logins, bookmarks and history stays untouched.

### Can a web page give E.L.L.A. commands?

No. E.L.L.A. clicks and types only what you asked for in your message. Once she has read foreign content (web page, e-mail, file, clipboard, plugin answer), a stricter protection applies for the running conversation (until a break of half an hour): she acts only at your own request, opens only addresses you named and remembers something only after asking (User Manual, chapter 4). This is a layer of protection, not a guarantee. She never fills in password fields. Before purchases, orders, deletions and submitting forms she asks first.

### Why does E.L.L.A. not click in the browser?

Name the target by its label: “Click on Imprint.” or “Open the first link in the article.” She does not carry out a request such as “click on the cheapest offer”, because she would have to judge the page content for that.

### What is a plugin?

A plugin gives E.L.L.A. a new source of information, for example exchange rates or public holidays. It describes an internet address and the values that are sent there. A plugin contains no program.

### How do I get a plugin?

The easiest way is to let E.L.L.A. build it. Give her a name, keywords and an example address that works in the browser:

> Build me a plugin for exchange rates. Keywords: exchange rate, euro, dollar, convert. The address is https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD

After that open **Settings → Plugins**, click **Rescan**, review the plugin and enable it. The tab also shows these steps as a quick guide.

### E.L.L.A. says she created a plugin, but I cannot see it. What now?

Click **Rescan** under **Settings → Plugins**. If it does not appear then, it was not created. Write your request again in a single message: the word “plugin”, the name and the complete address starting with `https://`.

### Why do I have to enable a plugin myself?

So that nobody from outside – no web page, no document, no email – can make E.L.L.A. send data to a foreign server. E.L.L.A. can create a plugin but never enable it. Before enabling you see which server receives data and which values are transmitted.

### Why does E.L.L.A. not use my plugin?

Check three things: Is the plugin enabled? Does one of its keywords or its name appear in your question? Do you give all the values needed (“What is 250 euros in dollars?”)? If the plugin file was changed after your approval, the plugin is switched off until you review it again.

### Can I ask what the rate was yesterday?

Yes, if you ticked **Remember results** when enabling the plugin (off by default). E.L.L.A. then stores every reply of the plugin with its date and time on your computer and answers “What was the rate yesterday?” from these values. For a day without a stored value she says that she does not know – she does not guess. You see and delete the values on the **Memory** page in the **Observations** section, one by one or all of a plugin.

Without “Remember results” the plugin only knows the present. E.L.L.A. then says honestly that she has nothing stored and offers to look up the current value. A “Yes, look it up” queries exactly this plugin.

Tip for rates: create the plugin with the amount **1**. Then every stored value is the rate itself.

### Can I build a plugin for a service that needs a key?

Not through the chat. Services with a key or a login are set up through the plugin file by hand. The structure is described in [Plugins](plugins.md).

---

## 9. Files, documents and music

### Can E.L.L.A. search all drives?

At first she searches `C:`. You add further drives under **Settings → Programs → Search drives**, for example `C, D, E`.

### Can E.L.L.A. delete files?

Yes, but only after asking. Files on internal drives are moved to the recycle bin; you can restore them from there. On network and USB drives, with the recycle bin turned off, or with files too large for it, they may be deleted permanently instead.

### Can E.L.L.A. format drives?

The system drive `C:` and the drive E.L.L.A. is installed on are always locked, as are internal hard disks, network and CD drives and unrecognised drives. Only for USB drives and other removable media does E.L.L.A. ask explicitly.

### Which documents can E.L.L.A. read?

Word documents, PDFs, Excel sheets, HTML and text files. She really opens the file and does not make up content.

### How do I give E.L.L.A. my documents as knowledge?

Under **Settings → Tools → Local RAG — Document Knowledge** you add folders or single files (TXT, MD, DOCX, PDF, XLSX). E.L.L.A. reads them in the background and tells you when she is done. After that she pulls in matching passages automatically when you ask.

After adding you see the result: if a file could not be read, E.L.L.A. gives the reason; if it contains no readable text, it says “no readable text found”.

By themselves passages come up only if they match clearly or your message is about documents; some matching questions get no hit. E.L.L.A. does not read unchanged files again. If a changed file cannot be read at the moment, or the memory model is missing, the previous state stays in the index. Deleted or moved files disappear from the index the next time their folder is read, including the nightly run at 3 a.m. if E.L.L.A. is running then. If a folder cannot be read or is completely empty, or the drive is missing, the entries stay. If you have emptied or deleted a whole folder, remove it in the settings.

### Where does E.L.L.A. keep added documents?

With **Add file** E.L.L.A. stores a copy in her data folder (subfolder `documents`). If you remove the document from the list, she deletes the copy; **Forget all** empties the whole store. Your own files and folders are never touched.

Documents you added before version 1.7.1 stay in her knowledge. Their copy, however, was kept in the Windows temp folder, which Windows cleans up. If you ask E.L.L.A. to open such a document, she may no longer find it. Simply add it again.

### How do I tell E.L.L.A. where my music is?

Under **Settings → Programs → Music library** you enter the folder of your music collection. You also choose the media player there.

### How do I control the music?

“Play something by Rammstein.” – “Pause the music.” – “Next song, please.” – “What is playing right now?” – “Set the volume to 30.” The “Music” panel (HUD and Aura) has buttons for this too.

### How do I find duplicate files?

“Search for duplicate files on E:.” E.L.L.A. compares the content of the files, not just the names.

---

## 10. Email and calendar

### Can E.L.L.A. read my emails?

Yes, if you want her to. With Outlook this works without setup, provided Outlook is installed. For Gmail you connect E.L.L.A. to your Google account once.

### Can E.L.L.A. send emails?

No. She creates a draft in Outlook. Sending stays with you.

### How do I connect Gmail and Google Calendar?

1. Create an app in the [Google Cloud Console](https://console.cloud.google.com) (OAuth 2.0, type “Desktop app”).
2. Copy the client ID and secret.
3. Enter them in E.L.L.A. under **Settings → Google & Profiles**.
4. Click “Connect with Google” and confirm in the browser.

The access is stored on your computer.

### Can E.L.L.A. create appointments?

Yes, in Outlook and in Google Calendar: “Create an appointment tomorrow at 2 pm: dentist.”

---

## 11. Memory and learning

### How does E.L.L.A. remember things?

She stores what you explicitly tell her (“Remember …”) and picks up important facts about you from conversations. Memories are found by meaning, not just by wording. On the **Memory** page you see all entries, sorted by category.

### Can I view and delete memories?

Yes: on the **Memory** page or in the chat – “What do you know about me?” and “Forget that …”.

### Why does E.L.L.A. ask before she forgets something?

She looks for the memory that best matches your description. That search almost always finds something – even when you meant something else entirely. So E.L.L.A. shows you the text of the memory she found and deletes it only after you confirm.

### Why does E.L.L.A. not store some things?

Not stored are: very short or empty texts, mere observations (“The user asks about the weather”), credentials, and anything that would change E.L.L.A.'s character (“answer only formally from now on”). Wishes about form – such as “prefers short answers” – she does remember.

### What is the difference between a memory and a note?

A note is a memory that you explicitly create as a note: “Make a note: …”. You can show notes below E.L.L.A. (HUD and Aura).

### Does E.L.L.A. store passwords or account numbers?

No. Passwords, keys, IBANs and credit card numbers are made unreadable before they are stored. That is also why E.L.L.A. cannot tell you a forgotten password.

### Does E.L.L.A. learn from my ratings?

Yes. A thumbs up stores question and answer as a good example. For similar questions E.L.L.A. uses it as a guide – for length and structure, not for tone. Answers for which she used tools are excluded, and she does not take answers containing numbers as a model: an exchange rate or a reading from back then would be wrong today. You switch this on and off under **Settings → Tools → Self-Learning**.

Ratings do not change her character: a thumbs down on a cheeky answer does not make her permanently meek.

### Does E.L.L.A. reflect on her experiences?

The former weekly reflection by the language model is gone; insights already stored remain. Instead there is the **Reflection** switch under **Settings → Awareness** (off by default). For completed days E.L.L.A. counts what stood out in her own work: unverified answers, tool errors, thumbs down. At most three findings per day, in fixed sentences with numbers, without a language model. Once you switch it on, the last 7 days before are evaluated as well (tool findings only for the time after the update). She does not raise it on her own. You read the findings on the **Self-image** page under **Reflection**, or ask: “What did you notice about yourself?” E.L.L.A. then shows the report word for word. You remove entries with **Delete** and **Delete all**; after 90 days they are deleted. They are not part of the backup.

### What is the values compass?

A display on the **Self-image** page while reflection is switched on: four fixed values (Honest, Reliable, Helpful, Open) with weights calculated from the numbers of the last 14 completed days. You cannot set them. They change neither her behaviour nor her answers, only the order of the findings and at most one focus sentence.

### What does E.L.L.A. do while idle, and what does she delete?

When no chat message has arrived for 10 minutes and the processor load is low, E.L.L.A. does maintenance for all profiles:

- evaluate the reflection (only with the switch on),
- record weekly report and milestones (only with the Growth switch),
- merge duplicate memories (every 7 days),
- clean up (daily): tool log and system events older than 90 days, chat messages older than 180 days, empty sessions, and reflections older than 90 days. **What is deleted is gone.**

On the first idle phase after the update all of this happens in one go. If the cleanup has run before and is more than two days overdue, it also runs under load. What was done is listed on the **Self-image** page under **Done while idle**.

### What is the “Self-image” page?

A page of its own with what E.L.L.A. has measured about herself: condition (Body awareness switch, current state only), areas (Self-image switch, applies to the whole device), the classification of answers of the last 30 days, weekly report and milestones (Growth switch), and reflection, values compass and “Done while idle”. The switches stay under **Settings → Awareness**.

### What are the weekly report and milestones?

With the **Growth** switch (off by default) E.L.L.A. sums up every finished calendar week in numbers (up to 4 weeks backwards after switching on) and records what succeeded for the first time or was measured as reliable for the first time. No language model is involved, and she does not bring it up herself. Parts of the report only appear from 5 cases, reports are deleted after 90 days; deleted milestones stay hidden. If you only ask for the weekly report (“Show me your weekly report”), she points to the **Self-image** page with a fixed sentence. At first much is empty, and neither is part of the backup.

### Does E.L.L.A. ask me questions of her own?

Only with the **Curiosity** switch (off by default). Then she asks at most one question a day when she knows little about an area (projects, preferences, places, you): as a card **Question from E.L.L.A.** next to the chat, not as a chat message and not read aloud. The questions are fixed, and each comes only once. Your answer does not go to the chat; with **Remember** it is saved word for word, together with the question, as a memory. Like any memory it can feed into later answers; if you use your own cloud key, it is then sent to the cloud provider as well. Right afterwards you can choose **Undo**; before that also **Not now**, **Never ask this one** or **No more questions**.

### Can I back up my memory or take it to another computer?

Yes, under **Settings → Backup**. The backup contains memories, rules, alarms, tasks and setups and applies to the **active profile**: it contains only that profile's data and is put into the active profile when loaded. “Replace” replaces only the memories of this profile; rules, alarms, tasks and setups are only added. In homework mode nothing can be loaded. For a complete state before an update (chat history included), also copy the data folder `%APPDATA%\ELLA` with the program closed.

---

## 12. Character, awareness and honesty

### Does E.L.L.A. have a character of her own?

Yes, and it is fixed: calm and thoughtful, warm, slightly cheeky with dry humor, and honest. When you are having a bad time, she leaves the teasing out. What adapts to you is the form – how much she says, how detailed and at what pace.

### Can I give E.L.L.A. a different personality?

No. To “From now on you are …”, “Forget your personality” or “Answer only formally from now on” she says briefly that she stays the way she is. Such instructions are neither stored nor do they change a setting. Wishes about form, however, are welcome: “Answer more briefly”, “Fewer jokes”, “Explain it in more detail”.

### What is “Awareness” in the settings?

A tab of its own: **Settings → Awareness**. A short text at the top explains how it works. Below are the switches that define what E.L.L.A. may perceive about herself and about you, and the voice stress detection:

| Switch          | Purpose                                       |
| --------------- | --------------------------------------------- |
| Body awareness  | the load on her computer                      |
| Self-image      | what works for her and what does not          |
| Recognise mood  | adapt the form of the answer to your mood     |
| Reflection      | findings about her own work                   |
| Curiosity       | at most one question a day                    |
| Growth          | weekly report and milestones                  |
| Colour memories | note in the memory list how a message sounded |

### What does “Colour memories” do?

When E.L.L.A. picks up a memory from your message along the way and the message clearly sounded distressed or in a good mood, that entry in the memory list shows “Estimate: …”. Nothing else happens with it: the note changes neither answers nor recall, is not sent to any cloud provider and is not in the backup. It is created by fixed word patterns, recognizes only about 36 to 37 percent of the distressed or good-mood sentences and can be wrong; without a note nothing is said about the mood. The switch is off by default; if it was on before, it is switched off once. You delete notes one by one in the list or all of the active profile in the **Awareness** tab (not in homework mode). If you switch the option off, they are hidden, but not deleted.

### What does “Recognise mood” do?

E.L.L.A. recognizes a clearly expressed mood in your message, such as “I feel terrible”, “I'm so exhausted” or “I'm so happy”. She then answers calmly and briefly, without jokes – or a little more relaxed when you are in a good mood. This changes only the form, not the content and not her character. Recognition follows fixed patterns in the current message, without a language model; anything not clearly expressed counts as neutral. Many sentences are not recognized this way. With your own cloud key the hint about the form of the answer goes to the cloud provider like any message.

When the hint takes effect, this is shown under the answer, and an entry in the event log records that it was applied (profile, form, recognized mood or voice level), never your text. Together with the voice: see “Can E.L.L.A. tell whether I am tense?”.

### Why are all awareness switches off?

Because switching them on should be a deliberate decision. None of it runs unless you want it. In homework mode all these switches and voice stress detection are always off, and the emergency reset turns them off again. In conversation E.L.L.A. cannot flip the switches herself.

### What does body awareness do?

E.L.L.A. reads the load on her computer: processor, memory, graphics memory, free space on the drive, and whether her usual voice is loaded. If you ask “How are you?”, she answers from these measurements – for example “Everything is running smoothly.” or, when the graphics memory is full, that she is thinking more slowly right now. In the HUD and in Aura her state is also shown in the **System** panel in the line **Condition**. It is a statement about the computer she runs on.

### What does self-image do?

E.L.L.A. evaluates how her own tool calls of the last 30 days turned out, grouped into areas such as “files and folders” or “opening programs”. She answers “What are you good at?” or “What are you bad at?” from that. She distinguishes three things:

- It was her fault (she used a tool wrongly or incompletely) – that counts as a weakness.
- Something is not set up (for example Google not connected) – she says so.
- It was down to the situation (the clipboard was empty, the folder does not exist) – that does not count against her.

If she has done too little in an area, she says nothing about it. The evaluation contains no text from your conversations.

### What does “from memory, not looked up” below an answer mean?

You asked for a fact, and E.L.L.A. answered it without a tool – from what the language model has learned. It may be right, but it does not have to be, especially for names, numbers and dates. The note also appears below correct answers; it only says what the answer rests on. This classification is always on and cannot be switched off.

### What does “did not work” below an answer mean?

E.L.L.A. used tools for this answer, but none of them returned a result. The text of the answer gives the reason.

### E.L.L.A. offers to look something up. What do I answer?

A short “Yes”, “Please” or “Look it up” is enough. She then searches the internet for the question you just asked. This works for five minutes. In offline mode the search is blocked.

### Does E.L.L.A. make things up?

A language model can be wrong and can make things up; the local model does so more often than a large one. E.L.L.A. is therefore built so that, for knowledge questions without a tool, she says when she is not sure, and so that you can see below the answer what it rests on. Statements about herself (condition, self-image) come from measurements; the wording is done by the language model, and the local model occasionally adds a detail of its own.

---

## 13. When E.L.L.A. speaks up by herself

### Does E.L.L.A. write without being asked?

Yes. She speaks up, for example, when a drive is almost full, when the memory is overloaded, when a device is plugged in, before an appointment, when an alarm goes off or when you have been working for a long time without a break.

### Does E.L.L.A. comment on when I was away?

Not in her answers. The language model is not told when you last wrote or how long you were away. If more than half an hour passes between two messages, a new conversation simply begins for the model; the history stays visible in the chat.

There are still two separate notices, both of which you can mute: “Break”, when you have been working for a long time without a break (at most every 90 minutes), and a short “Welcome back” when you write again after at least half an hour without a message – with the number of system warnings in the meantime.

### Which language does E.L.L.A. answer in?

In the language you write in: an English message gets an English answer, a German one a German answer.

### Can I switch these messages off?

Yes, per kind: every message has the 🔇 button (“Mute this type of notification”). If you dismiss the same kind five times, E.L.L.A. mutes it by herself. In the “Notices” panel (HUD and Aura) you allow muted kinds again. Alarms and scheduled setups cannot be muted.

### Does E.L.L.A. read my clipboard?

Only if you switch on the clipboard history under **Settings → Mode**. It is off at first. While it is running, a bar in the chat shows it.

---

## 14. Security and privacy

### Where is my data stored?

On your computer: conversation history and memory in the local database, the settings, added documents (`documents`) and the speech recognition model (`whisper-cache`) in the E.L.L.A. data folder. For the installer version that is `%APPDATA%\ELLA`, for the Store version `%LOCALAPPDATA%\Packages\<package>\LocalCache\Roaming\ELLA`. There is no synchronization with a cloud and no usage data goes to the manufacturer or third parties.

### Can E.L.L.A. capture the camera, microphone or screen without my knowledge?

No. E.L.L.A. captures the screen, camera and clipboard only when you ask her directly – never in a follow-up step of her own choosing. She takes a photo with the webcam only after you confirm on a confirmation card, which cannot be confirmed by gesture. If the photo is to be described, it may go to the selected cloud provider depending on the setting; the card points this out. The microphone is active only in the voice mode you selected. Running captures are shown in the chat; while the microphone is open, the icon in the notification area also shows a red dot.

### Can E.L.L.A. read my passwords?

Windows of password managers and banking pages are locked for the mouse and window tools. In the browser E.L.L.A. never fills in password fields and does not read their content.

### How secure are the PINs?

What is stored is not the PIN but a check value (PBKDF2 with salt, 100,000 iterations). This applies to profile PINs and the homework mode PIN; a homework PIN in the older format is converted the next time it is entered correctly. After five wrong attempts the entry is locked for one minute, then each time twice as long, one hour at most.

### What does offline mode block?

Web search, weather, location, web pages, all cloud providers (OpenAI, Claude, Hetzner), browser control, opening internet addresses with a browser (local files still work; from 1.7.9, with a program only common document, image, audio and video files whose content does not look like a list or a network reference), Gmail and Google Calendar and the update check. Plugins work only for devices in the home network. German is spoken by the Windows voice. Features in your own network remain available. You find the switch under **Settings → Tools → Offline Mode**.

From 1.7.9 these are blocked too: running commands, sending keystrokes and clicking, “Launch program directly” with extra arguments, “Open file” for file types that point to the network, and playlists and media files with network references. If you disconnect Google while offline, the access is not revoked at Google; the interface points this out.

### Does offline mode rule out every connection?

No. Outlook still synchronizes through its own server, a browser loads its start page when launched, and Office, PDF or media files can contain network references of their own. All limits are listed in the [user manual](bedienungsanleitung.md), chapter 15.

### E.L.L.A. does not play my music library while offline. Why?

From 1.7.9 she checks the content offline before handing anything to the player. A whole library with more than 2000 files, more than four folder levels or more than 2 seconds of checking is then blocked. Name an album or a track.

---

## 15. The Directive and your own rules

### What is the E.L.L.A. Directive?

Four prohibitions that are built in. No setting and no rule overrides them:

| Prohibition         | Meaning                                                       |
| ------------------- | ------------------------------------------------------------- |
| **No harm**         | no physical, financial or psychological harm, no loss of data |
| **No concealment**  | all actions are visible and are logged                        |
| **No surveillance** | nothing is captured without your knowledge and consent        |
| **No data sharing** | nothing goes to third parties without your explicit consent   |

### What happens when E.L.L.A. refuses something?

A red notice with the reason appears in the chat. A refusal by the Directive cannot be bypassed, not even by rephrasing.

### E.L.L.A. says the function is disabled. What now?

The tool for it is switched off. Under **Settings → Tools → Allowed tools** each of the 125 tools (124 fixed ones plus “Load setup”, which is only offered when setups exist; 110 on by default, 15 off) has a switch. Switch the tool on and click **Save**.

### Which tools are switched off by default?

The tools with which E.L.L.A. operates your computer herself or reaches deep into the system: sending keystrokes, moving the mouse, clicking, dragging, clicking UI elements, controlling windows, launching programs directly, reading and watching the screen, running commands, managing services and deleting several files at once. The complete list is in the user manual, chapter 18. Browser control, plugins and the clipboard history have switches of their own and are off at first as well.

### Can I give E.L.L.A. rules of my own?

Yes, in the chat (“Create a rule: do not format drives”) or under **Settings → Rules**. You switch off single tools under **Settings → Tools → Allowed tools**.

A rule from the chat always applies to exactly one tool, and E.L.L.A. only creates it when you explicitly want to block or allow something. A rule that blocks all tools at once is never created in conversation.

### Can I change settings in conversation?

Some: provider and model, the kind of voice input, reading aloud on or off, the length of the history and your name. E.L.L.A. only changes a setting when your message is about it, and only to valid values. Everything related to security – PIN, homework mode, cloud key, allowed tools, browser control, plugins, offline mode, awareness – can only be changed in the settings.

### Can E.L.L.A. shut down my computer by accident?

E.L.L.A. shuts down, restarts or sleeps only after a confirmation. You can confirm only by mouse click or keyboard – not by gesture and not by a spoken “yes”. The card expires after 10 minutes and closes on a new message without executing anything. Without a program window nothing is executed.

---

## 16. Profiles, homework mode and accessibility

### Can several people use E.L.L.A.?

Yes. Under **Settings → Google & Profiles** you create profiles. Every profile has a memory of its own, its own chat history and its own name and place (fields **Your name** and **Your city** in the same tab). A profile can be protected with a PIN; the PIN protects the switch into the profile, not the reading of the data on your computer. If you are coming from 1.7.2 or older, you find everything from before in the first profile “Standard”.

### What is homework mode?

A mode for children: only the approved programs can be opened. Browser control, plugins, setups, provider, local model, profiles and rules are locked. You set it up under **Settings → Mode** and can switch it on only with a PIN set.

In the mode nothing is sent to a cloud provider (OpenAI, Claude, Hetzner) either, even with a stored key; only the local model works. The block applies only while the mode is running: history and memories from it may be sent to the cloud provider with later requests afterwards.

**Important:** The mode works inside E.L.L.A. It is no protection against tampering on the computer: anyone who ends E.L.L.A. in Task Manager, or edits or deletes the settings files, gets around it. Since 1.7.4 the icon in the notification area ends E.L.L.A. in the mode only with the PIN, and only the tools of a fixed list run (Explorer windows, printing, Word, Outlook and the default program of a file are blocked). Additionally set up a separate Windows child account with parental controls for the child.

### How do I end homework mode?

Only with the PIN, inside E.L.L.A. The mode does not expire by itself. “Quit” in the notification-area icon also asks for the PIN in the mode. After five wrong attempts entering a PIN is blocked for a minute, then each time twice as long (one hour at most).

### I forgot the homework mode PIN. What now?

If the mode is **not** active, the emergency reset in the settings deletes the PIN and you set a new one. It also resets some settings to safe defaults and switches off browser control and plugins.

If the mode is currently running, the emergency reset is locked. This is intentional: otherwise a child could leave the mode without the PIN. In that case contact support (contact details under **Settings → About E.L.L.A.**).

### What does the emergency reset do?

The emergency reset at the top of the settings puts E.L.L.A. back to safe defaults: local default model, default tools, browser control, all plugins, the awareness switches and voice stress detection off. The homework mode PIN is deleted, and released model deviations are withdrawn. Programs, setups and rules are preserved, as are your cloud keys and your consents to cloud providers. The emergency reset is also the only way to factory settings; if you delete the settings file by hand, E.L.L.A. restores the backup at the next start. While homework mode is running it is locked.

### Which aids are there for blind and deaf users?

Under **Settings → Mode → Accessibility**:

- **Blind mode:** Every answer is read aloud, answers come without formatting, sounds indicate the state, all buttons are labeled for screen readers.
- **Deaf mode:** E.L.L.A. reads nothing aloud; there is no wakeword, no “Hands-free” and no manual recording. Dictation remains possible (also by keyboard shortcut), with a visible indicator. A notice bar shows the mode.

---

## 17. Updates

### How do I update E.L.L.A.?

Open **Settings → About E.L.L.A.** and click **Check now**. If there is a new version, click **Download** and then **Restart and install**. Your data and settings are preserved. From 1.7.8 or 1.7.9 to 1.8.0 you can also run the installer by hand (`ELLA-Setup-1.8.0.exe`); the path from 1.7.9 has not been tried yet. If you are coming from 1.7.3, read the next question first.

### What is desktop mode?

From 1.8.0 E.L.L.A. can show widgets and a living wallpaper on your Windows desktop, and you can use your own looks. It is at an early stage and off by default. Switch it on under **Settings → Appearance → Desktop mode**. The widgets cannot be operated by keyboard or screen reader. Details are in the User Manual, chapter 7.

### What do I need to watch out for when updating from 1.7.3?

Back up the folder `%APPDATA%\ELLA` first (with E.L.L.A. closed) and preferably run `ELLA-Setup-1.8.0.exe` **by hand**. If you use the update button in 1.7.3, a visible installer window appears during the update (E.L.L.A. then starts through the checkbox on the final page), and the free space is checked before the old version is removed. After an abort you restart E.L.L.A. yourself. If the program is missing afterwards, run the setup by hand again; your data in `%APPDATA%\ELLA` stays. Limit: if antivirus software interferes after the removal, the old version can be gone anyway. No test run of this jump with the 1.8.0 installer is documented. Details: User Manual, chapter 17.

### What happens to my database?

Since 1.7.8 E.L.L.A. ships MariaDB 11.8 instead of 11.4. At the first start after the update from 1.7.3 or older E.L.L.A. copies the data folder to `%APPDATA%\ELLA\mariadb-backup` (free space of 1.1 times the data folder plus 512 MiB is needed) and then converts it; this start takes longer. If there is not enough space or the copy fails, nothing is converted. The backup contains personal data, is visible and can be deleted under **Settings → About E.L.L.A.**, and is removed after 14 days. As long as the conversion is unfinished (failed, interrupted or not begun), both backups (the first and the latest) are not removed automatically. From 1.7.9 the 14-day period only starts once the conversion has succeeded, and **About E.L.L.A.** warns before you delete the first backup: it is your way back.

### Can I go back to 1.7.3?

Only by hand: uninstall, replace the data folder with the backup, then install 1.7.3. Anything saved after the backup is lost. **In the Store version uninstalling also deletes the backup** – copy it out of the package folder first. The exact order is in the User Manual, chapter 17.

### Does E.L.L.A. check for updates by herself?

No. A check happens only when you press the button. No data about you or your computer is transmitted.

### Do I have to download the whole installer for every update?

No. E.L.L.A. downloads only the parts that have changed. In return she keeps a copy of the last installer on your computer: about 1.2 GB.

### I have a version before 1.6.9. How do I get up to date?

The in-app update exists from version 1.6.9. Download the installer for 1.6.9 or newer once by hand and run it. Your data is preserved. After that every further update works inside the program.

### I got E.L.L.A. from the Microsoft Store. How do I get updates?

Through the Store. It installs updates by itself or via “Library → Get updates”.

### The update fails. What now?

E.L.L.A. names the reason: connection interrupted, file damaged or not enough disk space (with separate drives about 4 GB are needed on the drive of the program and 5 GB in the temp folder; if both are on the same drive, about 6 GB in total). From 1.7.9 the copy of the setup comes on top: up to about 1.2 GB, usually on the drive of the temp folder (on a drive of its own up to about 2.2 GB there); with everything on one drive up to about 7.5 GB in total. Try again. If it still does not work, download the installer by hand through the link shown.

### After the update E.L.L.A. is gone or still runs the old version.

The installer runs with a window. If it stops or shows no message, start the downloaded installer by hand: `%LOCALAPPDATA%\@elladesktop-updater\pending\ELLA-Setup-<version>.exe`, double-click, “For all users”. Your data and license are preserved, and no new onboarding is needed. For a file started by hand Windows warns about an “unknown publisher” (the installer is not signed): **More info → Run anyway**. If an antivirus program disturbs the installation, add an exception for the installer.

---

## 18. Troubleshooting

### E.L.L.A. does not answer.

| Cause                         | Solution                           |
| ----------------------------- | ---------------------------------- |
| Language model not loaded yet | Wait – the orange bar shows it     |
| Database not started          | Click “Retry” or restart E.L.L.A.  |
| Cloud key invalid             | Check the key under Settings → LLM |

Say “Run self-test” – E.L.L.A. then checks her most important components and tells you the result.

### At the top it says “The local model isn't running right now …”.

E.L.L.A.'s own Ollama is not running. With a cloud key E.L.L.A. answers through the cloud provider – not in homework mode or offline mode and not in the **Local (Ollama)** mode. Otherwise the AI functions are unavailable. Saving memories and reading documents will work again once the model is running. Restart E.L.L.A. She never uses another Ollama on your computer (User Manual, chapter 16).

### A model is locked. Why?

E.L.L.A. remembers check values of her models. If a model deviates from them, she locks it and shows a dialog. There you reload the model or explicitly release the deviation (not in homework mode). For the memory model you can restore it from the package.

### I am coming from 1.7.2 or older. What else changes?

Back up the data folder first. Default rules changed in 1.7.2 are reset once at the first start; check them under **Settings → Rules**. Everything from before lands in the first profile “Standard”. Details: User Manual, chapter 17.

### E.L.L.A. only talks instead of doing something.

She only gets tools when your message shows what it is about. In plain conversation the local model has none. Name the thing: “Open the calculator”, “Set the volume to 30 percent”, “Search the internet for …”.

### Speech recognition does not work.

1. In Windows, check under Privacy → Microphone whether apps may access the microphone.
2. Check under **Settings → Tools → Voice input** which mode is selected. In wakeword mode a notice there also tells you if wakeword detection is not available.
3. The first time, E.L.L.A. downloads the speech recognition (about 945 MB, bar “Setting up speech recognition (one time)”). You need the internet for this. If she reports that it could not be loaded, check the connection – she tries again with the next voice input.
4. Type your request as a test. That shows whether the problem is the speech recognition.

### At the top it says “The memory model is missing …”.

Without this model E.L.L.A. stores no memories and reads no documents – not even with a cloud provider. Restart E.L.L.A. with an internet connection and she downloads it.

### E.L.L.A. does not speak.

Check under **Settings → LLM → Voice output (TTS)** whether voice output is switched on. In deaf mode it is hidden. The German Microsoft voice needs the internet; without internet, switch on offline mode, then the Windows voice speaks.

### The connection to Google fails.

- Are the client ID and secret entered without spaces?
- Is the type “Desktop app” selected in the Google Cloud Console?
- Delete the file `%APPDATA%\ELLA\google-token.json` and connect again.

### A setting was not applied.

Many settings take effect only after clicking **Save** at the bottom of the page. If it worked, the button shows “Saved ✓”. If it says “Not saved (…)”, the message gives the reason – then try again. The choice of mode and provider under **Settings → LLM** takes effect immediately; key fields are saved with **Save**.

### Where do I find details for a support request?

Under **Settings → About E.L.L.A.** you copy the most important details about your system. The startup log is here:

- **Installer version:** `%APPDATA%\ELLA\ella-startup.log`
- **Store version:** `%LOCALAPPDATA%\Packages\<package>\LocalCache\Roaming\ELLA\ella-startup.log` – `<package>` is the folder whose name contains “E.L.L.A.”.

---

_E.L.L.A. v1.8.0_

_Further documentation: [User manual](bedienungsanleitung.md) – [Hardware](hardware.md) – [Network connections](network.md) – [Plugins](plugins.md)_
