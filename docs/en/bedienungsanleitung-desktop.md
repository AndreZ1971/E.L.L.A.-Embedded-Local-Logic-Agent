# E.L.L.A. – User Manual: Desktop Mode

This part is for you if E.L.L.A. should appear on your Windows desktop: with widgets, a living wallpaper and a look of your own. It belongs to the general [User manual](bedienungsanleitung.md), which explains installation, settings and the chat. If you are looking for plugins, see the [User manual: Plugins](bedienungsanleitung-plugins.md).

Version 1.8.1 (work in progress, not yet released)

> **Tip: Give this file to E.L.L.A. as a document and she will help you.** Add it under **Settings → Tools → Local RAG — Document Knowledge → Add file**. After that E.L.L.A. answers questions about it right in the chat. Which files exist and how this works is explained in the [User manual](bedienungsanleitung.md), chapter 2.

## Desktop mode (from 1.8.0)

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

**Monitors.** The widgets appear on the main monitor. There is no monitor choice for them like the one for the living wallpaper. You can drag a widget by its top handle to another monitor. Fixed slots and the places set in the kit, however, apply only on the main monitor.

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

**Microphone sign.** While the microphone is open, the widget windows show the sign **Microphone on**, even when the widgets are hidden. Without any selected widgets there is no sign on the desktop, and the living wallpaper shows none. Other windows or a full-screen program can cover the sign. The reliable indicator is the red dot on the notification area icon (see the [User manual](bedienungsanleitung.md), chapter 6).

**Calm display.** In homework mode, in blind mode and with the Windows setting for reduced motion, the widgets are shown without motion.

**Homework mode.** Private content stays held back and cannot be released. Everything else in this section can still be changed.

**Emergency switch.** It (only outside homework mode) turns desktop mode off and resets its settings. Saved positions stay.

**If something does not work.** If the desktop shows **No connection to E.L.L.A.**, E.L.L.A. is not responding in the background at the moment. If the widgets fail repeatedly, they stay closed; turn desktop mode off and on again.

**Limits:**

- The widgets are meant for the installed E.L.L.A. app. Neither the installed version nor the Store version has been tested yet.
- The widgets on the desktop cannot be operated by keyboard or screen reader.
- Each additional layer in use (**Normal**, **Always on top**) needs more memory: measured with two monitors, about 110 MB of private memory per layer.
- Screen sharing without full screen is not detected.

### Living wallpaper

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

### Desktop look

The desktop look sets how the orb and the widgets look on the desktop. It applies to desktop mode only; the look in the program window stays as it is. The built-in **HUD** is fixed and cannot be changed. Your own looks are copies of it.

**Changing it.** Open **Settings → Appearance → Desktop mode**, section **Look**. Click **Customize (creates a copy)** and change the accent color, **Position of the orb**, the state text, smooth display or the display (orb or holo avatar). Every change runs at once as a preview on the desktop and ends by itself after 60 seconds. It is only saved with **Apply**; **Discard changes** takes it back. **Back to HUD** selects the built-in look again. **Delete look** removes the copy, and the HUD applies. If its folder holds other files, the folder stays and E.L.L.A. says so. All other values (colors, fonts, corners, your own font files, places) you change in the file or, partly, by request.

**Rename.** Every design of your own has a **Rename** button (never the HUD). It only changes the displayed name; folder, images, selection and unsaved changes stay. Allowed are 1 to 40 characters: letters (including Ä, Ö, Ü and ß, no other accents), digits, single spaces, `-` and `_`. Folder names stay without umlauts. The button is locked in homework mode. A copy of a design you named yourself takes that name plus “Kopie”, for example “Mein Büro Kopie”.

**Where it is stored.** Each look is a folder with a file `design.json` at `%APPDATA%\ELLA\desktop-designs\<name>\design.json`. In the Store version the data folder is elsewhere (usually under `%LOCALAPPDATA%\Packages\<package>\LocalCache\Roaming\ELLA`); **Open folder** in the Look section always opens the right one. The folder name consists of lowercase letters a-z, digits, `-`, `_` and inner spaces, at most 32 characters. `hud` and names reserved by Windows such as `nul` or `com1` do not count. After editing by hand, click **Reload**. If `%APPDATA%` lies on a network drive (UNC path), E.L.L.A. reads no looks; the HUD applies then.

**Layout of the file.** `design.json` is a plain JSON object in UTF-8, at most 32 KB, without comments. Only `schmuck` (list), `gehaeuse` (object), `aufsaetze` (list) and `widgets` (object) are nested, at most three levels deep; the file from the AI ("Create with E.L.L.A.") stays flat and at most 8 KB. Only `name` is required; whatever is missing comes from the HUD. `null` is not allowed anywhere: leave the field out. Numbers are whole numbers without quotes. An unknown or duplicate field, a wrong type or a value that is not allowed rejects the whole file. Field names and values are German words and must be written exactly as shown.

| Field                 | Meaning                                                                                                                                                          | Allowed values                                                                               | Without the field |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ----------------- |
| `name`                | display name                                                                                                                                                     | a-z, A-Z, ÄÖÜäöüß (no other accents), digits, single spaces, `-`, `_`; at most 40 characters | (required)        |
| `basis`               | what the look builds on                                                                                                                                          | `"hud"`                                                                                      | `"hud"`           |
| `darstellung`         | orb or avatar                                                                                                                                                    | `"kugel"` (orb) or `"holo"`                                                                  | `"kugel"`         |
| `akzent`              | resting color of the orb                                                                                                                                         | `#rrggbb`                                                                                    | from the settings |
| `position`            | position of the orb                                                                                                                                              | `"links"` (left), `"mitte"` (center), `"rechts"` (right)                                     | `"mitte"`         |
| `zustandstext`        | text Ready, Thinking, Speaking under the orb                                                                                                                     | `true` or `false`                                                                            | `true`            |
| `fluessig`            | more frames per second                                                                                                                                           | `true` or `false`                                                                            | `false`           |
| `farbe_flaeche`       | surface of the widgets                                                                                                                                           | `#rrggbb`, dark                                                                              | HUD               |
| `farbe_rahmen`        | border of the widgets                                                                                                                                            | `#rrggbb`                                                                                    | HUD               |
| `farbe_text`          | text of the widgets                                                                                                                                              | `#rrggbb`                                                                                    | HUD               |
| `farbe_text_leise`    | secondary text of the widgets                                                                                                                                    | `#rrggbb`                                                                                    | HUD               |
| `farbe_hintergrund`   | base color of the living wallpaper                                                                                                                               | `#rrggbb`, dark                                                                              | HUD               |
| `schrift_titel`       | title font                                                                                                                                                       | see **Fonts**                                                                                | HUD               |
| `schrift_text`        | text font                                                                                                                                                        | see **Fonts**                                                                                | HUD               |
| `ecken`               | shape of the widget corners                                                                                                                                      | `"schraeg"` (slanted), `"eckig"` (square), `"rund"` (rounded)                                | HUD               |
| `rahmen_staerke`      | thickness of the border                                                                                                                                          | 1 to 4                                                                                       | HUD               |
| `leuchten`            | strength of the glow, 0 is off                                                                                                                                   | 0 to 20                                                                                      | HUD               |
| `schrift_titel_datei` | your own title font                                                                                                                                              | file name `.woff2`                                                                           | none              |
| `schrift_text_datei`  | your own text font                                                                                                                                               | file name `.woff2`                                                                           | none              |
| `bild_hintergrund`    | your own picture for the living wallpaper                                                                                                                        | file name `.png` or `.webp`                                                                  | none              |
| `bild_vordergrund`    | your own picture in front of the orb or figure                                                                                                                   | file name `.png` or `.webp`                                                                  | none              |
| `bild_figur`          | your own figure for the Holo avatar                                                                                                                              | file name `.png` or `.webp`                                                                  | none              |
| `rahmen_bild`         | your own picture as widget frame                                                                                                                                 | file name `.png` or `.webp`                                                                  | none              |
| `rahmen_schnitt`      | width of the edge strip in the frame picture                                                                                                                     | 1 to 128 (image pixels)                                                                      | 32                |
| `rahmen_breite`       | width of the picture frame on the widget                                                                                                                         | 4 to 32 (pixels)                                                                             | 12                |
| `widget_form`         | shape of the widget surface (`"weich"` = soft: no border and no slant, the edge fades out, the surface covers 85 % under the text, a frame picture is not shown) | `"kasten"` (box), `"weich"`                                                                  | `"kasten"`        |
| `schleier`            | strength of the darkening over the background picture; below 66 a fixed dark circle lies behind sphere and figure                                                | whole number 0 to 66 (percent)                                                               | 66                |
| `figur_groesse`       | size of the figure in percent of the previous size                                                                                                               | whole number 50 to 115 (percent)                                                             | `100`             |
| `figur_hoehe`         | height of the figure in percent of the window height, positive = higher                                                                                          | whole number -13 to 35 (percent)                                                             | `0`               |
| `figur_seite`         | sideways shift of the figure in percent of the width, in addition to `position`                                                                                  | whole number -35 to 35 (percent)                                                             | `0`               |
| `figur_sichtbar`      | show the figure; `false` hides it completely (the orb does not step in)                                                                                          | `true` or `false`                                                                            | `true`            |
| `kugel_groesse`       | size of the orb in percent of the previous size                                                                                                                  | whole number 50 to 115 (percent)                                                             | `100`             |
| `kugel_hoehe`         | height of the orb in percent of the window height, positive = higher                                                                                             | whole number -13 to 35 (percent)                                                             | `0`               |
| `kugel_seite`         | sideways shift of the orb in percent of the width, in addition to `position`                                                                                     | whole number -35 to 35 (percent)                                                             | `0`               |
| `kugel_sichtbar`      | show the orb; `false` hides it completely                                                                                                                        | `true` or `false`                                                                            | `true`            |
| `platz_l0`            | place left top                                                                                                                                                   | widget ID                                                                                    | not set           |
| `platz_l1`            | place left middle                                                                                                                                                | widget ID                                                                                    | not set           |
| `platz_l2`            | place left bottom                                                                                                                                                | widget ID                                                                                    | not set           |
| `platz_r0`            | place right top                                                                                                                                                  | widget ID                                                                                    | not set           |
| `platz_r1`            | place right middle                                                                                                                                               | widget ID                                                                                    | not set           |
| `platz_r2`            | place right bottom                                                                                                                                               | widget ID                                                                                    | not set           |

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

**Choosing background and frame.** In the **Look** section, **Choose background**, **Choose foreground** and **Choose box frame** let you pick a picture (PNG or WebP) from your computer; **Remove** takes it out again. E.L.L.A. puts a copy into the folder of the look, your file stays untouched. The frame goes around each single box, not around the screen; a darkening lies over the background picture. The foreground (PNG or WebP with transparent areas, meant for 16:9) is stretched to the whole area, lies over the background and the darkening and behind the figure and the status text; you only see background and foreground with the living wallpaper. With the built-in HUD a copy is created first and selected right away. A replaced or removed picture is deleted from the folder of the look, also one you entered there by hand, unless another field still names it. A new frame starts with the defaults for `rahmen_schnitt` and `rahmen_breite`. With unsaved changes and in homework mode the buttons are locked. The limits are in the table below; all files of a look together may be at most 24 MB, and there are at most 24 different files. For the background image, JPEG (`.jpg`, `.jpeg`) is also allowed: it is converted to WebP when you pick it, and a JPEG is never stored; the foreground, the frame and the figure do not accept JPEG, nor do JPEG files copied in by hand. A rotation stored in the image data is ignored. These buttons have been checked on screen on the development machine, but not yet in the installed program; the JPEG support has been checked on the development machine. **Pictures that are too large are shrunk when you pick them** (background, foreground, frame and the figure picture). If the picture already fits, it stays unchanged. Otherwise E.L.L.A. makes it only as small as needed and stores the result as WebP; transparent areas are kept, otherwise it is rejected. After picking, a sentence with the numbers appears, for example "The image was too large and has been shrunk (6.9 MB, 2048 px → 31 KB, 512 px). The original file is unchanged." The file you picked is never changed. The source may be at most 40 MB, 8192 pixels per side and 50 megapixels; otherwise you see that the file is too large to shrink. This applies only to picking, not to files you copy into the folder of the look by hand: the limits in the table below apply there. If shrinking takes longer than 10 seconds it is stopped and nothing is changed.

**Widget shape and veil.** Below the pictures in the **Look** section you set **Box** or **Soft** and adjust the **Veil** (0 to 66 percent; 66 is the HUD value). The slider only writes when you let go of it (or release the key). The veil only has an effect with a background picture; with **Soft** a frame picture is not shown. With the built-in HUD a copy is created first and selected right away. If **Soft** does not reach enough contrast with the colors of the look, everything stays as it was. With unsaved changes and in homework mode the controls are locked. Checked on screen on the development computer (shape **Soft** with veil 45), not yet in the installed program.

**Setting figure and orb (from 1.8.1, not yet released).** Below the controls for shape and veil is the section **Figure and orb** with two groups, **Figure (hologram)** and **Orb**. Each group has its own switch (**Show figure**, **Show orb**), three sliders and its own button **Reset figure** or **Reset orb**, which restores the factory values and turns the switch back on:

- **Size:** 50 to 115 percent, factory 100.
- **Height:** -13 to 35 percent of the window height, factory 0; a positive value moves it up.
- **Side:** -35 to 35 percent of the width, factory 0, in addition to the position (left, center, right).

The values apply per look: figure and orb have their own values, and the look remembers both. For the placement, the values of whichever is currently shown count. In the file they are `figur_*` and `kugel_*` (table above); E.L.L.A. never writes factory values into it, and the switch only appears as `false`. The values travel with the ZIP package. The sliders only write when you let go of them. With the built-in HUD, the first change creates a copy ("meine-hud") that is selected right away. At the edges the values are limited so the display stays on screen. With unsaved changes and in homework mode the switches and sliders are locked.

If you turn the figure off, nothing is shown and E.L.L.A. does not fall back to the orb (meant, for example, for a background picture that already contains a figure); the same applies to the orb. The sliders of that group are then locked. Background picture, widgets and the state text stay; "Listening" is always visible. The state text moves with the height and side of the display; its font size stays. The earlier fields `anzeige_groesse`, `anzeige_hoehe`, `anzeige_seite` and `anzeige_sichtbar` (only in local development builds) are still read and apply to both figure and orb unless the new field is set itself; they are never written.

Checked on screen on the development computer (19.12.2026): size, the orb with all three sliders, hiding, and the separation of figure and orb. Not yet in the installed program.

**Limits.** Moving the figure up has hardly any effect at 100 percent size, because it already sits at the top; downward it goes at most 13 percent. With more than 150 percent Windows scaling, the taskbar can slightly cover the state text at the lowest height. On portrait-oriented surfaces the side slider has hardly any effect. **Going back to 1.8.0:** as soon as one of these fields differs from the factory value, E.L.L.A. writes the package as version 2 or 3 (see the section "Design toolkit" further below); version 1.8.0 only reads version 1 and rejects both as "from a newer version". A look of your own with such a field is rejected by 1.8.0 as an unknown field, and the HUD applies there.

**Your own files.** Pictures and fonts lie directly in the folder of the look, without subfolders. The file names only the name, never a path: lowercase letters a-z, digits, `-`, `_`, inner spaces, at most 32 characters, then the extension in lowercase (`rahmen.png`, not `Rahmen.PNG`). The content is checked, not just the extension.

| File               | Format                    | Limits                                                |
| ------------------ | ------------------------- | ----------------------------------------------------- |
| Background picture | PNG or WebP, not animated | at most 6 MB, 4096 pixels per side                    |
| Foreground picture | PNG or WebP, not animated | at most 2.5 MB, 4096 pixels per side                  |
| Frame picture      | PNG or WebP, not animated | at most 512 KB, 1024 pixels per side                  |
| Figure             | PNG or WebP, not animated | at most 6 MB, 4096 px (12 million), at least 256 high |
| Font               | WOFF2                     | at most 512 KB (8 MB unpacked) per file               |

If a named file is missing or fails the check, the HUD applies for the whole look. Only the edge of the frame picture is shown: `rahmen_schnitt` says how many image pixels on each side form the edge, and the middle stays the widget surface. The background picture fills the living wallpaper and is darkened by a fixed amount so that the state text stays readable. `bild_vordergrund` (stretched, behind the figure and the status text) is dropped when someone changes the background color by request, like `bild_hintergrund`. You see `bild_hintergrund`, `bild_vordergrund` and `farbe_hintergrund` only with the living wallpaper on.

**Your own figure per look.** With a look of your own selected, **Choose a figure for this look** under **Figure of this look** sets a figure for the Holo avatar; **Remove own figure** takes it out again (in the file: `bild_figur`). Without an own figure, the shared **Image of the figure** or the default figure applies, as with the HUD. **Customize** and copies take the own figure along.

**Passing on a look as a package.** Below every look of your own there is **Save as package**. It creates a ZIP file with `paket.json` (version number of the package), `design.json` and exactly the files named in it; nothing else from the folder is included. If the look uses the Holo avatar with your shared image, E.L.L.A. asks whether it should go into the package (unticked: no). Only pass on images that are yours or that you are allowed to share. Image files can contain details such as the location where a photo was taken; E.L.L.A. does not remove them.

**Load package** opens a file dialog. A new look is always created (20 at most), nothing is overwritten; it is only applied once you select it. The whole package is checked before anything is written: no subfolders, no encryption, no extra or duplicate files, and the same checks as for the folder of a look. On any violation nothing is created. The message then names the limit that was exceeded, the value found and the value allowed and, if an image is involved, the field (for example "Ornament 3"). It collects up to 8 findings at once.

_Packages that are too heavy are adjusted._ The limits of 32 MB and 32 entries apply to **Save as package** and to the stored look, not to loading. When loading, E.L.L.A. also accepts larger packages (it rejects very large packages and very many or very large images with a message that names the limit). Images that are too large for their use are shrunk and re-encoded, usually from PNG to WebP; the file extension follows the content. This includes cases and attachments; the `schnitt` of a case is scaled along. The result then goes through the same check as any package. The message states how many images were adjusted and, per image, the field and the size before and after. The originals in your ZIP file stay unchanged. A package that fits anyway is loaded unchanged. Adjusting takes a few seconds for several large images; it can reduce sharpness, so check the result on screen.

_JPEG in a package_ is allowed only for the background picture and becomes WebP on loading. For any other image the message names the format as the reason.

_A file used more than once_ (for example the background and an attachment share one file) is adjusted to the strictest of its uses, and that then applies to all places. For such cases, prefer separate files.

To change a package, load it with **Load package**, edit the files in the folder of the look and save it again with **Save as package**. If you pack it yourself: ZIP files from Explorer or `Compress-Archive` are accepted when you select the files themselves; a packed whole folder is rejected, as are ZIP files from 7-Zip or `tar`. A package from a newer version of E.L.L.A. says so. In homework mode saving and loading are locked; neither is possible via chat.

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

### Design toolkit (from 1.8.1)

This chapter is for you if you build your own desktop looks, for example as a Rainmeter user switching over. You need no programming skills, but you do need a text editor and an image editor. Everything applies to the desktop program only, under **Settings → Appearance → Desktop mode**, section **Look**.

**Status:** How the parts work together on a real screen has not yet been checked by hand. Expect rough edges, especially at 125% and 150% scaling.

**1. Download the template**

Next to **Copy template** (and **Create with E.L.L.A.**) there is **Download template**. The button is always there, even without a cloud key. It saves a ZIP file that you unpack. It is not a package and cannot be opened with **Load package**. In homework mode the button is locked.

| Content                        | Purpose                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------- |
| `README-de.md`, `README-en.md` | explanation of the fields and limits                                            |
| `massetabelle-de.md`, `-en.md` | pixel sizes per image type                                                      |
| `ki-vorlage.md`                | text for an AI program of your choice (in German)                               |
| `design-beispiel.json`         | example with every field you can write by hand                                  |
| 17 placeholder images (PNG)    | for measuring; the size is in the file name, for example `zierteil-256x256.png` |

The template and placeholders are free to use, without warranty. The images are only meant for measuring. The example also shows a round widget with content and a ring.

How to use it:

1. Replace the placeholders with your own images. Keep the names and sizes.
2. Adjust `design-beispiel.json` and save it as `design.json`.
3. Put the folder in as a look (**Open folder**, then **Reload**) or load it as a package.

Make images (except backgrounds) at twice the size of the display, up to the limit in the table at most: this keeps them sharp at high scaling. Backgrounds are measured 1:1 in screen pixels, widget sizes in DIP (280 DIP at 150% scaling is 420 pixels).

**2. Ornaments**

Ornaments are small images on the live background, for example screws, gears or edges. They sit between the foreground and the orb or figure and do not react to clicks. Up to 16 are allowed. They appear only on the live background.

Each ornament in `schmuck` has these fields:

| Field       | Values                                                                      | Default          |
| ----------- | --------------------------------------------------------------------------- | ---------------- |
| `bild`      | file name, PNG or WebP (required)                                           | -                |
| `anker`     | `bild`, `links_oben`, `rechts_oben`, `links_unten`, `rechts_unten`, `mitte` | `bild`           |
| `x`, `y`    | -1000 to 2000 per mille (‰); centre of the part                             | 500 (`mitte`: 0) |
| `breite`    | 10 to 2000 ‰ of the frame width; height follows the aspect ratio            | 250              |
| `drehung`   | 0, 90, 180, 270 (clockwise, then mirrored left-right)                       | 0                |
| `spiegeln`  | `true` only                                                                 | off              |
| `deckkraft` | 10 to 100                                                                   | 100              |

The anchor sets what is measured from. With `bild` it is the background image (cropped as with `cover`; without an image, the monitor). The corners measure inwards, `mitte` measures from the monitor centre.

**Fixing the figure or orb on the image:** With `figur_ort_x` and `figur_ort_y` (or `kugel_ort_x`, `kugel_ort_y`) you set the position in per mille of the image, 0 to 1000 each. Both values must be given together. They take precedence over `figur_hoehe` and `figur_seite` (or `kugel_…`).

**Arrange ornaments (editor)**

In the section **Arrange ornaments** you place ornaments without writing the file.

1. Pick a look you may change. A built-in one (HUD) must first be copied with **Customize**.
2. Click **Add part**. A new part starts at 500/500 with width 120 and anchor `bild`.
3. Drag the part in the preview. The arrow keys move it by 5 ‰, with Shift by 50 ‰ (in each case relative to the size of the preview).
4. The list offers **Bring forward**, **Send backward**, **Rotate 90°**, **Mirror** and **Remove** (with a confirmation). The bottom part is listed first, later parts lie on top.
5. **Kit: step back** undoes up to 20 steps (shared history with cases, add-ons and widget sizes, section 4). The history stays in memory only.
6. Click **Apply** to save or **Discard changes**.

The preview offers the aspect ratios **This screen**, 16:9, 21:9, 16:10, 4:3 and 9:16. A dashed circle marks roughly where the orb or figure stands. The editor does not change the anchor; that only works in the file.

The editor is locked in homework mode, with unsaved changes (first **Apply** or **Discard changes**), while another operation runs, and for the built-in HUD look. It works only in the program window.

A voice request to E.L.L.A. with a background colour removes, in the copy, the background and foreground image, ornaments with anchor `bild`, the image positions of figure and orb, and the widget positions.

**3. Cases and attachments**

A case is an image placed around a widget. It is stretched in nine parts and the corners stay unchanged. Attachments are small images at a corner of the case (rivets, handles). They lie below the widget content.

`gehaeuse` holds an object: the key is the name (`a-z`, `0-9`, `_`, 1 to 16 characters), at most 6 cases.

| Field        | Values                                                 | Default    |
| ------------ | ------------------------------------------------------ | ---------- |
| `bild`       | PNG or WebP, at most 1024 pixels and 512 KB (required) | -          |
| `schnitt`    | 0 to 256, whole number                                 | 32         |
| `rand`       | 0 to 48 DIP                                            | 0          |
| `ueberstand` | 0 to 48 DIP                                            | 0          |
| `kanten`     | `strecken` (stretch) or `kacheln` (tile)               | `strecken` |

- `schnitt` is the distance from the edge from which the image is stretched in the middle. Twice its value must be smaller than the shorter image side. This rule applies to cases only.
- `rand` is a band inside the widget. It does not move the content.
- `ueberstand` is how far the case reaches beyond the widget. It applies only in the layer **On the desktop**. In the layers **Normal** and **Always on top** the overhang is 0; border, image and attachments stay.

`aufsaetze` holds a list, at most 4 per case and 24 in total:

| Field      | Values                                                | Default |
| ---------- | ----------------------------------------------------- | ------- |
| `gehaeuse` | name of a case (required)                             | -       |
| `bild`     | PNG or WebP, at most 512 pixels and 256 KB (required) | -       |
| `ecke`     | `lo`, `ro`, `lu`, `ru` (required)                     | -       |
| `x`, `y`   | -64 to 64 DIP                                         | 0       |
| `breite`   | 16 to 128 DIP (longer side)                           | 64      |

A case is assigned under `widgets`. The key is `alle` (must come first) or a widget ID. An entry for a widget wins over `alle`.

| Field            | Values                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------- |
| `breite`         | 220 to 440 DIP (default 280)                                                                |
| `hoehe`          | 80 to 480 DIP (minimum height)                                                              |
| `ort_x`, `ort_y` | 0 to 1000 ‰; only as a pair, not for `alle`, not together with `platz_*` on the same widget |
| `gehaeuse`       | name of a case                                                                              |

**4. Set cases and widget sizes in the program**

You can also set cases, add-ons and widget sizes in the program, without writing `design.json` by hand. (In the program the small corner images are called **add-ons**; in the file they are `aufsaetze`, called attachments above.) The section **Cases, add-ons and widget sizes** is under **Settings → Appearance → Desktop mode → Look**, below the ornaments. It appears only for a look of your own (copy the built-in HUD first with **Customize**) and only in the program window.

Every step is written to the look immediately; there is no **Apply** for it. Before writing, the new state is checked like a loaded file. If it fails the check, everything stays as it was and a message names the reason (with field and file where needed, see below).

- **Cases:** **Add case (choose image)** opens a file dialog (PNG or WebP). Each case has a name, **Replace image**, slice, border, overhang and edges (stretch or tile). Next to each value there is **Default**; the button takes the value out of the file again. The name consists of `a-z`, `0-9` and `_` (at most 16 characters); when you rename, the references of add-ons and widgets follow. **Remove case** asks first and also removes the case's add-ons and the widgets' references to it.
- **Add-ons:** Per case **Add add-on (choose image)**, then corner, **Replace image**, offset x and y, width and **Remove add-on**. At most 4 per case and 24 in total.
- **Widget sizes and cases:** One card **All widgets** and one for each of the 13 desktop widgets (cards since 1.8.1, see section 5a). Each card has case, shape, size, content and place. An entry for a widget wins over **All widgets**.
- **Input:** Numbers are written when you leave the field or press Enter, never on every keystroke. Whole numbers in the allowed range are accepted; otherwise a message shows the range and nothing is changed.
- **Preview:** **Show preview** picks a case; below it a sample widget with fixed sample text appears in that case, with its add-ons.
- **Usage:** A list shows cases (n of 6), add-ons (n of 24), files (n of 24), pixels (n of 16 megapixels) and the file size (n KB of 32 KB). From 80% “almost full” is added.

Notes:

- **Kit: step back** undoes the last step. The history is shared by ornaments, cases, add-ons, widget sizes and building blocks: this button and the one in the ornaments section use the same history. Up to 20 steps, in memory only; it is lost when the program quits. It is not the same as **Undo arrangement** for the widgets.
- **Locked** in homework mode, with unsaved changes in the Look section (first **Apply** or **Discard changes**) and while another operation runs. In homework mode and with unsaved changes the reason is shown in the section; the display stays readable, only writing is locked.
- **Free place:** Place x and place y only count as a pair (enter both) and replace the widget's fixed slot; the slot is removed from the file in the process. **Back to fixed slot** removes the free place. **All widgets** has no place.
- **Places dragged on the desktop** are not written back to the look. You set size and place here (cards and miniature, section 5a); arranging on the desktop remains a separate path with its own undo.
- **Images are not shrunk.** If a case image is larger than 1024 pixels or 512 KB, or an add-on image larger than 512 pixels or 256 KB, a fixed message appears and nothing is changed. The same applies if the slice would be too large for the image (twice its value must be smaller than the shorter image side) or if the look would get too many files, too many pixels or too large a file.
- **Appearance:** How the preview and the building blocks look on the real desktop has not yet been checked by hand (see the notes below).

**5. Building blocks**

Under **Building blocks** in the section there are ready-made cases and sizes. One click applies the block immediately; **Kit: step back** undoes it together with its images. The images are made in the program from its own formulas, with no outside image and no network.

Three case sets, each with a case image (512 × 512 pixels) and four add-ons (128 × 128 pixels, one in each corner):

| Block             | Add-ons | Slice | Border | Overhang |
| ----------------- | ------- | ----- | ------ | -------- |
| Plain iron        | screws  | 48    | 12     | 0        |
| Brass with rivets | rivets  | 64    | 14     | 6        |
| Light glass edge  | pearls  | 56    | 8      | 0        |

Four sizes that set only **All widgets** (width × minimum height in DIP):

| Block    | Width | Minimum height |
| -------- | ----- | -------------- |
| compact  | 240   | 120            |
| standard | 280   | 160            |
| wide     | 340   | 160            |
| tall     | 280   | 200            |

- A case block **adds** and never replaces an existing case. If one already has the block's name, the new one gets a free name (for example `eisen2`). If space or budget is not enough (6 cases, 24 add-ons, files, pixels, file size), a fixed message appears and nothing is written.
- With **Use the new case for all widgets** the block also sets the case on **All widgets**. A case already entered there is replaced; entries of single widgets stay.
- A size block sets width and minimum height on **All widgets** anew and **overwrites** existing values there. A case entered there and the entries of single widgets stay.
- After applying, the values are ordinary values in the file. You can keep changing them in the section. No link to the block remains.
- **Licence:** The building blocks are free to use, without warranty. This is not a legally reviewed statement.
- The blocks are plain (flat shading, no text). How they look on screen has not yet been checked.

**5a. The widget as a whole: cards, round or square, place in the miniature**

Since 1.8.1 you set each widget as a whole: case, shape, size, content and place. A cockpit with a square widget in the middle and a round one on each side can be built without touching the file. Everything is in the same section as above and works only for a look of your own.

_The cards._ In the section **Widget sizes and cases** every widget has a card, preceded by the card **All widgets** for everything without a value of its own. A card shows:

- **Header:** the name and whether the widget is **On the desktop** or **Off the desktop**. This is display only; a widget is switched on as before under **Settings → Appearance → Desktop mode**.
- **Preview:** the widget in the chosen case and shape, with two sample lines.
- **Case:** the choice among the existing cases, or **Default (none)**.
- **Shape:** the switch **Round** or **Square**.
- **Size:** for Square **Width** and **Minimum height**, for Round **Size (diameter)**. Every value has a slider and a number field; **Default** takes the value out of the file again.
- **Content (%):** a slider with number field over a wide range; the slider shows the allowed values. It makes the content inside the widget smaller or larger without changing the widget itself.
- **Position:** for example “14 % from the left, 28 % from the top” or “fixed column”. **Back to fixed slot** removes the free place. **All widgets** has no position.
- **Footer:** the number of round and square widgets. The button **Cases & add-ons** opens the area **Advanced** with cases, add-ons, building blocks and file view (slice, border, overhang, edges and the number fields for the place are there).

As before, every step is written immediately, checked first, and **Kit: step back** undoes it. Everything is locked in homework mode, with unsaved changes in the Look section, while another operation runs, and for the built-in HUD (copy it first).

_Round._ A round widget is a circle: the height always equals the width, a minimum height of its own does not count. The case image is laid on the circle as a whole image, not stretched in nine parts; slice and border play no role. The content sits inside a square that fits in the circle (a little over two thirds of the diameter) and is cut off outside. Widgets with little text suit this well, for example clock and system; widgets with a lot of text (Directive, network, notices) are only partly readable when round. The corners outside the circle should not swallow clicks on the desktop; this has not yet been checked on screen.

- If the chosen case is an image for the edge only (square), the card shows a note: the image is cropped to a circle and then looks cut off. A ring fits better; add one with **Add a ring** right in the card.
- A round widget always shows its case as a whole image, even if the file does not classify the case that way.

_Ring blocks._ Under **Building blocks** there are three rings in addition to the cases above: **Plain ring (iron)**, **Ring with brass** and **Light glass ring**. A ring is a circular ring as a whole image (square, transparent outside and inside, slightly tinted for glass) with no add-ons. Like the other blocks it is made in the program from its own formulas, only adds and never replaces. With **Use the new case for all widgets** it sets the case on **All widgets**; it is more convenient to use **Add a ring** on the card of a round widget: there you choose **Iron**, **Brass** or **Glass**, the ring is added and chosen as the case for that widget right away.

_Place in the miniature._ In the section **Arrange ornaments** the preview now also shows the widgets that are switched on, as small housings in their size, above the ornaments.

- **Dragging:** Drag a widget to its spot in the picture. With the keyboard, select it and move it with the arrow keys. Use the handle at the bottom right to change the size with the mouse; with the keyboard use the sliders of the card.
- **Fixed column:** Widgets without a free place stand in a strip beside the picture (“fixed column”). Drag them into the picture to give them a place.
- **Notes:** The preview says how many widgets are not switched on at the desktop, and when two widgets overlap.
- **History:** Dragging, arrow keys and the cards share the history **Kit: step back** with ornaments, cases and building blocks.

_Places apply at once._ The places of a look apply at the desktop without clicking **Use this arrangement**: when you choose the look and whenever you change a place in the kit, in each case on the main monitor. For a change only the changed widget counts. A widget you moved yourself at the desktop stays there until you choose the look again or change the place, size or shape of exactly that widget in the kit; **Back to fixed slot** only removes the free place from the look and does not move the widget at the desktop (choose the look again for that). If there is no free room at the desktop or the widget is on another monitor, the change stays saved and a message says it was not applied at the desktop. E.L.L.A. still does not write places dragged at the desktop back into the look.

_New fields._ In `widgets` (for `alle` and for each widget) there are `form` (`"eckig"` or `"rund"`) and `inhalt` (whole number in percent, over a wide range); in a case `modus` (`"rahmen"` as before or `"ganz"` for the whole image). With `form: "rund"` `breite` is the diameter (the slider shows the allowed values) and `hoehe` is ignored. All three fields are optional: if they are missing, everything is as before. They do not change the package version (it stays 3), but 1.8.0 does not know them. One entry per line, for example:

```text
"widgets": {
  "clock": { "form": "rund", "breite": 200, "gehaeuse": "ring_eisen" }
}
```

_Example cockpit._ A square widget in the middle, a round one on each side:

1. Create a look of your own with **Customize** (makes a copy) and choose a background image.
2. Under **Building blocks** add a ring, for example **Plain ring (iron)**.
3. On the cards **Clock & Time** and **Tasks** set the case to the ring and the shape to **Round**; choose the size (diameter) and, if the text looks too large, a smaller content.
4. Set the card **System** to **Square**, with a frame case or **Default (none)**.
5. In the miniature drag System to the middle, Clock & Time to the left and Tasks to the right. Check at the desktop that everything stands as intended.
6. If you like, save the look with **Save as package**.

Apart from the background image everything comes from the program; the image and the order of steps are only a suggestion.

**6. What the file looks like**

When the program saves for the first time (any step above, including a block), `design.json` is written in order. This applies:

- The flat fields (colours, position and so on) stay one per line as before.
- In `schmuck`, `widgets`, `gehaeuse` and `aufsaetze` there is **one entry per line**, with spaces inside: `{ "a": 1, "b": "x" }`. This makes the file much shorter and easier to read.
- The order of the fields is fixed (flat fields, `schmuck`, `widgets` with `alle` first, `gehaeuse`, `aufsaetze`). The order of the cases in the file is kept; it is not sorted alphabetically.
- **The format has no comments.** If you kept the file by hand, the program rewrites it at the first step; indentation and order change, the values do not. If you only looked at the file it stays unchanged; a step that changes nothing writes nothing either.
- Below the kit, the **file view** shows the text of the file as it stands now, with a “Copy” button. It is read only; you cannot edit the file there.
- The program reads the old, fully indented notation and the new one the same way. Without `schmuck`, `widgets`, `gehaeuse` and `aufsaetze` the file looks as before.
- The tidying itself adds no fields. Only `form`, `inhalt` and `modus` are new (section 5a); they are optional, the package version stays 3.

A small example (the image file names are examples; the program assigns them):

```json
{
  "name": "Boiler room",
  "gehaeuse": {
    "eisen": {
      "bild": "ella-gehaeuse-1.png",
      "schnitt": 48,
      "rand": 12,
      "ueberstand": 0,
      "kanten": "strecken"
    }
  },
  "aufsaetze": [
    {
      "gehaeuse": "eisen",
      "bild": "ella-aufsatz-1.png",
      "ecke": "lo",
      "breite": 32
    },
    {
      "gehaeuse": "eisen",
      "bild": "ella-aufsatz-1.png",
      "ecke": "ro",
      "breite": 32
    }
  ]
}
```

**7. Guides**

In the preview, **Guides** switches lines on. The switch is off by default and is not saved. The lines are display only and change nothing.

| Line             | Meaning                                                            |
| ---------------- | ------------------------------------------------------------------ |
| dashed turquoise | thirds and centre of the image                                     |
| solid turquoise  | image edge                                                         |
| dotted yellow    | widget columns at 250 ‰ and 750 ‰                                  |
| dotted red       | safety margin, 30 ‰                                                |
| solid red        | taskbar; only with **This screen** and only if it is at the bottom |

**8. Error messages with field and file**

If a look cannot apply, the message (at "The HUD applies because the chosen look cannot be used.", at **Load package** and at **Create with E.L.L.A.**) names the field and, if an image file is involved, the file:

- `Field: schmuck[2].bild`
- `File: Ornament 3`

Careful when counting: in the field the index starts at 0, in "File" and in the editor at 1. `schmuck[2]` is therefore "Ornament 3". If the message concerns a field without an image (such as `schmuck[2].breite`), only "Field" is shown. For cases the position in the file counts, never the name. File kinds are background, foreground, frame, figure, font (title), font (text), ornament, case and attachment.

**9. Package version 3 and limits**

A package carries the lowest version its content needs. Version 3 is needed by packages with ornaments, widget sizes and positions, cases, attachments, figure or orb position on the image, or a veil below 30. Packages from 1.8.0 still load. 1.8.0 rejects a package of version 2 or 3, and a loose `design.json` with new fields as well. There the HUD applies. In homework mode saving and loading are locked.

| Limit                                                               | Value                       |
| ------------------------------------------------------------------- | --------------------------- |
| `design.json`                                                       | 32 KB (AI file, flat: 8 KB) |
| ornament image                                                      | 2048 pixels, 2 MB           |
| background image                                                    | 4096 pixels, 6 MB           |
| foreground image                                                    | 4096 pixels, 2.5 MB         |
| frame image                                                         | 1024 pixels, 512 KB         |
| different files per look                                            | 24, together 24 MB          |
| pixels in the background window (background, foreground, ornaments) | 48 megapixels               |
| pixels per widget window (frame, case, attachments)                 | 16 megapixels               |
| package when saving (export)                                        | 32 MB, 32 entries           |
| looks                                                               | 20                          |

The limit "package 32 MB, 32 entries" applies to saving. When loading, further, higher intake limits apply to the size of the package, the unpacked amount, the number of images and the processing time. If one is exceeded, the message names the limit. Images above the limits in the table are adjusted on loading (see "Load package"); the limits of the stored look stay unchanged.

**10. Notes**

- Images carry their metadata (for example camera, location, program). Remove it before sharing.
- An image can fake displays and buttons. Rely only on the tray menu; it stays authoritative.
- An overhang can partly cover desktop icons. It is cut off at the taskbar and at the monitor edge.
- Several monitors: the same per-mille values apply, but each monitor shows its own part of the image.
- Not yet checked: the example with its placeholders on screen, the 125% and 150% scalings, and graphics memory with many large images.
- Also not yet checked on screen: the kit's interface (section “Cases, add-ons and widget sizes”), the preview compared with the real layer, and how the building blocks look.

---

### Create a look with E.L.L.A.

In the section **Look** (desktop program only) you can have a cloud AI design a look for you:

1. Click **Create with E.L.L.A.** and describe the world (required). Optional: mood, three things, orb or hologram figure, which images, soft windows and a free field.
2. Provider and model are shown before sending. The request uses **your own cloud key**, costs money at the provider and can take up to five minutes. Only the template and your details are sent, no chat history and no memories. **Cancel** or leaving the page ends the request; what the provider charges up to then is its decision.
3. If the AI asks back, answer below (two rounds at most). If E.L.L.A. rejects the file, she requests a corrected version once by herself.
4. The new look then appears in the list. It is only applied when you click it. There are at most 20 looks; none is ever overwritten.
5. Copy the **image prompts** with **Copy** into your image generator and choose the finished images with the buttons in the same section. Read the notes below them.

This is blocked in homework mode, in offline mode, with the provider “Local (Ollama)”, without a key or consent and while the spending cap is reached; E.L.L.A. names the reason. There is no fallback to the local model. The AI's questions and image prompts come in German, even with the English interface.

**Your own AI:** **Copy template** puts the questions and rules (in German) on the clipboard, even without a cloud key. Fill in the details, give the text to your AI, save the JSON block as `design.json` in a new folder (**Open folder**) and click **Reload**.

**State of testing.** “Create with E.L.L.A.” has been tried with OpenAI on the development computer, not yet with Claude or Hetzner or in the installed app.
