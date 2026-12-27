# E.L.L.A. – Frequently Asked Questions: Plugins

This file belongs to the general [FAQ](faq.md) and to the manual `bedienungsanleitung-plugins.md`. It covers plugins only. The technical structure of a plugin file is described in [Plugins](plugins.md).

> **Tip: Give this file to E.L.L.A. as a document and she will help you.** Add it under **Settings → Tools → Local RAG — Document Knowledge → Add file**. After that E.L.L.A. answers questions about it right in the chat. Which files exist and how this works is explained in the [User manual](bedienungsanleitung.md), chapter 2.

---

## 1. Basics

### What is a plugin?

A plugin gives E.L.L.A. a new source of information, for example exchange rates or public holidays. It describes an internet address and the values that are sent there. A plugin contains no program.

### How do I get a plugin?

The easiest way is to let E.L.L.A. build it. Give her a name, keywords and an example address that works in the browser:

> Build me a plugin for exchange rates. Keywords: exchange rate, euro, dollar, convert. The address is https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD

After that open **Settings → Plugins**, click **Rescan**, review the plugin and enable it. The tab also shows these steps as a quick guide.

### How do I enable a plugin?

Open **Settings → Plugins** and click **Rescan**. The plugin appears in the list. Click **Review and enable…**. You see which server receives data and which values are transmitted. If you agree, click **Approve and enable**.

### Why do I have to enable a plugin myself?

So that nobody from outside – no web page, no document, no email – can make E.L.L.A. send data to a foreign server. E.L.L.A. can create a plugin but never enable it. Before enabling you see which server receives data and which values are transmitted. Your approval applies exactly to the state you saw: if the plugin file is changed later, E.L.L.A. switches the plugin off at once and you have to review it again.

### Can I build a plugin for a service that needs a key?

Not through the chat. Services with a key or a login are set up through the plugin file by hand. The structure is described in [Plugins](plugins.md).

---

## 2. Using plugins and remembering results

### How do I ask a plugin?

Ask your question with all the values needed, for example “What is 250 euros in dollars?” or “Convert 80 dollars to euros.” One of the plugin's keywords or its name must appear in the question.

### Why does E.L.L.A. not use my plugin?

Check three things: Is the plugin enabled? Does one of its keywords or its name appear in your question? Do you give all the values needed (“What is 250 euros in dollars?”)? If the plugin file was changed after your approval, the plugin is switched off until you review it again.

### Can I ask what the rate was yesterday?

Yes, if you ticked **Remember results** when enabling the plugin (off by default). E.L.L.A. then stores every reply of the plugin with its date and time on your computer and answers “What was the rate yesterday?” from these values. For a day without a stored value she says that she does not know – she does not guess. You see and delete the values on the **Memory** page in the **Observations** section, one by one or all of a plugin.

Without “Remember results” the plugin only knows the present. E.L.L.A. then says honestly that she has nothing stored and offers to look up the current value. A “Yes, look it up” queries exactly this plugin.

Tip for rates: create the plugin with the amount **1**. Then every stored value is the rate itself.

---

## 3. When something does not work

### E.L.L.A. says she created a plugin, but I cannot see it. What now?

Click **Rescan** under **Settings → Plugins**. If it does not appear then, it was not created. Write your request again in a single message: the word “plugin”, the name and the complete address starting with `https://`.

### What happens to plugins in homework mode, offline mode and with the emergency switch?

In homework mode plugins are locked. In offline mode they work only for devices in the home network. The emergency switch turns all plugins off. More in the general [FAQ](faq.md), chapters 14 and 16.

---

_Further documentation: [FAQ](faq.md) – [FAQ Desktop mode](faq-desktop.md) – [Plugins manual](bedienungsanleitung-plugins.md) – [Plugins](plugins.md)_
