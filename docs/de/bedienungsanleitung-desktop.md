# E.L.L.A. – Bedienungsanleitung: Desktop-Modus

Dieser Teil ist für dich, wenn E.L.L.A. auf deinem Windows-Desktop erscheinen soll: mit Widgets, einem lebenden Hintergrund und einem eigenen Aussehen. Er gehört zur allgemeinen [Bedienungsanleitung](bedienungsanleitung.md), in der Installation, Einstellungen und Chat erklärt sind. Wer Plugins sucht, findet sie in der [Bedienungsanleitung: Plugins](bedienungsanleitung-plugins.md).

Version 1.8.1 (in Arbeit, noch nicht veröffentlicht)

> **Tipp: Gib diese Datei E.L.L.A. als Dokument, dann hilft sie dir.** Füge sie unter **Einstellungen → Tools → Lokales RAG – Dokument-Wissen → Datei hinzufügen** hinzu. Danach beantwortet E.L.L.A. Fragen dazu direkt im Chat. Welche Dateien es gibt und wie das geht, steht in der [Bedienungsanleitung](bedienungsanleitung.md), Kapitel 2.

## Desktop-Modus (ab 1.8.0)

Der Desktop-Modus ist in einem frühen Stadium und kann sich noch ändern. Im installierten Programm, in der Store-Fassung und nach dem Update von 1.7.9 ist er noch nicht erprobt.

Der Desktop-Modus zeigt Widgets aus dem HUD direkt auf deinem Windows-Desktop, unabhängig davon, welches Erscheinungsbild du in E.L.L.A. gewählt hast. Er ist ab Werk aus. Neben den Widgets gehen Klicks hindurch auf das, was darunter liegt. Ohne aktive Lizenz, ohne abgeschlossene Einrichtung oder ohne Datenbank erscheinen keine Widgets, auch keine Meldung dazu.

_[Screenshot folgt: Windows-Desktop mit Widgets im Desktop-Modus]_

**Einschalten.** Öffne **Einstellungen → Aussehen**, Abschnitt **Desktop-Modus**, und wähle **An**. Änderungen wirken nach wenigen Sekunden. Mit **Aus** schaltest du wieder ab.

**Ausführung.** Die Desktop-Widgets erscheinen in der Ausführung **HUD**; **Aura** folgt und lässt sich noch nicht wählen.

**Widgets wählen.** Unter **Widget anzeigen** klickst du jedes Widget an, das du sehen willst; ein zweiter Klick wählt es ab. Zur Wahl stehen die HUD-Felder außer **Fine-Tuning**. Ab Werk gewählt sind **Uhr & Zeit**, **System**, **Routinen** und **Directive**. Ohne ausgewähltes Widget zeigt der Desktop-Modus nichts, außer du hast den lebenden Hintergrund eingeschaltet (siehe unten).

Jedes gewählte Widget fragt seine Daten laufend ab, auch mit **Nur Anzahl**; für das E-Mail-Widget wird dabei Outlook bzw. Thunderbird gelesen. Sind die Widgets ausgeblendet, werden keine Daten abgefragt.

**Ebenen.** Für jedes ausgewählte Widget steht darunter eine Zeile, in der du die Ebene wählst:

| Ebene               | Verhalten                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Auf dem Desktop** | Liegt hinter allen Fenstern. Das ist die Vorgabe.                                                                       |
| **Normal**          | Verhält sich wie ein Fenster: Andere Programme können es verdecken. Fasst du es am oberen Griff an, kommt es nach vorn. |
| **Immer oben**      | Bleibt über den anderen Fenstern.                                                                                       |

**Monitore.** Die Widgets erscheinen auf dem Hauptmonitor. Eine Monitor-Wahl wie beim lebenden Hintergrund gibt es für sie nicht. Du kannst ein Widget am oberen Griff auf einen anderen Monitor ziehen. Plätze und die Orte aus dem Baukasten gelten aber nur auf dem Hauptmonitor.

**Vollbild-Pause.** Meldet Windows Vollbild, ein Spiel oder eine Präsentation, weichen die Widgets auf **Immer oben** auf allen Monitoren. Sonst weichen sie nur auf dem Monitor, den das gerade aktive Fenster ganz abdeckt. Wechselst du in ein anderes Fenster, können sie wieder erscheinen. Ein normal maximiertes Fenster zählt nicht.

**Private Inhalte.** Ab Werk hält E.L.L.A. private Inhalte zurück. In der Zeile dieser Widgets ist dafür eine Schaltfläche aktiv:

| Schaltfläche           | Widgets                                           | Zurückgehalten wird                       |
| ---------------------- | ------------------------------------------------- | ----------------------------------------- |
| **Nur Anzahl**         | Aufgaben, E-Mails, Gedächtnis, Netzwerk, Hinweise | die Einträge selbst; du siehst nur Zahlen |
| **Ohne Programmnamen** | Monitore                                          | Programmnamen und Monitornamen            |
| **Ohne Texte**         | Uhr & Zeit                                        | Texte von Weckern und Erinnerungen        |
| **Ohne Titel**         | Musik                                             | Titel, Interpret und Album                |

Willst du die Inhalte sehen, schalte die Schaltfläche mit einem Klick aus. Die übrigen Widgets haben keine solche Schaltfläche. Nicht zurückgehalten werden die Namen deiner Routinen, die Weck- und Erinnerungszeiten und die Angaben im **Selbstbild**.

**Achtung:** Sichtbare Widgets sind auf jeder Ebene in Bildschirmfreigaben und Screenshots zu sehen. Sie können auch in Screenshots enthalten sein, die E.L.L.A. selbst für dich macht und gegebenenfalls an den Cloud-Anbieter schickt. Freigegebene private Inhalte auf **Immer oben** liegen dabei über allem anderen. Eine Bildschirmfreigabe ohne Vollbild erkennt E.L.L.A. nicht. Blende die Widgets vorher mit `Strg+Alt+H` aus.

**Bedienen.** Auf den Widgets kannst du:

- eine Routine starten. Das braucht zwei Klicks: Der erste zeigt **Starten?** (4 Sekunden lang), der zweite startet. Ein Doppelklick reicht nicht. Eine laufende Routine brichst du mit einem Klick ab. Tragen zwei Setups denselben Namen, lässt sich keines davon vom Desktop starten.
- die Musik steuern und die Lautstärke ändern, auch mit **Ohne Titel**.
- Aufgaben abhaken und Hinweise stummschalten, aber nur, wenn du bei diesen Widgets **Nur Anzahl** abgewählt hast.

**Verschieben und Andocken.** Ziehe ein Widget am Griff an seinem oberen Rand, auch auf einen anderen Monitor. Mit **Widgets an festen Plätzen andocken** (ab Werk an) rastet es in der Nähe eines festen Platzes ein; es gibt drei links und drei rechts. Hältst du beim Loslassen die Umschalttaste, bleibt es genau dort, wo du es ablegst. Die Positionen merkt sich E.L.L.A. je Monitor-Anordnung. **Positionen zurücksetzen** verwirft sie nach Rückfrage; Auswahl und Ebenen bleiben. Widgets an festen Plätzen stapeln sich nach ihrer tatsächlichen Höhe; passt eine Spalte unten nicht mehr, rücken die oberen nach oben. Ziehst du ein Widget auf den Platz eines ausgeschalteten, wird dessen gemerkter Platz verworfen.

**Ausblenden.** `Strg+Alt+H` blendet alle Widgets aus und wieder ein. Dasselbe geht im Menü des E.L.L.A.-Symbols im Infobereich mit **Desktop-Widgets ausblenden**. Nach einem Neustart sind die Widgets wieder sichtbar. Ist das Kürzel schon belegt, sagt E.L.L.A. es dir und belegt kein anderes. Gib es frei und schalte den Desktop-Modus aus und wieder ein.

**Mikrofon-Zeichen.** Solange das Mikrofon offen ist, zeigen die Widget-Fenster das Zeichen **Mikrofon an**, auch bei ausgeblendeten Widgets. Ohne gewählte Widgets gibt es kein Zeichen auf dem Desktop, und der lebende Hintergrund zeigt keines. Andere Fenster oder ein Vollbild können das Zeichen verdecken. Verlässlich ist der rote Punkt am Symbol im Infobereich (siehe [Bedienungsanleitung](bedienungsanleitung.md), Kapitel 6).

**Ruhige Darstellung.** Im Hausaufgaben-Modus, im Blind-Modus und mit der Windows-Einstellung „Bewegung reduzieren“ werden die Widgets ohne Bewegung dargestellt.

**Hausaufgaben-Modus.** Private Inhalte bleiben zurückgehalten und lassen sich nicht freigeben. Alles andere in diesem Abschnitt lässt sich weiter einstellen.

**Notschalter.** Er (nur außerhalb des Hausaufgaben-Modus) schaltet den Desktop-Modus aus und setzt seine Einstellungen zurück. Gespeicherte Positionen bleiben.

**Wenn etwas nicht geht.** Steht auf dem Desktop **Keine Verbindung zu E.L.L.A.**, antwortet E.L.L.A. im Hintergrund gerade nicht. Fallen die Widgets mehrfach aus, bleiben sie zu; schalte den Desktop-Modus dann aus und wieder ein.

**Grenzen:**

- Die Widgets sind für das installierte E.L.L.A.-Programm gedacht. Installierte Fassung und Store-Fassung sind noch nicht geprüft.
- Die Widgets auf dem Desktop lassen sich nicht mit Tastatur oder Bildschirmleser bedienen.
- Jede zusätzlich benutzte Ebene (**Normal**, **Immer oben**) braucht mehr Arbeitsspeicher: gemessen bei zwei Monitoren rund 110 MB privater Speicher je Ebene.
- Eine Bildschirmfreigabe ohne Vollbild wird nicht erkannt.

### Lebender Hintergrund

Der lebende Hintergrund zeigt E.L.L.A. als Kugel hinter deinen Desktop-Symbolen. Er läuft auch ohne Widgets und lässt dein Windows-Hintergrundbild unberührt. Du schaltest ihn unter **Einstellungen → Aussehen → Desktop-Modus** im Abschnitt **Lebender Hintergrund** ein.

_[Screenshot folgt: Kugel als lebender Hintergrund hinter den Desktop-Symbolen]_

**Zustände.** Die Kugel zeigt, ob E.L.L.A. bereit ist, zuhört, nachdenkt oder spricht; jeder Zustand hat eine eigene Farbe. Im Zustand bereit zeichnet sie 15 Bilder pro Sekunde, sonst 30.

**Monitor.** Wähle **Hauptmonitor** (Vorgabe), **Alle Monitore** oder einen einzelnen Monitor. Ob dort die Kugel oder der **Holo-Avatar** zu sehen ist, wählst du unter **Gestaltung** (siehe unten).

**Wann der Hintergrund ruht.** Zeichnen kostet Strom und Rechenzeit, die du gerade nicht brauchst. Deshalb steht der Hintergrund still (kein Zeichnen), solange

- auf diesem Monitor ein Vollbild- oder maximiertes Fenster liegt (andere Monitore laufen weiter),
- der Bildschirm gesperrt ist,
- der Rechner im Ruhezustand ist,
- der Bildschirm ausgeschaltet ist,
- der Akku unter 20 % liegt und kein Netz angeschlossen ist, oder der Energiesparmodus an ist. Dann zeigt er ein Standbild; ab 25 % oder am Netz läuft er wieder.

Den aktuellen Grund zeigt dir derselbe Abschnitt als Text. Kann E.L.L.A. einen Grund auf deinem Rechner nicht erkennen, steht auch das dort; der Hintergrund ruht dann in diesem Fall nicht.

**Wenn etwas nicht geht.** Lässt sich der Hintergrund nicht einhängen, meldet das der Abschnitt; die Widgets laufen weiter. Startet Windows den Explorer neu, hängt sich der Hintergrund neu ein. Gelingt das mehrfach nicht, beendet er sich; schalte ihn dann aus und wieder ein.

**Lively und ähnliche Programme.** Läuft schon ein Hintergrund-Programm wie Lively, kann die Kugel über dessen Hintergrund liegen und ihn teilweise verdecken. Wie sich beide ordnen, ist nicht geprüft. Schalte im Zweifel eines der beiden aus.

**Arbeitsspeicher.** Gemessen auf einem Rechner (ein Lauf, zwei Monitore): ein Hintergrund-Fenster braucht rund 100 MB privaten Speicher, ein zweites weitere rund 125 MB.

### Desktop-Aussehen

Das Desktop-Aussehen legt fest, wie die Kugel und die Widgets auf dem Desktop aussehen. Es gilt nur für den Desktop-Modus; das Aussehen im Programmfenster bleibt, wie es ist. Das mitgelieferte **HUD** ist fest eingebaut und lässt sich nicht ändern. Eigene Gestaltungen sind Kopien davon.

**Ändern.** Öffne **Einstellungen → Aussehen → Desktop-Modus**, Abschnitt **Gestaltung**. Klicke auf **Anpassen (legt eine Kopie an)** und ändere Akzentfarbe, **Lage der Kugel**, Zustandstext, flüssige Darstellung oder Darstellung (Kugel oder Holo-Avatar). Jede Änderung läuft sofort als Vorschau auf dem Desktop und endet nach 60 Sekunden von selbst. Gespeichert wird erst mit **Übernehmen**; **Änderungen verwerfen** nimmt sie zurück. **Zurück zu HUD** wählt wieder das mitgelieferte Aussehen. **Gestaltung löschen** entfernt die Kopie, danach gilt das HUD. Liegen in ihrem Ordner noch andere Dateien, bleibt der Ordner, und E.L.L.A. sagt es. Alle übrigen Werte (Farben, Schriften, Ecken, eigene Schriftdateien, Plätze) änderst du in der Datei oder, teilweise, per Zuruf.

**Umbenennen.** Unter jeder eigenen Gestaltung steht **Umbenennen** (nie beim HUD). Es ändert nur den angezeigten Namen; Ordner, Bilder, Auswahl und ungespeicherte Änderungen bleiben. Erlaubt sind 1 bis 40 Zeichen: Buchstaben (auch Ä, Ö, Ü und ß, keine anderen Akzente), Ziffern, einzelne Leerzeichen, `-` und `_`. Ordnernamen bleiben ohne Umlaute. Im Hausaufgaben-Modus ist der Knopf gesperrt. Eine Kopie einer selbst benannten Gestaltung heißt nach diesem Namen mit dem Zusatz „Kopie“, zum Beispiel „Mein Büro Kopie“.

**Ablageort.** Jede Gestaltung ist ein Ordner mit einer Datei `design.json` unter `%APPDATA%\ELLA\desktop-designs\<Name>\design.json`. In der Store-Fassung liegt der Datenordner woanders (meist unter `%LOCALAPPDATA%\Packages\<Paket>\LocalCache\Roaming\ELLA`); **Ordner öffnen** im Abschnitt Gestaltung öffnet immer den richtigen. Der Ordnername besteht aus Kleinbuchstaben a–z, Ziffern, `-`, `_` und Leerzeichen innen, höchstens 32 Zeichen. `hud` und von Windows reservierte Namen wie `nul` oder `com1` zählen nicht. Nach einer Änderung von Hand klickst du auf **Neu laden**. Liegt `%APPDATA%` auf einem Netzlaufwerk (UNC-Pfad), liest E.L.L.A. keine Gestaltungen; es gilt dann das HUD.

**Aufbau der Datei.** `design.json` ist ein einfaches JSON-Objekt in UTF-8, höchstens 32 KB, ohne Kommentare. Verschachtelt sind nur `schmuck` (Liste), `gehaeuse` (Objekt), `aufsaetze` (Liste) und `widgets` (Objekt), höchstens drei Ebenen tief; die Datei der KI („Mit E.L.L.A. erstellen“) bleibt flach und höchstens 8 KB groß. Pflicht ist nur `name`; was fehlt, kommt aus dem HUD. `null` ist nirgends erlaubt: Lass das Feld weg. Zahlen sind ganze Zahlen ohne Anführungszeichen. Ein unbekanntes oder doppeltes Feld, ein falscher Typ oder ein nicht erlaubter Wert lehnt die ganze Datei ab.

| Feld                  | Bedeutung                                                                                                                                                   | Erlaubte Werte                                                                                           | Ohne das Feld         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------- |
| `name`                | Anzeigename                                                                                                                                                 | a–z, A–Z, ÄÖÜäöüß (keine anderen Akzente), Ziffern, einzelne Leerzeichen, `-`, `_`; höchstens 40 Zeichen | (Pflicht)             |
| `basis`               | worauf die Gestaltung aufbaut                                                                                                                               | `"hud"`                                                                                                  | `"hud"`               |
| `darstellung`         | Kugel oder Avatar                                                                                                                                           | `"kugel"` oder `"holo"`                                                                                  | `"kugel"`             |
| `akzent`              | Ruhefarbe der Kugel                                                                                                                                         | `#rrggbb`                                                                                                | aus den Einstellungen |
| `position`            | Lage der Kugel                                                                                                                                              | `"links"`, `"mitte"`, `"rechts"`                                                                         | `"mitte"`             |
| `zustandstext`        | Text Bereit, Denkt, Spricht unter der Kugel                                                                                                                 | `true` oder `false`                                                                                      | `true`                |
| `fluessig`            | mehr Bilder pro Sekunde                                                                                                                                     | `true` oder `false`                                                                                      | `false`               |
| `farbe_flaeche`       | Fläche der Widgets                                                                                                                                          | `#rrggbb`, dunkel                                                                                        | HUD                   |
| `farbe_rahmen`        | Rahmen der Widgets                                                                                                                                          | `#rrggbb`                                                                                                | HUD                   |
| `farbe_text`          | Schrift der Widgets                                                                                                                                         | `#rrggbb`                                                                                                | HUD                   |
| `farbe_text_leise`    | Nebentexte der Widgets                                                                                                                                      | `#rrggbb`                                                                                                | HUD                   |
| `farbe_hintergrund`   | Grundfarbe des lebenden Hintergrunds                                                                                                                        | `#rrggbb`, dunkel                                                                                        | HUD                   |
| `schrift_titel`       | Titelschrift                                                                                                                                                | siehe **Schriften**                                                                                      | HUD                   |
| `schrift_text`        | Textschrift                                                                                                                                                 | siehe **Schriften**                                                                                      | HUD                   |
| `ecken`               | Form der Widget-Ecken                                                                                                                                       | `"schraeg"`, `"eckig"`, `"rund"`                                                                         | HUD                   |
| `rahmen_staerke`      | Dicke des Rahmens                                                                                                                                           | 1 bis 4                                                                                                  | HUD                   |
| `leuchten`            | Stärke des Leuchtens, 0 ist aus                                                                                                                             | 0 bis 20                                                                                                 | HUD                   |
| `schrift_titel_datei` | eigene Titelschrift                                                                                                                                         | Dateiname `.woff2`                                                                                       | keine                 |
| `schrift_text_datei`  | eigene Textschrift                                                                                                                                          | Dateiname `.woff2`                                                                                       | keine                 |
| `bild_hintergrund`    | eigenes Bild für den lebenden Hintergrund                                                                                                                   | Dateiname `.png` oder `.webp`                                                                            | keines                |
| `bild_vordergrund`    | eigenes Bild vor der Kugel oder Figur                                                                                                                       | Dateiname `.png` oder `.webp`                                                                            | keines                |
| `bild_figur`          | eigene Figur des Holo-Avatars                                                                                                                               | Dateiname `.png` oder `.webp`                                                                            | keine                 |
| `rahmen_bild`         | eigenes Bild als Widget-Rahmen                                                                                                                              | Dateiname `.png` oder `.webp`                                                                            | keines                |
| `rahmen_schnitt`      | Breite des Randstreifens im Rahmenbild                                                                                                                      | 1 bis 128 (Bildpixel)                                                                                    | 32                    |
| `rahmen_breite`       | Breite des Bildrahmens am Widget                                                                                                                            | 4 bis 32 (Pixel)                                                                                         | 12                    |
| `widget_form`         | Form der Widget-Fläche (`"weich"`: ohne Rahmen und Schräge, der Rand läuft aus, die Fläche deckt unter dem Text zu 85 %, ein Rahmenbild wird nicht gezeigt) | `"kasten"`, `"weich"`                                                                                    | `"kasten"`            |
| `schleier`            | Stärke der Abdunklung über dem Hintergrundbild; unter 66 liegt ein fester dunkler Kreis hinter Kugel und Figur                                              | ganze Zahl 0 bis 66 (Prozent)                                                                            | 66                    |
| `figur_groesse`       | Größe der Figur in Prozent der bisherigen Größe                                                                                                             | ganze Zahl 50 bis 115 (Prozent)                                                                          | `100`                 |
| `figur_hoehe`         | Höhe der Figur in Prozent der Fensterhöhe, positiv = höher                                                                                                  | ganze Zahl -13 bis 35 (Prozent)                                                                          | `0`                   |
| `figur_seite`         | Seitenversatz der Figur in Prozent der Breite, zusätzlich zu `position`                                                                                     | ganze Zahl -35 bis 35 (Prozent)                                                                          | `0`                   |
| `figur_sichtbar`      | Figur anzeigen; `false` blendet sie ganz aus (die Kugel springt nicht ein)                                                                                  | `true` oder `false`                                                                                      | `true`                |
| `kugel_groesse`       | Größe der Kugel in Prozent der bisherigen Größe                                                                                                             | ganze Zahl 50 bis 115 (Prozent)                                                                          | `100`                 |
| `kugel_hoehe`         | Höhe der Kugel in Prozent der Fensterhöhe, positiv = höher                                                                                                  | ganze Zahl -13 bis 35 (Prozent)                                                                          | `0`                   |
| `kugel_seite`         | Seitenversatz der Kugel in Prozent der Breite, zusätzlich zu `position`                                                                                     | ganze Zahl -35 bis 35 (Prozent)                                                                          | `0`                   |
| `kugel_sichtbar`      | Kugel anzeigen; `false` blendet sie ganz aus                                                                                                                | `true` oder `false`                                                                                      | `true`                |
| `platz_l0`            | Platz links oben                                                                                                                                            | Widget-Kennung                                                                                           | keine Vorgabe         |
| `platz_l1`            | Platz links Mitte                                                                                                                                           | Widget-Kennung                                                                                           | keine Vorgabe         |
| `platz_l2`            | Platz links unten                                                                                                                                           | Widget-Kennung                                                                                           | keine Vorgabe         |
| `platz_r0`            | Platz rechts oben                                                                                                                                           | Widget-Kennung                                                                                           | keine Vorgabe         |
| `platz_r1`            | Platz rechts Mitte                                                                                                                                          | Widget-Kennung                                                                                           | keine Vorgabe         |
| `platz_r2`            | Platz rechts unten                                                                                                                                          | Widget-Kennung                                                                                           | keine Vorgabe         |

**Schriften.** `schrift_titel` und `schrift_text` nehmen: `"system"` (Systemschrift), `"chakra"` (Chakra Petch, technisch), `"jetbrains"` (JetBrains Mono, gleich breite Zeichen), `"fraunces"` (Fraunces, mit Serifen), `"hanken"` (Hanken Grotesk, schlicht), `"caveat"` (Caveat, Handschrift), `"nunito"` (Nunito, rundlich). Eine eigene Schriftdatei geht vor.

**Widget-Kennungen** für die Plätze, jede höchstens einmal je Datei:

| Kennung     | Widget     | Kennung     | Widget         |
| ----------- | ---------- | ----------- | -------------- |
| `system`    | System     | `music`     | Musik          |
| `monitors`  | Monitore   | `memory`    | Gedächtnis     |
| `routines`  | Routinen   | `cloud`     | Cloud-Anfragen |
| `directive` | Directive  | `network`   | Netzwerk       |
| `clock`     | Uhr & Zeit | `proactive` | Hinweise       |
| `tasks`     | Aufgaben   | `selfview`  | Selbstbild     |
| `mails`     | E-Mails    |             |                |

**Hintergrund und Rahmen wählen.** Im Abschnitt **Gestaltung** wählst du mit **Hintergrund wählen**, **Vordergrund wählen** und **Rahmen der Kästen wählen** ein Bild (PNG oder WebP) von deinem Rechner; **Entfernen** nimmt es wieder heraus. E.L.L.A. legt eine Kopie in den Ordner der Gestaltung, deine Datei bleibt unberührt. Der Rahmen liegt um jeden einzelnen Kasten, nicht um den Bildschirm; über dem Hintergrundbild liegt eine Abdunklung. Der Vordergrund (PNG oder WebP mit durchsichtigen Stellen, gedacht für 16:9) wird auf die ganze Fläche gestreckt, liegt über Hintergrund und Abdunklung und hinter der Figur und der Zustandsanzeige; Bild und Vordergrund siehst du nur beim lebenden Hintergrund. Beim mitgelieferten HUD entsteht zuerst eine Kopie, die gleich ausgewählt wird. Ein ersetztes oder entferntes Bild löscht E.L.L.A. aus dem Ordner der Gestaltung, auch eines, das du dort von Hand eingetragen hast, sofern kein anderes Feld es noch nennt. Ein neuer Rahmen beginnt mit den Vorgaben für `rahmen_schnitt` und `rahmen_breite`. Mit ungespeicherten Änderungen und im Hausaufgaben-Modus sind die Knöpfe gesperrt. Die Grenzen stehen in der Tabelle unten; alle Dateien einer Gestaltung zusammen dürfen höchstens 24 MB groß sein, es sind höchstens 24 verschiedene Dateien. **Zu große Bilder werden beim Auswählen verkleinert** (bei Hintergrund, Vordergrund, Rahmen und beim Bild der Figur). Passt das Bild schon, bleibt es unverändert. Sonst macht E.L.L.A. es nur so klein wie nötig und legt das Ergebnis als WebP ab; durchsichtige Stellen bleiben erhalten, sonst wird abgelehnt. Nach der Auswahl steht ein Satz mit den Zahlen, etwa „Bild war zu groß und wurde verkleinert (6,9 MB, 2048 px → 31 KB, 512 px). Die Originaldatei ist unverändert.“ Deine ausgewählte Datei wird nie verändert. Die Quelle darf höchstens 40 MB, 8192 Pixel je Seite und 50 Megapixel haben; sonst erscheint „Die Datei ist zu groß, um sie zu verkleinern“. Das gilt nur für die Auswahl, nicht für Dateien, die du von Hand in den Ordner der Gestaltung kopierst: dort gelten die Grenzen der Tabelle unten. Dauert das Verkleinern länger als 10 Sekunden, wird es abgebrochen und nichts geändert. Beim Hintergrundbild ist auch JPEG erlaubt (`.jpg`, `.jpeg`): Es wird beim Auswählen in WebP umgewandelt, gespeichert wird nie ein JPEG; Vordergrund, Rahmen und Figur nehmen kein JPEG an, ebenso keine von Hand kopierten JPEG-Dateien. Eine in den Bilddaten gespeicherte Drehung wird nicht beachtet. Diese Knöpfe sind am Entwicklungsrechner am Bildschirm geprüft, im installierten Programm noch nicht; die JPEG-Annahme ist am Entwicklungsrechner geprüft.

**Form der Widgets und Schleier.** Unter den Bildern im Abschnitt **Gestaltung** stellst du **Kasten** oder **Weich** ein und regelst den **Schleier** (0 bis 66 Prozent; 66 ist der Wert des HUD). Der Regler schreibt erst, wenn du ihn loslässt (oder die Taste loslässt). Der Schleier wirkt nur mit einem Hintergrundbild; bei **Weich** wird ein Rahmenbild nicht gezeigt. Beim mitgelieferten HUD entsteht zuerst eine Kopie, die gleich ausgewählt wird. Reicht bei **Weich** der Kontrast mit den Farben der Gestaltung nicht, bleibt alles wie es war. Mit ungespeicherten Änderungen und im Hausaufgaben-Modus sind die Bedienelemente gesperrt. Am Entwicklungsrechner am Bildschirm geprüft (Form „Weich“ mit Schleier 45), im installierten Programm noch nicht.

**Figur und Kugel einstellen (ab 1.8.1, noch nicht veröffentlicht).** Unter den Reglern für Form und Schleier steht der Abschnitt **Figur und Kugel** mit zwei Gruppen, **Figur (Hologramm)** und **Kugel**. Jede Gruppe hat einen eigenen Schalter (**Figur anzeigen**, **Kugel anzeigen**), drei Regler und einen eigenen Knopf **Figur zurücksetzen** beziehungsweise **Kugel zurücksetzen**, der die Werkslage herstellt und den Schalter wieder einschaltet:

- **Größe:** 50 bis 115 Prozent, Werk 100.
- **Höhe:** −13 bis 35 Prozent der Fensterhöhe, Werk 0; ein positiver Wert schiebt nach oben.
- **Seite:** −35 bis 35 Prozent der Breite, Werk 0, zusätzlich zur Lage (links, Mitte, rechts).

Die Werte gelten je Gestaltung: Figur und Kugel haben eigene Werte, die Gestaltung merkt sich beide. Für die Lage zählen die Werte der Darstellung, die gerade gezeigt wird. In der Datei stehen sie als `figur_*` und `kugel_*` (Tabelle oben); Werkswerte schreibt E.L.L.A. nie hinein, der Schalter erscheint nur als `false`. Die Werte reisen im ZIP-Paket mit. Die Regler schreiben erst, wenn du sie loslässt. Beim mitgelieferten HUD entsteht bei der ersten Änderung eine Kopie („meine-hud“), die gleich gewählt wird. An den Rändern wird begrenzt, damit die Anzeige im Bild bleibt. Mit ungespeicherten Änderungen und im Hausaufgaben-Modus sind Schalter und Regler gesperrt.

Schaltest du die Figur aus, zeigt E.L.L.A. nichts an und springt nicht auf die Kugel zurück (das ist zum Beispiel für ein Hintergrundbild gedacht, das schon eine Figur enthält); bei ausgeschalteter Kugel ebenso. Die Regler dieser Gruppe sind dann gesperrt. Hintergrundbild, Widgets und Zustandsschrift bleiben, „Hört zu“ ist immer sichtbar. Die Zustandsschrift wandert mit Höhe und Seite der Darstellung mit, ihre Schriftgröße bleibt. Die früheren Felder `anzeige_groesse`, `anzeige_hoehe`, `anzeige_seite` und `anzeige_sichtbar` (nur in lokalen Entwicklungsständen) werden weiter gelesen und gelten für Figur und Kugel, solange das neue Feld nicht selbst gesetzt ist; geschrieben werden sie nie.

Am Entwicklungsrechner am Bildschirm geprüft (19.12.2026): Größe, die Kugel mit allen drei Reglern, Ausblenden und die Trennung von Figur und Kugel. Im installierten Programm noch nicht.

**Grenzen.** Nach oben wirkt die Höhe bei der Figur mit 100 Prozent Größe kaum, weil sie dann oben anliegt; nach unten geht sie höchstens 13 Prozent. Bei mehr als 150 Prozent Windows-Skalierung kann die Taskleiste bei kleinster Höhe die Zustandsschrift leicht überdecken. Bei Hochkant-Flächen greift der Seitenregler kaum. **Rückschritt auf 1.8.0:** Sobald eines dieser Felder vom Werk abweicht, schreibt E.L.L.A. das Paket als Version 2 oder 3 (Näheres im Abschnitt „Gestaltungs-Baukasten“ weiter unten); Version 1.8.0 liest nur Version 1 und lehnt beide als „aus einer neueren Version“ ab. Eine eigene Gestaltung mit einem solchen Feld lehnt 1.8.0 als unbekanntes Feld ab, dann gilt dort das HUD.

**Eigene Dateien.** Bilder und Schriften liegen direkt im Ordner der Gestaltung, ohne Unterordner. Die Datei nennt nur den Namen, nie einen Pfad: Kleinbuchstaben a–z, Ziffern, `-`, `_`, Leerzeichen innen, höchstens 32 Zeichen, dann die Endung in Kleinbuchstaben (`rahmen.png`, nicht `Rahmen.PNG`). Geprüft wird der Inhalt, nicht nur die Endung.

| Datei           | Format                        | Grenzen                                                |
| --------------- | ----------------------------- | ------------------------------------------------------ |
| Hintergrundbild | PNG oder WebP, ohne Animation | höchstens 6 MB, 4096 Pixel je Seite                    |
| Vordergrundbild | PNG oder WebP, ohne Animation | höchstens 2,5 MB, 4096 Pixel je Seite                  |
| Rahmenbild      | PNG oder WebP, ohne Animation | höchstens 512 KB, 1024 Pixel je Seite                  |
| Figur           | PNG oder WebP, ohne Animation | höchstens 6 MB, 4096 Pixel (12 Millionen), ab 256 hoch |
| Schrift         | WOFF2                         | höchstens 512 KB (entpackt 8 MB) je Datei              |

Fehlt eine genannte Datei oder besteht sie die Prüfung nicht, gilt für die ganze Gestaltung das HUD. Vom Rahmenbild wird nur der Rand gezeigt: `rahmen_schnitt` sagt, wie viele Bildpixel an jeder Seite der Rand sind, die Mitte bleibt die Widget-Fläche. Das Hintergrundbild füllt den lebenden Hintergrund und wird fest abgedunkelt, damit die Zustandsschrift lesbar bleibt. `bild_vordergrund` (gestreckt, hinter Figur und Zustandsanzeige) fällt weg, wenn jemand per Zuruf die Hintergrundfarbe ändert, wie `bild_hintergrund`. `bild_hintergrund`, `bild_vordergrund` und `farbe_hintergrund` siehst du nur mit eingeschaltetem lebendem Hintergrund.

**Eigene Figur je Gestaltung.** Ist eine eigene Gestaltung gewählt, legst du unter **Figur dieser Gestaltung** mit **Figur für diese Gestaltung wählen** eine Figur für den Holo-Avatar fest; **Eigene Figur entfernen** nimmt sie wieder heraus (in der Datei: `bild_figur`). Ohne eigene Figur gilt wie beim HUD das gemeinsame **Bild der Figur** oder die Standardfigur. **Anpassen** und Kopien nehmen die eigene Figur mit.

**Gestaltung als Paket weitergeben.** Unter jeder eigenen Gestaltung steht **Als Paket speichern**. Das ergibt eine ZIP-Datei mit `paket.json` (Versionsnummer des Pakets), `design.json` und genau den Dateien, die darin genannt sind; anderes aus dem Ordner kommt nicht mit. Nutzt die Gestaltung den Holo-Avatar mit deinem gemeinsamen Bild, fragt E.L.L.A., ob es mit ins Paket soll (ohne Haken: nein). Gib nur Bilder weiter, die von dir stammen oder die du weitergeben darfst. Bilddateien können Angaben enthalten, zum Beispiel den Aufnahmeort; E.L.L.A. entfernt sie nicht.

**Paket laden** öffnet einen Dateidialog. Es entsteht immer eine neue Gestaltung (höchstens 20), nichts wird überschrieben; angewendet wird sie erst, wenn du sie auswählst. Vor dem Schreiben wird das ganze Paket geprüft: keine Unterordner, keine Verschlüsselung, keine fremden oder doppelten Dateien, und dieselben Prüfungen wie für den Ordner einer Gestaltung. Bei einem Verstoß wird nichts angelegt. Die Meldung nennt dann die überschrittene Grenze, den gefundenen und den erlaubten Wert und, wenn es ein Bild betrifft, das Feld (zum Beispiel „Zierteil 3“). Sie sammelt bis zu 8 Befunde auf einmal.

_Zu schwere Pakete werden angepasst._ Die Grenzen von 32 MB und 32 Einträgen gelten für **Als Paket speichern** und für die gespeicherte Gestaltung, nicht für das Laden. Beim Laden nimmt E.L.L.A. auch größere Pakete an (sehr große Pakete, sehr viele oder sehr große Bilder lehnt es mit einer Meldung ab, die die Grenze nennt). Bilder, die für ihre Verwendung zu groß sind, werden verkleinert und umkodiert, meist von PNG zu WebP; die Endung folgt dem Inhalt. Das gilt auch für Gehäuse und Aufsätze; der `schnitt` eines Gehäuses wird mitverkleinert. Danach läuft das Ergebnis durch dieselbe Prüfung wie jedes Paket. Die Meldung nennt, wie viele Bilder angepasst wurden, und je Bild das Feld und die Größe vorher und nachher. Die Originale in deiner ZIP-Datei bleiben unverändert. Ein Paket, das ohnehin passt, wird unverändert geladen. Das Anpassen dauert bei einigen großen Bildern einige Sekunden; es kann die Schärfe mindern, prüfe das Ergebnis am Bildschirm.

_JPEG im Paket_ ist nur für das Hintergrundbild erlaubt und wird beim Laden zu WebP. Bei jedem anderen Bild nennt die Meldung das Format als Grund.

_Eine Datei, die mehrfach vorkommt_ (zum Beispiel Hintergrund und Aufsatz teilen eine Datei) wird auf die strengste ihrer Verwendungen angepasst, und das gilt dann für alle Stellen. Nimm für solche Fälle lieber getrennte Dateien.

Willst du ein Paket ändern, lade es mit **Paket laden**, ändere die Dateien im Ordner der Gestaltung und speichere es neu mit **Als Paket speichern**. Packst du selbst: ZIP-Dateien aus dem Explorer oder aus `Compress-Archive` werden angenommen, wenn du die Dateien selbst markierst; ein gepackter ganzer Ordner wird abgelehnt, ebenso ZIP-Dateien von 7-Zip oder `tar`. Ein Paket aus einer neueren Version von E.L.L.A. nennt das als Grund. Im Hausaufgaben-Modus sind Speichern und Laden gesperrt; per Chat geht beides nicht.

**Farben und Kontrast.** Damit alles lesbar bleibt, lehnt E.L.L.A. zu schwache Farben ab. Der Kontrast ist die übliche Zahl von 1:1 (gleich) bis 21:1 (Schwarz auf Weiß).

- `akzent` muss sich vom dunklen Grund der Kugel mit mindestens 3:1 abheben. `#101820` ist zum Beispiel zu dunkel.
- `farbe_flaeche` und `farbe_hintergrund` müssen dunkel sein. Ein Grau bis etwa `#595959` geht, helleres nicht.
- Schrift und Nebentexte brauchen auf der Widget-Fläche mindestens 4,5:1. Die Fläche ist leicht durchsichtig; gerechnet wird mit dem ungünstigsten Fall, einem weißen Desktop dahinter.
- Akzentfarbe und, bei eigener Fläche, die festen Warnfarben (Rot, Bernstein, Grün, Violett) brauchen auf der Fläche mindestens 3:1. Bei eigenem Hintergrund gilt 3:1 dort für den Akzent und die Farben der Zustände.
- Ohne `akzent` werden die drei Akzentfarben der Einstellungen geprüft.
- Geprüft wird zusammen mit den HUD-Werten, die du nicht änderst. `farbe_rahmen` darf jede Farbe sein.

Ein kurzes Beispiel für `design.json`, etwa im Ordner `violett-links`:

```json
{
  "name": "Violett links",
  "basis": "hud",
  "darstellung": "kugel",
  "akzent": "#a78bfa",
  "position": "links",
  "zustandstext": true,
  "fluessig": false
}
```

Ein Beispiel mit Farben, Schriften, Form und Anordnung. Es braucht keine weiteren Dateien:

```json
{
  "name": "Altes Messing",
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

Ein Beispiel mit eigenen Dateien. **Die sechs Dateien sind nicht dabei:** Lege sie selbst unter genau diesen Namen in den Ordner der Gestaltung, sonst gilt das HUD.

```json
{
  "name": "Mit eigenen Dateien",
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

**Was fest bleibt.** Die Farben der Zustände (zuhören, nachdenken, sprechen) sind fest; nur die Ruhefarbe folgt dem Akzent. Schaltest du **Zustandstext** aus, verschwinden Bereit, Denkt und Spricht, aber „Hört zu“ bleibt immer sichtbar. Pausen des Hintergrunds (zum Beispiel bei Vollbild oder Akkusparen) gehen vor **Flüssig**.

**Holo-Avatar.** Statt der Kugel zeigt der lebende Hintergrund eine Figur als Hologramm; Standard bleibt die Kugel. Wähle im Abschnitt **Gestaltung** die Karte **Holo-Avatar**; die Vorschau läuft sofort. Klicke dann auf **Übernehmen** (beim mitgelieferten HUD legst du zuerst eine Kopie an). Zu sehen ist er nur mit eingeschaltetem lebendem Hintergrund. Bereit atmet die Figur leicht, beim Zuhören läuft eine Welle am Sockel, beim Nachdenken eine Abtastlinie von unten nach oben, beim Sprechen pulsiert das Licht mit Ringen. Das Pulsieren ist nicht im Takt zur Stimme, der Mund bewegt sich nicht. Akzentfarbe, Lage, Zustandstext und die Pausen des Hintergrunds gelten wie bei der Kugel. Das Werkzeug **Desktop-Aussehen** kann ihn auch auf Zuruf vorschlagen („Zeig dich als Hologramm“).

_[Screenshot folgt: Holo-Avatar auf dem Desktop]_

_[Screenshot folgt: Einstellungen, Abschnitt Gestaltung mit der Karte Holo-Avatar]_

**Wann er wählbar ist.** E.L.L.A. misst den Grafikspeicher neben dem geladenen Sprachmodell und zeigt das Ergebnis unter der Karte:

| Befund                                             | Wählbar                                   |
| -------------------------------------------------- | ----------------------------------------- |
| Mindestens 1 GB Grafikspeicher frei                | ja                                        |
| Gerade kein Sprachmodell geladen                   | ja („noch nicht prüfbar“)                 |
| Keine NVIDIA-Grafikkarte                           | ja („Leistung nicht prüfbar“)             |
| Modell passt nicht vollständig auf die Grafikkarte | nein (ein kleineres Modell schafft Platz) |
| Weniger als 1 GB frei                              | nein                                      |
| Grafikspeicher gerade nicht messbar                | nein                                      |

**Rückfall.** Wird der Platz knapp, während das Hologramm läuft (zum Beispiel durch ein Spiel oder ein größeres Modell), zeigt der Hintergrund nach rund 30 bis 60 Sekunden wieder die Kugel und meldet das im Infobereich. Ist wieder genug frei (ab rund 1,5 GB), kehrt das Hologramm nach einigen Minuten zurück. Bleibt es trotzdem bei der Kugel, schalte den lebenden Hintergrund aus und wieder ein; dann wird neu geprüft. Zeichnet die Grafikkarte das Hologramm nicht (Fehler), bleibt es für dieses Bild bei der Kugel, ebenfalls bis zum Aus und Ein. Solange das Hologramm läuft, zeigt das **System**-Widget auf dem Desktop (nicht das HUD im Programmfenster) die Zeile **davon Avatar ca. X MB**.

**Eigenes Bild.** Unter der Darstellung siehst du, welches Bild gilt. **Eigenes Bild wählen** öffnet den Dateidialog. Angenommen werden PNG und WebP ohne Animation, mindestens 256 Pixel hoch, höchstens 4096 Pixel je Seite (12 Millionen insgesamt) und 6 MB. Am besten eignet sich eine freigestellte Figur; leere durchsichtige Ränder werden abgeschnitten, damit die Figur die Höhe nutzt. Ohne Transparenz ist der Hintergrund des Bildes mit zu sehen, und E.L.L.A. sagt es. Das Bild wird in den Datenordner (`avatar`) kopiert, bleibt auf diesem Rechner; die Datei geht an kein Sprachmodell. Ein Bildschirmfoto, das E.L.L.A. für dich macht, kann aber den Desktop samt Hologramm aufnehmen und gegebenenfalls an den Cloud-Anbieter gehen. **Standardbild wiederherstellen** nimmt es zurück, **Bild-Ordner öffnen** zeigt den Ordner. Dateien über Verknüpfungen, aus Cloud-Synchronisierungen wie OneDrive oder von Netzlaufwerken werden abgelehnt; kopiere das Bild dann in einen gewöhnlichen lokalen Ordner. Ein größeres Bild verkleinert E.L.L.A. beim Auswählen selbst (Quelle bis 40 MB, 8192 Pixel je Seite, 50 Megapixel); die gewählte Datei bleibt unverändert. Das mitgelieferte Standardbild ist die E.L.L.A.-Figur in kleiner Auflösung (677 × 369 Pixel); vergrößert wirkt sie weich.

**Noch nicht abgenommen.** Am Bildschirm geprüft ist das Hologramm nur mit einem eigenen Bild auf dem Entwicklungsrechner, nicht mit dem mitgelieferten Bild und nicht im installierten Programm.

**Wenn etwas nicht stimmt.** Lässt sich die gewählte Gestaltung nicht anwenden (Datei fehlt, ungültig, zu groß, zu wenig Kontrast, fehlendes oder kaputtes Bild, unsicherer Ort), gilt das HUD. Der Abschnitt Gestaltung zeigt dann **Es gilt das HUD, weil die gewählte Gestaltung nicht gelten kann.** und den Grund, zum Beispiel **Die Datei enthält ein unbekanntes Feld.** Eine neue Datei mit Fehler in `design.json` erscheint gar nicht erst in der Liste, und für sie wird kein Grund genannt. Tipp: Lege mit **Anpassen** eine Kopie an und bearbeite deren Datei; dann siehst du den Grund. Gibt es mehr als 20 Ordner, bleiben die übrigen unberücksichtigt.

**Anordnung übernehmen.** Die Plätze `platz_l0` bis `platz_r2` wirken nicht schon beim Wählen. Nennt die gewählte Gestaltung Plätze, gibt es den Knopf **Anordnung übernehmen**. Er setzt die genannten, eingeschalteten Widgets einmal auf dem Hauptmonitor an ihre Plätze; ausgeschaltete bleiben aus. Danach verschiebst du sie wie gewohnt. Reicht der Platz auf dem Bildschirm nicht, wird nichts verschoben. **Anordnung zurück** stellt die Stellen von davor wieder her, **auch bei Widgets, die du seither selbst verschoben hast**. Gemerkt wird je Monitor-Anordnung ein Stand, auch über einen Neustart. **Positionen zurücksetzen** verwirft ihn mit.

**Per Zuruf.** Das Werkzeug **Desktop-Aussehen** (`set_desktop_look`) lässt E.L.L.A. eine Änderung vorschlagen. Es ist **ab Werk aus**: Schalte es unter **Einstellungen → Tools → Erlaubte Tools** ein und klicke auf **Speichern**; der Desktop-Modus muss ebenfalls an sein. E.L.L.A. startet dann eine Vorschau von 60 Sekunden und zeigt im Programmfenster eine Karte mit **Übernehmen** und **Zurück**; ohne Klick ändert sich nichts. Die Anordnung der Widgets zeigt die Vorschau nicht, die Karte nennt sie nur. Bittest du nur um eine Anordnung, gibt es keine Vorschau, sondern nur die Karte **E.L.L.A. schlägt vor, die Widgets neu anzuordnen**.

Sätze zum Ausprobieren:

- „Mach die Kugel violett und rück sie nach links.“
- „Mach die Rahmen der Widgets rot.“
- „Mach die Widgets eckig.“
- „Nimm für die Widgets eine Handschrift.“
- „Gib dem Desktop ein Farbschema in Grün.“
- „Gestalte den Desktop im Matrix-Stil.“
- „Ordne die Widgets links an.“ / „Verteile die Widgets auf beide Seiten.“
- „Blende den Zustandstext der Kugel aus.“
- „Stell den Desktop zurück auf das Standard-Aussehen.“
- „Zeig dich als Hologramm.“

Per Zuruf gehen Darstellung, Akzent, Lage, Zustandstext, flüssige Darstellung, die fünf Farben, die beiden Schriften (aus der Liste oben), Ecken, Leuchten, die Anordnung (links, rechts, beide Seiten; höchstens drei Widgets je Seite, nur eingeschaltete auf dem Hauptmonitor) und die Rückkehr zum HUD. Nicht per Zuruf gehen Rahmenstärke, eigene Bilder und Schriftdateien, Namen sowie Auswahl und Größe der Widgets. Ersetzt ein neuer Wert etwas, wofür die bisherige Gestaltung eine eigene Datei nutzt (zum Beispiel neue Ecken statt Rahmenbild), kommt diese Datei nicht in die Kopie.

**Farbschemata.** Ein Schema setzt Fläche, Rahmen, Schrift, Nebentext, Hintergrund und Akzent zusammen:

| Schema    | Rahmenfarbe | Stilnamen, die dazu führen können               |
| --------- | ----------- | ----------------------------------------------- |
| Cyan      | `#22d3ee`   | Tron                                            |
| Bernstein | `#f59e0b`   | Sonnenuntergang (auch Orange, Gelb, Gold)       |
| Grün      | `#22c55e`   | Matrix, Wald                                    |
| Braun     | `#b0793f`   | altes Radio, Bronze, Steampunk (nur die Farben) |
| Violett   | `#a78bfa`   | Cyberpunk (auch Lila)                           |
| Rot       | `#f87171`   |                                                 |
| Blau      | `#60a5fa`   | Ozean                                           |
| Grau      | `#9ca3af`   |                                                 |

**Grenzen des Zurufs mit dem lokalen Modell.**

- Sag je Satz nur eine Bitte. Mehreres auf einmal geht leichter schief.
- Freie Stilbilder wie „wie ein Wald bei Nacht“ werden oft nicht verstanden. Nenne lieber Farben, Formen oder ein Schema aus der Tabelle.
- Du siehst immer zuerst die Vorschau mit Karte (bei reinem Anordnen nur die Karte). Gespeichert wird nur nach deinem Klick auf **Übernehmen**. Lies die Karte vorher.

**Kopien beim Zuruf.** Übernimmst du per Zuruf eine Änderung am Aussehen, entsteht immer eine neue Kopie; das gilt auch für die Rückkehr zum Standard-Aussehen (ohne Kopie geht das mit **Zurück zu HUD**). Kommt eine Anordnung dazu, steht sie in der Kopie. Bittest du nur um eine Anordnung, entsteht keine Kopie: Die Widgets werden verschoben, die gewählte Gestaltung bleibt, und **Anordnung zurück** nimmt es zurück. Es gibt höchstens 20 eigene Gestaltungen; ist die Grenze erreicht, lösche eine. Für reines Anordnen gilt sie nicht.

Im Hausaufgaben-Modus ist der Zuruf gesperrt. Es greift nur, wenn deine Nachricht einen Gegenstand (Kugel, Orb, Desktop, Hintergrund) und eine Eigenschaft des Aussehens nennt oder ausdrücklich um das Hologramm bittet (zum Beispiel „Zeig dich als Hologramm“ oder „Schalte auf den Holo-Avatar“); Verneinungen („nicht violett“), Fragen („Welche Farbe hat die Kugel?“), Zitate, Übersetzungen und Zusammenfassungen von Texten zählen nicht. Die Erkennung arbeitet mit Wortlisten und ist nicht fehlerfrei; die Messung steht im Änderungsprotokoll. E.L.L.A. übernimmt nur Werte, zu denen deine Nachricht etwas sagt: Das lokale Modell füllt gern weitere Felder mit Vorgabewerten (zum Beispiel die Lage „Mitte“); solche Felder werden verworfen, die Karte zeigt nur, was sich wirklich ändert. Nennst du eine Farbe oder Lage, gilt dein Wort, auch wenn das Modell einen anderen Wert schickt. Steht zu keinem Wert etwas in deiner Nachricht, meldet E.L.L.A. „Nichts zu ändern“. Lies die Karte trotzdem, bevor du übernimmst. Farbnamen gehen auf Deutsch und Englisch, auch ohne Umlaut (violett, lila, blau, cyan, türkis, grün, gelb, orange, bernstein, rot, pink, rosa, grau, weiß) oder als `#rrggbb`.

**Mit einem Cloud-Anbieter: Stil und Stimmung.** Antwortet ein Cloud-Modell (OpenAI, Claude oder Hetzner), darf es bei einer Stil- oder Stimmungsbitte das Aussehen selbst zusammenstellen: Farbschema, Akzent, die fünf Farben, beide Schriften, Ecken und Leuchten. Du musst dann keine Farbe und keine Form nennen. Beispiele: „Mach den Desktop gemütlich für den Abend.“ oder „Mach den Desktop wie im Weltraum.“

- Nenne immer den Gegenstand (Desktop, Widgets, Kugel, Hintergrund oder „dein Look“). „Mach es gemütlich“ allein reicht nicht.
- Stimmungen erkennt E.L.L.A. an einer kurzen Wortliste und an Sätzen wie „Mach den Desktop …“ oder „Kannst du den Desktop … machen?“. Andere Formulierungen werden wie mit dem lokalen Modell behandelt.
- Lage, Anordnung, Hologramm, Zustandstext, flüssige Darstellung und die Rückkehr zum HUD ändern sich weiterhin nur, wenn du sie nennst. Klar Verlangtes gilt: eine Farbe („in Grün“, „gemütlich und violett“, „nimm Blau“), Handschrift oder Serifenschrift, die Lage der Kugel. Eine nur erwähnte oder bemängelte Farbe („mir zu grau“) zählt nicht. Bittest du, etwas zu behalten („behalte das Farbschema“), gilt die strenge Regel.
- Flächen und Hintergrund sind immer dunkel. Auf dem mitgelieferten HUD lässt E.L.L.A. schlecht lesbare Einzelwerte weg und behält die übrigen. Bei einer eigenen Gestaltung kann erst das Programm merken, dass etwas schlecht lesbar ist; dann lehnt es den ganzen Vorschlag ab. Die Rahmenfarbe wird nicht auf Lesbarkeit geprüft.
- Die gewählten Werte können auch ein eigenes Bild oder eine eigene Schriftdatei deiner Gestaltung in der Kopie ersetzen. Die Vorschau zeigt das Ergebnis, das Original bleibt.
- Vorschau, **Übernehmen** und **Zurück** bleiben gleich.
- Hat E.L.L.A. im Gespräch vorher fremde Inhalte gelesen (zum Beispiel eine Webseite, eine Mail oder ein Dokument), oder antwortet das lokale Modell, gilt die strenge Regel. Verlangt dieselbe Nachricht auch etwas mit Dateien, Notizen oder Erinnerungen, stelle die Stimmungsbitte als eigene Nachricht.
- Mit echten Cloud-Modellen ist diese Funktion noch nicht erprobt. Ob die Vorschläge stimmig aussehen, ist offen.

---

### Gestaltungs-Baukasten (ab 1.8.1)

Dieses Kapitel ist für dich, wenn du eigene Desktop-Gestaltungen baust, zum Beispiel als Umsteiger von Rainmeter. Du brauchst keine Programmierkenntnisse, aber einen Texteditor und ein Bildprogramm. Alles gilt nur im Desktop-Programm unter **Einstellungen → Aussehen → Desktop-Modus**, Abschnitt **Gestaltung**.

**Stand:** Das Zusammenspiel am echten Bildschirm ist noch nicht von Hand abgenommen. Rechne mit Kanten, besonders bei 125 % und 150 % Skalierung.

**1. Vorlage herunterladen**

Neben **Vorlage kopieren** (und **Mit E.L.L.A. erstellen**) steht **Vorlage herunterladen**. Der Knopf ist immer da, auch ohne Cloud-Schlüssel. Er speichert eine ZIP-Datei, die du entpackst. Sie ist kein Paket und lässt sich nicht mit **Paket laden** öffnen. Im Hausaufgaben-Modus ist der Knopf gesperrt.

| Inhalt                         | Wofür                                                                           |
| ------------------------------ | ------------------------------------------------------------------------------- |
| `README-de.md`, `README-en.md` | Erklärung der Felder und Grenzen                                                |
| `massetabelle-de.md`, `-en.md` | Pixelmaße je Bildart                                                            |
| `ki-vorlage.md`                | Text für ein KI-Programm deiner Wahl (auf Deutsch)                              |
| `design-beispiel.json`         | Beispiel mit allen Feldern, die du von Hand schreiben kannst                    |
| 17 Platzhalter-Bilder (PNG)    | zum Ausmessen; das Maß steht im Dateinamen, zum Beispiel `zierteil-256x256.png` |

Vorlage und Platzhalter sind frei verwendbar, ohne Gewähr. Die Bilder sind nur zum Ausmessen gedacht. Das Beispiel zeigt auch ein rundes Widget mit Inhalt und Ring.

So benutzt du sie:

1. Ersetze die Platzhalter durch eigene Bilder. Behalte Namen und Maße bei.
2. Passe `design-beispiel.json` an und speichere sie als `design.json`.
3. Lege den Ordner als Gestaltung an (**Ordner öffnen**, dann **Neu laden**) oder lade ihn als Paket.

Lege Bilder (außer Hintergründen) in doppelter Größe der Anzeige an, höchstens bis zur Grenze der Tabelle: Das hält sie bei hoher Skalierung scharf. Hintergründe messen 1:1 in Bildschirmpixeln, Widget-Maße in DIP (280 DIP bei 150 % Skalierung sind 420 Pixel).

**2. Zierteile**

Zierteile sind kleine Bilder auf dem lebenden Hintergrund, zum Beispiel Schrauben, Zahnräder oder Kanten. Sie liegen zwischen Vordergrund und Kugel oder Figur und reagieren nicht auf Klicks. Erlaubt sind bis zu 16. Sie erscheinen nur im lebenden Hintergrund.

Jedes Zierteil in `schmuck` hat diese Felder:

| Feld        | Werte                                                                       | Ohne Angabe         |
| ----------- | --------------------------------------------------------------------------- | ------------------- |
| `bild`      | Dateiname, PNG oder WebP (Pflicht)                                          | -                   |
| `anker`     | `bild`, `links_oben`, `rechts_oben`, `links_unten`, `rechts_unten`, `mitte` | `bild`              |
| `x`, `y`    | -1000 bis 2000 Promille (‰); Mitte des Teils                                | 500 (bei `mitte` 0) |
| `breite`    | 10 bis 2000 ‰ der Rahmenbreite; die Höhe folgt dem Seitenverhältnis         | 250                 |
| `drehung`   | 0, 90, 180, 270 (im Uhrzeigersinn, danach links-rechts gespiegelt)          | 0                   |
| `spiegeln`  | nur `true`                                                                  | aus                 |
| `deckkraft` | 10 bis 100                                                                  | 100                 |

Der Anker bestimmt, wovon aus gemessen wird. Bei `bild` ist es das Hintergrundbild (zugeschnitten wie bei `cover`; ohne Bild der Monitor). Bei den Ecken wird nach innen gemessen, bei `mitte` ab der Monitormitte.

**Figur oder Kugel am Bild festlegen:** Mit `figur_ort_x` und `figur_ort_y` (oder `kugel_ort_x`, `kugel_ort_y`) setzt du den Ort in Promille des Bildes, jeweils 0 bis 1000. Beide Werte müssen zusammen stehen. Sie gehen vor `figur_hoehe` und `figur_seite` (bzw. `kugel_…`).

**Zierteile anordnen (Editor)**

Im Abschnitt **Zierteile anordnen** legst du Zierteile an, ohne die Datei zu schreiben.

1. Wähle eine Gestaltung, die du ändern darfst. Eine mitgelieferte (HUD) musst du erst mit **Anpassen (legt eine Kopie an)** kopieren.
2. Klicke **Teil hinzufügen**. Ein neues Teil startet bei 500/500 mit Breite 120 und Anker `bild`.
3. Ziehe das Teil in der Vorschau. Mit den Pfeiltasten verschiebst du es um 5 ‰, mit der Umschalttaste um 50 ‰ (jeweils bezogen auf die Größe der Vorschau).
4. In der Liste stehen **Nach vorn**, **Nach hinten**, **Um 90° drehen**, **Spiegeln** und **Entfernen** (mit Rückfrage). Das unterste Teil steht zuerst, spätere Teile liegen oben.
5. **Baukasten: Schritt zurück** nimmt bis zu 20 Schritte zurück (gemeinsamer Verlauf mit Gehäusen, Aufsätzen und Widget-Größen, Abschnitt 4). Der Verlauf bleibt nur im Speicher.
6. Klicke **Übernehmen**, um zu speichern, oder **Änderungen verwerfen**.

Die Vorschau zeigt die Seitenverhältnisse **Dieser Bildschirm**, 16:9, 21:9, 16:10, 4:3 und 9:16. Ein gestrichelter Kreis markiert ungefähr, wo Kugel oder Figur stehen. Den Anker ändert der Editor nicht, das geht nur in der Datei.

Der Editor ist gesperrt bei Hausaufgaben-Modus, bei ungespeicherten Änderungen (erst **Übernehmen** oder **Änderungen verwerfen**), während ein anderer Vorgang läuft, und bei der mitgelieferten HUD-Gestaltung. Er läuft nur im Programmfenster.

Ein Zuruf an E.L.L.A. mit einer Hintergrundfarbe entfernt in der Kopie das Hintergrund- und Vordergrundbild, Zierteile mit Anker `bild`, die Orte von Figur und Kugel am Bild und die Orte der Widgets.

**3. Gehäuse und Aufsätze**

Ein Gehäuse ist ein Bild, das um ein Widget gelegt wird. Es wird in neun Teilen gedehnt, die Ecken bleiben unverändert. Aufsätze sind kleine Bilder an einer Ecke des Gehäuses (Nieten, Griffe). Sie liegen unter dem Inhalt des Widgets.

Unter `gehaeuse` steht ein Objekt: der Name ist der Schlüssel (`a-z`, `0-9`, `_`, 1 bis 16 Zeichen), höchstens 6 Gehäuse.

| Feld         | Werte                                                    | Ohne Angabe |
| ------------ | -------------------------------------------------------- | ----------- |
| `bild`       | PNG oder WebP, höchstens 1024 Pixel und 512 KB (Pflicht) | -           |
| `schnitt`    | 0 bis 256, ganze Zahl                                    | 32          |
| `rand`       | 0 bis 48 DIP                                             | 0           |
| `ueberstand` | 0 bis 48 DIP                                             | 0           |
| `kanten`     | `strecken` oder `kacheln`                                | `strecken`  |

- `schnitt` ist der Abstand vom Rand, ab dem das Bild in der Mitte gedehnt wird. Er muss mal 2 kleiner sein als die kürzere Bildkante. Die Regel gilt nur für Gehäuse.
- `rand` ist ein Band innen am Widget. Es schiebt den Inhalt nicht.
- `ueberstand` ragt das Gehäuse über das Widget hinaus. Das gilt nur in der Ebene **Auf dem Desktop**. In den Ebenen **Normal** und **Immer oben** ist der Überstand 0; Rand, Bild und Aufsätze bleiben.

Unter `aufsaetze` steht eine Liste, höchstens 4 je Gehäuse und 24 insgesamt:

| Feld       | Werte                                                   | Ohne Angabe |
| ---------- | ------------------------------------------------------- | ----------- |
| `gehaeuse` | Name eines Gehäuses (Pflicht)                           | -           |
| `bild`     | PNG oder WebP, höchstens 512 Pixel und 256 KB (Pflicht) | -           |
| `ecke`     | `lo`, `ro`, `lu`, `ru` (Pflicht)                        | -           |
| `x`, `y`   | -64 bis 64 DIP                                          | 0           |
| `breite`   | 16 bis 128 DIP (längere Kante)                          | 64          |

Zugewiesen wird ein Gehäuse unter `widgets`. Der Schlüssel ist `alle` (muss zuerst stehen) oder die Kennung eines Widgets. Ein Eintrag für ein Widget gewinnt gegenüber `alle`.

| Feld             | Werte                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------- |
| `breite`         | 220 bis 440 DIP (Standard 280)                                                              |
| `hoehe`          | 80 bis 480 DIP (Mindesthöhe)                                                                |
| `ort_x`, `ort_y` | 0 bis 1000 ‰; nur als Paar, nicht bei `alle`, nicht zusammen mit `platz_*` am selben Widget |
| `gehaeuse`       | Name eines Gehäuses                                                                         |

**4. Gehäuse und Widget-Größen im Programm einstellen**

Gehäuse, Aufsätze und die Größe der Widgets stellst du auch im Programm ein, ohne `design.json` von Hand zu schreiben. Der Abschnitt **Gehäuse, Aufsätze und Widget-Größen** steht unter **Einstellungen → Aussehen → Desktop-Modus → Gestaltung**, unter den Zierteilen. Er erscheint nur bei einer eigenen Gestaltung (die mitgelieferte HUD kopierst du zuerst mit **Anpassen (legt eine Kopie an)**) und nur im Programmfenster.

Jeder Schritt wird sofort in die Gestaltung geschrieben; ein **Übernehmen** gibt es dafür nicht. Vor dem Schreiben wird der neue Stand geprüft wie eine geladene Datei. Besteht er die Prüfung nicht, bleibt alles, wie es war, und eine Meldung nennt den Grund (bei Bedarf mit Feld und Datei, siehe unten).

- **Gehäuse:** **Gehäuse hinzufügen (Bild wählen)** öffnet einen Dateidialog (PNG oder WebP). Je Gehäuse gibt es Name, **Bild ersetzen**, Schnitt, Rand, Überstand und Kanten (strecken oder kacheln). Neben jedem Wert steht **Standard**; der Knopf nimmt den Wert wieder aus der Datei. Der Name besteht aus `a-z`, `0-9` und `_` (höchstens 16 Zeichen); beim Umbenennen ziehen die Verweise von Aufsätzen und Widgets mit. **Gehäuse entfernen** fragt nach und entfernt zugleich die Aufsätze des Gehäuses und die Verweise der Widgets darauf.
- **Aufsätze:** Je Gehäuse **Aufsatz hinzufügen (Bild wählen)**, danach Ecke, **Bild ersetzen**, Verschiebung x und y, Breite und **Aufsatz entfernen**. Höchstens 4 je Gehäuse und 24 insgesamt.
- **Widget-Größen und Gehäuse:** Eine Karte **Alle Widgets** und je eine für die 13 Widgets des Desktops (ab 1.8.1 als Karten, siehe Abschnitt 5a). Je Karte Gehäuse, Form, Größe, Inhalt und Ort. Ein Eintrag für ein Widget gewinnt gegenüber **Alle Widgets**.
- **Eingabe:** Zahlen schreiben beim Verlassen des Felds oder mit Enter, nie bei jedem Tastendruck. Erlaubt sind ganze Zahlen im jeweiligen Bereich; sonst kommt eine Meldung mit dem Bereich und nichts wird geändert.
- **Vorschau:** Der Knopf **Vorschau zeigen** wählt ein Gehäuse; darunter erscheint ein Beispiel-Widget mit festem Beispieltext in diesem Gehäuse samt Aufsätzen.
- **Verbrauch:** Eine Liste zeigt Gehäuse (n von 6), Aufsätze (n von 24), Dateien (n von 24), Bildpunkte (n von 16 Megapixeln) und die Größe der Datei (n KB von 32 KB). Ab 80 % steht „fast voll“ dahinter.

Hinweise:

- **Baukasten: Schritt zurück** nimmt den letzten Schritt zurück. Der Verlauf gehört zu Zierteilen, Gehäusen, Aufsätzen, Widget-Größen und Bausteinen zugleich: der Knopf hier und der im Abschnitt Zierteile sind derselbe Verlauf. Bis zu 20 Schritte, nur im Speicher; er geht mit dem Beenden des Programms verloren. Es ist nicht dasselbe wie **Anordnung zurück** bei den Widgets.
- **Gesperrt** ist der Abschnitt im Hausaufgaben-Modus, bei ungespeicherten Änderungen im Abschnitt Gestaltung (erst **Übernehmen** oder **Änderungen verwerfen**) und solange ein anderer Vorgang läuft. Im Hausaufgaben-Modus und bei ungespeicherten Änderungen steht der Grund im Abschnitt; die Anzeige bleibt lesbar, nur das Schreiben ist gesperrt.
- **Freier Ort:** Ort x und Ort y gelten nur als Paar (trage beide ein) und ersetzen den festen Platz des Widgets; der Platz wird dabei aus der Datei genommen. **Auf festen Platz zurück** entfernt den freien Ort. Bei **Alle Widgets** gibt es keinen Ort.
- **Am Desktop gezogene Plätze** werden nicht in die Gestaltung zurückgeschrieben. Größe und Ort stellst du hier ein (Karten und Miniatur, Abschnitt 5a); die Anordnung am Desktop bleibt ein eigener Weg mit eigenem Zurück.
- **Bilder werden nicht verkleinert.** Ist ein Gehäusebild größer als 1024 Pixel oder 512 KB oder ein Aufsatzbild größer als 512 Pixel oder 256 KB, kommt eine feste Meldung und nichts wird geändert. Das gilt auch, wenn der Schnitt für das Bild zu groß wäre (das Doppelte des Schnitts muss kleiner sein als die kürzere Bildkante) oder wenn die Gestaltung zu viele Dateien, zu viele Bildpunkte oder eine zu große Datei bekäme.
- **Aussehen:** Wie die Vorschau und die Bausteine am echten Desktop aussehen, ist noch nicht von Hand abgenommen (siehe Hinweise unten).

**5. Bausteine**

Im Abschnitt stehen unter **Bausteine** fertige Gehäuse und Größen. Ein Klick wendet den Baustein sofort an; **Baukasten: Schritt zurück** nimmt ihn samt seiner Bilder wieder zurück. Die Bilder entstehen im Programm aus eigenen Formeln, ohne fremdes Bild und ohne Netz.

Drei Gehäuse-Sätze, je mit einem Gehäusebild (512 × 512 Pixel) und vier Aufsätzen (128 × 128 Pixel, je einer in jeder Ecke):

| Baustein           | Aufsätze  | Schnitt | Rand | Überstand |
| ------------------ | --------- | ------- | ---- | --------- |
| Eisen schlicht     | Schrauben | 48      | 12   | 0         |
| Messing mit Nieten | Nieten    | 64      | 14   | 6         |
| Glasrand hell      | Perlen    | 56      | 8    | 0         |

Vier Größen, die nur **Alle Widgets** setzen (Breite × Mindesthöhe in DIP):

| Baustein | Breite | Mindesthöhe |
| -------- | ------ | ----------- |
| kompakt  | 240    | 120         |
| standard | 280    | 160         |
| breit    | 340    | 160         |
| hoch     | 280    | 200         |

- Ein Gehäuse-Baustein **fügt hinzu** und ersetzt nie ein vorhandenes Gehäuse. Heißt schon eines wie der Baustein, bekommt das neue einen freien Namen (zum Beispiel `eisen2`). Reicht der Platz oder das Budget nicht (6 Gehäuse, 24 Aufsätze, Dateien, Bildpunkte, Größe der Datei), kommt eine feste Meldung und nichts wird geschrieben.
- Mit der Wahl **Neues Gehäuse für alle Widgets verwenden** setzt der Baustein zusätzlich das Gehäuse bei **Alle Widgets**. Ein dort schon eingetragenes Gehäuse wird ersetzt; Einträge einzelner Widgets bleiben.
- Ein Größen-Baustein setzt Breite und Mindesthöhe bei **Alle Widgets** neu und **überschreibt** dort vorhandene Werte. Ein eventuell dort eingetragenes Gehäuse und die Einträge einzelner Widgets bleiben.
- Nach dem Anwenden sind die Werte ganz normal in der Datei. Du kannst sie im Abschnitt weiter ändern. Eine Verbindung zum Baustein bleibt nicht bestehen.
- **Lizenz:** Die Bausteine sind frei verwendbar, ohne Gewähr. Das ist keine rechtlich geprüfte Aussage.
- Die Bausteine sind schlicht gehalten (flach schattiert, ohne Text). Wie sie am Bildschirm aussehen, ist noch nicht abgenommen.

**5a. Widget als Ganzes: Karten, rund oder eckig, Ort in der Miniatur**

Ab 1.8.1 stellst du jedes Widget als Ganzes ein: Gehäuse, Form, Größe, Inhalt und Ort. Ein Cockpit mit einem eckigen Widget in der Mitte und je einem runden links und rechts baust du ohne Dateiarbeit. Alles steht im selben Abschnitt wie oben und gilt nur bei einer eigenen Gestaltung.

_Die Karten._ Im Abschnitt **Widget-Größen und Gehäuse** hat jedes Widget eine Karte, davor die Karte **Alle Widgets** für alles ohne eigenen Wert. Eine Karte zeigt:

- **Kopf:** den Namen und, ob das Widget **Am Desktop an** oder **Am Desktop aus** ist. Das ist nur eine Anzeige; eingeschaltet wird das Widget wie bisher unter **Einstellungen → Aussehen → Desktop-Modus**.
- **Vorschau:** das Widget im gewählten Gehäuse und in der gewählten Form, mit zwei Beispielzeilen.
- **Gehäuse:** die Auswahl unter den vorhandenen Gehäusen, oder **Standard (keines)**.
- **Form:** der Schalter **Rund** oder **Eckig**.
- **Größe:** bei Eckig **Breite** und **Mindesthöhe**, bei Rund **Größe (Durchmesser)**. Jeder Wert hat einen Regler und ein Zahlenfeld; **Standard** nimmt den Wert wieder aus der Datei.
- **Inhalt (%):** ein Regler mit Zahlenfeld in einem weiten Bereich; der Regler zeigt die erlaubten Werte. Er macht den Inhalt im Widget kleiner oder größer, ohne das Widget selbst zu ändern.
- **Position:** zum Beispiel „links 14 %, oben 28 %“ oder „feste Spalte“. **Auf festen Platz zurück** nimmt den freien Ort wieder weg. Bei **Alle Widgets** gibt es keine Position.
- **Fuß:** die Zahl der runden und eckigen Widgets. Der Knopf **Gehäuse & Aufsätze** öffnet den Bereich **Erweitert** mit Gehäusen, Aufsätzen, Bausteinen und Datei-Ansicht (Schnitt, Rand, Überstand, Kanten und die Zahlenfelder für den Ort stehen dort).

Wie bisher wird jeder Schritt sofort geschrieben, vorher geprüft, und **Baukasten: Schritt zurück** nimmt ihn zurück. Gesperrt ist alles im Hausaufgaben-Modus, bei ungespeicherten Änderungen im Abschnitt Gestaltung, während ein anderer Vorgang läuft und beim mitgelieferten HUD (erst eine Kopie anlegen).

_Rund._ Ein rundes Widget ist ein Kreis: die Höhe ist immer so groß wie die Breite, eine eigene Mindesthöhe zählt nicht. Das Gehäusebild wird als ganzes Bild auf den Kreis gelegt, nicht in neun Teilen gedehnt; Schnitt und Rand spielen dabei keine Rolle. Der Inhalt sitzt innen in einem Quadrat, das in den Kreis passt (gut zwei Drittel des Durchmessers), und wird außen abgeschnitten. Gut geeignet sind Widgets mit wenig Text, zum Beispiel Uhr und System; Widgets mit viel Text (Directive, Netzwerk, Hinweise) sind rund nur eingeschränkt lesbar. Die Ecken außerhalb des Kreises sollen am Desktop keine Klicks schlucken; das ist noch nicht am Bildschirm geprüft.

- Ist das gewählte Gehäuse ein Bild für den Rand (eckig), steht an der Karte ein Hinweis: Das Bild wird auf einen Kreis zugeschnitten und sieht dann beschnitten aus. Besser passt ein Ring; den fügst du mit **Ring hinzufügen** direkt in der Karte hinzu.
- Ein rundes Widget zeigt sein Gehäuse immer als ganzes Bild, auch wenn die Datei das Gehäuse nicht so einstuft.

_Ring-Bausteine._ Unter **Bausteine** gibt es drei Ringe, zusätzlich zu den Gehäusen oben: **Ring schlicht (Eisen)**, **Ring mit Messing** und **Ring Glas hell**. Ein Ring ist ein Kreisring als ganzes Bild (quadratisch, außen und innen durchsichtig, beim Glas leicht getönt) und hat keine Aufsätze. Er entsteht wie die übrigen Bausteine im Programm aus eigenen Formeln, fügt nur hinzu und ersetzt nichts. Mit **Neues Gehäuse für alle Widgets verwenden** setzt er das Gehäuse bei **Alle Widgets**; bequemer ist **Ring hinzufügen** direkt an der Karte eines runden Widgets: Dort wählst du **Eisen**, **Messing** oder **Glas**, der Ring wird hinzugefügt und gleich für dieses Widget als Gehäuse gewählt.

_Ort in der Miniatur._ Im Abschnitt **Zierteile anordnen** zeigt die Vorschau jetzt auch die eingeschalteten Widgets, als kleine Gehäuse in ihrer Größe, über den Zierteilen.

- **Ziehen:** Ziehe ein Widget an seinen Platz im Bild. Mit der Tastatur wählst du es und verschiebst es mit den Pfeiltasten. Am Griff unten rechts änderst du die Größe mit der Maus; mit der Tastatur nimmst du die Regler der Karte.
- **Feste Spalte:** Widgets ohne freien Ort stehen in einem Streifen neben dem Bild („feste Spalte“). Ziehe sie ins Bild, um ihnen einen Platz zu geben.
- **Hinweise:** Die Vorschau meldet, wie viele Widgets am Desktop nicht eingeschaltet sind, und wenn sich zwei Widgets überschneiden.
- **Verlauf:** Ziehen, Pfeiltasten und die Karten teilen sich den Verlauf **Baukasten: Schritt zurück** mit Zierteilen, Gehäusen und Bausteinen.

_Orte gelten sofort._ Die Orte einer Gestaltung gelten am Desktop, ohne dass du **Anordnung übernehmen** klickst: beim Wählen der Gestaltung und bei jeder Änderung eines Orts im Baukasten, jeweils auf dem Hauptmonitor. Bei einer Änderung zählt nur das geänderte Widget. Ein Widget, das du am Desktop selbst verschoben hast, bleibt dort, bis du die Gestaltung neu wählst oder Ort, Größe oder Form genau dieses Widgets im Baukasten änderst; **Auf festen Platz zurück** nimmt nur den freien Ort aus der Gestaltung, am Desktop bewegt es das Widget nicht (dafür die Gestaltung neu wählen). Ist am Desktop kein Platz frei oder liegt das Widget auf einem anderen Monitor, bleibt die Änderung gespeichert, und eine Meldung sagt, dass sie am Desktop nicht übernommen wurde. Am Desktop gezogene Plätze schreibt E.L.L.A. weiterhin nicht in die Gestaltung zurück.

_Neue Felder._ In `widgets` (bei `alle` und bei jedem Widget) gibt es `form` (`"eckig"` oder `"rund"`) und `inhalt` (ganze Zahl in Prozent, in einem weiten Bereich); in einem Gehäuse `modus` (`"rahmen"` wie bisher oder `"ganz"` für das ganze Bild). Bei `form: "rund"` zählt `breite` als Durchmesser (der Regler zeigt die erlaubten Werte) und `hoehe` wird ignoriert. Alle drei Felder sind freiwillig: Fehlen sie, ist alles wie vorher. Sie ändern die Paketversion nicht (sie bleibt 3), sind aber 1.8.0 unbekannt. Ein Eintrag je Zeile, zum Beispiel:

```text
"widgets": {
  "clock": { "form": "rund", "breite": 200, "gehaeuse": "ring_eisen" }
}
```

_Beispiel Cockpit._ Ein eckiges Widget in der Mitte, rechts und links ein rundes:

1. Lege über **Anpassen (legt eine Kopie an)** eine eigene Gestaltung an und wähle ein Hintergrundbild.
2. Füge unter **Bausteine** einen Ring hinzu, zum Beispiel **Ring schlicht (Eisen)**.
3. Stelle an den Karten **Uhr & Zeit** und **Aufgaben** das Gehäuse auf den Ring und die Form auf **Rund**; wähle die Größe (Durchmesser) und, wenn der Text zu groß wirkt, einen kleineren Inhalt.
4. Stelle die Karte **System** auf **Eckig**, mit einem Rahmen-Gehäuse oder **Standard (keines)**.
5. Ziehe in der Miniatur **System** in die Mitte, **Uhr & Zeit** nach links und **Aufgaben** nach rechts. Kontrolliere am Desktop, ob alles so steht.
6. Speichere die Gestaltung bei Bedarf mit **Als Paket speichern**.

Bis auf das Hintergrundbild kommt alles aus dem Programm; Bild und Reihenfolge der Schritte sind ein Vorschlag.

**6. So sieht die Datei aus**

Beim ersten Speichern durch das Programm (jeder Schritt oben, auch ein Baustein) wird `design.json` geordnet geschrieben. Dabei gilt:

- Die flachen Felder (Farben, Lage und so weiter) stehen wie bisher je Zeile.
- In `schmuck`, `widgets`, `gehaeuse` und `aufsaetze` steht **ein Eintrag je Zeile**, mit Leerzeichen innen: `{ "a": 1, "b": "x" }`. Das macht die Datei viel kürzer und lesbarer.
- Die Reihenfolge der Felder ist fest (flache Felder, `schmuck`, `widgets` mit `alle` zuerst, `gehaeuse`, `aufsaetze`). Die Reihenfolge der Gehäuse in der Datei bleibt erhalten; sie wird nicht nach dem Alphabet sortiert.
- **Kommentare gibt es im Format nicht.** Hast du die Datei von Hand gepflegt, schreibt das Programm sie beim ersten Schritt neu; Einrückung und Reihenfolge ändern sich, die Werte nicht. Hast du die Datei nur angesehen, bleibt sie unverändert; auch ein Schritt, der nichts ändert, schreibt nichts.
- Unter dem Baukasten zeigt die **Datei-Ansicht** den Text der Datei, wie sie jetzt gilt, mit einem Knopf „Kopieren“. Sie ist nur zum Lesen; bearbeiten kannst du die Datei dort nicht.
- Das Programm liest die alte, ausführlich eingerückte Schreibweise und die neue gleich. Ohne `schmuck`, `widgets`, `gehaeuse` und `aufsaetze` sieht die Datei aus wie früher.
- Das Ordnen selbst fügt keine Felder hinzu. Neu sind nur `form`, `inhalt` und `modus` (Abschnitt 5a); sie sind freiwillig, die Paketversion bleibt 3.

Ein kleines Beispiel (die Bilddateinamen sind Beispiele; sie vergibt das Programm):

```json
{
  "name": "Kesselraum",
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

**7. Hilfslinien**

In der Vorschau schaltest du mit **Hilfslinien** Linien ein. Der Schalter ist ab Werk aus und wird nicht gespeichert. Die Linien sind nur eine Anzeige und ändern nichts.

| Linie              | Bedeutung                                                               |
| ------------------ | ----------------------------------------------------------------------- |
| gestrichelt türkis | Drittel und Mitte des Bildes                                            |
| voll türkis        | Bildrand                                                                |
| gepunktet gelb     | Spalten der Widgets bei 250 ‰ und 750 ‰                                 |
| gepunktet rot      | Sicherheitsrand, 30 ‰                                                   |
| voll rot           | Taskleiste; nur bei **Dieser Bildschirm** und nur, wenn sie unten liegt |

**8. Fehlermeldungen mit Feld und Datei**

Kann eine Gestaltung nicht gelten, nennt die Meldung (bei "Es gilt das HUD, weil die gewählte Gestaltung nicht gelten kann.", bei **Paket laden** und bei **Mit E.L.L.A. erstellen**) das Feld und, wenn eine Bilddatei betroffen ist, die Datei:

- `Feld: schmuck[2].bild`
- `Datei: Zierteil 3`

Achtung beim Zählen: Im Feld zählt der Index ab 0, bei "Datei" und im Editor ab 1. `schmuck[2]` ist also "Zierteil 3". Betrifft die Meldung ein Feld ohne Bild (etwa `schmuck[2].breite`), steht nur "Feld". Bei Gehäusen zählt die Stelle in der Datei, nie der Name. Dateiarten sind Hintergrund, Vordergrund, Rahmen, Figur, Schrift (Titel), Schrift (Text), Zierteil, Gehäuse und Aufsatz.

**9. Paket Version 3 und Grenzen**

Ein Paket trägt die niedrigste Version, die für seinen Inhalt nötig ist. Version 3 brauchen Pakete mit Zierteilen, Widget-Maßen und -Orten, Gehäusen, Aufsätzen, Ort von Figur oder Kugel am Bild oder einem Schleier unter 30. Pakete aus 1.8.0 laden weiter. Ein Paket mit Version 2 oder 3 lehnt 1.8.0 ab, eine lose `design.json` mit neuen Feldern auch. Dann gilt dort das HUD. Im Hausaufgaben-Modus sind Speichern und Laden gesperrt.

| Grenze                                                                  | Wert                          |
| ----------------------------------------------------------------------- | ----------------------------- |
| `design.json`                                                           | 32 KB (KI-Datei, flach: 8 KB) |
| Zierteil-Bild                                                           | 2048 Pixel, 2 MB              |
| Hintergrundbild                                                         | 4096 Pixel, 6 MB              |
| Vordergrundbild                                                         | 4096 Pixel, 2,5 MB            |
| Rahmenbild                                                              | 1024 Pixel, 512 KB            |
| verschiedene Dateien je Gestaltung                                      | 24, zusammen 24 MB            |
| Pixelmenge im Hintergrund-Fenster (Hintergrund, Vordergrund, Zierteile) | 48 Megapixel                  |
| Pixelmenge je Widget-Fenster (Rahmen, Gehäuse, Aufsätze)                | 16 Megapixel                  |
| Paket beim Speichern (Export)                                           | 32 MB, 32 Einträge            |
| Gestaltungen                                                            | 20                            |

Die Grenze „Paket 32 MB, 32 Einträge“ gilt für das Speichern. Beim Laden gelten weitere, höhere Eingangsgrenzen für die Größe des Pakets, die entpackte Menge, die Zahl der Bilder und die Bearbeitungszeit. Wird eine überschritten, nennt die Meldung die Grenze. Bilder, die über den Grenzen der Tabelle liegen, werden beim Laden angepasst (siehe „Paket laden“); die Grenzen der gespeicherten Gestaltung bleiben unverändert.

**10. Hinweise**

- Bilder tragen ihre Metadaten mit (zum Beispiel Kamera, Ort, Programm). Entferne sie vor dem Weitergeben.
- Ein Bild kann Anzeigen und Knöpfe vortäuschen. Verlass dich nur auf das Tray-Menü; es bleibt verbindlich.
- Ein Überstand kann Symbole auf dem Desktop teilweise verdecken. Er wird an der Taskleiste und am Monitorrand abgeschnitten.
- Mehrere Monitore: Es gelten dieselben Promille, aber jeder Monitor zeigt seinen eigenen Bildausschnitt.
- Nicht abgenommen sind das Beispiel samt Platzhaltern am Bildschirm, die Skalierungen 125 % und 150 % sowie der Grafikspeicher bei vielen großen Bildern.
- Ebenfalls nicht am Bildschirm abgenommen: die Oberfläche des Baukastens (Abschnitt „Gehäuse, Aufsätze und Widget-Größen“), die Vorschau im Vergleich zur echten Ebene und das Aussehen der Bausteine.

---

### Gestaltung mit E.L.L.A. erstellen

Im Abschnitt **Gestaltung** (nur im Desktop-Programm) kannst du dir ein Aussehen von einer Cloud-KI entwerfen lassen:

1. Klicke auf **Mit E.L.L.A. erstellen** und beschreibe die Welt (Pflichtfeld). Dazu freiwillig: Stimmung, drei Dinge, Kugel oder Hologramm-Figur, welche Bilder, weiche Fenster und ein freies Feld.
2. Vor dem Senden stehen dort Anbieter und Modell. Die Anfrage läuft über **deinen eigenen Cloud-Schlüssel**, kostet beim Anbieter Geld und kann bis zu fünf Minuten dauern. Gesendet werden nur die Vorlage und deine Angaben, kein Chatverlauf und keine Erinnerungen. Mit **Abbrechen** oder beim Verlassen der Seite endet die Anfrage; was der Anbieter bis dahin berechnet, entscheidet er.
3. Fragt die KI zurück, antworte darunter (höchstens zwei Runden). Lehnt E.L.L.A. die Datei ab, holt sie einmal selbst eine berichtigte Fassung.
4. Die neue Gestaltung steht danach in der Liste. Angewendet wird sie erst, wenn du sie anklickst. Es gibt höchstens 20 Gestaltungen; überschrieben wird nie eine.
5. Die **Bildaufträge** kopierst du mit **Kopieren** in deinen Bildgenerator und wählst die fertigen Bilder über die Knöpfe im selben Abschnitt aus. Beachte die Hinweise darunter.

Gesperrt ist das im Hausaufgaben-Modus, im Offline-Modus, beim Anbieter „Lokal (Ollama)“, ohne Schlüssel oder Zustimmung und solange der Verbrauchsdeckel erreicht ist; E.L.L.A. nennt den Grund. Ein Ausweichen auf das lokale Modell gibt es nicht. Rückfragen und Bildaufträge der KI kommen auf Deutsch, auch bei englischer Oberfläche.

**Eigene KI:** **Vorlage kopieren** legt Fragen und Regeln in die Zwischenablage, auch ohne Cloud-Schlüssel. Fülle die Angaben aus, gib den Text deiner KI, speichere den JSON-Block als `design.json` in einem neuen Ordner (**Ordner öffnen**) und klicke auf **Neu laden**.

**Stand der Erprobung.** „Mit E.L.L.A. erstellen“ ist mit OpenAI auf dem Entwicklungsrechner ausprobiert, mit Claude und Hetzner sowie im installierten Programm noch nicht.
