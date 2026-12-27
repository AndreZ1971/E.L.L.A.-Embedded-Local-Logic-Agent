# E.L.L.A. – Häufig gestellte Fragen: Desktop-Modus

Diese Datei gehört zur allgemeinen [FAQ](faq.md) und zur Anleitung `bedienungsanleitung-desktop.md`. Hier stehen nur Fragen zum Desktop-Modus (Widgets, lebender Hintergrund, eigene Gestaltungen, Baukasten). Der Desktop-Modus ist in einem frühen Stadium und ab Werk aus.

> **Tipp: Gib diese Datei E.L.L.A. als Dokument, dann hilft sie dir.** Füge sie unter **Einstellungen → Tools → Lokales RAG – Dokument-Wissen → Datei hinzufügen** hinzu. Danach beantwortet E.L.L.A. Fragen dazu direkt im Chat. Welche Dateien es gibt und wie das geht, steht in der [Bedienungsanleitung](bedienungsanleitung.md), Kapitel 2.

---

## 1. Einschalten und Grundlagen

### Was ist der Desktop-Modus?

Ab 1.8.0 kann E.L.L.A. Widgets und einen lebenden Hintergrund auf deinem Windows-Desktop zeigen und du kannst eigene Gestaltungen verwenden. Er ist in einem frühen Stadium und ab Werk aus. Einschalten: **Einstellungen → Aussehen → Desktop-Modus**. Die Widgets sind nicht per Tastatur oder Bildschirmleser bedienbar. Einzelheiten stehen in der [Anleitung zum Desktop-Modus](bedienungsanleitung-desktop.md).

### Wie schalte ich den Desktop-Modus ein?

Öffne **Einstellungen → Aussehen**, Abschnitt **Desktop-Modus**, und wähle **An**. Änderungen wirken nach wenigen Sekunden. Mit **Aus** schaltest du wieder ab.

### Welche Widgets gibt es, und wie wähle ich sie?

Unter **Widget anzeigen** klickst du jedes Widget an, das du sehen willst; ein zweiter Klick wählt es ab. Zur Wahl stehen die HUD-Felder außer **Fine-Tuning**. Ab Werk gewählt sind **Uhr & Zeit**, **System**, **Routinen** und **Directive**. Ohne ausgewähltes Widget zeigt der Desktop-Modus nichts, außer du hast den lebenden Hintergrund eingeschaltet.

### Ich sehe keine Widgets. Woran liegt das?

Prüfe der Reihe nach:

- Ohne aktive Lizenz, ohne abgeschlossene Einrichtung oder ohne Datenbank erscheinen keine Widgets, auch keine Meldung dazu.
- Ist kein Widget ausgewählt, zeigt der Desktop-Modus nichts.
- Mit `Strg+Alt+H` blendest du alle Widgets aus und wieder ein; nach einem Neustart sind sie wieder sichtbar.
- Meldet Windows Vollbild, ein Spiel oder eine Präsentation, weichen Widgets der Ebene **Immer oben** zurück.

### Was bedeuten die Ebenen?

**Auf dem Desktop** (Vorgabe) liegt hinter allen Fenstern. **Normal** verhält sich wie ein Fenster: Andere Programme können es verdecken, am oberen Griff kommt es nach vorn. **Immer oben** bleibt über den anderen Fenstern. Jede zusätzlich benutzte Ebene braucht mehr Arbeitsspeicher.

### Wie blende ich die Widgets schnell aus?

Mit `Strg+Alt+H`, oder im Menü des E.L.L.A.-Symbols im Infobereich mit **Desktop-Widgets ausblenden**. Ist das Kürzel schon belegt, sagt E.L.L.A. es dir und belegt kein anderes. Gib es frei und schalte den Desktop-Modus aus und wieder ein.

### Zeigen die Widgets private Inhalte?

Ab Werk hält E.L.L.A. private Inhalte zurück: Bei Aufgaben, E-Mails, Gedächtnis, Netzwerk und Hinweisen siehst du nur Zahlen (**Nur Anzahl**), bei Monitoren keine Programm- und Monitornamen, bei Uhr & Zeit keine Texte von Weckern und Erinnerungen, bei Musik keine Titel. Willst du die Inhalte sehen, schaltest du die Schaltfläche des Widgets mit einem Klick aus. Sichtbare Widgets sind in Bildschirmfreigaben und Screenshots zu sehen, auch in Screenshots, die E.L.L.A. selbst macht. Blende die Widgets vor einer Bildschirmfreigabe mit `Strg+Alt+H` aus.

### Wie bediene ich die Widgets?

- **Routine starten:** zwei Klicks. Der erste zeigt **Starten?**, der zweite startet. Ein Doppelklick reicht nicht. Eine laufende Routine brichst du mit einem Klick ab.
- **Musik steuern und Lautstärke ändern:** auch mit **Ohne Titel**.
- **Aufgaben abhaken und Hinweise stummschalten:** nur, wenn du bei diesen Widgets **Nur Anzahl** abgewählt hast.

### Auf welchem Monitor erscheinen die Widgets?

Auf dem Hauptmonitor. Eine Monitor-Wahl wie beim lebenden Hintergrund gibt es für Widgets nicht. Du kannst ein Widget am oberen Griff auf einen anderen Monitor ziehen. Plätze und die Orte aus dem Baukasten gelten nur auf dem Hauptmonitor. Hintergrund und Vordergrund laufen dagegen auf den Monitoren, die du dafür gewählt hast.

### Wie verschiebe ich ein Widget?

Ziehe es am Griff an seinem oberen Rand, auch auf einen anderen Monitor. Mit **Widgets an festen Plätzen andocken** (ab Werk an) rastet es in der Nähe eines festen Platzes ein. Hältst du beim Loslassen die Umschalttaste, bleibt es genau dort, wo du es ablegst. **Positionen zurücksetzen** verwirft die gemerkten Positionen nach Rückfrage; Auswahl und Ebenen bleiben.

---

## 2. Lebender Hintergrund

### Was ist der lebende Hintergrund?

Er zeigt E.L.L.A. als Kugel hinter deinen Desktop-Symbolen. Er läuft auch ohne Widgets und lässt dein Windows-Hintergrundbild unberührt. Du schaltest ihn unter **Einstellungen → Aussehen → Desktop-Modus** im Abschnitt **Lebender Hintergrund** ein. Die Kugel zeigt, ob E.L.L.A. bereit ist, zuhört, nachdenkt oder spricht.

### Warum steht der Hintergrund manchmal still?

Zeichnen kostet Strom und Rechenzeit. Deshalb ruht der Hintergrund, solange auf diesem Monitor ein Vollbild- oder maximiertes Fenster liegt, der Bildschirm gesperrt oder ausgeschaltet ist, der Rechner im Ruhezustand ist oder der Akku fast leer und kein Netz angeschlossen ist (oder der Energiesparmodus an ist). Den aktuellen Grund zeigt derselbe Abschnitt als Text.

### Kann ich eine Figur statt der Kugel zeigen?

Ja, den Holo-Avatar. Wähle im Abschnitt **Gestaltung** die Karte **Holo-Avatar** und klicke auf **Übernehmen** (beim mitgelieferten HUD legst du zuerst eine Kopie an). Er ist nur bei eingeschaltetem lebendem Hintergrund zu sehen. Ob er wählbar ist, hängt vom freien Grafikspeicher ab; das Ergebnis steht unter der Karte. Wird der Platz knapp, zeigt der Hintergrund wieder die Kugel und meldet das im Infobereich. Ein eigenes Bild wählst du mit **Eigenes Bild wählen**.

### Der Hintergrund lässt sich nicht einhängen, oder neben Lively sieht es komisch aus. Was tun?

Lässt sich der Hintergrund nicht einhängen, meldet das der Abschnitt; die Widgets laufen weiter. Gelingt das Einhängen mehrfach nicht, schalte ihn aus und wieder ein. Läuft schon ein Hintergrund-Programm wie Lively, kann die Kugel dessen Hintergrund teilweise verdecken. Wie sich beide ordnen, ist nicht geprüft; schalte im Zweifel eines der beiden aus.

---

## 3. Gestaltungen und Pakete

### Wie ändere ich das Aussehen der Kugel und der Widgets?

Öffne **Einstellungen → Aussehen → Desktop-Modus**, Abschnitt **Gestaltung**. Das mitgelieferte **HUD** lässt sich nicht ändern; klicke auf **Anpassen (legt eine Kopie an)** und ändere dann Akzentfarbe, **Lage der Kugel**, Zustandstext, flüssige Darstellung oder Darstellung. Jede Änderung läuft sofort als Vorschau auf dem Desktop und endet nach einiger Zeit von selbst. Gespeichert wird erst mit **Übernehmen**; **Änderungen verwerfen** nimmt sie zurück. **Zurück zu HUD** wählt wieder das mitgelieferte Aussehen.

### Wo liegen meine Gestaltungen?

Jede Gestaltung ist ein Ordner mit einer Datei `design.json` unter `%APPDATA%\ELLA\desktop-designs\<Name>\design.json`. In der Store-Fassung liegt der Datenordner woanders; **Ordner öffnen** im Abschnitt Gestaltung öffnet immer den richtigen. Nach einer Änderung von Hand klickst du auf **Neu laden**.

### Warum gilt das HUD statt meiner Gestaltung?

Lässt sich die gewählte Gestaltung nicht anwenden (Datei fehlt oder ist ungültig, zu groß, zu wenig Kontrast, fehlendes oder kaputtes Bild, unsicherer Ort), gilt das HUD. Der Abschnitt Gestaltung zeigt dann **Es gilt das HUD, weil die gewählte Gestaltung nicht gelten kann.** und den Grund. Tipp: Lege mit **Anpassen** eine Kopie an und bearbeite deren Datei; dann siehst du den Grund. Eine neue Datei mit Fehler in `design.json` erscheint gar nicht erst in der Liste.

### Wie gebe ich eine Gestaltung weiter?

Unter jeder eigenen Gestaltung steht **Als Paket speichern**. Das ergibt eine ZIP-Datei mit `paket.json`, `design.json` und genau den Dateien, die darin genannt sind. Gib nur Bilder weiter, die von dir stammen oder die du weitergeben darfst. Bilddateien können Angaben enthalten, zum Beispiel den Aufnahmeort; E.L.L.A. entfernt sie nicht.

### Wie lade ich ein Paket?

Mit **Paket laden**. Es entsteht immer eine neue Gestaltung, nichts wird überschrieben; angewendet wird sie erst, wenn du sie auswählst.

### „Paket laden“ schlägt fehl. Was kann ich tun?

Vor dem Schreiben wird das ganze Paket geprüft; bei einem Verstoß wird nichts angelegt. Die Meldung nennt die überschrittene Grenze, den gefundenen und den erlaubten Wert und, wenn es ein Bild betrifft, das Feld (zum Beispiel „Zierteil 3“). Sie sammelt mehrere Befunde auf einmal. Beachte:

- Zu große Bilder werden beim Laden angepasst (verkleinert und meist von PNG zu WebP umkodiert); deine Originale in der ZIP-Datei bleiben unverändert. Das kann die Schärfe mindern, prüfe das Ergebnis am Bildschirm.
- Sehr große Pakete oder sehr viele oder sehr große Bilder lehnt E.L.L.A. mit einer Meldung ab, die die Grenze nennt.
- JPEG im Paket ist nur für das Hintergrundbild erlaubt. Bei jedem anderen Bild nennt die Meldung das Format als Grund.
- Packst du selbst: ZIP-Dateien aus dem Explorer oder aus `Compress-Archive` werden angenommen, wenn du die Dateien selbst markierst. Ein gepackter ganzer Ordner wird abgelehnt, ebenso ZIP-Dateien von 7-Zip oder `tar`.
- Ein Paket aus einer neueren Version von E.L.L.A. nennt das als Grund.
- Im Hausaufgaben-Modus sind Speichern und Laden gesperrt.

### Kann ich das Aussehen auch per Zuruf ändern?

Ja, mit dem Werkzeug **Desktop-Aussehen** (`set_desktop_look`). Es ist ab Werk aus: Schalte es unter **Einstellungen → Tools → Erlaubte Tools** ein und klicke auf **Speichern**; der Desktop-Modus muss ebenfalls an sein. E.L.L.A. startet dann eine Vorschau und zeigt im Programmfenster eine Karte mit **Übernehmen** und **Zurück**; ohne Klick ändert sich nichts. Sag je Satz nur eine Bitte und lies die Karte, bevor du übernimmst. Im Hausaufgaben-Modus ist der Zuruf gesperrt.

---

## 4. Baukasten (ab 1.8.1)

### Was ist der Baukasten?

Mit dem Baukasten stellst du Gehäuse, Aufsätze, Zierteile und die Größe und Form der Widgets im Programm ein, ohne `design.json` von Hand zu schreiben. Er steht unter **Einstellungen → Aussehen → Desktop-Modus → Gestaltung**, erscheint nur bei einer eigenen Gestaltung (das mitgelieferte HUD kopierst du zuerst mit **Anpassen (legt eine Kopie an)**) und nur im Programmfenster. Jeder Schritt wird sofort geschrieben, vorher geprüft; ein **Übernehmen** gibt es dafür nicht. Einzelheiten: [Anleitung zum Desktop-Modus](bedienungsanleitung-desktop.md), Kapitel „Gestaltungs-Baukasten“.

### Wie nehme ich einen Schritt zurück?

Mit **Baukasten: Schritt zurück**. Der Verlauf gehört zu Zierteilen, Gehäusen, Aufsätzen, Widget-Größen und Bausteinen zugleich. Er liegt nur im Speicher und geht mit dem Beenden des Programms verloren. Das ist nicht dasselbe wie **Anordnung zurück** bei den Widgets.

### Wo bekomme ich eine Vorlage zum Selberbauen?

Neben **Vorlage kopieren** steht **Vorlage herunterladen**. Der Knopf ist immer da, auch ohne Cloud-Schlüssel. Er speichert eine ZIP-Datei mit Erklärungen, einer Maßtabelle, einem Text für ein KI-Programm deiner Wahl, einem Beispiel für `design.json` und Platzhalter-Bildern zum Ausmessen. Sie ist kein Paket und lässt sich nicht mit **Paket laden** öffnen. Im Hausaufgaben-Modus ist der Knopf gesperrt.

### Wie mache ich ein Widget rund?

Im Abschnitt **Widget-Größen und Gehäuse** hat jedes Widget eine Karte. Stelle dort den Schalter **Form** auf **Rund** und wähle bei **Größe (Durchmesser)** die Größe. Ein rundes Widget ist ein Kreis; das Gehäusebild wird als ganzes Bild darauf gelegt. Am besten passt ein Ring: Mit **Ring hinzufügen** direkt in der Karte wählst du **Eisen**, **Messing** oder **Glas**. Gut geeignet sind Widgets mit wenig Text, zum Beispiel Uhr und System; Widgets mit viel Text sind rund nur eingeschränkt lesbar.

### Wie ändere ich Position und Größe der Widgets?

Auf den Karten stellst du Gehäuse, Form, Größe, Inhalt und Position ein. Im Abschnitt **Zierteile anordnen** zeigt die Vorschau auch die eingeschalteten Widgets als kleine Gehäuse; ziehe sie an ihren Platz im Bild oder verschiebe sie mit den Pfeiltasten. Widgets ohne freien Ort stehen in der „festen Spalte“. **Auf festen Platz zurück** nimmt den freien Ort wieder weg.

### Gelten die Orte sofort am Desktop?

Ja. Die Orte einer Gestaltung gelten am Desktop, ohne dass du **Anordnung übernehmen** klickst: beim Wählen der Gestaltung und bei jeder Änderung eines Orts im Baukasten, jeweils auf dem Hauptmonitor. Ein Widget, das du am Desktop selbst verschoben hast, bleibt dort, bis du die Gestaltung neu wählst oder Ort, Größe oder Form genau dieses Widgets im Baukasten änderst. Ist am Desktop kein Platz frei oder liegt das Widget auf einem anderen Monitor, bleibt die Änderung gespeichert, und eine Meldung sagt, dass sie am Desktop nicht übernommen wurde. Am Desktop gezogene Plätze schreibt E.L.L.A. nicht in die Gestaltung zurück.

### Warum sind die Knöpfe im Baukasten gesperrt?

Der Baukasten ist gesperrt im Hausaufgaben-Modus, bei ungespeicherten Änderungen im Abschnitt Gestaltung (erst **Übernehmen** oder **Änderungen verwerfen**), solange ein anderer Vorgang läuft und beim mitgelieferten HUD (erst eine Kopie anlegen). Der Grund steht im Abschnitt; die Anzeige bleibt lesbar.

### Meine Gestaltung wird in Version 1.8.0 abgelehnt. Warum?

Sobald eine Gestaltung Felder des Baukastens nutzt, schreibt E.L.L.A. das Paket in einer neueren Paketversion. Version 1.8.0 liest nur die älteste Paketversion und lehnt neuere als „aus einer neueren Version“ ab; eine lose `design.json` mit neuen Feldern lehnt sie als unbekanntes Feld ab. Dann gilt dort das HUD. Pakete aus 1.8.0 laden weiterhin.

---

## 5. Wenn etwas nicht klappt

### Auf dem Desktop steht „Keine Verbindung zu E.L.L.A.“.

E.L.L.A. antwortet im Hintergrund gerade nicht. Fallen die Widgets mehrfach aus, bleiben sie zu; schalte den Desktop-Modus dann aus und wieder ein.

### Kann ich die Widgets mit Tastatur oder Bildschirmleser bedienen?

Nein. Die Widgets auf dem Desktop lassen sich nicht mit Tastatur oder Bildschirmleser bedienen.

### Was gilt im Hausaufgaben-Modus?

Private Inhalte bleiben zurückgehalten und lassen sich nicht freigeben. Speichern und Laden von Paketen, die Umbenennung, der Zuruf und der Baukasten sind gesperrt. Alles andere im Desktop-Modus lässt sich weiter einstellen. Die Widgets werden ohne Bewegung dargestellt, ebenso im Blind-Modus und mit der Windows-Einstellung „Bewegung reduzieren“.

### Was macht der Notschalter mit dem Desktop-Modus?

Der Notschalter (nur außerhalb des Hausaufgaben-Modus) schaltet den Desktop-Modus aus und setzt seine Einstellungen zurück. Gespeicherte Positionen bleiben.

### Wie sicher ist der Desktop-Modus für Bildschirmfreigaben?

Eine Bildschirmfreigabe ohne Vollbild erkennt E.L.L.A. nicht. Blende die Widgets vorher mit `Strg+Alt+H` aus. Verlässlich zeigt der rote Punkt am Symbol im Infobereich, ob das Mikrofon offen ist; das Zeichen auf dem Desktop kann von anderen Fenstern oder einem Vollbild verdeckt werden.

---

_Weitere Dokumentation: [FAQ](faq.md) – [FAQ Plugins](faq-plugins.md) – [Anleitung Desktop-Modus](bedienungsanleitung-desktop.md) – [Bedienungsanleitung](bedienungsanleitung.md)_
