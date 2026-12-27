# E.L.L.A. – Frequently Asked Questions: Desktop mode

This file belongs to the general [FAQ](faq.md) and to the manual `bedienungsanleitung-desktop.md`. It covers desktop mode only (widgets, living wallpaper, your own looks, the design toolkit). Desktop mode is at an early stage and off by default.

> **Tip: Give this file to E.L.L.A. as a document and she will help you.** Add it under **Settings → Tools → Local RAG — Document Knowledge → Add file**. After that E.L.L.A. answers questions about it right in the chat. Which files exist and how this works is explained in the [User manual](bedienungsanleitung.md), chapter 2.

---

## 1. Turning it on and the basics

### What is desktop mode?

From 1.8.0 E.L.L.A. can show widgets and a living wallpaper on your Windows desktop, and you can use your own looks. It is at an early stage and off by default. Switch it on under **Settings → Appearance → Desktop mode**. The widgets cannot be operated by keyboard or screen reader. Details are in the [desktop mode manual](bedienungsanleitung-desktop.md).

### How do I turn desktop mode on?

Open **Settings → Appearance**, section **Desktop mode**, and choose **On**. Changes take effect after a few seconds. **Off** turns it off again.

### Which widgets are there, and how do I choose them?

Under **Show widget**, click every widget you want to see; a second click removes it. All HUD panels except **Fine-Tuning** are available. **Clock & Time**, **System**, **Routines** and **Directive** are selected by default. With no widget selected, desktop mode shows nothing, unless you have turned on the living wallpaper.

### I do not see any widgets. What is wrong?

Check in this order:

- Without an active license, a completed setup or the database, no widgets appear, and there is no message about it.
- If no widget is selected, desktop mode shows nothing.
- `Ctrl+Alt+H` hides and shows all widgets; after a restart they are visible again.
- If Windows reports full screen, a game or a presentation, widgets on **Always on top** give way.

### What do the layers mean?

**On the desktop** (default) sits behind all windows. **Normal** behaves like a window: other programs can cover it, and if you grab it by the handle at the top it comes to the front. **Always on top** stays above the other windows. Each additional layer in use needs more memory.

### How do I hide the widgets quickly?

With `Ctrl+Alt+H`, or with **Hide desktop widgets** in the menu of the E.L.L.A. icon in the notification area. If the shortcut is already in use, E.L.L.A. tells you and does not register another one. Free it, then turn desktop mode off and on again.

### Do the widgets show private content?

By default E.L.L.A. holds private content back: for Tasks, Emails, Memory, Network and Notices you see only numbers (**Count only**), for Monitors no program or monitor names, for Clock & Time no texts of alarms and reminders, for Music no titles. To see the content, click the widget's button to switch it off. Visible widgets show up in screen sharing and screenshots, also in screenshots that E.L.L.A. takes herself. Hide the widgets with `Ctrl+Alt+H` before sharing your screen.

### How do I use the widgets?

- **Start a routine:** two clicks. The first shows **Start?**, the second starts it. A double click is not enough. One click cancels a running routine.
- **Control music and change the volume:** also with **Without titles**.
- **Tick off tasks and mute notices:** only if you have switched **Count only** off for these widgets.

### On which monitor do the widgets appear?

On the main monitor. There is no monitor choice for widgets like the one for the living wallpaper. You can drag a widget by its top handle to another monitor. Fixed slots and the places set in the kit apply only on the main monitor. The wallpaper and the foreground, by contrast, run on the monitors you chose for them.

### How do I move a widget?

Drag it by the handle at its top edge, also to another monitor. With **Dock widgets to fixed places** (on by default) it snaps into place near a fixed spot. Hold Shift while releasing and it stays exactly where you drop it. **Reset positions** discards the remembered positions after a confirmation; your selection and layers stay.

---

## 2. Living wallpaper

### What is the living wallpaper?

It shows E.L.L.A. as an orb behind your desktop icons. It also runs without widgets and leaves your Windows wallpaper untouched. You turn it on under **Settings → Appearance → Desktop mode** in the section **Living wallpaper**. The orb shows whether E.L.L.A. is ready, listening, thinking or speaking.

### Why does the wallpaper sometimes stand still?

Drawing costs power and processing time. So the wallpaper rests while a full-screen or maximized window covers this monitor, the screen is locked or off, the computer is asleep, or the battery is low with no mains power connected (or battery saver is on). The same section shows the current reason as text.

### Can I show a figure instead of the orb?

Yes, the Holo avatar. In the **Look** section choose the card **Holo avatar** and click **Apply** (with the built-in HUD you create a copy first). It only appears while the living wallpaper is on. Whether it can be selected depends on free graphics memory; the result is shown below the card. If memory runs short, the wallpaper shows the orb again and says so in the notification area. You pick an image of your own with **Choose your own image**.

### The wallpaper cannot be attached, or it looks odd next to Lively. What now?

If the wallpaper cannot be attached, the section says so; the widgets keep running. If attaching fails several times, turn it off and on again. If a wallpaper program such as Lively is already running, the orb may partly cover its background. How the two stack has not been checked; if in doubt, turn one of them off.

---

## 3. Looks and packages

### How do I change the look of the orb and the widgets?

Open **Settings → Appearance → Desktop mode**, section **Look**. The built-in **HUD** cannot be changed; click **Customize (creates a copy)** and then change the accent color, **Position of the orb**, the state text, smooth display or the display. Every change runs at once as a preview on the desktop and ends by itself after a while. It is only saved with **Apply**; **Discard changes** takes it back. **Back to HUD** selects the built-in look again.

### Where are my looks stored?

Each look is a folder with a file `design.json` at `%APPDATA%\ELLA\desktop-designs\<name>\design.json`. In the Store version the data folder is elsewhere; **Open folder** in the Look section always opens the right one. After editing by hand, click **Reload**.

### Why does the HUD apply instead of my look?

If the chosen look cannot be used (file missing or invalid, too large, not enough contrast, missing or damaged picture, unsafe location), the HUD applies. The Look section then shows **The HUD applies because the chosen look cannot be used.** and the reason. Tip: create a copy with **Customize** and edit its file; then you see the reason. A new file with an error in `design.json` does not appear in the list at all.

### How do I pass on a look?

Below every look of your own there is **Save as package**. It creates a ZIP file with `paket.json`, `design.json` and exactly the files named in it. Only pass on images that are yours or that you are allowed to share. Image files can contain details such as the location where a photo was taken; E.L.L.A. does not remove them.

### How do I load a package?

With **Load package**. A new look is always created, nothing is overwritten; it is only applied once you select it.

### “Load package” fails. What can I do?

The whole package is checked before anything is written; on any violation nothing is created. The message names the limit that was exceeded, the value found and the value allowed and, if an image is involved, the field (for example “Ornament 3”). It collects several findings at once. Note:

- Images that are too large are adjusted when loading (shrunk and usually re-encoded from PNG to WebP); the originals in your ZIP file stay unchanged. This can reduce sharpness, so check the result on screen.
- E.L.L.A. rejects very large packages and very many or very large images with a message that names the limit.
- JPEG in a package is allowed only for the background picture. For any other image the message names the format as the reason.
- If you pack it yourself: ZIP files from Explorer or `Compress-Archive` are accepted when you select the files themselves. A packed whole folder is rejected, as are ZIP files from 7-Zip or `tar`.
- A package from a newer version of E.L.L.A. says so as the reason.
- In homework mode saving and loading are locked.

### Can I change the look by request?

Yes, with the tool **Desktop look** (`set_desktop_look`). It is off by default: switch it on under **Settings → Tools → Allowed tools** and click **Save**; desktop mode must be on as well. E.L.L.A. then starts a preview and shows a card in the program window with **Apply** and **Back**; without a click nothing changes. Ask for one thing per sentence and read the card before you apply. By request is blocked in homework mode.

---

## 4. Design toolkit (from 1.8.1)

### What is the design toolkit?

With the toolkit you set cases, add-ons, ornaments and the size and shape of the widgets in the program, without writing `design.json` by hand. It is under **Settings → Appearance → Desktop mode → Look**, appears only for a look of your own (copy the built-in HUD first with **Customize (creates a copy)**) and only in the program window. Every step is written at once, checked first; there is no **Apply** for it. Details: [desktop mode manual](bedienungsanleitung-desktop.md), chapter “Design toolkit”.

### How do I undo a step?

With **Kit: step back**. The history is shared by ornaments, cases, add-ons, widget sizes and building blocks. It is kept in memory only and is lost when the program quits. It is not the same as **Undo arrangement** for the widgets.

### Where do I get a template to build from?

Next to **Copy template** there is **Download template**. The button is always there, even without a cloud key. It saves a ZIP file with explanations, a table of sizes, a text for an AI program of your choice, an example for `design.json` and placeholder images for measuring. It is not a package and cannot be opened with **Load package**. In homework mode the button is locked.

### How do I make a widget round?

In the section **Widget sizes and cases** every widget has a card. Set the switch **Shape** to **Round** and choose the **Size (diameter)**. A round widget is a circle; the case image is laid on it as a whole image. A ring fits best: with **Add a ring** right in the card you choose **Iron**, **Brass** or **Glass**. Widgets with little text suit this well, for example clock and system; widgets with a lot of text are only partly readable when round.

### How do I change the position and size of the widgets?

On the cards you set case, shape, size, content and position. In the section **Arrange ornaments** the preview also shows the widgets that are switched on as small housings; drag them to their spot in the picture or move them with the arrow keys. Widgets without a free place stand in the “fixed column”. **Back to fixed slot** removes the free place.

### Do the places apply at once on the desktop?

Yes. The places of a look apply at the desktop without clicking **Use this arrangement**: when you choose the look and whenever you change a place in the kit, in each case on the main monitor. A widget you moved yourself at the desktop stays there until you choose the look again or change the place, size or shape of exactly that widget in the kit. If there is no free room at the desktop or the widget is on another monitor, the change stays saved and a message says it was not applied at the desktop. E.L.L.A. does not write places dragged at the desktop back into the look.

### Why are the buttons in the toolkit locked?

The toolkit is locked in homework mode, with unsaved changes in the Look section (first **Apply** or **Discard changes**), while another operation runs, and for the built-in HUD (create a copy first). The reason is shown in the section; the display stays readable.

### My look is rejected by version 1.8.0. Why?

As soon as a look uses fields of the toolkit, E.L.L.A. writes the package in a newer package version. Version 1.8.0 only reads the oldest package version and rejects newer ones as “from a newer version”; a loose `design.json` with new fields is rejected as an unknown field. The HUD applies there then. Packages from 1.8.0 still load.

---

## 5. When something does not work

### The desktop shows “No connection to E.L.L.A.”.

E.L.L.A. is not responding in the background at the moment. If the widgets fail repeatedly, they stay closed; turn desktop mode off and on again.

### Can I operate the widgets by keyboard or screen reader?

No. The widgets on the desktop cannot be operated by keyboard or screen reader.

### What applies in homework mode?

Private content stays held back and cannot be released. Saving and loading packages, renaming, the request and the toolkit are locked. Everything else in desktop mode can still be changed. The widgets are shown without motion, as in blind mode and with the Windows setting for reduced motion.

### What does the emergency switch do to desktop mode?

The emergency switch (only outside homework mode) turns desktop mode off and resets its settings. Saved positions stay.

### How safe is desktop mode with screen sharing?

E.L.L.A. does not detect screen sharing without full screen. Hide the widgets with `Ctrl+Alt+H` first. The reliable indicator for an open microphone is the red dot on the notification area icon; the sign on the desktop can be covered by other windows or a full-screen program.

---

_Further documentation: [FAQ](faq.md) – [FAQ Plugins](faq-plugins.md) – [Desktop mode manual](bedienungsanleitung-desktop.md) – [User manual](bedienungsanleitung.md)_
