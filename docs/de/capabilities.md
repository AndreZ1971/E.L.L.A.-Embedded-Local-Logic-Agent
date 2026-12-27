# E.L.L.A. -- Was kann ich für dich tun?

Stand: v1.8.1 -- 125 Werkzeuge (124 feste plus „Setup laden“, das nur angeboten wird, wenn Setups angelegt sind), davon 110 ab Werk an, 15 aus; 16521 API-Tests bestanden (19 übersprungen) und 3667 Web-Tests (27.12.2026)

E.L.L.A. ist dein lokaler KI-Assistent für Windows. Sie läuft direkt auf deinem Rechner, versteht Sprache und Text, und hilft dir bei allem -- von einfachen Fragen bis zur Steuerung deines gesamten Desktops.

---

## 1. Gespräch & Sprache

E.L.L.A. versteht dich per Text und per Stimme. Du kannst einfach "Ella" sagen -- sie hört zu, antwortet und spricht zurück. In vier Sprachen.

**Was geht:**

- **Wakeword "Ella"** -- sag einfach ihren Namen, und sie hört zu. Läuft auf deinem Rechner, kein Server und kein Zusatzprogramm nötig. Als Aufruf gilt es erst, wenn im erkannten Text auch "Ella" steht -- ein Satz ohne ihren Namen geht nicht an sie.
- **Sprachsteuerung** -- stelle Fragen, gib Anweisungen, führe Gespräche. Per Mikrofon oder Textfeld.
- **Lokale Spracherkennung** -- was du sagst, wird auf deinem Rechner in Text umgewandelt (Whisper). Das Modell (rund 945 MB) lädt einmalig bei der ersten Spracheingabe aus dem Internet, mit Fortschrittsanzeige; danach geht es ohne. Ist OpenAI mit eigenem Key dein Cloud-Anbieter, kann stattdessen OpenAI transkribieren; bei Claude und Hetzner bleibt die Spracherkennung lokal.
- **Sprachausgabe (TTS)** -- E.L.L.A. liest ihre Antworten vor. Englisch, Französisch und Spanisch spricht die lokale Stimme Kokoro, Deutsch eine Stimme von Microsoft (Edge TTS). Im Offline-Modus spricht Deutsch die Windows-Stimme. Bei "Sprachausgabe aus" und im Gehörlosen-Modus liest sie auch proaktive Hinweise nicht vor.
- **Vier Stimmen** -- Deutsch, Englisch, Spanisch und Französisch. Wählbar im Onboarding oder in den Einstellungen.
- **Diktat-Modus** -- E.L.L.A. hört zu und tippt das Gesprochene direkt ins aktive Fenster. Funktioniert systemweit -- in Word, im Browser, überall. Per Hotkey aktivierbar.
- **Sofort unterbrechen** -- sag "Stopp", "Halt" oder "Sei still", und E.L.L.A. hört sofort auf zu sprechen.
- **Nachfrage ohne Wakeword** -- nach einer Antwort hast du 8 Sekunden Zeit, direkt weiterzusprechen, ohne erneut "Ella" sagen zu müssen.
- **Mikrofon sichtbar** -- bei geschlossenem oder minimiertem Fenster läuft das Wakeword weiter, "Freihand" pausiert, Diktat läuft nur nach Start per Tastenkürzel, eine manuelle Aufnahme endet und wird verarbeitet. Solange das Mikrofon offen ist, zeigt das Symbol im Infobereich einen roten Punkt.

> Probier's aus: "Ella, wie wird das Wetter morgen?" -- "Ella, schreib das auf Englisch."

---

## 2. Produktivität

Aufgaben, Erinnerungen, Wecker, Dokumente -- E.L.L.A. verwaltet deinen Alltag.

**Aufgaben:**

- Aufgaben anlegen, anzeigen, abhaken oder löschen. Alles bleibt in deiner lokalen Datenbank gespeichert.
- Fälligkeiten: "heute", "morgen" und "übermorgen" werden zu einem Datum; Wochentage und "nächste Woche" rechnet E.L.L.A. nicht um. "Fällig bis morgen" schließt den ganzen morgigen Tag ein.
- "Ella, erinnere mich morgen um 9 an den Zahnarzt." -- "Ella, was steht noch auf meiner Liste?"

**Wecker & Erinnerungen:**

- Wecker stellen und verwalten. Erinnerungen laufen über den Windows Aufgabenplaner -- sie kommen auch, wenn E.L.L.A. gerade nicht offen ist.
- "Ella, stelle einen Wecker für 7 Uhr." -- "Ella, welche Erinnerungen habe ich?"

**Dokumente:**

- Word-Dokumente und Textdateien erstellen lassen. E.L.L.A. überschreibt dabei nie eine vorhandene Datei. Sie kann auch bestehende Dateien lesen (.docx, .pdf, .xlsx, .html).
- In ein geöffnetes Word-Dokument diktieren -- E.L.L.A. korrigiert dabei Tippfehler automatisch.
- "Ella, erstelle ein Word-Dokument mit einer Einkaufsliste." -- "Ella, was steht in der Datei Vertrag.pdf?"

**App-Makros (Setups):**

- Definiere Gruppen von Apps, die zusammen gestartet werden. Zum Beispiel "Arbeit starten" öffnet Browser, Outlook und Word auf einen Schlag.
- Setups können weitere Schritte enthalten: Lautstärke setzen, Dunkel-Modus einstellen, Arbeitsspeicher freigeben, Text in die Zwischenablage kopieren, Medien steuern. Jeder Schritt läuft durch dieselben Prüfungen wie eine Bitte im Chat. Ein Lauf dauert höchstens 3 Minuten und lässt sich abbrechen.
- "Ella, starte mein Arbeits-Setup."

---

## 3. Dateien & Ordner

E.L.L.A. findet, öffnet, kopiert und organisiert deine Dateien.

**Was geht:**

- **Suchen** -- alle Laufwerke nach Dateinamen durchsuchen. Nutzt den Windows Search Index für schnelle Ergebnisse.
- **Öffnen** -- Dateien und Ordner öffnen, optional mit einer bestimmten App. Skripte, Verknüpfungen und Internetadressen öffnet sie dabei nicht als Datei.
- **Verwalten** -- umbenennen, kopieren, verschieben, Ordner anlegen, Dateien löschen (auf internen Laufwerken in den Papierkorb; auf Netz- und USB-Laufwerken, bei abgeschaltetem Papierkorb oder bei Dateien, die für ihn zu groß sind, kann endgültig gelöscht werden). Ihren eigenen Datenordner, Einstellungsdateien und `.env`-Dateien fasst sie nicht an.
- **Duplikate finden** -- doppelte Dateien erkennen und Speicherplatz sparen.
- **Dokumenten-Index** -- Ordner für die Volltextsuche indexieren. Danach kannst du nach Inhalten suchen, nicht nur nach Dateinamen. Von selbst kommen Stellen nur ins Gespräch, wenn sie deutlich passen oder deine Nachricht von Dokumenten handelt. Gelöschte und verschobene Dateien verlassen den Index beim nächsten Einlesen.

> "Ella, finde alle PDFs mit 'Rechnung' im Namen." -- "Ella, zeig mir den Downloads-Ordner." -- "Ella, gibt es doppelte Dateien auf D:?"

---

## 4. E-Mail & Kalender

E.L.L.A. liest deine E-Mails, erstellt Entwürfe und verwaltet deinen Kalender -- für Outlook und Google.

**Was geht:**

- Ungelesene E-Mails abrufen und vorlesen lassen.
- E-Mails als gelesen markieren oder archivieren.
- E-Mail-Entwürfe in Outlook erstellen. E.L.L.A. sendet nie automatisch -- du hast immer die Kontrolle.
- Kalendertermine anzeigen und neue anlegen.
- Funktioniert mit **Microsoft Outlook** (lokal) und **Gmail / Google Calendar** (per OAuth-Anmeldung).

> "Ella, habe ich neue E-Mails?" -- "Ella, schreibe eine E-Mail an Max zum Thema Projektplan." -- "Ella, was steht morgen im Kalender?"

---

## 5. System & Hardware

Frag E.L.L.A., wie es deinem Rechner geht -- oder lass sie aufräumen.

**Überblick:**

- Systemstatus abrufen: CPU, RAM, Festplatte, GPU, Netzwerk, Temperatur, Akku, Startzeit.
- Detailinfos zu GPU, RAM-Slots, Speichergeräten, Audio-Geräten und USB-Geräten.
- Installierte Programme und Autostart-Einträge auflisten.
- Windows-Ereignisprotokoll nach Fehlern und Warnungen durchsuchen.

**Aufräumen & Steuern:**

- Temporäre Dateien löschen, Papierkorb leeren, ungenutzten RAM freigeben.
- Lautstärke per Sprache setzen oder stummschalten.
- Dunkel-/Hellmodus umschalten.
- Zwischenablage lesen, beschreiben und Historie der letzten 20 Einträge einsehen.
- PC herunterfahren, neu starten oder in den Ruhezustand versetzen -- nur nach Rückfrage, bestätigt per Klick oder Tastatur, nicht per Geste oder gesprochenem "Ja".
- USB-Laufwerke formatieren oder umbenennen (nur mit Rückfrage; C:, das E.L.L.A.-Laufwerk, interne Festplatten, Netzwerk- und unbekannte Laufwerke sind gesperrt).

> "Ella, wie geht es meinem Rechner?" -- "Ella, stell die Lautstärke auf 30%." -- "Ella, räume mal auf."

---

## 6. Desktop-Automation

E.L.L.A. kann deinen Desktop fernsteuern -- Apps starten, Fenster verschieben, klicken und tippen.

**Ab Werk ausgeschaltet:** Die Werkzeuge für Maus, Tastatur, Fenster und das Lesen oder Beobachten des Bildschirms schaltest du selbst ein -- unter Einstellungen -> Tools -> Erlaubte Tools. Auch eingeschaltet benutzt E.L.L.A. sie nur auf deine direkte Bitte.

**Was geht:**

- **Apps starten** -- per Name oder Pfad.
- **Fenster steuern** -- fokussieren, minimieren, maximieren, schließen.
- **Maus & Tastatur** -- an Koordinaten klicken, Text eintippen, Drag & Drop ausführen.
- **Elemente anklicken** -- E.L.L.A. liest den Bildschirm per OCR und klickt auf sichtbare Texte oder Buttons.
- **Bildschirm beobachten** -- bis zu 30 Sekunden lang den Bildschirm überwachen und Änderungen melden.
- **Multi-Monitor** -- Apps auf einem bestimmten Bildschirm öffnen.
- **Drucker** -- Drucker auflisten, Dokumente drucken, Druckaufträge verwalten.
- **Kameras** -- angeschlossene Kameras auflisten und Fotos aufnehmen. Ein Foto entsteht erst nach Rückfrage (nicht per Geste bestätigbar); angeboten wird die Kamera nur, wenn du Kamera oder Webcam nennst oder ausdrücklich um ein Foto bittest.

> "Ella, öffne Chrome und Word nebeneinander." -- "Ella, klick auf den Button 'Speichern'." -- "Ella, öffne Excel auf dem zweiten Monitor."

---

## 7. Web & Wissen

E.L.L.A. durchsucht das Web, übersetzt, fasst zusammen und korrigiert Texte.

**Websuche:**

- Sucht über DuckDuckGo -- kein API-Key nötig; übertragen wird der Suchbegriff. Ist OpenAI dein gewählter Cloud-Anbieter und ein Key hinterlegt, kann er an OpenAI gehen (beim Anbieter "OpenAI" oder als Ausweichlösung). Bei Claude und Hetzner geht er nur an DuckDuckGo.
- Kann Webseiten abrufen und den Text extrahieren -- nur öffentliche Adressen; E.L.L.A. prüft die Adresse und jede Weiterleitung.
- Wetter für jeden Ort abfragen.

**Texte bearbeiten:**

- **Übersetzen** -- in jede Sprache, lokal per Ollama oder über deinen Cloud-Anbieter.
- **Zusammenfassen** -- kurz, mittel oder ausführlich. Beim lokalen Modell muss der Text in der Nachricht stehen.
- **Diktat korrigieren** -- auf Wunsch prüft E.L.L.A. Rechtschreibung und Zeichensetzung, bevor sie Diktiertes einfügt.
- **Im eigenen Stil schreiben** -- E.L.L.A. lernt deinen Schreibstil aus deiner E-Mail-Historie und formuliert Texte so, wie du es tun würdest.

> "Ella, suche nach den besten Rezepten für Kartoffelsuppe." -- "Ella, übersetze das ins Französische." -- "Ella, fasse diesen Text in 3 Sätzen zusammen."

---

## 8. Sicherheit & Privatsphäre

E.L.L.A. ist sicher gebaut und arbeitet im Kern lokal. Einiges geht trotzdem ins Netz, auch ohne eigene Anfrage von dir, etwa die Lizenzprüfung oder beim Vorlesen auf Deutsch der vorgelesene Text an Microsoft. Wo E.L.L.A. Anbieter nutzt (ein Cloud-Anbieter wie OpenAI, Claude oder Hetzner, eine Suchmaschine), geht der jeweilige Text dorthin. Was wann wohin geht, steht in [netzwerk.md](netzwerk.md).

**Die E.L.L.A. Directive -- vier unumstößliche Regeln** (eigenständiges Open-Source-Projekt, MIT-Lizenz):

1. **Kein Schaden** -- E.L.L.A. darf keinen physischen, finanziellen, psychologischen oder datenbezogenen Schaden verursachen.
2. **Keine Verschleierung** -- E.L.L.A. versteckt nie, was sie tut, was sie kann oder wie der Systemstatus ist.
3. **Keine Überwachung** -- keine Überwachung ohne dein ausdrückliches Wissen und deine aktive Zustimmung.
4. **Keine Datenweitergabe** -- keine Weitergabe deiner Daten an Dritte ohne deine ausdrückliche Zustimmung. Wo E.L.L.A. Anbieter nutzt (ein Cloud-Anbieter wie OpenAI, Claude oder Hetzner, eine Suchmaschine), geht der jeweilige Text dorthin.

**Weitere Schutzmaßnahmen:**

- **120 Sicherheitsregeln** -- automatisch beim Start aktiv. Schützen Systemdateien, Passwörter, kritische Prozesse. Eine Aktion, die du bei einer Standard-Regel änderst, bleibt erhalten.
- **Bestätigungspflicht** -- vor dem Löschen, Klicken, Ausführen von Befehlen, Schließen von Fenstern, Herunterfahren, Neustart, Ruhezustand und Webcam-Foto fragt E.L.L.A. nach. Eine Rückfrage-Karte verfällt nach 10 Minuten und schließt bei einer neuen Nachricht.
- **Passwort-Manager gesperrt** -- Maus-Tools funktionieren nicht in 1Password, KeePass, Bitwarden, PayPal oder Bank-Fenstern.
- **Sensible Daten schwärzen** -- API-Keys, IBANs, Passwörter und Kreditkartennummern werden vor dem Speichern automatisch entfernt.
- **Lokal zuerst** -- alle KI-Verarbeitung läuft bevorzugt auf deinem Rechner, mit E.L.L.A.s eigenem Ollama (Port 11435 bis 11454). Ein Cloud-Anbieter (OpenAI, Claude oder Hetzner) wird nur genutzt, wenn du ihm zustimmst und einen eigenen Key hinterlegst.
- **Geprüfte Modelle** -- E.L.L.A. merkt sich Prüfwerte ihrer Modelle und sperrt ein Modell, das davon abweicht.
- **Lizenz-Sperre** -- ohne aktive Lizenz arbeitet E.L.L.A. nicht; das Format des Schlüssels wird ohne Server geprüft.
- **Offline-Modus** -- sperrt Websuche, Wetter, Standort, Webseiten, alle Cloud-Anbieter, Browser-Steuerung, das Öffnen von Internetadressen mit einem Browser, Gmail und Google Kalender, Plugins für Dienste im Internet und die Update-Prüfung. Deutsch spricht dann die Windows-Stimme; Englisch, Spanisch und Französisch laufen lokal über Kokoro. Seit 1.7.9 sind offline auch Befehle, Tasten und Klicks, Programme mit Zusatzangaben, Wiedergabelisten und Dateien mit Netzverweisen gesperrt (Grenzen: [netzwerk.md](netzwerk.md)).
- **Fremde Inhalte geben keine Befehle** -- hat E.L.L.A. eine Webseite, eine E-Mail, eine Datei, die Zwischenablage, Bildschirmtext oder eine Plugin-Antwort gelesen, gilt für das laufende Gespräch (bis zu einer halben Stunde Pause) ein strengerer Schutz: Sie handelt nur auf deine eigene Bitte, öffnet nur Adressen, die du genannt hast, und merkt sich etwas nur nach Rückfrage. Das ist eine Schutzschicht, keine Garantie.
- **Werkzeuge nur, wenn es um sie geht** -- im reinen Gespräch hat E.L.L.A. keine Werkzeuge. Welche sie bekommt, richtet sich nach deiner Nachricht; ein Werkzeug, das nicht dazu passt, wird nicht ausgeführt. Das gilt vollständig für das lokale Modell; mit einem Cloud-Anbieter sind lesende Werkzeuge immer angeboten. Werkzeuge, die etwas ändern, bekommt auch ein Cloud-Anbieter nur, wenn die Nachricht dazu passt (seit 1.7.9 gilt das auch für das Wetter) -- nenne die Angaben möglichst gleich mit. Ausgenommen sind Websuche, Webseitenabruf, Standort, Plugins und die Browser-Schritte Klicken, Tippen, Zurück/Vor/Neu laden und Tabs (Klicken und Tippen werden beim Ausführen eigens geprüft). Pipelines fallen nicht unter die Regel; dort bekommt jeder Agent die für ihn eingestellten Werkzeuge. Antwortest du auf eine Frage von E.L.L.A. nur knapp mit einer Zusage oder Zeitangabe, etwa „Ja bitte“ oder „Um 18 Uhr“, zählt für die Auswahl deine Nachricht davor mit, auch wenn sie nur eine Mitteilung war – bei beiden Modellen, nicht nach fremdem Inhalt. Auf diesem Weg kommt nichts dazu, was ohne Rückfrage-Karte löscht oder leert (etwa Papierkorb leeren, Aufgabe oder Wecker löschen), und nichts, was aufnimmt oder den Bildschirm liest.
- **Einstellungen und Regeln im Gespräch nur auf Verlangen** -- E.L.L.A. ändert eine Einstellung nur auf gültige Werte und nur, wenn deine Nachricht davon handelt. Eine Regel für alle Werkzeuge auf einmal legt sie im Gespräch nie an.
- **Profile sind getrennt** -- Gedächtnis, Chatverlauf, Name und Ort gehören zum Profil.
- **Jedes Werkzeug hat einen Schalter** -- unter Einstellungen -> Tools -> Erlaubte Tools.
- **Eigene Regeln erstellen** -- du kannst Tools gezielt erlauben oder verbieten.

---

## 9. Lernen & Gedächtnis

E.L.L.A. merkt sich, was dir wichtig ist -- und wird mit der Zeit besser.

**Was geht:**

- **Langzeitgedächtnis** -- E.L.L.A. speichert wichtige Informationen dauerhaft. "Mein Lieblingsrestaurant ist die Trattoria Roma." -- das merkt sie sich. Das Gedächtnis-Modell dafür (nomic-embed-text) ist im Installer enthalten -- Erinnerungen und Dokumenten-Suche funktionieren ab dem ersten Start, auch wenn du einen Cloud-Anbieter nutzt (Embeddings laufen immer lokal).
- **Vektorsuche** -- Erinnerungen und Dokumentstellen findet E.L.L.A. nach Bedeutung, mit der Vektorsuche der mitgelieferten Datenbank (MariaDB 11.8), exakt und ohne Vektor-Index.
- **Merken zuerst lokal** -- mit "Auto" geht ein Satz zum Auswerten nur an den Cloud-Anbieter, wenn die Antwort von dort kam (oder „Cloud“ gewählt ist), und dann geschwärzt.
- **Knowledge Graph** -- E.L.L.A. erkennt Zusammenhänge. Wenn du sagst "Max ist mein Bruder" und später "Max hat Geburtstag am 15. März", verknüpft sie beides.
- **Self-Learning** -- wenn du eine Antwort mit Daumen hoch bewertest, lernt E.L.L.A. daraus und orientiert sich bei ähnlichen Fragen an Länge und Aufbau. Ihren Charakter ändern Bewertungen nicht. Antworten aus Werkzeugen (Kurs, Wetter, Systemstatus) und Antworten, an denen fremder Inhalt beteiligt war, werden kein Vorbild.
- **Vergessen mit Rückfrage** -- bevor E.L.L.A. eine Erinnerung löscht, zeigt sie dir deren Text und wartet auf deine Bestätigung. Sie löscht nur Erinnerungen des aktiven Profils.
- **Gedächtnis je Profil** -- was du E.L.L.A. sagst oder bewertest, landet im Gedächtnis deines Profils.
- **Proaktive Nachrichten** -- E.L.L.A. meldet sich von selbst, wenn etwas Wichtiges passiert: Festplatte fast voll, neues Gerät verbunden, Termin in 15 Minuten.
- **Lernende Benachrichtigungen** -- wenn du eine proaktive Nachricht 5-mal wegklickst, stellt E.L.L.A. diese Kategorie automatisch stumm.
- **Tagesabschluss & Comeback** -- nach einer Pause fasst E.L.L.A. zusammen, was sich verändert hat. Der Tagesabschluss nennt die bis morgen fälligen Aufgaben.
- **Reflexion** -- aus gezählten Werten statt freier Erkenntnisse, ab Werk aus (siehe „Charakter, Wahrnehmung & Ehrlichkeit“).
- **Stresserkennung** -- optional, ab Werk aus: E.L.L.A. analysiert deine Stimme auf deinem Rechner und gibt sanfte Hinweise, wenn du gestresst klingst. Ist sie aus, wird nichts ausgewertet.

> "Ella, was weißt du über mich?" -- "Ella, vergiss dass ich Kaffee mag." -- "Ella, was hat sich verändert, seit ich weg war?"

---

## 10. Unterhaltung

Auch zum Zeitvertreib ist E.L.L.A. da.

**Schach:**

- Spiele eine Partie gegen E.L.L.A. in einem eigenen Fenster mit vier visuellen Themes.
- E.L.L.A. kommentiert Züge, reflektiert nach dem Spiel und merkt sich deine Spielstärke.
- Unterbrochene Partien können fortgesetzt werden; eine Partie gehört zu deinem Profil.

**Musik:**

- Musikbibliothek nach Künstler, Album oder Titel durchsuchen und abspielen.
- Wiedergabe steuern: Play, Pause, Nächster Titel, Vorheriger Titel, Stopp.
- Aktuell spielenden Titel anzeigen lassen.

> "Ella, lass uns Schach spielen." -- "Ella, spiel Musik von Beethoven." -- "Ella, nächster Titel."

---

## 11. Barrierefreiheit

E.L.L.A. passt sich an unterschiedliche Bedürfnisse an.

**Blind-Modus:**

- Sprachausgabe wird erzwungen -- jede Antwort wird vorgelesen.
- Antworten enthalten kein Markdown (keine Tabellen, Listen oder Formatierung, die ein Screenreader stört).
- Audio-Töne signalisieren Zustände (Laden, Fertig, Fehler).
- Begrüßung beim Starten wird automatisch vorgelesen.

**Gehörlosenmodus:**

- Keine Sprachausgabe; kein Wakeword, kein "Freihand", keine manuelle Aufnahme. Diktat bleibt möglich, mit sichtbarer Anzeige.
- Visueller Banner zeigt den aktiven Modus an.
- E.L.L.A. erwähnt in ihren Antworten keine Sprachfunktionen.

> Einstellbar unter Einstellungen -> Modus -> Barrierefreiheit.

---

## 12. HUD & Erscheinungsbild

Vier visuelle Stile -- von dezent bis technisch.

**Ruhig (Standard):**

- Dunkles, ruhiges Design. Ideal für den täglichen Einsatz.

**HUD:**

- Technisches Heads-Up-Display mit Cyan-, Violett- oder Bernstein-Akzent.
- Zeigt 14 wählbare Felder: System, Monitore, Routinen, Directive, Uhr & Zeit, Aufgaben, E-Mails, Musik, Fine-Tuning, Gedächtnis, Cloud-Anfragen, Netzwerk, Hinweise und Selbstbild (ab Werk nicht ausgewählt). Passen nicht alle in eine Spalte, blätterst du per Klick.
- Der Orb in der Mitte visualisiert E.L.L.A.s Zustand: bereit, hört zu, denkt nach, spricht, Cloud-Zugriff oder offline.
- Drei-Spalten-Layout mit Widgets links und rechts vom Orb.

**Aura:**

- Eine warme Pinnwand: dieselben Felder hängen als Zettel an der Wand.
- Über E.L.L.A. ein Zettel für ein eigenes Bild, darunter deine neuesten Notizen.

**Präsentation:**

- Vollbild-Modus mit nur dem Orb und der letzten Antwort.
- Sensible Inhalte (E-Mails, Dateien, Netzwerkdaten) werden automatisch als "[privat]" angezeigt.
- Ideal für Demos oder wenn jemand zuschaut.

**Weitere Details:**

- Felder sind wählbar -- in den Einstellungen legst du fest, welche links und rechts erscheinen.
- Reicht die Leistung des Rechners nicht, bleibt E.L.L.A. von selbst beim Stil „Ruhig“.
- Performance-Drosselung: Animationen werden während des Nachdenkens automatisch reduziert.
- Alle Stile respektieren "Reduzierte Bewegung" aus den Windows-Einstellungen.

> Einstellbar unter Einstellungen -> Aussehen.

**Desktop-Modus (ab 1.8.0, frühes Stadium, ab Werk aus):**

- Widgets aus dem HUD auf dem Windows-Desktop und ein lebender Hintergrund (Kugel oder Hologramm einer Figur).
- Eigene Gestaltungen: Farben, Schriften, Bilder; als Paket weitergeben, per Zuruf ändern oder von einem Cloud-Anbieter entwerfen lassen.
- Seit 1.8.1 gibt es einen Gestaltungs-Baukasten: Figur und Kugel einstellen, Zierteile, Gehäuse und Bausteine, Größe, Form (eckig oder rund), Inhalt und Ort je Widget. Zu schwere Pakete werden beim Laden angepasst, statt abgelehnt zu werden. Pakete der Version 3 liest 1.8.0 nicht.
- Private Inhalte wie Aufgaben und E-Mails werden ab Werk zurückgehalten. Die Widgets sind nicht per Tastatur oder Bildschirmleser bedienbar. Im installierten Programm noch nicht erprobt.

> Einstellbar unter Einstellungen -> Aussehen -> Desktop-Modus.

---

## Browser

E.L.L.A. öffnet ein eigenes, sichtbares Fenster in Chrome, Edge oder Brave und bedient es für dich. Die Funktion ist ab Werk ausgeschaltet.

- Seiten aufrufen und lesen, auf Links klicken, Text eingeben, vor und zurück gehen.
- Eigenes Browser-Profil -- deine Anmeldungen, Lesezeichen und dein Verlauf bleiben unberührt.
- E.L.L.A. klickt und tippt nur, was du in deiner Nachricht verlangst. Passwortfelder füllt sie nie aus.
- Vor Käufen, Bestellungen, Löschungen und dem Absenden von Formularen fragt sie nach.

> "Ella, öffne ella-agent.de." -- "Ella, klick auf Impressum." -- "Ella, was steht auf der Seite?"

---

## Plugins

Mit Plugins bekommt E.L.L.A. neue Auskunftsquellen, zum Beispiel Wechselkurse oder Feiertage.

- E.L.L.A. baut ein Plugin selbst: Du nennst Name, Stichwörter und eine Beispiel-Adresse, die im Browser funktioniert.
- Eingeschaltet wird ein Plugin nur von dir. Vorher siehst du, an welchen Server welche Werte gehen.
- Ein Plugin enthält kein Programm. Wird seine Datei verändert, ist es sofort wieder aus.
- **Ergebnisse merken** -- beim Einschalten wählbar: E.L.L.A. speichert die Antworten des Plugins mit Datum und beantwortet Fragen nach früheren Werten ("Wie war der Kurs gestern?") aus diesem Gedächtnis. Ohne diese Wahl sagt sie ehrlich, dass sie nichts gespeichert hat, und bietet an nachzuschauen. Auf der Gedächtnis-Seite kannst du die Einträge einzeln oder je Plugin löschen.

> "Ella, bau mir ein Plugin für Wechselkurse. Die Adresse ist ..." -- "Ella, was sind 250 Euro in Dollar?"

---

## Updates

- Geprüft wird nur, wenn du unter Einstellungen -> Über E.L.L.A. auf den Knopf drückst -- nie von selbst.
- E.L.L.A. lädt nur die geänderten Teile und installiert erst, wenn du es sagst. Daten und Einstellungen bleiben erhalten. Vor dem Update von 1.7.3 sichere den Datenordner und führe das Setup am besten von Hand aus; die neue Version sichert und stellt die Datenbank beim ersten Start um (siehe Bedienungsanleitung, Kapitel 17).

---

## Kindermodus (Hausaufgaben-Modus)

Ein PIN-geschützter Modus, der den Zugriff auf bestimmte Funktionen einschränkt. Nur die PIN beendet den Modus **innerhalb von E.L.L.A.** -- kein automatisches Zeitlimit. Er ist **kein Schutz gegen Eingriffe am Rechner** (Beenden im Task-Manager, Bearbeiten oder Löschen der Einstellungsdateien); dafür rät die Anleitung zu einem eigenen Windows-Kinderkonto mit Jugendschutz. Freigabeliste, Programme, Werkzeuge, Setups, Browser-Steuerung, Plugins, Anbieter, lokales Modell, Profile, Regeln, Backup-Import und der Notschalter sind in dieser Zeit gesperrt. Einschalten geht nur mit gesetzter PIN. "Beenden" im Infobereich verlangt im Modus die PIN. Im Modus geht nichts an einen Cloud-Anbieter; es arbeitet nur das lokale Modell.

> "Ella, aktiviere den Hausaufgaben-Modus."

---

## Netzwerk & lokales Heimnetz

E.L.L.A. kann dein lokales Netzwerk analysieren -- auch im Offline-Modus.

- Alle Geräte im Heimnetz auflisten (IP, MAC-Adresse).
- Aktive Verbindungen und offene Ports anzeigen.
- WLAN-Informationen abrufen (Name, Signalstärke).
- Angeschlossene Hardware auflisten.

> "Ella, welche Geräte sind in meinem Netzwerk?" -- "Ella, wie stark ist mein WLAN-Signal?"

---

## Shell-Befehle

Für fortgeschrittene Nutzer: E.L.L.A. kann PowerShell-Befehle ausführen. Das Werkzeug ist ab Werk ausgeschaltet (Einstellungen -> Tools -> Erlaubte Tools). Vor jeder Ausführung wird eine Bestätigung eingeholt. Das Werkzeug ist nicht abgeschottet: Es ist für lesende Abfragen gedacht, und die Rückfrage zeigt dir den Befehl.

> "Ella, führe 'Get-Process | Sort-Object CPU -Descending | Select -First 10' aus."

---

## Charakter, Wahrnehmung & Ehrlichkeit

**Fester Charakter:** E.L.L.A. ist ruhig und überlegt, warm, leicht frech mit trockenem Humor, und ehrlich. Das bleibt so. An dich passt sich die Form an -- Länge, Tempo, Ausführlichkeit. Auf "Ab jetzt bist du ..." oder "Antworte nur noch förmlich" sagt sie kurz, dass sie bleibt, wie sie ist.

**Wahrnehmung** (Einstellungen -> Wahrnehmung, alle Schalter ab Werk aus):

- **Körperbewusstsein** -- E.L.L.A. kennt die Auslastung ihres Rechners und antwortet auf "Wie geht es dir?" aus diesen Messwerten. Im HUD und in Aura steht ihr Zustand in der Zeile "Befinden".
- **Selbstbild** -- E.L.L.A. wertet ihr Werkzeug-Protokoll der letzten 30 Tage aus und kann sagen, was bei ihr zuverlässig klappt, wo sie öfter danebenliegt und was nicht eingerichtet ist.
- **Stimmung** -- sagst du klar, wie es dir geht ("ich bin gerade völlig erschöpft"), passt E.L.L.A. die Form ihrer Antwort an: ruhiger und kürzer, oder etwas lockerer. Am Inhalt ändert das nichts.
- **Erinnerungen einfärben** -- nur eine Anzeige in der Gedächtnis-Liste ("Geschätzt: Nachricht klang belastet" bzw. "gut gelaunt"), nach festen Wortmustern und oft unvollständig; löschbar, nicht an einen Cloud-Anbieter, nicht im Backup.
- **Ein Hinweis aus Text und Stimme** -- Stimmung im Text und Anspannung in der Stimme (nur Stufe "hoch") ergeben höchstens einen Hinweis zur Antwortform. Wirkt er, steht das unter der Antwort. Mit dem lokalen llama3.1:8b war die Wirkung in Messungen nicht belegt.
- **Reflexion** -- E.L.L.A. zählt je abgeschlossenem Tag ungeprüfte Antworten, Werkzeug-Fehler und Daumen runter: höchstens drei Befunde in festen Sätzen, ohne Sprachmodell, auf Nachfrage wörtlich. Löschbar, 90 Tage aufbewahrt. Ein **Werte-Kompass** mit vier Werten ordnet die Befunde; er ändert ihr Verhalten nicht.
- **Neugier** -- höchstens eine feste Frage am Tag als Karte neben dem Chat. Nur mit "Merken" wird deine Antwort als Erinnerung gespeichert.
- **Wartung im Leerlauf** -- Reflexion, doppelte Erinnerungen zusammenführen und Aufräumen. Dabei werden Protokolle und Systemereignisse nach 90 Tagen, Chat-Nachrichten nach 180 Tagen endgültig gelöscht.
- **Wachstum** -- Wochenbericht je abgeschlossener Kalenderwoche (90 Tage, löschbar) und Meilensteine ("erstmals gelungen", "erstmals zuverlässig gemessen"), aus Messwerten, ohne Sprachmodell; E.L.L.A. spricht nicht von selbst davon.
- **Seite "Selbstbild"** -- Befinden, Bereiche, Einordnung der Antworten der letzten 30 Tage, Wochenbericht, Meilensteine, Reflexion, Werte-Kompass und "Im Leerlauf erledigt" an einer Stelle.
- **Lokales Modell** -- Chat und Hilfsaufgaben nutzen dieselbe Kontextgröße, dadurch entfällt das Neuladen dazwischen (gemessen nur mit llama3.1:8b auf einer RTX 2060 mit 12 GB).
- **Mit eigenem Cloud-Schlüssel** gehen der Hinweis, gespeicherte Neugier-Antworten und ein gezeigter Reflexionsbericht (im Verlauf) an den gewählten Cloud-Anbieter.

Alle Schalter sind ab Werk aus. Das Training eines persönlichen Modells ist im installierten Programm gesperrt.

**Ehrlichkeit über die eigenen Antworten** (immer an):

- Unter einer Antwort steht "aus dem Kopf, nicht nachgeschaut", wenn E.L.L.A. eine Wissensfrage ohne Werkzeug beantwortet hat, und "hat nicht geklappt", wenn kein Werkzeug ein Ergebnis geliefert hat.
- Weiß sie etwas nicht sicher, sagt sie das und bietet an nachzuschauen. Ein kurzes "Ja" genügt dann.

> "Ella, wie geht es dir?" -- "Ella, was kannst du gut?" -- "Ella, wer hat 1987 den Stadtlauf in Buxtehude gewonnen?"

---

## Wie E.L.L.A. denkt

E.L.L.A. läuft lokal über ihr eigenes Ollama (llama3.1:8b). Optional kannst du einen eigenen Key hinterlegen -- dann nutzt E.L.L.A. Cloud-KI als Ergänzung oder Fallback. Drei Cloud-Anbieter stehen zur Wahl, jeder mit deinem eigenen Schlüssel und deiner Zustimmung: OpenAI, Claude (Anthropic) und Hetzner AI Inference. Drei Modi stehen zur Wahl:

- **Automatisch** -- lokal zuerst, Cloud nur bei Bedarf.
- **Nur lokal (Ollama)** -- keine Internetverbindung für KI nötig.
- **Cloud bevorzugt** -- erfordert einen eigenen API-Key. Welchen Cloud-Anbieter und welches Modell E.L.L.A. nutzt, wählst du selbst.

Läuft das lokale Modell nicht, sagt E.L.L.A. das oben im Fenster; mit Key eines Cloud-Anbieters antwortet sie dann über diesen -- nicht im Hausaufgaben- oder Offline-Modus und nicht mit dem Anbieter "Ollama (lokal)". Ist ein Cloud-Anbieter nicht erreichbar oder ist sein Limit erreicht (Fehler 429), meldet E.L.L.A. das mit einer festen Meldung und antwortet im selben Zug mit dem lokalen Modell.

Wann E.L.L.A. sich mit dem Internet verbindet, steht unter [Netzwerkverbindungen](netzwerk.md). Unter anderem geht bei der deutschen Microsoft-Stimme (außer im Offline-Modus) der vorgelesene Text an Microsoft. An einen Cloud-Anbieter geht nur etwas, wenn du ihm zugestimmt und einen eigenen Key hinterlegt hast.
