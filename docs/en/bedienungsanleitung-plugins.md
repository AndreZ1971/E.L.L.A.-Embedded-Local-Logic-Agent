# E.L.L.A. – User Manual: Plugins

This part is for you if E.L.L.A. should fetch information from a service on the internet or in your home network, for example exchange rates or public holidays. It belongs to the general [User manual](bedienungsanleitung.md), which explains installation, settings and the chat. The notes on long responses apply from 1.8.0.

> **Tip: Give this file to E.L.L.A. as a document and she will help you.** Add it under **Settings → Tools → Local RAG — Document Knowledge → Add file**. After that E.L.L.A. answers questions about it right in the chat. Which files exist and how this works is explained in the [User manual](bedienungsanleitung.md), chapter 2.

## Plugins – teaching E.L.L.A. something new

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
