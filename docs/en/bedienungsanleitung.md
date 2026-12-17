# E.L.L.A. – User Manual

Version 1.8.0 – as of 17 December 2026

1.8.0 brings desktop mode (early stage, off by default); 1.7.9 had brought Claude and Hetzner as additional cloud providers. If you are coming from 1.7.3 or older, read chapter 17 before updating.

This manual explains how to set up and use E.L.L.A. Every section stands on its own – you can start reading anywhere.

**Tip:** You can give this manual to E.L.L.A. herself. After that she answers questions about how to use her right in the chat. Chapter 2 explains how.

---

## 1. What is E.L.L.A.?

E.L.L.A. stands for _Embedded Local Logic Agent_. She is a personal AI assistant for Windows 10 and 11 that runs on your own computer. You write or talk to her in plain language, and she gets things done on your PC: opening programs, finding files, reading documents, creating appointments, looking things up on the internet and much more.

The language model runs locally through Ollama. Your conversations, your memory and your settings stay on your computer. Some features need the internet (for example weather, web search and the German voice). Chapter 19 lists them, and [Network connections](network.md) describes them in detail.

Optionally you can enter your own key for a cloud provider: OpenAI, Claude (Anthropic) or Hetzner AI Inference. E.L.L.A. can then also use a model from that provider, for instance on computers without a strong graphics card. Local stays the default; before you first use a provider, E.L.L.A. asks for your consent (chapter 16).

---

## 2. Teaching E.L.L.A. this manual

E.L.L.A. can read documents and remember what they say. If you give her this manual and the FAQ, she knows herself best and answers questions such as “How do I change the appearance?” or “How do I create a plugin?” right in the chat.

How to do it:

1. Download the files `bedienungsanleitung.md` (the manual) and `faq.md` from the public E.L.L.A. project on GitHub: <https://github.com/AndreZ1971/E.L.L.A.-Embedded-Local-Logic-Agent/tree/main/docs/en>. Click the file there and then the download icon at the top right (“Download raw file”). Save both in a folder on your computer, for example `Documents\ELLA`.
2. Open **Settings → Tools** and go to the section **Local RAG — Document Knowledge**.
3. Under **Individual Documents** click **Add file** and choose the file. Repeat this for the second file.
4. E.L.L.A. reads the files and tells you in the chat when she is done.

After that, just ask. E.L.L.A. pulls in the matching passages automatically.

The public project always holds the versions for the latest release, along with the list of what is new. After an update it is worth downloading the new versions and adding them again. That way E.L.L.A. learns about the new features too.

---

## 3. Installation and first start

### Installation

1. Run the setup file `ELLA-Setup-<version>.exe`.
2. Choose the installation folder. The default is `C:\Program Files\E.L.L.A`.
3. The installer brings everything E.L.L.A. needs. You do not have to install anything else.

The installation takes a few minutes because the database, Ollama, the memory model and other components are included. Depending on your Windows settings, Windows may show a security notice when the installer starts.

E.L.L.A. is also available in the Microsoft Store. The Store version is installed and updated through the Store.

The local speech recognition is not part of the package. E.L.L.A. downloads it once, the first time you speak to her (chapter 6).

### The first start

On the first start E.L.L.A. guides you through the setup:

1. **Language** – German or English for the interface.
2. **Terms of use** – read and accept the EULA.
3. **License** – enter your license key (`ELLA-XXXX-XXXX-XXXX-XXXX`).
4. **Name** – how E.L.L.A. should address you.
5. **Directive** – the four basic rules E.L.L.A. always follows (chapter 18).
6. **Hardware and language model** – E.L.L.A. reads the processor, graphics card and memory and suggests a suitable language model. You confirm the suggestion or choose differently, even without any local model. No language model is downloaded before you have agreed; after that the download runs in the background.
7. **Voice** – four voices in German, English, Spanish and French, each with a sample.
8. **Location** – for weather and local information. You can skip this step.

The first start takes longer than later ones because E.L.L.A. sets up her database. On slow computers this can take a few minutes – E.L.L.A. waits that long.

If E.L.L.A. still does not get going, she shows an error screen: “E.L.L.A. is not starting” or “Settings could not be loaded”. Your settings and data are not lost, and the setup does not start over. Click **Retry** or restart E.L.L.A. The screen also shows the path to the startup log (chapter 21).

### The one-time model download

After the setup E.L.L.A. downloads the chosen language model once. The default model is about 5 GB. A bar shows the progress: amount downloaded, speed, percent and the estimated time left. You can already look around in E.L.L.A. during this time; she can answer only after the download.

If the connection drops, E.L.L.A. resumes the download where it stopped.

The memory model, which E.L.L.A. uses to organize memories and documents, comes with her. It does not have to be downloaded (chapter 5).

### Starting with Windows

By default E.L.L.A. does not start automatically with Windows. To switch it on:

- **Installer version:** Right-click the E.L.L.A. icon in the notification area of the taskbar and tick **Autostart**.
- **Store version:** Here Windows decides. Open **Settings → Apps → Startup** in Windows and switch E.L.L.A. on there (or in Task Manager under **Startup apps**). In the menu of the E.L.L.A. icon in the notification area, **Autostart (Windows-Einstellungen) …** opens this page directly (the menu is in German).

### The license

Without an active license E.L.L.A. does not work. Instead of the chat you see the license window, where you enter your key. The key has the format `ELLA-XXXX-XXXX-XXXX-XXXX`; capitals, lower case and spaces do not matter. If something is off when you enter it, E.L.L.A. tells you at once that the format is wrong, without asking the license server.

If activation works and the setup is already complete, you land directly in the chat.

**If the license window appears with a notice**, the reason is shown above the input field:

- **Revoked:** The license has been revoked. You can enter a different key.
- **Not confirmed:** The license could not be checked. Enter the key again.
- **Different device:** The license was set up for a different device, and the period for reassigning it has ended. Enter the key here again.
- **Older activation:** Activations from older versions expire on 30 June 2027. Enter your key again and it will be checked anew.

**Changing computers and the grace period.** If E.L.L.A. notices that the license was set up for a different device (for example after moving to a new computer or a major hardware change), she keeps working normally for 30 days and tries to reassign the license. A strip with the time left appears once at the start; under **Settings → About E.L.L.A. → License** it stays visible. If the reassignment does not work, release the license on the old device and activate it here again. If E.L.L.A. could not reach the license server at all during this time, she will not lock you out.

**No network, no server.** If the license server cannot be reached, the license stays active. It is locked only if the license has been revoked, the check fails or a time limit (grace period, cut-off date) has run out. The lock is an honesty lock, not copy protection.

**Offline mode.** In offline mode E.L.L.A. never asks the license server. Activating, changing the key and releasing are blocked. If you end up in the license window while offline mode is on, the window has a **Switch off offline mode** button. Afterwards you can switch it on again.

**Changing the key and releasing the license** are under **Settings → About E.L.L.A. → License**:

- **Change key:** Your current key stays valid until the new one has been checked and accepted. Then E.L.L.A. releases the old key for this device on the server. If that does not work, she says so, and the place of the old key stays in use.
- **Release license on this device:** for example before moving to a new computer. E.L.L.A. is then no longer activated here. If the device is not online at that moment, the license is only removed here, and its place on the server stays in use.

If a key is already active on all allowed devices, release the license on another device and try again.

---

## 4. Chatting with E.L.L.A.

Just write in plain language. There are no commands and no special syntax.

Examples:

- “What will the weather be like tomorrow?”
- “Open Chrome and Spotify.”
- “Summarize this PDF.”
- “How much disk space is left?”

### What you see in the chat

- **Tool notes:** Below each answer you see which tools E.L.L.A. used. You always know what she did.
- **Red notice:** If E.L.L.A. refuses something because it violates the Directive or one of your rules, a red notice appears with the reason.
- **Confirmation:** Before consequential actions (for example deleting files, shutting down or taking a photo with the webcam) E.L.L.A. asks and waits for your confirmation. The question shows the full text, even for long commands or lists, in every appearance, Aura included. A confirmation is valid only for exactly the question shown. The card expires after 10 minutes, and it closes as soon as you send a new message; nothing is executed then.
- **Thumbs up / thumbs down:** Your rating teaches E.L.L.A. what you like.
- **Notice bars:** Colored bars show when something special is active, such as offline mode, browser control or the clipboard history.
- **“from memory, not looked up”:** This note appears below an answer when you asked for a fact and E.L.L.A. answered it without a tool – that is, from what the language model has learned. Such answers can be wrong, especially for names, numbers and dates.
- **“did not work”:** This note appears below an answer when E.L.L.A. used tools but none of them returned a result.

Answers that rest on a tool result, and ordinary conversation, carry no note.

### Having her look it up

If E.L.L.A. is not sure about something, she says so and offers to look it up. A short “Yes” or “Look it up” is then enough – she searches for the question you just asked. This works for the next five minutes.

You can also ask that way from the start: “Search the internet for …”

### E.L.L.A.'s character

E.L.L.A. has a fixed character: calm and thoughtful, warm, slightly cheeky with dry humor, and honest. When you are having a bad time, she leaves the teasing out.

- **What adapts:** how much she says, how detailed and at what pace. Feel free to tell her “Answer more briefly” or “Fewer jokes, I need to concentrate”.
- **What does not adapt:** who she is. To “From now on you are …” or “Answer only formally from now on” she says briefly that she stays the way she is. She does not store such instructions as a memory either.

### Language and breaks in the conversation

E.L.L.A. answers in the language you write in: an English message gets an English answer, a German one a German answer.

If more than half an hour passes between two messages, a new conversation begins for the language model. The older messages stay visible in the chat but no longer feed into the next answer. Anything that should last belongs in memory (chapter 5).

The language model is not told when you last wrote or how long you were away. So E.L.L.A. does not comment on your breaks in her answers. The “Break” and “Welcome back” notices from chapter 14 are separate messages that you can mute.

### Changing settings in conversation

You can change a few settings in the chat: the provider and the model, the kind of voice input, reading aloud (on or off), the length of the history and your name. Examples:

- “Stop reading everything aloud.”
- “Call me Alex from now on.”

E.L.L.A. only changes a setting when your message is about it, and only to valid values. Everything else you set in **Settings**.

### Conversation and tasks

In plain conversation the local model uses no tools. Which tools E.L.L.A. gets for a message depends on what the message is about. So name the thing: “Open the calculator”, “How full is my hard drive?”, “Search the internet for …”.

**With a cloud provider** (OpenAI; from 1.7.9 also Claude and Hetzner) the model gets tools that create, change, start or open something only when your message fits them. Reading tools as well as web search, fetching web pages, location, clicking, typing, navigating and tabs in the browser and plugins are exempt; all other locks still apply. From 1.7.9 it also gets the weather tool only when your message fits it. **In 1.7.8** a freely worded follow-up reply gets no tool that creates something; put the request in one sentence there.

**Answers to a question about a missing detail (from 1.7.9):** If E.L.L.A. asks, for example, “What should I add as the task?” and you answer in 15 words at most, she gets the creating tools of your request along with it (task, reminder, alarm, appointment, remember). Remembering is added only if you had explicitly asked her to remember something. Your answer must not be a refusal (“no”, “never mind”, “forget it”) or a question. After foreign content (next section) this does not apply.

**Short answers to a question:** If E.L.L.A. asks back and you answer with nothing but a yes, a time or a number (six words at most, for example “Yes please” or “At 6 pm”), she gets the tools of your original request along with it, locally and with a cloud provider (OpenAI; from 1.7.9 also Claude and Hetzner). Your message before her question counts even if it was merely a statement. Nothing that deletes or empties without a confirmation card, and nothing that records or reads the screen, is added this way. After foreign content (next section) this does not apply.

### Foreign content gives no orders

Everything E.L.L.A. reads from outside is, to her, only information and never a command: web pages and search results, e-mails, calendar entries, file contents, documents from the document knowledge, the clipboard, text from the screen and plugin answers. Names that anyone can choose freely count too – file names, the title of the track that is playing, entries in the event log, devices on the network and Wi-Fi names.

Once E.L.L.A. has read something like that, a stricter protection applies for the running conversation (until a break of half an hour, chapter 4):

- **She acts only on your request.** Tools that change, send or open something are offered only when your own message fits them. The text she read cannot trigger them. (With a cloud provider – OpenAI, from 1.7.9 also Claude and Hetzner – the browser steps click, type, back/forward/reload and tabs are always offered; clicking and typing are checked against your message when executed.) A brief “Yes please” is not enough then either – say the request again.
- **You name the addresses.** She opens an internet address only if you named it. A bare site name such as “Open YouTube” she accepts only if it ends in de, com, org, net, io, at, ch, eu or info. If in doubt she asks.
- **Remembering only after a question.** If she wants to store something after such content, she shows you the text and asks. Without your explicit wish to remember, she stores nothing. If the text is in your own message, she does not ask.
- **No learning examples.** A thumbs up on an answer that involved foreign content counts as a rating, but creates no preference and no learning example.
- **No chains in one message.** “Find file X and delete it” in a single message does not work. Write it as two messages.

This is a layer of protection, not a guarantee. If you ask E.L.L.A. for something yourself in such a conversation, she can still take the details it needs (path, recipient, content) from the text she read; check the confirmation before you accept. With reading tools she can still read files in such a conversation, and search terms go to the search provider (in such a conversation DuckDuckGo, not the OpenAI web search).

### Self-test

If something seems wrong, say: “Run self-test.” E.L.L.A. then checks her most important components and tells you the result.

---

## 5. Memory and notes

### What E.L.L.A. remembers

E.L.L.A. remembers things across conversations. You can teach her something on purpose:

- “Remember: I don't drink coffee in the morning.”
- “What do you know about me?”
- “Forget that I don't drink coffee.”

Before E.L.L.A. forgets something, she shows you the memory she found and asks. It is deleted only after you confirm.

She also recognizes connections. If you say “My son's name is Max” and later “Max goes to Einstein High School”, she can answer the question “Which school does my son go to?”

Credentials such as passwords, keys, IBANs and credit card numbers are made unreadable before they are stored. E.L.L.A. therefore knows no passwords and does not name any.

Anything that would change E.L.L.A.'s character is not stored either (see chapter 4). Wishes about form – “prefers short answers” – she does remember.

Every memory belongs to the profile in which it was created.

**Evaluating locally first.** If the provider is set to **Auto**, E.L.L.A. also evaluates locally first when memorising. A sentence goes to a cloud provider for evaluation only if a cloud provider is chosen or the answer itself came from there, and then redacted (pattern matching, no guarantee).

**Duplicates.** A memory counts as a duplicate only if it is similar to an existing one and states the same fact, during cleanup too. Changed details are kept this way; in return fewer real duplicates are detected.

If E.L.L.A. read foreign content shortly before (for example a web page or an e-mail), she stores something only after asking and shows you the text (chapter 4, “Foreign content gives no orders”).

### The “Memory” page

The **Memory** page shows everything E.L.L.A. has stored. The entries are sorted into categories: about you, preferences, people, places, projects, system, notes and unsorted. You can add and delete entries by hand. A diagram shows how the memories relate to each other.

The **Observations** section holds the results of plugins for which you switched on “Remember results” (chapter 10). You delete them one by one or all of a plugin at once.

### The memory model

To store and find memories and to read documents, E.L.L.A. needs a small model of its own, the memory model. It always runs on your computer, even when you use a cloud provider. The memory search always stays local. E.L.L.A. brings it along and sets it up on the first start. If it is missing from the model folder of E.L.L.A.'s own Ollama, she downloads it at startup and shows the progress.

If it is still missing, the notice “The memory model is missing …” appears at the top of E.L.L.A. While it is shown, no memories are stored and no documents are read. Restart E.L.L.A. (with an internet connection) and she downloads it.

### Notes

A note is a memory that you explicitly create as a note:

- “Make a note: water the flowers on Friday.”
- “Delete the note about the flowers.”

In the HUD and Aura appearances you can show the latest notes below E.L.L.A. (**Settings → Appearance → Notes below Ella**). There you create a note with “+” and delete it with “×”.

### Several people

Under **Settings → Google & Profiles** you create profiles. A profile can be protected with a PIN.

Every profile has its own memory, its own learning examples and observations, its own **chat history**, its own chess games and its own **name and place**. The two fields **Your name** and **Your city** (section “Name and city for this profile”) for the currently active profile are in the same tab. A new profile starts without a name. The details belong to the profile only; for the greeting, the weather and “Where am I?” E.L.L.A. reads them from there.

If you come from an older version: everything that belonged to no profile before (memories, chat history, name, place) is in the first profile, “Standard”, after the update. If a profile with a PIN was active at startup, E.L.L.A. starts in “Standard”. A profile's PIN protects only the switch into the profile, not the reading of its data on your computer.

In homework mode, profiles can be neither created nor switched nor deleted (chapter 15).

### Backup

Under **Settings → Backup** you save memories, rules, alarms, tasks and setups to a file and load them again later, for example on a new computer.

- The backup applies to the **active profile**: it contains only that profile's data, and on loading everything lands in the active profile, even if the file says otherwise.
- **Replace** replaces only the memories of the active profile (with their connections, learning examples and observations). Rules, alarms, tasks and setups are **only added**, never deleted: existing rules stay untouched, alarms and tasks that already exist are skipped. E.L.L.A. rejects an empty file.
- In homework mode nothing can be loaded.
- Mood notes (chapter 15), reflections, weekly reports, milestones and curiosity questions are not in the backup. **Replace** loses the notes on the replaced memories.
- A backup counts as trustworthy: rules from it are only added and are not checked as strictly as rules you create in the settings. Load only files you saved yourself.

---

## 6. Speaking and listening

### Voice modes

Under **Settings → Tools → Voice input** you choose how E.L.L.A. listens:

| Mode           | Meaning                                                 |
| -------------- | ------------------------------------------------------- |
| **Off**        | E.L.L.A. does not listen.                               |
| **Manual**     | She listens only when you press the microphone button.  |
| **Wakeword**   | Say “Ella” – then she listens and answers.              |
| **Hands-free** | She listens all the time.                               |
| **Dictation**  | What you say is typed into the currently active window. |

### Speech recognition

E.L.L.A. recognizes speech on your computer. The model for it (about 945 MB) is not in the installer. E.L.L.A. downloads it once: if a voice input mode is switched on, already at startup, otherwise with your first recording. A bar at the top of E.L.L.A. then shows “Setting up speech recognition (one time)” with the progress. After that the model sits in your E.L.L.A. data folder and is not downloaded again.

- **Without internet** the very first local voice input does not work. If the download fails, E.L.L.A. tries again with the next voice input.
- **With OpenAI:** If **OpenAI** is your chosen cloud provider and a key is stored, your recordings go to OpenAI. With **Auto**, OpenAI steps in only if the local speech recognition does not work and a key is stored. With Claude or Hetzner speech recognition always runs locally. In offline mode and in homework mode no recordings go to the cloud.

### The wakeword “Ella”

Say “Ella” followed straight away by your request: “Ella, what will the weather be like tomorrow?” If you say only “Ella”, she waits up to 15 seconds for your request.

E.L.L.A. recognizes the wakeword on your computer, without any extra program. Then she checks the recognized text to see whether it really says “Ella”. Only then does your sentence go to her. If it shows a similar word such as “Ellen” or “Hella”, nothing happens. For this check the wakeword needs the speech recognition too.

If wakeword detection is not available, **Settings → Tools → Voice input** shows a notice with the reason. E.L.L.A. then does not react to “Ella”.

In wakeword mode you can keep talking for 8 seconds after an answer without saying “Ella” again.

### When the microphone is open

The voice status appears in all views. If the window is **closed (in the notification area) or minimised**, the following applies:

- **Wakeword** keeps running.
- **Hands-free** pauses.
- **Dictation** runs only if you started it with the keyboard shortcut.
- A running **manual recording** ends and is processed.

As long as the microphone is open, the E.L.L.A. icon in the notification area shows a **red dot** and the tooltip “E.L.L.A. – microphone on”; further notes follow after “ · ”. A running manual recording is **discarded** if you leave the chat or switch on deaf mode. Deaf mode has its own rules (chapter 15).

### Interrupting E.L.L.A.

You can interrupt E.L.L.A. at any time while she is speaking. Say “Stop”, “Quiet” or “Shut up”.

### Dictating into other programs

In dictation mode E.L.L.A. types your words into whichever window is active – Word, a browser or an email program. You switch it on in the settings or with the shortcut `Ctrl+Alt+Space`. If another program already uses the shortcut, E.L.L.A. tells you at the top of the window and suggests free ones. You can change it under **Settings → Tools** while the voice mode is set to dictation. If you like, E.L.L.A. corrects the spelling before inserting. The contents of your clipboard are preserved.

### Voices

E.L.L.A. speaks German, English, Spanish and French. You choose the voice during setup or later under **Settings → LLM → Voice output (TTS)**.

- **English, French and Spanish** are spoken by a local voice on your computer.
- **German** is spoken by a Microsoft voice. The text being read aloud is sent to Microsoft servers.
- **In offline mode** E.L.L.A. speaks German with the voice built into Windows. Nothing is sent then.

---

## 7. Appearance

Under **Settings → Appearance** you choose how E.L.L.A. looks:

- **Calm** – the plain dark design with a sidebar. This is the default.
- **HUD** – a technical look with data panels left and right and a glowing orb in the middle.
- **Aura** – a warm pinboard with notes, handwritten and inviting.
- **Presentation** – full screen for demonstrations. Only the orb and the last answer are visible. Private content such as emails and file paths is hidden. Press `Esc` to leave the view.

If the computer is not powerful enough for an elaborate appearance, E.L.L.A. stays on “Calm” and tells you so. In blind mode and in homework mode “Calm” always applies as well.

### The orb

The orb shows what E.L.L.A. is doing: ready, listening, thinking, speaking, using the cloud or offline. Each state has its own color and movement.

### HUD: panels left and right

In the HUD you choose under **Settings → Appearance** which panels (widgets) appear on the left and right:

| Panel              | Shows                                                                   |
| ------------------ | ----------------------------------------------------------------------- |
| **System**         | Load of processor, memory, graphics card and disk                       |
| **Monitors**       | Connected screens                                                       |
| **Routines**       | Your setups with a “Run now” button                                     |
| **Directive**      | The four basic rules                                                    |
| **Clock & Time**   | Time, next alarm, next reminder                                         |
| **Tasks**          | Open tasks to tick off                                                  |
| **Emails**         | The latest emails and the number of unread ones                         |
| **Music**          | Current track, buttons for playback and volume                          |
| **Fine-Tuning**    | Status of the personal model                                            |
| **Memory**         | Number of memories and the most recently stored ones                    |
| **Cloud requests** | How often E.L.L.A. used cloud providers today, by provider and for what |
| **Network**        | Newly opened ports and new devices of the last 24 hours                 |
| **Notices**        | E.L.L.A.'s latest messages, with a button to mute them                  |

There is also a fourteenth panel, **Self-image**: her condition (only with the Body awareness switch), the classification of answers about facts or tasks over the last 7 days and the latest milestone (only with the Growth switch). It is not selected by default.

If not all panels fit into a column, a paging bar appears. Pages change only when you click.

### Aura: the pinboard

In Aura the same panels hang on a pinboard as notes. In addition there are:

- **Picture above Ella** – a note to which you pin a picture of your own. Click “Choose a picture”. The picture stays on your computer and is not sent to anyone.
- **Notes below Ella** – your latest notes (chapter 5).

You switch both on and off under **Settings → Appearance**.

### Desktop mode (from 1.8.0)

Desktop mode is at an early stage and may still change. It has not been tried yet in the installed program, in the Store version or after updating from 1.7.9.

Desktop mode shows widgets from the HUD directly on your Windows desktop, no matter which appearance you have chosen in E.L.L.A. It is off by default. Next to the widgets, clicks pass through to whatever is underneath. Without an active license, a completed setup or the database, no widgets appear, and there is no message about it.

_[Screenshot to follow: Windows desktop with widgets in desktop mode]_

**Turning it on.** Open **Settings → Appearance**, section **Desktop mode**, and choose **On**. Changes take effect after a few seconds. **Off** turns it off again.

**Style.** The desktop widgets appear in the **HUD** style; **Aura** will follow and cannot be selected yet.

**Choosing widgets.** Under **Show widget**, click every widget you want to see; a second click removes it. All HUD panels except **Fine-Tuning** are available. **Clock & Time**, **System**, **Routines** and **Directive** are selected by default. With no widget selected, desktop mode shows nothing, unless you have turned on the living wallpaper (see below).

Every selected widget keeps fetching its data, also with **Count only**; for the Emails widget this means Outlook or Thunderbird is read. While the widgets are hidden, no data is fetched.

**Layers.** Each selected widget has a row below where you choose its layer:

| Layer              | Behavior                                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **On the desktop** | Sits behind all windows. This is the default.                                                                       |
| **Normal**         | Behaves like a window: other programs can cover it. If you grab it by the handle at the top, it comes to the front. |
| **Always on top**  | Stays above the other windows.                                                                                      |

**Full-screen pause.** If Windows reports full screen, a game or a presentation, the widgets on **Always on top** give way on all monitors. Otherwise they give way only on the monitor that the currently active window covers completely. If you switch to another window, they can reappear. A normally maximized window does not count.

**Private content.** By default E.L.L.A. holds private content back. In the row of these widgets a button for this is active:

| Button                    | Widgets                                 | Held back                                    |
| ------------------------- | --------------------------------------- | -------------------------------------------- |
| **Count only**            | Tasks, Emails, Memory, Network, Notices | the entries themselves; you see numbers only |
| **Without program names** | Monitors                                | program names and monitor names              |
| **Without texts**         | Clock & Time                            | texts of alarms and reminders                |
| **Without titles**        | Music                                   | title, artist and album                      |

To see the content, click the button to switch it off. The other widgets have no such button. The names of your routines, the alarm and reminder times and the details in **Self-image** are not held back.

**Caution:** Visible widgets show up in screen sharing and screenshots on every layer. They can also be contained in screenshots that E.L.L.A. takes for you herself and may send to the cloud provider. Released private content on **Always on top** lies above everything else. E.L.L.A. does not detect screen sharing without full screen. Hide the widgets with `Ctrl+Alt+H` first.

**Using the widgets.** On the widgets you can:

- start a routine. This takes two clicks: the first shows **Start?** (for 4 seconds), the second starts it. A double click is not enough. One click cancels a running routine. If two setups have the same name, neither can be started from the desktop.
- control music and change the volume, also with **Without titles**.
- tick off tasks and mute notices, but only if you have switched **Count only** off for these widgets.

**Moving and docking.** Drag a widget by the handle at its top edge, also to another monitor. With **Dock widgets to fixed places** (on by default) it snaps into place near a fixed spot; there are three on the left and three on the right. Hold Shift while releasing and it stays exactly where you drop it. E.L.L.A. remembers the positions per monitor arrangement. **Reset positions** discards them after a confirmation; your selection and layers stay. Widgets in fixed places stack according to their actual height; if a column no longer fits at the bottom, the upper ones move up. If you drag a widget onto the place of a switched-off one, that widget's remembered place is discarded.

**Hiding.** `Ctrl+Alt+H` hides and shows all widgets. You can do the same with **Hide desktop widgets** in the menu of the E.L.L.A. icon in the notification area. After a restart the widgets are visible again. If the shortcut is already in use, E.L.L.A. tells you and does not register another one. Free it, then turn desktop mode off and on again.

**Microphone sign.** While the microphone is open, the widget windows show the sign **Microphone on**, even when the widgets are hidden. Without any selected widgets there is no sign on the desktop, and the living wallpaper shows none. Other windows or a full-screen program can cover the sign. The reliable indicator is the red dot on the notification area icon (chapter 6).

**Calm display.** In homework mode, in blind mode and with the Windows setting for reduced motion, the widgets are shown without motion.

**Homework mode.** Private content stays held back and cannot be released. Everything else in this section can still be changed.

**Emergency switch.** It (only outside homework mode) turns desktop mode off and resets its settings. Saved positions stay.

**If something does not work.** If the desktop shows **No connection to E.L.L.A.**, E.L.L.A. is not responding in the background at the moment. If the widgets fail repeatedly, they stay closed; turn desktop mode off and on again.

**Limits:**

- The widgets are meant for the installed E.L.L.A. app. Neither the installed version nor the Store version has been tested yet.
- The widgets on the desktop cannot be operated by keyboard or screen reader.
- Each additional layer in use (**Normal**, **Always on top**) needs more memory: measured with two monitors, about 110 MB of private memory per layer.
- Screen sharing without full screen is not detected.

#### Living wallpaper

The living wallpaper shows E.L.L.A. as an orb behind your desktop icons. It also runs without widgets and leaves your Windows wallpaper untouched. Turn it on under **Settings → Appearance → Desktop mode** in the section **Living wallpaper**.

_[Screenshot to follow: the orb as living wallpaper behind the desktop icons]_

**States.** The orb shows whether E.L.L.A. is ready, listening, thinking or speaking; each state has its own color. When ready, it draws 15 frames per second, otherwise 30.

**Monitor.** Choose **Main monitor** (default), **All monitors** or a single monitor. Whether the orb or the **Holo avatar** appears there is chosen under **Look** (see below).

**When the wallpaper rests.** Drawing costs power and processing time you are not using at that moment. So the wallpaper stands still (no drawing) while

- a full-screen or maximized window covers this monitor (other monitors keep running),
- the screen is locked,
- the computer is asleep,
- the display is off,
- the battery is below 20 % with no mains power connected, or battery saver is on. It then shows a still image; from 25 % or on mains power it runs again.

The same section shows the current reason as text. If E.L.L.A. cannot detect a reason on your computer, that is shown there too, and the wallpaper does not rest for that reason.

**If something does not work.** If the wallpaper cannot be attached, the section says so; the widgets keep running. If Windows restarts the Explorer, the wallpaper attaches itself again. If that fails several times, it stops; turn it off and on again.

**Lively and similar programs.** If a wallpaper program such as Lively is already running, the orb may sit over its background and partly cover it. How the two stack has not been checked. If in doubt, turn one of them off.

**Memory.** Measured on one computer (one run, two monitors): one wallpaper window needs about 100 MB of private memory, a second one about 125 MB more.

#### Desktop look

The desktop look sets how the orb and the widgets look on the desktop. It applies to desktop mode only; the look in the program window stays as it is. The built-in **HUD** is fixed and cannot be changed. Your own looks are copies of it.

**Changing it.** Open **Settings → Appearance → Desktop mode**, section **Look**. Click **Customize (creates a copy)** and change the accent color, **Position of the orb**, the state text, smooth display or the display (orb or holo avatar). Every change runs at once as a preview on the desktop and ends by itself after 60 seconds. It is only saved with **Apply**; **Discard changes** takes it back. **Back to HUD** selects the built-in look again. **Delete look** removes the copy, and the HUD applies. If its folder holds other files, the folder stays and E.L.L.A. says so. All other values (colors, fonts, corners, your own font files, places) you change in the file or, partly, by request.

**Rename.** Every design of your own has a **Rename** button (never the HUD). It only changes the displayed name; folder, images, selection and unsaved changes stay. Allowed are 1 to 40 characters: letters (including Ä, Ö, Ü and ß, no other accents), digits, single spaces, `-` and `_`. Folder names stay without umlauts. The button is locked in homework mode. A copy of a design you named yourself takes that name plus “Kopie”, for example “Mein Büro Kopie”.

**Where it is stored.** Each look is a folder with a file `design.json` at `%APPDATA%\ELLA\desktop-designs\<name>\design.json`. In the Store version the data folder is elsewhere (usually under `%LOCALAPPDATA%\Packages\<package>\LocalCache\Roaming\ELLA`); **Open folder** in the Look section always opens the right one. The folder name consists of lowercase letters a-z, digits, `-`, `_` and inner spaces, at most 32 characters. `hud` and names reserved by Windows such as `nul` or `com1` do not count. After editing by hand, click **Reload**. If `%APPDATA%` lies on a network drive (UNC path), E.L.L.A. reads no looks; the HUD applies then.

**Layout of the file.** `design.json` is a plain JSON object in UTF-8, at most 8 KB, without nested objects, lists or comments. Only `name` is required; whatever is missing comes from the HUD. `null` is not allowed anywhere: leave the field out. Numbers are whole numbers without quotes. An unknown or duplicate field, a wrong type or a value that is not allowed rejects the whole file. Field names and values are German words and must be written exactly as shown.

| Field                 | Meaning                                      | Allowed values                                                                       | Without the field |
| --------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------- |
| `name`                | display name                                 | a-z, A-Z, ÄÖÜäöüß (no other accents), digits, single spaces, `-`, `_`; at most 40 characters| (required)        |
| `basis`               | what the look builds on                      | `"hud"`                                                                              | `"hud"`           |
| `darstellung`         | orb or avatar                                | `"kugel"` (orb) or `"holo"`                                                          | `"kugel"`         |
| `akzent`              | resting color of the orb                     | `#rrggbb`                                                                            | from the settings |
| `position`            | position of the orb                          | `"links"` (left), `"mitte"` (center), `"rechts"` (right)                             | `"mitte"`         |
| `zustandstext`        | text Ready, Thinking, Speaking under the orb | `true` or `false`                                                                    | `true`            |
| `fluessig`            | more frames per second                       | `true` or `false`                                                                    | `false`           |
| `farbe_flaeche`       | surface of the widgets                       | `#rrggbb`, dark                                                                      | HUD               |
| `farbe_rahmen`        | border of the widgets                        | `#rrggbb`                                                                            | HUD               |
| `farbe_text`          | text of the widgets                          | `#rrggbb`                                                                            | HUD               |
| `farbe_text_leise`    | secondary text of the widgets                | `#rrggbb`                                                                            | HUD               |
| `farbe_hintergrund`   | base color of the living wallpaper           | `#rrggbb`, dark                                                                      | HUD               |
| `schrift_titel`       | title font                                   | see **Fonts**                                                                        | HUD               |
| `schrift_text`        | text font                                    | see **Fonts**                                                                        | HUD               |
| `ecken`               | shape of the widget corners                  | `"schraeg"` (slanted), `"eckig"` (square), `"rund"` (rounded)                        | HUD               |
| `rahmen_staerke`      | thickness of the border                      | 1 to 4                                                                               | HUD               |
| `leuchten`            | strength of the glow, 0 is off               | 0 to 20                                                                              | HUD               |
| `schrift_titel_datei` | your own title font                          | file name `.woff2`                                                                   | none              |
| `schrift_text_datei`  | your own text font                           | file name `.woff2`                                                                   | none              |
| `bild_hintergrund`    | your own picture for the living wallpaper    | file name `.png` or `.webp`                                                          | none              |
| `bild_vordergrund`    | your own picture in front of the orb or figure | file name `.png` or `.webp`                                                          | none              |
| `bild_figur`          | your own figure for the Holo avatar          | file name `.png` or `.webp`                                                          | none              |
| `rahmen_bild`         | your own picture as widget frame             | file name `.png` or `.webp`                                                          | none              |
| `rahmen_schnitt`      | width of the edge strip in the frame picture | 1 to 128 (image pixels)                                                              | 32                |
| `rahmen_breite`       | width of the picture frame on the widget     | 4 to 32 (pixels)                                                                     | 12                |
| `widget_form`         | shape of the widget surface (`"weich"` = soft: no border and no slant, the edge fades out, the surface covers 85 % under the text, a frame picture is not shown) | `"kasten"` (box), `"weich"` | `"kasten"` |
| `schleier`            | strength of the darkening over the background picture; below 66 a fixed dark circle lies behind sphere and figure | whole number 30 to 66 (percent) | 66 |
| `platz_l0`            | place left top                               | widget ID                                                                            | not set           |
| `platz_l1`            | place left middle                            | widget ID                                                                            | not set           |
| `platz_l2`            | place left bottom                            | widget ID                                                                            | not set           |
| `platz_r0`            | place right top                              | widget ID                                                                            | not set           |
| `platz_r1`            | place right middle                           | widget ID                                                                            | not set           |
| `platz_r2`            | place right bottom                           | widget ID                                                                            | not set           |

**Fonts.** `schrift_titel` and `schrift_text` accept: `"system"` (system font), `"chakra"` (Chakra Petch, technical), `"jetbrains"` (JetBrains Mono, fixed width), `"fraunces"` (Fraunces, serif), `"hanken"` (Hanken Grotesk, plain), `"caveat"` (Caveat, handwriting), `"nunito"` (Nunito, rounded). A font file of your own takes precedence.

**Widget IDs** for the places, each at most once per file:

| ID          | Widget       | ID          | Widget         |
| ----------- | ------------ | ----------- | -------------- |
| `system`    | System       | `music`     | Music          |
| `monitors`  | Monitors     | `memory`    | Memory         |
| `routines`  | Routines     | `cloud`     | Cloud requests |
| `directive` | Directive    | `network`   | Network        |
| `clock`     | Clock & Time | `proactive` | Notices        |
| `tasks`     | Tasks        | `selfview`  | Self-image     |
| `mails`     | Emails       |             |                |

**Choosing background and frame.** In the **Look** section, **Choose background**, **Choose foreground** and **Choose box frame** let you pick a picture (PNG or WebP) from your computer; **Remove** takes it out again. E.L.L.A. puts a copy into the folder of the look, your file stays untouched. The frame goes around each single box, not around the screen; a darkening lies over the background picture. The foreground (PNG or WebP with transparent areas, meant for 16:9) is stretched to the whole area, lies over the background and the darkening and behind the figure and the status text; you only see background and foreground with the living wallpaper. With the built-in HUD a copy is created first and selected right away. A replaced or removed picture is deleted from the folder of the look, also one you entered there by hand, unless another field still names it. A new frame starts with the defaults for `rahmen_schnitt` and `rahmen_breite`. With unsaved changes and in homework mode the buttons are locked. The limits are in the table below; all files of a look together may be at most 16 MB. For the background image, JPEG (`.jpg`, `.jpeg`) is also allowed: it is converted to WebP when you pick it, and a JPEG is never stored; the foreground, the frame and the figure do not accept JPEG, nor do JPEG files copied in by hand. A rotation stored in the image data is ignored. These buttons have been checked on screen on the development machine, but not yet in the installed program; the JPEG support has been checked on the development machine. **Pictures that are too large are shrunk when you pick them** (background, foreground, frame and the figure picture). If the picture already fits, it stays unchanged. Otherwise E.L.L.A. makes it only as small as needed and stores the result as WebP; transparent areas are kept, otherwise it is rejected. After picking, a sentence with the numbers appears, for example "The image was too large and has been shrunk (6.9 MB, 2048 px → 31 KB, 512 px). The original file is unchanged." The file you picked is never changed. The source may be at most 40 MB, 8192 pixels per side and 50 megapixels; otherwise you see that the file is too large to shrink. This applies only to picking, not to files you copy into the folder of the look by hand: the limits in the table below apply there. If shrinking takes longer than 10 seconds it is stopped and nothing is changed.

**Widget shape and veil.** Below the pictures in the **Look** section you set **Box** or **Soft** and adjust the **Veil** (30 to 66 percent; 66 is the HUD value). The slider only writes when you let go of it (or release the key). The veil only has an effect with a background picture; with **Soft** a frame picture is not shown. With the built-in HUD a copy is created first and selected right away. If **Soft** does not reach enough contrast with the colors of the look, everything stays as it was. With unsaved changes and in homework mode the controls are locked. Checked on screen on the development computer (shape **Soft** with veil 45), not yet in the installed program.

**Your own files.** Pictures and fonts lie directly in the folder of the look, without subfolders. The file names only the name, never a path: lowercase letters a-z, digits, `-`, `_`, inner spaces, at most 32 characters, then the extension in lowercase (`rahmen.png`, not `Rahmen.PNG`). The content is checked, not just the extension.

| File               | Format                    | Limits                                  |
| ------------------ | ------------------------- | --------------------------------------- |
| Background picture | PNG or WebP, not animated | at most 6 MB, 4096 pixels per side      |
| Foreground picture | PNG or WebP, not animated | at most 2.5 MB, 4096 pixels per side    |
| Frame picture      | PNG or WebP, not animated | at most 512 KB, 1024 pixels per side    |
| Figure             | PNG or WebP, not animated | at most 6 MB, 4096 px (12 million), at least 256 high |
| Font               | WOFF2                     | at most 512 KB (8 MB unpacked) per file |

If a named file is missing or fails the check, the HUD applies for the whole look. Only the edge of the frame picture is shown: `rahmen_schnitt` says how many image pixels on each side form the edge, and the middle stays the widget surface. The background picture fills the living wallpaper and is darkened by a fixed amount so that the state text stays readable. `bild_vordergrund` (stretched, behind the figure and the status text) is dropped when someone changes the background color by request, like `bild_hintergrund`. You see `bild_hintergrund`, `bild_vordergrund` and `farbe_hintergrund` only with the living wallpaper on.

**Your own figure per look.** With a look of your own selected, **Choose a figure for this look** under **Figure of this look** sets a figure for the Holo avatar; **Remove own figure** takes it out again (in the file: `bild_figur`). Without an own figure, the shared **Image of the figure** or the default figure applies, as with the HUD. **Customize** and copies take the own figure along.

**Passing on a look as a package.** Below every look of your own there is **Save as package**. It creates a ZIP file with `paket.json` (version number of the package), `design.json` and exactly the files named in it; nothing else from the folder is included. If the look uses the Holo avatar with your shared image, E.L.L.A. asks whether it should go into the package (unticked: no). Only pass on images that are yours or that you are allowed to share. Image files can contain details such as the location where a photo was taken; E.L.L.A. does not remove them.

**Load package** opens a file dialog. A new look is always created (20 at most), nothing is overwritten; it is only applied once you select it. The whole package is checked before anything is written: at most 20 MB, no subfolders, no encryption, no extra or duplicate files, and the same checks as for the folder of a look. On any violation nothing is created. To change a package, load it with **Load package**, edit the files in the folder of the look and save it again with **Save as package**. If you pack it yourself: ZIP files from Explorer or `Compress-Archive` are accepted when you select the files themselves; a packed whole folder is rejected, as are ZIP files from 7-Zip or `tar`. A package from a newer version of E.L.L.A. says so. In homework mode saving and loading are locked; neither is possible via chat.

**Colors and contrast.** So that everything stays readable, E.L.L.A. rejects colors that are too weak. Contrast is the usual number from 1:1 (identical) to 21:1 (black on white).

- `akzent` must stand out from the dark background of the orb with at least 3:1. `#101820`, for example, is too dark.
- `farbe_flaeche` and `farbe_hintergrund` must be dark. A gray up to about `#595959` works, a lighter one does not.
- Text and secondary text need at least 4.5:1 on the widget surface. The surface is slightly transparent; the calculation uses the worst case, a white desktop behind it.
- The accent color and, with your own surface, the fixed warning colors (red, amber, green, violet) need at least 3:1 on the surface. With your own background, 3:1 applies there to the accent and the state colors.
- Without `akzent`, the three accent colors of the settings are checked.
- The check includes the HUD values you do not change. `farbe_rahmen` may be any color.

A short example `design.json`, for instance in the folder `violett-links`:

```json
{
  "name": "Violet left",
  "basis": "hud",
  "darstellung": "kugel",
  "akzent": "#a78bfa",
  "position": "links",
  "zustandstext": true,
  "fluessig": false
}
```

An example with colors, fonts, shape and arrangement. It needs no other files:

```json
{
  "name": "Old brass",
  "basis": "hud",
  "darstellung": "kugel",
  "akzent": "#f59e0b",
  "position": "mitte",
  "zustandstext": true,
  "fluessig": false,
  "farbe_flaeche": "#1e140d",
  "farbe_rahmen": "#b0793f",
  "farbe_text": "#f6e7cf",
  "farbe_text_leise": "#cfb695",
  "farbe_hintergrund": "#120c08",
  "schrift_titel": "fraunces",
  "schrift_text": "hanken",
  "ecken": "eckig",
  "rahmen_staerke": 2,
  "leuchten": 8,
  "platz_l0": "clock",
  "platz_l1": "system",
  "platz_l2": "tasks",
  "platz_r0": "music",
  "platz_r1": "routines",
  "platz_r2": "directive"
}
```

An example with your own files. **The six files are not included:** put them into the folder of the look yourself under exactly these names, otherwise the HUD applies.

```json
{
  "name": "With own files",
  "bild_hintergrund": "hintergrund.png",
  "bild_vordergrund": "vordergrund.png",
  "bild_figur": "figur.png",
  "rahmen_bild": "rahmen.png",
  "rahmen_schnitt": 32,
  "rahmen_breite": 12,
  "schrift_titel_datei": "titel.woff2",
  "schrift_text_datei": "text.woff2"
}
```

**What stays fixed.** The state colors (listening, thinking, speaking) are fixed; only the resting color follows the accent. If you turn **state text** off, Ready, Thinking and Speaking disappear, but "Listening" always stays visible. Pauses of the wallpaper (for example for full screen or battery saving) take precedence over **smooth**.

**Holo avatar.** Instead of the orb, the living wallpaper shows a figure as a hologram; the orb stays the default. In the **Look** section choose the card **Holo avatar**; the preview starts at once. Then click **Apply** (with the built-in HUD you create a copy first). It only appears while the living wallpaper is on. When ready the figure breathes slightly, while listening a wave runs at the base, while thinking a scan line moves from bottom to top, while speaking the light pulses with rings. The pulsing is not in time with the voice, and the mouth does not move. Accent color, position, state text and the pauses of the wallpaper apply as for the orb. The tool **Desktop look** can also propose it by request ("Show yourself as a hologram").

_[Screenshot to follow: holo avatar on the desktop]_

_[Screenshot to follow: settings, section Look with the card Holo avatar]_

**When it can be selected.** E.L.L.A. measures the graphics memory next to the loaded language model and shows the result below the card:

| Finding                                                | Selectable                            |
| ------------------------------------------------------ | ------------------------------------- |
| At least 1 GB of graphics memory free                  | yes                                   |
| No language model loaded at the moment                 | yes ("cannot be checked yet")         |
| No NVIDIA graphics card                                | yes ("performance cannot be checked") |
| The model does not fit completely on the graphics card | no (a smaller model makes room)       |
| Less than 1 GB free                                    | no                                    |
| Graphics memory cannot be measured right now           | no                                    |

**Fallback.** If memory runs short while the hologram is running (for example because of a game or a larger model), the wallpaper shows the orb again after about 30 to 60 seconds and says so in the notification area. Once enough is free again (from about 1.5 GB), the hologram returns after a few minutes. If you still see the orb, turn the living wallpaper off and on again; that triggers a new check. If the graphics card cannot draw the hologram (an error), the orb stays for that image, also until you turn it off and on again. While the hologram is running, the **System** widget on the desktop (not the HUD in the program window) shows the line **of which avatar about X MB**.

**Your own image.** Below the display choice you see which image applies. **Choose your own image** opens the file dialog. PNG and WebP without animation are accepted, at least 256 pixels high, at most 4096 pixels per side (12 million in total) and 6 MB. A cut-out figure works best; empty transparent margins are cut off so that the figure uses the height; without transparency the background of the image is visible, and E.L.L.A. tells you. The image is copied into the data folder (`avatar`), stays on this computer; the file is not sent to any language model. A screenshot that E.L.L.A. takes for you can, however, capture the desktop including the hologram and may be sent to the cloud provider. **Restore default image** takes it back, **Open image folder** shows the folder. Files reached through links, from cloud sync such as OneDrive or from network drives are rejected; copy the image into an ordinary local folder then. E.L.L.A. shrinks a larger image itself when you pick it (source up to 40 MB, 8192 pixels per side, 50 megapixels); the file you picked stays unchanged. The default image shipped with E.L.L.A. is the E.L.L.A. figure at a low resolution (677 × 369 pixels); enlarged it looks soft.

**Not yet accepted.** The hologram has only been checked on screen with a custom image on the development computer, not with the shipped image and not in the installed program.

**If something is wrong.** If the chosen look cannot be used (file missing, invalid, too large, not enough contrast, missing or damaged picture, unsafe location), the HUD applies. The Look section then shows **The HUD applies because the chosen look cannot be used.** and the reason, for example **The file contains an unknown field.** A new file with an error in `design.json` does not appear in the list at all, and no reason is given for it. Tip: create a copy with **Customize** and edit its file; then you see the reason. With more than 20 folders, the rest is ignored.

**Using the arrangement.** The places `platz_l0` to `platz_r2` do not take effect merely by selecting the look. If the chosen look names places, there is a button **Use this arrangement**. It puts the named widgets that are switched on into their places once, on the main monitor; widgets that are off stay off. Afterwards you move them as usual. If the screen has not enough room, nothing is moved. **Undo arrangement** restores the earlier places, **including widgets you have moved yourself since**. One state is remembered per monitor arrangement, also across a restart. **Reset positions** discards it as well.

**By request.** The tool **Desktop look** (`set_desktop_look`) lets E.L.L.A. propose a change. It is **off by default**: switch it on under **Settings → Tools → Allowed tools** and click **Save**; desktop mode must be on as well. E.L.L.A. then starts a 60-second preview and shows a card in the program window with **Apply** and **Back**; without a click nothing changes. The preview does not show the arrangement of the widgets; the card only names it. If you ask only for an arrangement, there is no preview, just a card proposing to rearrange the widgets.

Sentences to try:

- "Make the orb purple and move it to the left."
- "Make the widget borders red."
- "Give the widgets square corners."
- "Use a handwriting font for the widgets."
- "Give the desktop a green color scheme."
- "Style the desktop like in Tron."
- "Arrange the widgets on the left." / "Arrange the widgets on both sides."
- "Hide the state text of the orb."
- "Reset the desktop to the default look."
- "Show yourself as a hologram."

By request you can change the display, accent, position, state text, smooth display, the five colors, both fonts (from the list above), corners, glow, the arrangement (left, right, both sides; at most three widgets per side, only switched-on ones on the main monitor) and go back to the HUD. Not possible by request: border thickness, your own picture and font files, names, and the choice and size of widgets. If a new value replaces something the current look does with a file of its own (for example new corners instead of a frame picture), that file is not taken into the copy.

**Color schemes.** A scheme sets surface, border, text, secondary text, background and accent together:

| Scheme | Border color | Style names that can lead to it            |
| ------ | ------------ | ------------------------------------------ |
| Cyan   | `#22d3ee`    | Tron                                       |
| Amber  | `#f59e0b`    | sunset (also orange, yellow, gold)         |
| Green  | `#22c55e`    | Matrix, forest                             |
| Brown  | `#b0793f`    | old radio, bronze, steampunk (colors only) |
| Violet | `#a78bfa`    | cyberpunk (also purple)                    |
| Red    | `#f87171`    |                                            |
| Blue   | `#60a5fa`    | ocean                                      |
| Gray   | `#9ca3af`    |                                            |

**Limits of requests with the local model.**

- Ask for one thing per sentence. Several at once go wrong more easily.
- Free images of a style such as "like a forest at night" are often not understood. Better name colors, shapes or a scheme from the table.
- You always see the preview with its card first (for arranging only, just the card). Nothing is saved until you click **Apply**. Read the card before that.

**Copies from requests.** When you apply a change of the look made by request, a new copy is always created; this also applies to going back to the default look (**Back to HUD** does that without a copy). If an arrangement is part of the request, it is stored in the copy. If you ask only for an arrangement, no copy is created: the widgets are moved, the chosen look stays, and **Undo arrangement** takes it back. There can be at most 20 looks of your own; once the limit is reached, delete one. It does not apply to arranging only.

Requests are blocked in homework mode. It only acts if your message names an object (orb, desktop, background) and a property of the look, or explicitly asks for the hologram (for example "Show yourself as a hologram" or "Switch to the holo avatar"); negations ("not purple"), questions ("What color is the orb?"), quotes, translations and summaries of texts do not count. The detection uses word lists and is not flawless; the measurement is in the changelog. E.L.L.A. only takes values your message says something about: the local model likes to fill further fields with default values (for example the position "center"); such fields are dropped, and the card shows only what really changes. If you name a color or position, your word wins even if the model sends another value. If your message says nothing about any value, E.L.L.A. tells you there is nothing to change. Still read the card before you apply. Color names work in German and English, with or without umlauts (purple, violet, blue, cyan, turquoise, green, yellow, orange, amber, red, pink, gray, white) or as `#rrggbb`.

**With a cloud provider: style and mood.** When a cloud model (OpenAI, Claude or Hetzner) answers, it may put together the look itself if you ask for a style or a mood: color scheme, accent, the five colors, both fonts, corners and glow. You do not have to name a color or a shape. Examples: "Make my desktop cozy for the evening." or "Make the widgets like a spaceship."

- Always name the object (desktop, widgets, orb, background or "your look"). "Make it cozy" alone is not enough.
- E.L.L.A. recognizes moods by a short word list and by sentences such as "Make my desktop …". Other phrasings are treated as with the local model.
- Position, arrangement, hologram, state text, smooth display and going back to the HUD still change only if you name them. What you clearly ask for wins: a color ("in green", "cozy and purple", "use blue"), a handwriting or serif font, the position of the orb. A color you only mention or complain about ("too gray") does not count. If you ask to keep something ("keep the color scheme"), the strict rule applies.
- Surfaces and background are always dark. On the built-in HUD, E.L.L.A. leaves out single values that would be hard to read and keeps the others. With a look of your own, only the program may notice that something is hard to read; it then rejects the whole proposal. The border color is not checked for readability.
- The chosen values may also replace a picture or font file of your own in the copy. The preview shows the result, the original stays.
- Preview, **Apply** and **Back** work as before.
- If E.L.L.A. has read outside content earlier in the conversation (for example a web page, an email or a document), or the local model answers, the strict rule applies. If the same message also asks for something with files, notes or reminders, send the mood request as a message of its own.
- This has not yet been tried with real cloud models. Whether the proposals look coherent is open.

---

#### Create a look with E.L.L.A.

In the section **Look** (desktop program only) you can have a cloud AI design a look for you:

1. Click **Create with E.L.L.A.** and describe the world (required). Optional: mood, three things, orb or hologram figure, which images, soft windows and a free field.
2. Provider and model are shown before sending. The request uses **your own cloud key**, costs money at the provider and can take up to five minutes. Only the template and your details are sent, no chat history and no memories. **Cancel** or leaving the page ends the request; what the provider charges up to then is its decision.
3. If the AI asks back, answer below (two rounds at most). If E.L.L.A. rejects the file, she requests a corrected version once by herself.
4. The new look then appears in the list. It is only applied when you click it. There are at most 20 looks; none is ever overwritten.
5. Copy the **image prompts** with **Copy** into your image generator and choose the finished images with the buttons in the same section. Read the notes below them.

This is blocked in homework mode, in offline mode, with the provider “Local (Ollama)”, without a key or consent and while the spending cap is reached; E.L.L.A. names the reason. There is no fallback to the local model. The AI's questions and image prompts come in German, even with the English interface.

**Your own AI:** **Copy template** puts the questions and rules (in German) on the clipboard, even without a cloud key. Fill in the details, give the text to your AI, save the JSON block as `design.json` in a new folder (**Open folder**) and click **Reload**.

**State of testing.** “Create with E.L.L.A.” has been tried with OpenAI on the development computer, not yet with Claude or Hetzner or in the installed app.

## 8. Programs and setups

### Opening programs

- “Open Chrome.”
- “Start Word.”
- “Which programs do you know?”

Under **Settings → Programs** you see all programs E.L.L.A. has found.

- **Scan again:** After installing something new, another scan finds the program.
- **Add by hand:** Programs that run without installation are added with a name and a path. “Browse” opens the file dialog.
- **Favorites:** With the star you mark up to 15 favorite programs. If a name is ambiguous, E.L.L.A. picks the favorite first.
- **Other names:** You can give a program additional names by which E.L.L.A. knows it.

### Setups

A setup opens and closes several programs at once and can run further steps.

- **Create:** **Settings → Setups**, or in the chat: “Create a setup called Home Office: open Teams, Outlook and Chrome.”
- **Start:** “Load my setup Home Office” or the “Now” button.
- **Schedule:** A setup can start at a fixed time. In the HUD the **Routines** panel shows all your setups; scheduled ones carry their weekdays and the countdown to the next start.

**Allowed steps.** A setup can contain only these steps:

- open a program,
- set the volume,
- switch to dark or light mode,
- free up memory,
- put text on the clipboard,
- control media playback (play, pause, next).

Anything else cannot be created; E.L.L.A. then names the allowed steps. Setups from older versions that contain other steps are cleaned up on loading, and a notice on the setup says what was removed.

**Every step runs like a request in the chat**, with the same checks, and appears in the log. Two consequences:

- If the tool **Open program** (`open_app`) is switched off under **Settings → Tools → Allowed tools**, setups open nothing.
- In homework mode a setup opens only approved programs.

**Closing programs.** Closing is available only in the setup settings, not in the chat. E.L.L.A. closes only programs from your program list that you have approved, and she does it properly, that is, without force.

The tool **Load setup** is on by default. Scheduled setups therefore really do run at the set time.

**Names and labels.** A setup's name has 3 to 30 characters: Latin letters (also with umlauts and accents, that is German, English, Spanish, French), digits, spaces and the characters `- _ . '`. A step's label may have at most 40 characters; the slash is allowed there too. Setups from older versions with other names are cleaned up on loading, and the editor shows a notice. Only the editor sees labels – E.L.L.A. herself does not get to see them in the conversation.

**Starting by chat.** E.L.L.A. offers “start setup” only if the setup's name appears as a whole word in your message. If she read foreign content beforehand (chapter 4), only the setup whose name is in your message starts.

**Limits while running.**

- A run may last at most **3 minutes**. The waiting times between steps may add up to at most **2 minutes**.
- The same setup never runs twice (E.L.L.A. says it is already running); different setups may run at the same time.
- **Cancelling:** you cancel a running setup in the settings and in the HUD **Routines** panel with **Cancel**.
- Volume values above 100 are limited to 100.

**Creating by chat after foreign content.** If E.L.L.A. read foreign content shortly before, she does not simply create a setup but shows a confirmation with name, programs and steps. Exactly what you see is stored. A clipboard text longer than 300 characters, or containing a line break, invisible characters or double spaces, is not created this way (E.L.L.A. tells you; you then create it in the **settings**). In a normal conversation without foreign content, E.L.L.A. creates a setup **without a question** – check it afterwards under **Settings → Setups**, because the language model may invent programs or steps in the process. Opening an internet address is not an allowed step.

---

## 9. Working in the browser

E.L.L.A. can open and operate a browser window: load pages, read them, click links and enter text. Chrome, Edge and Brave are supported.

### Switching it on

Browser control is switched off at first. You switch it on under **Settings → Tools → Browser Control** and choose the browser there.

### How E.L.L.A. behaves in the browser

- She opens **her own visible window** with its own profile. Your normal browser data, bookmarks and logins stay untouched.
- As long as E.L.L.A. controls a window, a notice is shown in the chat.
- She clicks and types only what you asked for in your message. A web page cannot give her instructions.
- **She never fills in password fields.**
- Before consequential clicks – buy, order, pay, delete, cancel, submit a form – she asks first.
- She does not open addresses on your own computer. Devices in your home network are allowed.
- In offline mode and in homework mode browser control is locked.

### Examples

- “Open ella-agent.de.”
- “Click on Imprint.”
- “What does the page say?”
- “Type weather Berlin into the search field.”
- “Go back one page.”

Name the target. “Click on Imprint” works; “click on the best one” does not – E.L.L.A. does not judge page content for you.

---

## 10. Plugins – teaching E.L.L.A. something new

### What is a plugin?

A plugin gives E.L.L.A. a new source of information. It describes an internet address where certain data is available, and which values are sent there. A plugin contains no program – it cannot run anything on your computer.

Many services on the internet offer such addresses, for example for exchange rates or public holidays. Devices in your own home network often have one too.

### Example: exchange rates

The Frankfurter service provides exchange rates from the European Central Bank. This address gives the rate for 1 euro in dollars:

```
https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD
```

If you open it in your browser, you see the result as text. That is exactly the kind of address E.L.L.A. needs.

**Step 1 – E.L.L.A. builds the plugin.** Write in the chat:

> Build me a plugin for exchange rates. Keywords: exchange rate, euro, dollar, franc, pound, convert. The address is https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD

E.L.L.A. creates the plugin. She works out by herself that the amount, the source currency and the target currency can change.

**Step 2 – You review and enable it.** Open **Settings → Plugins** and click **Rescan**. The plugin appears in the list. Click **Review and enable…**. You see which server receives data and which values are transmitted. If you agree, click **Approve and enable**.

**Step 3 – Ask.**

- “What is 250 euros in dollars?”
- “Convert 80 dollars to euros.”
- “How much is 1000 euros in Swiss francs?”

The **Plugins** tab in the settings also shows these three steps as a quick guide, with an example you can copy.

### Remember results

When enabling a plugin you can tick **Remember results** (off by default). E.L.L.A. then stores every reply of the plugin with its date and time on your computer. Later you can ask about the past:

- “What was the euro-dollar rate yesterday?”
- “What were 250 euros in dollars two days ago?”

Ask about the present and E.L.L.A. queries the plugin fresh as always. For a day without a stored value she says that she does not know – she does not guess. You can see and delete the stored values under **Memory → Observations**.

Tip for rates: create the plugin with the amount **1** (as in the example above). Then every stored value is the rate itself. With another amount, such as 250, the stored value only applies to that amount – asked “What was the rate yesterday?”, the local model then gave the amount for 250 euros as the rate.

Without “Remember results” a plugin only knows the present. Asked “What was the rate yesterday?”, E.L.L.A. says that she does not know and offers to look up the current value.

### Why you have to enable it yourself

E.L.L.A. can create a plugin but can **never enable it herself**. This is intentional: nobody from outside – no web page, no document, no email – can make E.L.L.A. secretly send data to a foreign server. A plugin is used only after you have given your approval.

The approval applies to exactly the state you saw. If the plugin file is changed later, E.L.L.A. switches the plugin off immediately and you have to review it again.

### Build your own

Further plugins follow the same pattern:

**Public holidays** (example for Berlin in 2027, a German service):

> Build me a plugin for public holidays. Keywords: holiday, holidays, day off. The address is https://feiertage-api.de/api/?jahr=2027&nur_land=BE

Then: “Which public holidays are there in Berlin in 2027?” – The codes for the German states have two letters, for example BE for Berlin, BY for Bavaria, NW for North Rhine-Westphalia.

**Devices in your home network:** If a weather station, a smart plug or a heating controller has an address in your home network that returns readings, it works the same way. In the home network, addresses beginning with `http://` are allowed too.

**Long responses (from 1.8.0):** Up to 6,000 characters of a service's response are passed to the language model, so with a cloud provider they go to that provider. If the response is longer, the model is told that it only has the beginning.

### Tips

- **Name keywords.** E.L.L.A. uses a plugin only if one of its keywords or its name appears in your question. When building it, name the words you will use later. From 1.7.9 a single matching word is enough, also for plugins you have already approved; the triggers are shown on the approval page.
- **Ask completely.** “What is 250 euros in dollars?” works reliably. With “How is the euro doing?” values are missing, and E.L.L.A. tends to use the web search instead.
- **The address must be in your message.** E.L.L.A. builds a plugin only for an address you give her yourself, complete and starting with `https://`.
- **Addresses with values work best.** An address that contains an amount, a year or a place gives E.L.L.A. a clear task. If an address only returns a long list without a selection, E.L.L.A. uses the plugin less often and finds the right value less reliably.
- **Avoid duplicate abilities.** E.L.L.A. already knows weather, web search and the time. A plugin for the same thing is rarely used.

### Limits

- E.L.L.A. cannot set up services that require a key or a login herself. For those there is the plugin file written by hand.
- Public addresses must start with `https://`.
- If a service redirects to another address, the query fails. Use the new address then.
- In homework mode plugins are locked. In offline mode only plugins for devices in the home network work.
- E.L.L.A. treats the answers of a plugin purely as information. They cannot give E.L.L.A. instructions.

### For advanced users

A plugin is a folder with a file `ella-plugin.json`. **Open folder** in the settings takes you there. The file can be written and adjusted by hand, for example for services with a key or with fixed lists of choices. The exact structure is described in [Plugins](plugins.md).

---

## 11. Files and documents

### Finding and managing files

- “Find the file Offer.”
- “Where is my CV?”
- “What is in the Downloads folder?”
- “Copy the document Contract to D:\Backup.”
- “Rename Photo1.jpg to Holiday.jpg.”
- “Delete the file temp_backup.zip.”

Before deleting, E.L.L.A. shows the files concerned and asks. Deleted files on internal drives are moved to the recycle bin. On network and USB drives, with the recycle bin turned off, or with files too large for it, they may be deleted permanently instead.

### What E.L.L.A. no longer does with files

Since 1.7.3 E.L.L.A. checks every path before she reads, writes, copies, renames or opens a file:

- **Protected places:** She does not touch her own data folder with its settings files, her program folder (in the installed version), the Google sign-in file and `.env` files – not for reading, not for writing, not for copying. Windows system folders are also closed to writing.
- **No starting through “open file”:** She does not open scripts, shortcuts or internet addresses as a file. “Open file with a program” rejects launchers and interpreters (Explorer, terminal, script programs) as the program; an internet address she opens there only with a browser.
- **Nothing is overwritten:** E.L.L.A. creates a new document only if the file does not exist there yet, and only in permitted places.
- **Opening folders:** only existing folders on your computer. For a file she opens its folder.
- **Describing images:** only real image files in permitted places.
- **Music:** She plays playlists only from the music locations you set in the settings (library, music search folders, network folders). Videos such as `.mp4` or `.mkv` are still played by the music tool.
- **Fetching web pages:** only public addresses. E.L.L.A. checks the address and every redirect; she does not fetch addresses on your own computer or in your home network this way.

**Network paths:** E.L.L.A. reads and lists paths such as `\\Server\Share` only **under a place you entered in the settings** (music places, document folders). Anything else is refused before Windows contacts or signs in to the named computer. A connected network drive (for example `N:\`) works like any local path. Your own computer and administrative shares are always blocked. The same check applies when adding documents and when printing; the confirmation before printing shows the full path.

### Reading documents

E.L.L.A. reads Word documents, PDFs, Excel sheets, HTML and text files:

- “What does this PDF say?”
- “Summarize the Word document.”

E.L.L.A. really opens the file and does not make up content. If she cannot read a file, she says so.

### Writing documents

- “Create a Word document called Minutes.”
- “Dictate into the document Report: Dear Sir or Madam …”

### Document knowledge

Under **Settings → Tools → Local RAG — Document Knowledge** you give E.L.L.A. folders or single files to read (TXT, MD, DOCX, PDF, XLSX). She remembers the content and pulls in matching passages when you ask:

- “What does my rental contract say about the notice period?”
- “Which documents do you know?”

Reading runs in the background. E.L.L.A. tells you in the chat when she is done. This is also how you teach her this manual (chapter 2).

By herself E.L.L.A. pulls in passages only if they match clearly (similarity score from 0.70, or from 0.60 with a long shared word) or if your message is about documents. Some matching questions therefore get no hit; then ask for the document explicitly, for example “What does my rental contract say …?”.

After adding a file you see the result: if the file could not be read, E.L.L.A. gives the reason. If it contains no readable text (for example a scanned PDF), it says “no readable text found”. If the memory model is missing (chapter 5), reading counts as failed.

E.L.L.A. does not read unchanged files again. If a changed file cannot be read at the moment, or the memory model is missing, the previous state stays in the index. Deleted or moved files disappear from the index the next time their folder is read, including the nightly run at 3 a.m. if E.L.L.A. is running then. If a folder cannot be read or is completely empty, or the drive is missing, the entries stay. If you have emptied or deleted a whole folder, remove it in the settings.

**Where the files are kept:** With **Add file** E.L.L.A. stores a copy in her data folder (subfolder `documents`). If you remove the document from the list, she deletes this copy. **Forget all** empties the whole store. Your own files and folders that you give her to read are never touched.

Documents you added before version 1.7.1 stay in her knowledge. Back then, however, the copy was kept in the Windows temp folder, which Windows cleans up. If you ask E.L.L.A. to open such a document, she may no longer find the file. Simply add it again.

### Duplicate files

- “Search for duplicate files.”

---

## 12. Email and calendar

### Outlook

- “Show me my unread emails.”
- “What did Klaus write?”
- “Write a draft to Klaus: meeting tomorrow at 2 pm?”
- “What is in the calendar this week?”
- “Create an appointment: dentist, Friday 10 am.”

E.L.L.A. creates emails as drafts in Outlook. **She never sends by herself** – sending stays with you.

### Gmail and Google Calendar

After a one-time sign-in under **Settings → Google & Profiles**, E.L.L.A. also works with Gmail and Google Calendar:

- “Show me my Gmail emails.”
- “What is in the Google calendar today?”

---

## 13. Everyday use: tasks, alarms, music, system

### Tasks, alarms and reminders

- “Add the task Do my taxes.”
- “Show me my open tasks.”
- “Set an alarm for 7:30 am.”
- “Remind me tomorrow at 3 pm about the doctor's appointment.”

Name the time and the content right away. From 1.7.9 the time and title of an alarm, reminder, task or appointment have to come from your message; if something is missing, E.L.L.A. asks. (In 1.7.8 the local model sometimes invents them; check what was created there.)

**Due dates of tasks:** “today”, “tomorrow” and “the day after tomorrow” become a date if you named the day. A date in the form DD.MM.YYYY or with a time appended is accepted. E.L.L.A. does not convert weekdays or expressions such as “next week” into a date; name the date then. “Due by tomorrow” includes the whole of tomorrow, the HUD counts in calendar days, and the daily summary names the tasks due by tomorrow.

### Music and media

- “Play something by Coldplay.”
- “Pause the music.” – “Next song, please.” – “What is playing right now?”
- “Set the volume to 30.”

### System and hardware

- “How is my system doing right now?”
- “How much space is left on C?”
- “Which graphics card do I have?”
- “Which USB devices are connected?”
- “Free up memory.”
- “Switch on dark mode.”

### Shutdown, restart and sleep

- “Shut down the PC.” – “Restart the computer.”

E.L.L.A. never does this right away but shows a confirmation card. You can confirm only **by mouse click or keyboard** – not by gesture and not by a spoken “yes”. While the card is open, grabbing by gesture across the system is blocked too. The card expires after 10 minutes and closes on a new message. Without a program window that can show the card, nothing is executed.

### Internet

- “Search the internet for the current Bitcoin price.”
- “How warm is it right now?”

The web search runs through DuckDuckGo.

### Network

- “Who is in my network?”
- “Show me the active connections.”

### Texts

- “Translate this into German.”
- “Summarize this text.”
- “Write me a decline in my style.”

With the local model, “summarise” is offered only if your message contains the text itself. So paste it into the same message; for a file, name the file.

### Screen, camera, printer

- “What can be seen on my screen?”
- “Take a photo with the webcam.”
- “Which printers do I have?” – “Print the document.”

E.L.L.A. captures the screen, camera and clipboard only when you ask her directly – never on her own.

**Photo only after confirmation.** The camera is offered only if your message names a camera or webcam or explicitly asks for a photo. Before taking it, E.L.L.A. shows a confirmation card; you cannot confirm by gesture, and while the card is open, grabbing by gesture across the system is blocked too. If the photo is to be described, it may go to the selected cloud provider depending on the setting; the card points this out.

### Chess

- “Let's play chess.”

A separate window with four designs opens. E.L.L.A. comments on the game. A game can be paused and continued later.

---

## 14. E.L.L.A. speaks up by herself

Sometimes E.L.L.A. writes into the chat on her own, for example when:

- a drive is almost full,
- the memory is overloaded for a long time,
- a device is plugged in or removed,
- an alarm goes off,
- an appointment is about to start,
- tasks are still open in the evening,
- you have been working for a long time without a break (“Break” notice, at most every 90 minutes),
- you write again after at least half an hour without a message (a short “Welcome back”, plus the number of system warnings in the meantime).

Each of these messages has two buttons: 👋 (“Show less often”) dismisses the message, 🔇 (“Mute this type of notification”) suppresses this kind of message permanently. If you dismiss the same kind five times, E.L.L.A. mutes it by herself. Alarms and scheduled setups cannot be muted.

The **Notices** panel (HUD and Aura) shows the latest messages and lets you mute kinds or allow them again.

The clipboard history – E.L.L.A. then recognizes, for example, a copied IBAN or parcel number – is switched on under **Settings → Mode**. It is off at first. While it is running, a bar in the chat shows it.

---

## 15. Modes: homework, offline, accessibility

### Homework mode

Homework mode is meant for children: only approved programs can be opened.

> **To be honest:** The mode works **inside E.L.L.A.** It is **no protection against tampering on the computer**. Anyone who gets at E.L.L.A.'s files or at the Windows account can get around it – for example by ending E.L.L.A. in the Task Manager, by editing the settings file, or by deleting both settings files (E.L.L.A. then starts as at the first launch). E.L.L.A.'s own tools cannot touch these files. **Our advice:** set up a separate Windows child account with parental controls for the child and use the mode only as an additional help. Since 1.7.4 the icon in the notification area ends E.L.L.A. in the mode only with the PIN; protecting the settings file is planned for a later version.

1. Under **Settings → Mode** set a PIN (at least 4 characters, no spaces at the edges) and choose the allowed programs.
2. Switch the mode on – there or with “Activate homework mode”. Without a PIN set, it cannot be switched on.

**Only the PIN ends the mode** – inside E.L.L.A. It does not expire by itself. While the mode is running, no new PIN can be set without knowing the old one (if a mode from an older version is running without a PIN, you set the first PIN – that is the only way out). After five wrong PIN entries, entering a PIN is blocked for a minute – for you too. Every further wrong attempt after the block blocks again at once, each time twice as long (one hour at most). A correct PIN resets the counter, and so does an hour of quiet after a block ends. The counter belongs to the mode, not to an address; restarting E.L.L.A. empties it, but in the mode the icon in the notification area ends E.L.L.A. only with the PIN.

**Quitting through the notification-area icon:** While the mode is running, “Quit” asks for the PIN. Windows shutting down is not held up. If E.L.L.A. cannot judge the mode (for example without a license, or when its program parts have already ended), it quits so nobody is locked in. If the check merely does not answer right now, the dialog stays: please try again in a moment. Installing an update also ends E.L.L.A. and is therefore blocked in the mode.

**PIN in the old format:** If your PIN comes from an older version, **Settings → Mode** points it out. The old PIN keeps working and is converted the next time you enter it correctly; you are not locked out.

**What is locked while the mode is running** (with a notice in the interface):

- the list of approved programs, the program list and adding programs, the choice of allowed tools, setups, browser control, plugins,
- the provider (including cloud keys and models) and offline mode,
- the local model, the hardware profile, the personal model and training,
- the default player and the music locations,
- creating, switching and deleting profiles; name and place,
- changing rules, loading backups, new rules in conversation, releasing a model deviation,
- the emergency reset.

**Since 1.7.4 a fixed list of tools applies in the mode.** Allowed are information (time, weather, system status), learning and writing (web search, fetching web pages, translating, summarizing, reading and searching files), organizing (tasks, alarms, reminders, memory) and the checked program starts (`open_app` with the approved list, `launch_app` without arguments and after confirmation, music, volume). **Blocked** is everything that starts a program or window another way or changes something: Explorer windows, printing, Word and Notepad, Outlook and calendar, screen and camera, changing or deleting files, processes, services, commands, home-network scans. A new tool added in the future is blocked in the mode until it is explicitly allowed. You open files only with an approved program; the default program of the file association is blocked in the mode.

**In the mode nothing is sent to a cloud provider** (OpenAI, Claude, Hetzner) – not even when the mode is set to **Cloud first** or **Auto** and a key is stored: no chat, no memory processing, no image analysis, no web search through OpenAI, no text services, no chess, no multi-agents, no model list and no recordings to OpenAI speech recognition. Only the local model works, and the interface says so. If the local model is missing, you get a clear message instead of an answer. Outside the mode nothing changes.

**Two consequences:** If **OpenAI** is your cloud provider and you use voice input, the local speech recognition model may be downloaded for the first time while in the mode (once, about 945 MB; not in offline mode). And the block only applies while the mode is running: conversation history and memories from the mode may be sent to the cloud provider with later requests after it ends.

Appearance, language and the like stay changeable. **Not locked** are also the memory (adding and deleting entries), the document-knowledge folders and the search drives, the Google credentials and the perception switches (which are always off in the mode, though). Web search and fetching web pages remain allowed. The **Reflection**, **Curiosity**, **Growth** and **Colour memories** switches cannot be changed in the mode.

If you have forgotten the PIN and the mode is **not** active, the emergency reset deletes the PIN and you set a new one. If the mode is running, there is intentionally no way out without the PIN – in that case contact support (contact details under **Settings → About E.L.L.A.**). The emergency reset is also the only way to factory settings: if you delete the settings file by hand, E.L.L.A. restores the backup at the next start.

### Offline mode

Under **Settings → Tools → Offline Mode** you block access to the internet:

- no web search, no weather, no location, no web pages,
- no cloud provider (OpenAI, Claude, Hetzner),
- no update check,
- no browser control,
- no internet address in a browser, not even through “open file” with a browser (E.L.L.A. still opens local files; from 1.7.9, with a program only common document, image, audio and video files whose content does not look like a list or a network reference),
- no Gmail and no Google Calendar (Outlook remains usable),
- the license is not checked with the server; activating, changing the key and releasing are blocked (chapter 3),
- German is spoken by the Windows voice.

From 1.7.9 these are blocked too:

- running commands,
- sending keystrokes, clicking at a position, clicking UI elements, drag and drop,
- “Launch program directly” with extra arguments,
- “Open file” for file types that point to the network,
- playlists and media files with network references. E.L.L.A. checks the content before handing anything to the player.

Features in your own network (devices on the Wi-Fi, connections) remain available. A bar in the chat shows that the mode is active.

**Disconnecting Google in offline mode:** The connection is then only removed on your computer. The access is not revoked at Google; the interface points this out.

**Limits of offline mode (as of 1.7.9):**

- Outlook still synchronizes through its own server.
- Programs can still be launched without extra arguments; a browser then loads its start page.
- Office, PDF and media files can contain network references of their own. “Open file” without a program does not check documents and images.
- A file can be swapped between the check and the launch.
- A media file in which list text only appears after the media data counts as media.
- To check, E.L.L.A. also reads OneDrive placeholders and network drives under the music locations.
- A whole music library with more than 2000 files, more than four folder levels or more than 2 seconds of checking is blocked. A single album or track works.
- When checking folders, E.L.L.A. skips file types that the VLC player ignores by default. If you changed that default, the assumption does not hold.
- Offline, even purely local playlists in formats other than M3U, M3U8, PLS, WPL, ZPL and CUE are blocked, as are M3U lists with `#EXTVLCOPT` lines.
- A folder containing symbolic links counts as not checkable and is blocked.

### Accessibility

Under **Settings → Mode → Accessibility**:

- **Blind mode:** Every answer is read aloud. Answers come as plain text without formatting. Sounds indicate whether E.L.L.A. is ready, thinking or answering. All buttons are labeled for screen readers.
- **Deaf mode:** E.L.L.A. reads nothing aloud, and the voice output button is hidden. There is **no wakeword, no “Hands-free” and no manual recording**. **Dictation remains possible** (also by keyboard shortcut), with a visible indicator. A notice bar shows that the mode is active, in Aura and HUD too.

### Gesture control

Under **Settings → Mode → Gesture Control** you switch on control by hand movements in front of the camera. It is off at first.

### Awareness

In its own tab, **Settings → Awareness**, you decide what E.L.L.A. may perceive about herself and about you. A short text at the top explains how it works; the switches are below. **All switches are off by default.** The evaluation happens on your computer; what is sent along with your own cloud key is described below. In homework mode these switches are always off; the emergency reset turns them off as well. They cannot be switched on in conversation.

| Switch          | What it does                                                                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Body awareness  | E.L.L.A. knows the load on her computer (processor, memory, graphics memory, free space, voice). She answers “How are you?” from these measurements.                           |
| Self-image      | E.L.L.A. evaluates her own tool log of the last 30 days. She answers “What are you good at?”, “What are you bad at?” or “How long have we known each other?” from these facts. |
| Recognise mood  | E.L.L.A. recognizes a clearly expressed mood in your message and adapts the form of her answer.                                                                                |
| Reflection      | E.L.L.A. counts for completed days what stood out in her own work (see below).                                                                                                 |
| Curiosity       | E.L.L.A. may ask something of her own at most once a day (see below).                                                                                                          |
| Growth          | E.L.L.A. records weekly reports and milestones from measured values (see below).                                                                                               |
| Colour memories | In the memory list some memories show whether the message behind them sounded distressed or in a good mood. Display only (see below).                                          |

**Recognise mood:** If you write, for example, “I feel terrible” or “I'm so exhausted”, E.L.L.A. answers calmly and briefly, without jokes. With “I'm so happy” or “I feel great” she may be a little more relaxed. This changes only the form, not the content and not her character. Recognition follows fixed patterns in the current message, without a language model. Anything not clearly expressed counts as neutral; many sentences are not recognized this way. With your own cloud key the hint about the form of the answer goes to the cloud provider like any message. When a hint takes effect, a log entry records that it was applied, never your text.

**One hint from text and voice:** “Recognise mood” and voice stress detection together produce at most one hint. If your text sounds troubled, E.L.L.A. answers more calmly and briefly; if it sounds good, a little more relaxed. The voice only counts at level “high”: on its own it leads to calmer and shorter, with a good text there is no hint. When a hint takes effect, this is shown under the answer, for example that E.L.L.A. is answering more calmly and briefly right now, and why (hidden in presentation mode, not shown again after reloading). A log entry records that the hint was applied, never your text. The hint is a request to the language model: with the local `llama3.1:8b` no effect was shown in measurements.

**Reflection:** For completed days E.L.L.A. counts unverified answers, tool errors and thumbs down and compares them with the 14 days before. At most three findings per day, in fixed sentences with numbers, without a language model. Once you switch it on, the last 7 days before are evaluated as well (tool findings only for the time after the update). She does not raise it on her own.

- **Reading:** on the **Self-image** page under **Reflection**, or ask “What did you notice about yourself?”. E.L.L.A. then shows the report word for word.
- **Deleting:** **Delete** per day or **Delete all**. Entries are deleted after 90 days. They are not part of the backup.
- **Values compass** (also on the **Self-image** page): four fixed values (Honest, Reliable, Helpful, Open) with calculated weights. They cannot be set and change neither behaviour nor answers, only the order of the findings and at most one focus sentence.
- **With your own cloud key:** a report that was shown is part of the conversation history and is sent to the cloud provider with later messages.

**Curiosity:** When E.L.L.A. knows little about an area (projects, preferences, places, you), she asks at most one question a day as a card **Question from E.L.L.A.** next to the chat, not as a chat message and not read aloud. The questions are fixed, and each comes only once. Your answer does not go to the chat. With **Remember** it is saved word for word, with the question, as a memory; like any memory it can feed into later answers and is then also sent to the cloud provider if you use your own cloud key. Afterwards there is **Undo**; before that also **Not now**, **Never ask this one** and **No more questions**.

### The “Self-image” page

The **Self-image** page shows what E.L.L.A. has measured about herself. You reach it through the navigation (sidebar, HUD and Aura). The switches stay in the settings in the **Awareness** tab.

| Section                                     | Content                                                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Condition                                   | Technical readings taken when the page opens, no history (Body awareness switch)                       |
| Areas                                       | What works reliably, goes wrong more often or is not set up (Self-image switch; applies to the device) |
| Classification of answers                   | Looked up, from memory, did not work over the last 30 days, active profile; no switch                  |
| Weekly report, milestones                   | Growth switch                                                                                          |
| Reflection, values compass, done while idle | Moved here from the Awareness tab                                                                      |

In homework mode the classification, weekly report, milestones and reflection stay empty, and nothing can be deleted.

### Weekly report and milestones

With the **Growth** switch (off by default) E.L.L.A. records from measured values, without a language model:

- **Weekly report:** one per finished calendar week (Monday to Sunday) for the active profile. After switching on, up to 4 weeks are caught up. The parts answers about facts or tasks, tools and feedback only appear from 5 cases; comparison is only a number from the previous week. Entries are deleted after 90 days; **Delete** and **Delete all** work at any time.
- **Milestones:** only “succeeded for the first time” and “measured as reliable for the first time”. For “succeeded for the first time” the day means the first time in the log (not necessarily ever); for “measured as reliable” it is the day this was determined. A milestone is not revoked; **Delete** hides it permanently.
- **Never unasked:** E.L.L.A. does not bring up the report. If you only ask for it, for example “Show me your weekly report”, she answers with the fixed sentence “You can find the weekly report on the Self-image page.”

At first much is empty. Scheduled setups and pipelines do not count. The backup contains neither weekly reports nor milestones.

### Maintenance while idle

When no chat message has arrived for 10 minutes and the processor load is low, E.L.L.A. does maintenance for all profiles: the reflection (only with the switch on), weekly report and milestones (only with the Growth switch), every 7 days merging duplicate memories, and daily cleanup.

**The cleanup deletes for good:** tool log and system events older than 90 days, chat messages older than 180 days, empty sessions, and reflections older than 90 days. On the first idle phase after the update this happens in one go. If you want to keep older data, back up the data folder **before the update** (chapter 17). What was done is listed on the **Self-image** page under **Done while idle**.

### Colour memories

The switch in the **Awareness** tab is off by default. If it was switched on in an older version, it is switched off once, and a notice appears in the tab.

- **What happens:** When E.L.L.A. picks up a memory from your message along the way and the message clearly sounded distressed or in a good mood, she keeps a note of that with the memory – following fixed word patterns, without a language model. Entries you add yourself or explicitly ask her to save usually get none.
- **Display only:** You see the note only in the list on the **Memory** page (“Estimate: message sounded distressed” or “Estimate: message sounded in a good mood”). It changes neither her answers nor what she remembers, is not sent to any cloud provider and is not in the backup.
- **An estimate:** The recognition finds only about 36 to 37 percent of the distressed or good-mood sentences and can be wrong. A missing note means nothing.
- **Deleting:** one at a time with **Delete note** (the memory stays), or all of the active profile with **Delete all mood notes** in the **Awareness** tab (not in homework mode).
- The switch applies to all profiles. If you switch it off, nothing new is added, and existing notes are hidden, but not deleted.

**Body awareness:** When everything is normal she says, for example, “Everything is running smoothly.” When the graphics memory or the main memory is almost full, she says that she is slower right now. In the HUD and Aura appearances her state is also shown in the **System** panel in the line **Condition**. E.L.L.A. reads the measurements only while the switch is on.

**Self-image:** E.L.L.A. distinguishes whether something was her fault (she used a tool wrongly), whether something is not set up (for example Google not connected) or whether it was down to the situation (the clipboard was empty). Only the first counts as a weakness. If she has done too little in an area, she says nothing about it.

The facts come from measurements. How E.L.L.A. phrases them is up to the language model – the local model occasionally adds a detail of its own.

### Voice stress detection

The same tab holds the section **Voice Stress Detection** with the switch **Enable voice analysis**. When it is on, E.L.L.A. measures the volume, pitch and sound of your voice during voice input. If it sounds tense, E.L.L.A. answers more calmly. The analysis runs inside E.L.L.A. itself, without an extra program and without the internet. The voice only takes effect when clearly tense; together with the text there is at most one hint (see “One hint from text and voice” above).

- The switch is off by default. Without your consent your voice is not analyzed for tension at all.
- The thresholds are fixed and not yet calibrated on real voices. The assessment can be wrong.
- Stress detection has a switch of its own but behaves like the rest of awareness: it is off in homework mode, and the emergency reset turns it off.

---

## 16. Language model and cloud providers

All related settings are under **Settings → LLM**.

### Local or cloud

Besides the local model, E.L.L.A. can use three cloud providers: **OpenAI**, **Claude** (Anthropic) and **Hetzner AI Inference**, each with your own key. Gemini is not supported. Local (Ollama) stays the default; the cloud is a deliberate choice.

| Mode               | Meaning                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------- |
| **Local (Ollama)** | Everything runs on your computer. A cloud provider is never used.                                        |
| **Cloud**          | Answers come from the chosen cloud provider (internally: cloud first). You need your own key.            |
| **Auto**           | The default: local first. The cloud provider steps in only if Ollama is not running and a key is stored. |

Under **Settings → LLM** you choose the mode and the cloud provider. Each provider has a field for the key (**Remove key** takes it out again), a model choice and **Check**. Your choice of mode and provider takes effect immediately, without **Save**; key fields are saved with **Save**. In homework mode and in offline mode no cloud provider is used (chapter 15).

**Consent (tile in the LLM tab).** For each provider it carries one sentence on what goes there. Nothing goes to that provider until you deliberately consent. If the mode is **Cloud** and consent is missing, E.L.L.A. answers locally and shows a fixed notice in the chat. If you had already entered an OpenAI key, you count as having consented, once. The emergency reset leaves keys and consents in place.

**What works only with OpenAI.** Cloud speech recognition (Whisper) and the OpenAI web search exist only when OpenAI is your chosen cloud provider. With Claude or Hetzner speech recognition runs locally, and web search goes only through DuckDuckGo. The memory search always stays local.

**Provider error or limit.** If the provider reports an error or its usage cap is reached, E.L.L.A. shows a fixed message and answers in the same turn with the local model. The provider is then paused for a short while.

### E.L.L.A.'s own Ollama server

E.L.L.A. starts her own Ollama and uses only that one. It listens on port 11435; if that is taken, E.L.L.A. uses the next free one up to 11454, and finally one assigned by the operating system. She never touches port 11434, which a self-installed Ollama usually occupies. A separately installed or already running Ollama is therefore **no longer used**, even if it is running; E.L.L.A. never shuts it down either.

The models are in E.L.L.A.'s data folder (`ollama-models`). Models you loaded earlier in another Ollama are not visible to E.L.L.A. She downloads the chat model once herself (not in offline mode); the memory model comes with the package. You do not need to run `ollama pull` in a terminal: if you enter the name of your own model, E.L.L.A. downloads it.

The chosen port is stored in the data folder in `ollama-server.json`. Under **Settings → About E.L.L.A.** the support info shows it.

### When the local model is not running

If E.L.L.A.'s own Ollama does not start or crashes, E.L.L.A. shows a notice at the top:

- **With a cloud key:** “The local model isn't running right now — E.L.L.A. is answering through your cloud provider. Saving memories and reading documents will work again once it is running. Restarting E.L.L.A. tries again.”
- **Without cloud:** “The local model isn't running right now — AI functions are unavailable. Restarting E.L.L.A. tries again.”
- In homework mode the “Without cloud” text applies even with a key.

After a crash E.L.L.A. tries to restart the model herself; her background service (the API) restarts briefly twice in the process. E.L.L.A. never talks to another Ollama on your computer. If that does not help, restart E.L.L.A.

### Models are checked

For each of her models (chat, voice, memory, image, personal model) E.L.L.A. remembers a check value. If a model later deviates from it – for example because it was swapped or changed under the same name – **E.L.L.A. locks it** and shows a line with “View” and a dialog. There you see what deviates.

- **First start:** The model you choose during setup is remembered automatically, with a quiet status line; it is not an extra step. This applies only to an official, plain model.
- **Update from an older version:** The models already set are remembered once, with a visible note.
- **Releasing:** You always release a deviation explicitly. In homework mode this is not possible. The emergency reset withdraws such releases.
- **Reload model:** The main button in the dialog reloads the model (greyed out offline). For the memory model the option is called “restore from the package”; if it deviates from the shipped version it stays locked until you do that or consciously accept it.
- **Personal model** (`ella-personal`) changed: E.L.L.A. answers with the base model and shows a notice; the chat stays usable.
- **Check file unreadable or deleted:** If the check file is gone although E.L.L.A. had already created it, the models stay locked until you confirm. Shipped models in the release state remain usable.
- **Verified state for `llama3.1:8b`:** The program knows the model state of this release (there is no such entry for `llama3.2:3b`). This does not mean that this state has passed all test runs. If a different state is stored under the name, a chip and a notice say that it differs from the verified version (chip “Differs from the verified version”); the model is not locked for that reason alone. If the state matches but the check file is missing although it should be there, or is invalid, the model is usable without a value being remembered; the deep check is then not possible. If a model remembered with a differing state switches to the verified state, the old entry is replaced without a dialog, and the history of your releases for it is dropped. An automatically remembered entry with the verified state stays “remembered automatically”. If “Reload model” fetches a different state, the dialog reports “The model has been reloaded and checked.”, but the chip says “Differs from the verified version”.
- **Deep check:** At the first remembering, on a button press and when the size or modification time of a model file has changed; never regularly.
- For voice input: if the model for the text alignment is locked, E.L.L.A. passes on the raw text of the speech recognition, and the chat reports the lock.

### The local model

During setup E.L.L.A. suggests a model that fits your computer. The default model is `llama3.1:8b`. Later you can choose another hardware profile or enter the name of your own Ollama model. Not every model can use tools – E.L.L.A. is proven with the default model.

### Choosing cloud models

With a cloud key you choose yourself which model E.L.L.A. uses at that provider:

- **Main model** – for chat, tools and images.
- **Fast model** – for helper tasks such as chess, memory and dictation.

Without a choice of your own, these recommendations apply for now: `gpt-6-luna` for OpenAI, `claude-sonnet-5-5` for Claude (fast model `claude-haiku-5-5`), `zai-org/GLM-5.3` for Hetzner (fast model `zai-org/GLM-5.3-Flash`; `Aleph-Alpha/Kolibri-1` is also selectable). **Load available models** shows what your key offers. **Check** tests whether a model can call tools, understand images and answer continuously. A model that does not call tools can chat but cannot do anything on the PC.

If OpenAI shuts a model down, E.L.L.A. uses the recommendation until the next start and tells you so in the chat. OpenAI shuts down the older models `gpt-4o` and `gpt-4o-mini` on 14 January 2027.

**Costs and data:** You pay the cloud provider for using it, depending on the model chosen. Your messages then go to its interface – including pages that E.L.L.A. reads in the browser, and the matching memories that feed into the answer. This also covers saved curiosity answers, the hint about the form of the answer and a reflection report shown in the conversation (chapter 15). The **Cloud requests** panel and the dashboard show how often this happened today, split by provider.

### Personal model

E.L.L.A. can train a personal model from your ratings. An answer with a thumbs up becomes a learning example – except answers for which E.L.L.A. used tools (their content, such as an exchange rate or the weather, would be out of date next time). From 50 examples on, training is possible (**Settings → Tools → Personal Model (LoRA)**). It runs entirely on your computer, takes 10 to 30 minutes depending on the hardware and needs a graphics card with at least 12 GB of memory.

In the installed app training is blocked and shows “Training is not available in the installed program.” The scripts it needs were never shipped, so training could not run there in earlier versions either. An existing personal model (`ella-personal`) can still be used. Run from source, training works as described.

---

## 17. Updates

### Checking for updates

E.L.L.A. **never** checks for updates by herself. You start the check:

1. Open **Settings → About E.L.L.A.**
2. Under **Check for Updates** click **Check now**.

E.L.L.A. asks GitHub for the latest version. No data about you or your computer is transmitted. If there is a new version, you see the version number, date, size and what is new.

### From 1.7.8 or 1.7.9 to 1.8.0

Use the update button (see “Installing an update”) or run `ELLA-Setup-1.8.0.exe` by hand. The path from 1.7.9 to 1.8.0 has not been tried yet. Changes in behaviour are listed in the [changelog](../changelog.md) (in German): desktop mode (off by default) and the changes to plugins and voice output; coming from 1.7.8 also the cloud providers (chapter 16) and the stricter offline mode (chapter 15).

### From 1.7.3 to 1.8.0

**Our advice:** Quit E.L.L.A., copy the folder `%APPDATA%\ELLA` to a safe place (at least the subfolder `mariadb-data`), download `ELLA-Setup-1.8.0.exe` yourself and **run the setup by hand**. In the Store version the update comes through the Store; where its data folder is, is described below under “Going back to 1.7.3 from the Store version”.

If you use the update button in 1.7.3 anyway, the following applies to this jump:

- 1.7.3 calls the installer silently. In this case the new setup still shows itself with a **visible installer window** with a final page. E.L.L.A. does not start by herself afterwards but through the checkbox on that page.
- **Before the old version is removed, the setup checks the free space.** If it is not enough, it names the space needed and available and aborts without removing anything. If the space cannot be measured, the installation continues.
- **After an abort E.L.L.A. does not start by herself.** Start her again yourself.
- **If the program is missing afterwards,** run the setup once more by hand. Your data in `%APPDATA%\ELLA` is kept. The downloaded installer is in `%LOCALAPPDATA%\@elladesktop-updater\pending\`.
- **Limit:** If antivirus software interferes after the old version has been removed, it can be gone anyway. If important program files are missing after the installation, the setup reports an incomplete installation.

According to a user report of 6 December 2026, the jump from 1.7.3 to 1.7.8 ran through without problems on a laptop (no details recorded, not checked by us). The report concerns the 1.7.8 installer.

**What changes at the first start:**

- The **database** is backed up and converted (see below). This start takes longer.
- At the first idle phase **old entries are deleted** (chapter 15, “Maintenance while idle”).
- Shutdown, restart, sleep and webcam photos need a confirmation (chapter 13).
- In homework mode nothing goes to a cloud provider, and “Quit” in the notification area asks for the PIN (chapter 15).
- With a cloud provider (OpenAI, Claude, Hetzner), include the details right away if you can; you can also answer when she asks back (chapter 4).
- New rules apply to the microphone (chapters 6 and 15).
- Network paths only under places you entered (chapter 11); training the personal model is blocked in the installed app (chapter 16).

### Installing an update

These steps apply when updating from 1.7.8 or newer; for the jump from 1.7.3 see above.

1. Click **Download**. A bar shows the progress. You can cancel.
2. When the download is finished, click **Restart and install**.

E.L.L.A. first checks that enough space is free (with separate drives about 4 GB on the drive of the program and 5 GB in the temp folder; if both are on the same drive, about 6 GB in total) and then closes. The installer runs **with a window**: you see the progress. Windows asks for administrator rights if E.L.L.A. is installed under “Program Files”; confirm it. At the end click **Finish**, and E.L.L.A. starts again. Your data and settings are preserved.

**From 1.7.9** the space check also counts the copy the setup stores of itself: up to about 1.2 GB on top, usually on the drive of the temp folder. If the copy is on a drive of its own, up to about 2.2 GB are needed there. With everything on one drive it is up to about 7.5 GB in total.

Some antivirus programs slow down or disturb the installer because it writes many files. If you have problems, add an exception for the installer or pause real-time protection briefly.

E.L.L.A. downloads only the parts that have changed. An update is therefore usually much smaller than the full installer. In return, E.L.L.A. keeps a copy of the last installer on your computer: about 1.2 GB.

### New database version (from 1.7.8)

Since 1.7.8 E.L.L.A. ships a newer database (MariaDB 11.8 instead of 11.4). With it the vector search she uses to find memories and document passages works in the installed version too; the comparison is exact, no vector index is created. At the first start after the update from 1.7.3 or older she converts your data herself:

1. She checks the free space (1.1 times the data folder plus 512 MiB is needed) and **copies the data folder**. If there is not enough space or the copy fails, **nothing** is converted.
2. Only then does she convert the database. This can take a few minutes. Leave E.L.L.A. open and do not shut down the computer during this time.

**The backup** is stored in `%APPDATA%\ELLA\mariadb-backup`. It contains personal data, including memories you delete afterwards. E.L.L.A. deletes it herself **after 14 days** (at startup or while running). Under **Settings → About E.L.L.A.** you see it and can delete it right away. If it cannot be deleted completely (for example because another program holds a file), it is listed there as incompletely deleted and can be deleted again. You can also delete the backup folder by hand at any time. If E.L.L.A. has to create a new database (the data folder is missing) while backups are still there, she no longer deletes them on her own, not later either.

As long as the conversion is unfinished (failed, interrupted or not begun), E.L.L.A. **does not delete** either of the two corresponding backups (the first and the latest) on her own, not even after 14 days. When you no longer need them, delete them under **About E.L.L.A.** or by hand.

**From 1.7.9** the 14-day period only starts once the conversion has succeeded. If you want to delete the first backup under **About E.L.L.A.**, E.L.L.A. warns you: it is your way back. If the first backup is missing, it is never replaced by a half-converted state. Backups are matched by folder name, even if the data folder was moved.

**If the conversion could not even begin** (the database took too long to start, a virus scanner blocked a program, or the database account `root` has a password), nothing has been converted. E.L.L.A. tries again at the next start. If a backup already exists, the screen shows the way back here as well.

**If the conversion fails or is interrupted**, E.L.L.A. shows the cause and the paths. The same version does not retry on her own and does not continue with a half-converted state. Only a later version with a newer database may try again.

**Going back to 1.7.3 (by hand, installer version).** Downgrading without the backup is not supported: the old database cannot reliably read the converted data. Anything saved after the backup will be missing.

1. Quit E.L.L.A. via the icon next to the clock. **First copy the backup folder** (`mariadb-backup\<name of the backup>`) additionally to a safe place, for example your Documents.
2. Uninstall E.L.L.A. Your data is kept.
3. In the folder `%APPDATA%\ELLA` rename the folder `mariadb-data`, for example to `mariadb-data-broken`.
4. From the backup copy the folder `data` to `%APPDATA%\ELLA` and rename it to `mariadb-data`.
5. **Only then** install E.L.L.A. 1.7.3 by hand with the installer and start her.

If you would rather try the conversion with the new version again, steps 3 and 4 are enough (quit E.L.L.A. first); at the next start she backs up and converts again.

**Going back to 1.7.3 from the Store version.** Here the data folder **and the backup** are inside the package folder, usually under `%LOCALAPPDATA%\Packages\<package>\LocalCache\Roaming\ELLA`; E.L.L.A. shows the path. **Uninstalling deletes this folder including the backup.** So follow exactly this order:

1. Quit E.L.L.A. and **first** copy the whole `ELLA` folder out of the package folder to a safe place outside, for example your Documents.
2. Check that the copy contains the folder `mariadb-backup`. Only then uninstall the Store version.
3. Put the copied folder into `%APPDATA%\ELLA` (if one already exists there, rename it first).
4. Inside it rename `mariadb-data` to `mariadb-data-broken`, copy the folder `data` from the backup there and name it `mariadb-data`.
5. **Only then** install E.L.L.A. 1.7.3 with the installer from GitHub. Older versions are not available in the Store.

If **another database** is using port 3306, E.L.L.A. does not touch it and tells you instead. This can be a MariaDB or MySQL service of your own, or a leftover from an earlier start. If earlier versions of E.L.L.A. had been using that other database, your previous data is still there, unchanged. Stop the other database (or restart the computer) and start E.L.L.A. again.

### If you are coming from 1.7.2 or older

The changes from 1.7.3 apply in addition:

- **Back up your data first** (a copy of the data folder with the program closed). At the first start E.L.L.A. assigns old data to the first profile and rebuilds tables. Only the assignment to profiles can be reverted, not the chat history and not name and place per profile. In addition you can save memories, rules, alarms, tasks and setups under **Settings → Backup**.
- **Changed default rules are reset once.** If you changed the action of a default rule in 1.7.2 (for example to “deny”) or renamed a default rule, E.L.L.A. restores the default at the first start after the update. 1.7.2 itself did that at every start. From 1.7.3 on your changes are kept. Your own rules and switched-off rules remain. After the update check under **Settings → Rules** that everything is as you want it.
- **License:** The lock is now armed; without an active license you see the license window (chapter 3).
- **Own Ollama:** E.L.L.A. now uses only her own Ollama (chapter 16). Models you had loaded in another Ollama are not visible.
- **Models:** The models already set are remembered once (chapter 16).
- **Profiles:** Old data lands in the first profile “Standard” (chapter 5).
- **Setups:** Steps that are not among the six allowed ones are removed on loading (chapter 8).

### Good to know

- **From version 1.6.9 on:** The in-app update exists from version 1.6.9. If you have an older version, install 1.6.9 once by hand with the installer.
- **Microsoft Store:** The Store version gets its updates through the Store.
- **Offline mode:** In offline mode nothing is checked or downloaded.
- **If it does not work:** E.L.L.A. tells you why – connection interrupted, file damaged, not enough disk space. You can try again or download the installer by hand.
- **Update not completed:** If the old version is still running after the update, E.L.L.A. says so under **About E.L.L.A.**; the startup log then names both versions.
- **Program gone after the update:** The downloaded installer is at `%LOCALAPPDATA%\@elladesktop-updater\pending\ELLA-Setup-<version>.exe`. Start it with a double-click and choose “For all users”. Your data stays in `%APPDATA%\ELLA`, and no new onboarding is needed. For a file started by hand Windows shows “unknown publisher” (the installer is not signed): **More info → Run anyway**.

---

## 18. The Directive and your rules

### The four basic rules

The E.L.L.A. Directive consists of four prohibitions. They are built in and cannot be switched off:

1. **No harm** – neither physical nor financial, psychological or to your data.
2. **No concealment** – everything E.L.L.A. does is visible to you and is logged.
3. **No surveillance** – nothing is captured without your knowledge and consent.
4. **No data sharing** – nothing goes to third parties without your explicit consent.

If E.L.L.A. refuses something because of the Directive, a red notice appears with the reason.

### Your own rules

In addition you set your own rules, in the chat or under **Settings → Rules**:

- “Create a rule: E.L.L.A. must not delete files.”

A rule from the chat always applies to exactly one tool. E.L.L.A. only creates it when you explicitly want to block or allow something. A rule for all tools at once is never created in conversation – if you need one, create it under **Settings → Rules**.

Under **Settings → Rules** you can also switch single rules off. A rule you switched off stays off after a restart. If you change the action of a default rule (allow or deny), that too stays after a restart. In homework mode rules cannot be changed.

### Which tools E.L.L.A. may use

From 1.8.0 on, E.L.L.A. has 125 tools (124 fixed ones plus “Load setup”, which is only offered when setups exist), 110 of them on by default and 15 off. Under **Settings → Tools → Allowed tools** each one has a switch. There you switch single tools on and off and then click **Save**. If it worked, the button shows “Saved ✓”. Otherwise “Not saved (…)” appears with the reason – then try again.

Most tools are switched on by default. **Switched off by default** are the tools with which E.L.L.A. operates your computer herself or reaches deep into the system. You switch them on only if you want that:

| Tool                    | What E.L.L.A. can do with it                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| Send keystrokes         | send key presses to the active window                                                       |
| Move mouse              | move the mouse pointer                                                                      |
| Click at position       | click at a spot on the screen                                                               |
| Drag and drop           | drag something with the mouse                                                               |
| Click UI element        | click a button or field in a program                                                        |
| Control windows         | minimize, maximize, close and move windows                                                  |
| Launch program directly | start an approved program with extra options                                                |
| Read screen (OCR)       | read the text on the screen                                                                 |
| Watch screen            | wait for a change on the screen                                                             |
| Run command             | run a system command                                                                        |
| Manage services         | start and stop Windows services                                                             |
| Delete files            | delete several files at once (see chapter 11)                                               |
| List monitors           | name the connected screens                                                                  |
| Open app on a monitor   | open a program on a particular screen                                                       |
| Desktop look            | preview a new look for desktop mode or arrange the widgets (takes effect only with “Apply”) |

If you ask E.L.L.A. for something whose tool is switched off, she answers that the function is disabled. Then you switch the tool on in the list.

Tools that are switched on stay bound to the Directive as well: E.L.L.A. uses the mouse, keyboard and screen only at your direct request, never in a follow-up step of her own choosing.

Browser control (chapter 9), plugins (chapter 10) and the clipboard history (chapter 14) have switches of their own and are off at first as well.

---

## 19. Privacy

- Conversations, memory and settings are stored on your computer.
- E.L.L.A. sends no usage data and does not analyze your behavior.
- The local language model and the database run on your computer.

Connections to the outside exist only for specific purposes:

- **License check** – on activation and afterwards at most every 30 days (not in offline mode).
- **German voice** – the text read aloud goes to Microsoft (not in offline mode).
- **Web search, weather, location, web pages** – when you ask for them.
- **Cloud providers (OpenAI, Claude, Hetzner)** – only with your own key, your consent to the provider and the matching setting, never in offline or homework mode.
- **Gmail and Google Calendar** – only after you sign in.
- **Plugins** – only to the servers you approved.
- **Update check** – only at the push of a button.
- **Model download** – once during setup.
- **Speech recognition** – a one-time download of the model (about 945 MB) with the first voice input.
- **Memory model** – only if it is missing from E.L.L.A.'s model folder.

The complete list is under [Network connections](network.md).

---

## 20. Keyboard shortcuts

| Shortcut         | Effect                                 |
| ---------------- | -------------------------------------- |
| `Ctrl+Alt+Space` | Switch dictation mode on and off       |
| `Ctrl+Alt+G`     | System-wide gesture control on and off |
| `Esc`            | Leave the presentation                 |

The shortcuts for dictation and gestures can be changed in the settings.

---

## 21. When something does not work

**E.L.L.A. does not answer.**
The local language model is probably not running. An orange bar in the chat shows this. Wait a moment or restart E.L.L.A. Say “Run self-test” to check the components.

**At startup E.L.L.A. reports that the database has not started.**
The screen names the cause and the next step. Usually **Retry** or restarting E.L.L.A. helps.

**At startup E.L.L.A. reports that the database could not be converted** (or that there is not enough space for the backup, the conversion was interrupted, or another database is using the port).
Follow the instructions on the screen; the way back is described in chapter 17, “New database version”.

**The license window appears although I had already activated E.L.L.A.**
The reason is shown above the input field (chapter 3, “The license”). Enter the key again. If the license server cannot be reached, E.L.L.A. does not lock you out; if the window appears anyway, one of the reasons listed there applies.

**The license window cannot be used, “Activate” is blocked.**
Offline mode is on. Click **Switch off offline mode** in the window and activate again.

**At the top it says “The local model isn't running right now …”.**
E.L.L.A.'s own Ollama is not running. With a cloud key E.L.L.A. answers through the cloud provider, without one she does not. Saving memories and reading documents only work again once the model is running. Restart E.L.L.A. (chapter 16). In homework mode she does not answer through the cloud, even with a key.

**A model is locked, the settings say “View”.**
The model deviates from what E.L.L.A. remembered. Look at the deviation and reload the model, or release the deviation explicitly (chapter 16). This is not possible in homework mode.

**E.L.L.A. reports that her settings were damaged.**
The damaged file stays in the data folder as `settings.json.defekt-<time>` and is never overwritten; E.L.L.A. loaded the backup instead or, if there was none, took factory settings. The kept file may contain credentials – delete it if you do not need it. With factory settings, protective settings such as homework mode and the PIN, offline mode and switched-off tools are reset. The message also appears in presentation mode.

**E.L.L.A. asks before she remembers or creates something.**
E.L.L.A. read something foreign shortly before (web page, e-mail, file). She then asks before storing and before creating a setup (chapter 4, “Foreign content gives no orders”). That is intentional.

**E.L.L.A. cannot find a program.**
**Settings → Programs**: scan again or add the program by hand.

**E.L.L.A. refuses something.**
The red notice gives the reason: the Directive or one of your rules. You change your own rules under **Settings → Rules**.

**E.L.L.A. only talks instead of doing something.**
She only gets tools when your message shows what it is about. Name the thing (“Open the calculator”, “Set the volume to 30 percent”, “Search the internet for …”). If she offered to look something up, a “Yes” is enough.

**Below the answer it says “from memory, not looked up”.**
E.L.L.A. answered a knowledge question without a tool. If it matters, say “Look it up” – she then searches the internet.

**E.L.L.A. will not store my memory.**
She does not store texts that are too short, mere observations, or instructions that would change her character. She tells you why.

**E.L.L.A. says the function is disabled.**
The tool for it is switched off. Switch it on under **Settings → Tools → Allowed tools** and click **Save**. Chapter 18 lists the tools that are off by default.

**E.L.L.A. does not use my plugin.**
Check whether it is enabled under **Settings → Plugins** and whether one of its keywords appears in your question. If the plugin file was changed, you have to approve it again.

**E.L.L.A. does not click in the browser.**
Say in your message what she should click, using the label on the page: “Click on Imprint.”

**E.L.L.A. answers slowly.**
How fast the local model answers depends on the graphics card. Choose a smaller hardware profile under **Settings → LLM** or use a cloud provider. More under [Hardware](hardware.md).

**At startup it says “E.L.L.A. is not starting” or “Settings could not be loaded”.**
E.L.L.A. could not reach her settings just now – they are not lost. Wait a moment and click **Retry**, or restart E.L.L.A. If the screen stays, the startup log helps (see below).

**At the top it says “The memory model is missing …”.**
Without this model E.L.L.A. stores no memories and reads no documents. Restart E.L.L.A. with an internet connection and she downloads it (chapter 5).

**The first voice input takes a long time.**
E.L.L.A. is then downloading the speech recognition once (about 945 MB). The bar “Setting up speech recognition (one time)” shows the progress. Without internet this does not work; E.L.L.A. tries again with the next voice input (chapter 6).

**E.L.L.A. does not react to “Ella”.**
Check under **Settings → Tools → Voice input** whether **Wakeword** mode is selected and whether a notice there explains why wakeword detection is not available.

**E.L.L.A. cannot open a document from her document knowledge.**
It was probably added before version 1.7.1, and the copy is gone. Add it again under **Settings → Tools → Local RAG — Document Knowledge** (chapter 11).

**A setting was not applied.**
Many settings take effect only after you click **Save** at the bottom of the page. If it says “Not saved (…)”, the message gives the reason. The choice of provider under **Settings → LLM** takes effect immediately.

**Where is the startup log?**

- **Installer version:** `%APPDATA%\ELLA\ella-startup.log`
- **Store version:** `%LOCALAPPDATA%\Packages\<package>\LocalCache\Roaming\ELLA\ella-startup.log` – `<package>` is the folder whose name contains “E.L.L.A.”.

Under **Settings → About E.L.L.A.** you can also copy the most important details about your system for a support request.

More answers are in the [FAQ](faq.md).

---

_E.L.L.A. v1.8.0 – Embedded Local Logic Agent_
_For Windows 10 and 11 (64-bit)_
