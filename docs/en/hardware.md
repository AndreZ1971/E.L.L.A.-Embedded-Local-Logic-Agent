# E.L.L.A. – Hardware Guide

Version 1.8.0

The figures on [ella-agent.de](https://ella-agent.de) are binding. This guide explains them.

---

## In short

E.L.L.A. runs on most Windows computers of recent years. She runs best with an NVIDIA graphics card, because the language model is loaded into the memory of the graphics card. Without a suitable graphics card the processor does the work – that works, but is slower.

> **What is VRAM?** VRAM is the memory of the graphics card. The language model is loaded there. The more VRAM, the more smoothly E.L.L.A. answers.

---

## System requirements

| Component        | Minimum                           | Recommended                   |
| ---------------- | --------------------------------- | ----------------------------- |
| Operating system | Windows 10/11 (64-bit)            | Windows 11                    |
| Processor        | Intel i3 (12th gen) / AMD Ryzen 3 | Intel i5/i7 / AMD Ryzen 5/7   |
| Memory           | 8 GB                              | 16 GB                         |
| Graphics card    | NVIDIA GTX 1060 (6 GB VRAM)       | NVIDIA RTX 2060+ (12 GB VRAM) |
| Storage          | 10 GB SSD                         | 20 GB SSD                     |

With the minimum configuration E.L.L.A. runs but answers more slowly. With the recommended configuration she answers smoothly.

On the first start E.L.L.A. checks your hardware and suggests a suitable language model. The suggestion is preselected; you confirm it or choose differently. Nothing is downloaded before that.

| Found                                               | Suggestion                                          |
| --------------------------------------------------- | --------------------------------------------------- |
| NVIDIA graphics card with 6 GB of VRAM or more      | `llama3.1:8b`                                       |
| NVIDIA graphics card with 4 to 6 GB of VRAM         | `llama3.2:3b`                                       |
| no or a smaller NVIDIA card, 8 GB of memory or more | `llama3.2:3b` – slow; alternative: a cloud provider |
| no or a smaller NVIDIA card, less memory            | no local model, cloud provider with your own key    |

Any other choice remains possible, including "No local model".

---

## With and without a graphics card

### With an NVIDIA graphics card

If your computer has an NVIDIA graphics card with enough VRAM, the language model runs directly on the graphics card. This is the fastest option.

The default model is `llama3.1:8b`. On a card with 12 GB of VRAM it fits completely into the graphics memory. If the graphics memory is not quite enough, the processor handles part of the work – E.L.L.A. then answers more slowly.

| Graphics card             | VRAM       | Experience with E.L.L.A.                     |
| ------------------------- | ---------- | -------------------------------------------- |
| RTX 2060 12 GB and above  | from 12 GB | smooth – the recommended configuration       |
| RTX 3060 8 GB and similar | 8 GB       | good                                         |
| GTX 1060 6 GB and similar | 6 GB       | minimum – runs, slower depending on the load |

> **Note:** AMD graphics cards are supported by Ollama on Windows only to a limited extent. If acceleration does not work, the processor takes over automatically.

### Without a graphics card

Without a suitable graphics card the processor computes the answers. That works but takes noticeably longer.

**Tip:** With your own **cloud key** (OpenAI, Claude or Hetzner AI Inference) E.L.L.A. can have the answers computed there. Your own hardware then matters less. In return your messages go to the chosen provider, and the provider bills you for the usage. This requires your explicit consent for that provider.

| Mode (Settings → LLM)           | Speed                                       | Data                              |
| ------------------------------- | ------------------------------------------- | --------------------------------- |
| Local (Ollama)                  | fast with a graphics card, otherwise slower | stays on your computer            |
| Cloud (internally: cloud first) | independent of your own graphics card       | goes to the chosen cloud provider |
| Auto                            | local first, the cloud only as a fallback   | depends on the request            |

---

## Does E.L.L.A. work on my laptop?

Yes, from 8 GB of memory (16 GB recommended). How fast she answers depends on the graphics card:

| Laptop                             | Experience                                     |
| ---------------------------------- | ---------------------------------------------- |
| with a strong NVIDIA graphics card | like a desktop computer                        |
| with a small NVIDIA graphics card  | works, answers more slowly                     |
| without a dedicated graphics card  | works but is slow – a cloud key is recommended |

**Battery:** The language model uses a lot of energy. On a laptop, mains power is recommended.

If the computer is not powerful enough for the elaborate HUD or Aura appearances, E.L.L.A. stays on the plain “Calm” appearance by herself.

---

## Automatic acceleration

E.L.L.A. switches on two Ollama optimizations by herself: **Flash Attention** speeds up the processing of your requests, and a compact way of storing the cache reduces the need for graphics memory. You do not have to configure anything.

With the local model, chat and helper tasks use the same context size, so it is no longer reloaded because of differing context sizes; different models still cause reloads. Measured only with `llama3.1:8b` on an RTX 2060 with 12 GB: graphics memory in use after a conversation rose from about 7.5 to 8.0 GB. `llama3.2:3b` and smaller cards were not measured. Training a personal model is blocked in the installed app.

---

## Disk space

| Component                         | Size (approx.) | Note                                                                     |
| --------------------------------- | -------------- | ------------------------------------------------------------------------ |
| Installer                         | about 1.2 GB   | measured on the 1.7.8 package                                            |
| Installed program                 | about 2.8 GB   | measured on the unpacked 1.7.8 package                                   |
| Language model `llama3.1:8b`      | 5 GB           | downloaded once on the first start                                       |
| Memory model                      | 0.3 GB         | for memories and document knowledge; in the installer, no download       |
| Local speech recognition          | 0.9 GB         | downloaded once on the first voice input (only if you speak)             |
| Copy of the installer for updates | about 1.2 GB   | the basis for keeping updates small                                      |
| Database                          | grows          | with use                                                                 |
| Database backup at update         | like data      | as large as the data folder; removed after 14 days, exception: see below |

**When updating from 1.7.3** E.L.L.A. copies the data folder before she converts the database. This needs free space of **1.1 times the data folder plus 512 MiB**. In measurements with test data the backup was as large as the data folder (about 200 MiB at around 1,000 and about 514 MiB at around 10,000 entries). The installer needs additional space and checks that itself. The backup is removed after 14 days. Exception: as long as the conversion is unfinished (failed, interrupted or not begun), both backups, the first and the latest, stay; you can delete them by hand.

The language model takes up most of the space. Its download shows progress, speed and time left.

---

## Frequently asked hardware questions

### Can I choose a smaller language model?

Yes. Under **Settings → LLM** you choose another hardware profile or enter the name of your own Ollama model. Smaller models need less graphics memory and answer faster but understand difficult requests less well. Not every model can use tools – E.L.L.A. is proven with `llama3.1:8b`. E.L.L.A. uses her own Ollama; models of another Ollama are not visible there. If the local model is not running, E.L.L.A. says so at the top of the window; with a key and your consent for a cloud provider she then answers through that provider – not in homework mode or offline mode, and not with the mode “Local (Ollama)”.

### My computer has only 8 GB of memory – does that work?

Yes, 8 GB is the minimum. Close other programs if E.L.L.A. gets slow. 16 GB is recommended.

### Do I need an SSD?

Recommended. An SSD speeds up the start of E.L.L.A. and the loading of the language model considerably.

### Can I use E.L.L.A. and games at the same time?

If the language model occupies the graphics memory, little is left for games. Quit E.L.L.A. before gaming via the icon in the notification area.

---

_E.L.L.A. v1.8.0_

_Further documentation: [FAQ](faq.md) – [Network connections](network.md) – [User manual](bedienungsanleitung.md)_
