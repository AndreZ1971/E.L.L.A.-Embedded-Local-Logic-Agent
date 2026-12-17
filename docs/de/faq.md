# E.L.L.A. – Häufig gestellte Fragen (FAQ)

Version 1.8.0 – Stand: 17.12.2026

1.8.0 bringt den Desktop-Modus (frühes Stadium, ab Werk aus); 1.7.9 hatte Claude und Hetzner als weitere Cloud-Anbieter gebracht.

Jede Antwort steht für sich. Du kannst diese Datei zusammen mit der [Bedienungsanleitung](bedienungsanleitung.md) E.L.L.A. zu lesen geben – dann beantwortet sie diese Fragen direkt im Chat (siehe „Kann E.L.L.A. Fragen zu sich selbst beantworten?“).

---

## 1. Allgemein

### Was ist E.L.L.A.?

E.L.L.A. steht für _Embedded Local Logic Agent_. Sie ist ein persönlicher KI-Assistent für Windows, der auf deinem eigenen Rechner läuft. Sie versteht normales Deutsch und erledigt Dinge am PC: Programme starten, Dateien suchen, Dokumente lesen, Musik abspielen, E-Mail-Entwürfe schreiben, Termine nachschlagen, Wecker stellen und vieles mehr.

### Was macht E.L.L.A. besonders?

- **Läuft lokal:** Das Sprachmodell läuft auf deinem Rechner. Deine Gespräche bleiben auf deinem PC.
- **Merkt sich Dinge:** E.L.L.A. hat ein Gedächtnis für Vorlieben, Personen, Orte und Projekte.
- **Meldet sich von selbst:** Sie schreibt in den Chat, wenn etwas wichtig ist, zum Beispiel bei einem vollen Laufwerk.
- **Zeigt, was sie tut:** Jede Aktion ist sichtbar. Vor folgenreichen Aktionen fragt sie nach.
- **Feste Grundregeln:** Vier eingebaute Verbote (Schaden, Verschleierung, Überwachung, Datenweitergabe) lassen sich durch keine Einstellung abschalten.

### Kann E.L.L.A. Fragen zu sich selbst beantworten?

Ja, wenn du ihr die Bedienungsanleitung und diese FAQ als Dokumente gibst. Lade die Dateien `bedienungsanleitung.md` und `faq.md` aus dem öffentlichen E.L.L.A.-Projekt bei GitHub (<https://github.com/AndreZ1971/E.L.L.A.-Embedded-Local-Logic-Agent/tree/main/docs/de>) und speichere sie auf deinem Rechner. Dort stehen immer die Fassungen zur neuesten Version. Öffne dann **Einstellungen → Tools → Lokales RAG – Dokument-Wissen** und klicke unter **Einzelne Dokumente** auf **Datei hinzufügen**. E.L.L.A. liest die Dateien ein und zieht bei Fragen zur Bedienung die passenden Stellen heran.

### Auf welchen Systemen läuft E.L.L.A.?

Auf Windows 10 und Windows 11 mit 64 Bit. Eine Fassung für Mac oder Linux ist nicht geplant.

### Brauche ich Internet?

Für den Kern nicht: Chat, Gedächtnis, Dateisuche, Systemsteuerung, Musik und die lokale Spracherkennung laufen auf deinem Rechner. Die Spracherkennung muss dafür einmal geladen sein (siehe unten).

Internet brauchst du für:

- die Lizenz: beim Aktivieren und danach höchstens alle 30 Tage (Ist der Lizenzserver nach der Aktivierung nicht erreichbar, bleibt die Lizenz aktiv.),
- Websuche, Wetter, Standort und das Öffnen von Webseiten,
- die deutsche Stimme von Microsoft (ohne Internet spricht die Windows-Stimme),
- einen Cloud-Anbieter (OpenAI, Claude oder Hetzner), falls du dafür einen eigenen Schlüssel eingetragen hast,
- Gmail und Google Kalender, falls verbunden,
- Plugins, die einen Dienst im Internet abfragen,
- die Update-Prüfung (nur auf Knopfdruck),
- den einmaligen Download des Sprachmodells beim ersten Start,
- den einmaligen Download der Spracherkennung (rund 945 MB) bei der ersten Spracheingabe.

Alle Verbindungen im Einzelnen: [Netzwerkverbindungen](netzwerk.md).

### Welche Daten verlassen meinen Rechner?

Im rein lokalen Betrieb verlassen keine Gesprächsinhalte deinen Rechner. Zwei Dinge solltest du wissen:

- **Deutsche Stimme:** Der Text, den E.L.L.A. auf Deutsch vorliest, geht an Microsoft-Server. Im Offline-Modus spricht stattdessen die Windows-Stimme, und es wird nichts gesendet. Englisch, Französisch und Spanisch spricht eine lokale Stimme.
- **Was du selbst anstößt:** Eine Websuche schickt den Suchbegriff an die Suchmaschine, ein Plugin die von dir bestätigten Werte an seinen Server.

Wenn du für **OpenAI, Claude oder Hetzner** einen eigenen Schlüssel einträgst und diesen Anbieter nutzt, gehen deine Chat-Nachrichten an ihn – samt dem, was E.L.L.A. dafür heranzieht: passende Erinnerungen, gelesene Dokumente und Seiten, die sie im Browser liest. Dazu kommen Bilder bei der Bildanalyse und, nur bei OpenAI, Tonaufnahmen, falls die Spracherkennung über OpenAI läuft. Vor der ersten Nutzung eines Anbieters fragt E.L.L.A. dich um Zustimmung; ohne sie geht nichts an ihn. Jede dieser Anfragen wird gezählt und im Dashboard sowie im Feld „Cloud-Anfragen“ nach Anbieter getrennt angezeigt.

---

## 2. Hardware und Geschwindigkeit

### Welche Hardware brauche ich?

E.L.L.A. läuft auf den meisten Windows-Rechnern der letzten Jahre. Am besten läuft sie mit einer NVIDIA-Grafikkarte, denn das Sprachmodell wird in den Speicher der Grafikkarte geladen.

| Anforderung     | Minimum                          | Empfohlen                     |
| --------------- | -------------------------------- | ----------------------------- |
| Prozessor       | Intel i3 (12. Gen) / AMD Ryzen 3 | Intel i5/i7 / AMD Ryzen 5/7   |
| Arbeitsspeicher | 8 GB                             | 16 GB                         |
| Grafikkarte     | NVIDIA GTX 1060 (6 GB VRAM)      | NVIDIA RTX 2060+ (12 GB VRAM) |
| Festplatte      | 10 GB SSD                        | 20 GB SSD                     |

Ohne passende Grafikkarte läuft E.L.L.A. auf dem Prozessor – langsamer, aber sie funktioniert. Die verbindlichen Angaben stehen auf [ella-agent.de](https://ella-agent.de). Mehr dazu: [Hardware](hardware.md).

### Funktioniert E.L.L.A. auf meinem Laptop?

Ja, ab 8 GB Arbeitsspeicher (16 GB empfohlen). Wie schnell sie antwortet, hängt von der Grafikkarte ab:

- **Laptop mit starker NVIDIA-Grafikkarte:** läuft wie ein Desktop-Rechner.
- **Laptop mit kleiner Grafikkarte:** funktioniert, antwortet aber langsamer.
- **Laptop ohne eigene Grafikkarte:** funktioniert, ist aber langsam. Hier empfiehlt sich ein Cloud-Anbieter mit eigenem Schlüssel.

Beim ersten Start prüft E.L.L.A. deine Hardware und schlägt ein passendes Modell vor.

### E.L.L.A. antwortet langsam – was tun?

| Ursache                       | Lösung                                                                                  |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| Keine oder kleine Grafikkarte | Kleineres Hardware-Profil wählen oder einen Cloud-Anbieter nutzen (Einstellungen → LLM) |
| Zu wenig Arbeitsspeicher      | Andere Programme schließen                                                              |
| Erste Antwort nach dem Start  | Das Modell wird erst in den Speicher geladen – kurz warten                              |
| Aufwendiges Erscheinungsbild  | Auf „Ruhig“ umstellen (Einstellungen → Aussehen)                                        |

### Warum bleibt E.L.L.A. beim Erscheinungsbild „Ruhig“?

Reicht die Leistung des Rechners für HUD oder Aura nicht aus, bleibt E.L.L.A. bei „Ruhig“ und sagt dir das. Das ist Absicht: So bleibt sie bedienbar. Auch im Blind-Modus und im Hausaufgaben-Modus gilt immer „Ruhig“.

---

## 3. Lizenz und Kosten

### Was kostet E.L.L.A.?

E.L.L.A. ist ein Kaufprodukt. Preis und Angebote stehen auf [ella-agent.de](https://ella-agent.de).

### Wie funktioniert die Lizenz?

Nach dem Kauf bekommst du einen Lizenzschlüssel der Form `ELLA-XXXX-XXXX-XXXX-XXXX`. Du gibst ihn beim ersten Start ein. Die Lizenz ist an deinen Rechner gebunden. E.L.L.A. prüft das Format des Schlüssels sofort, ohne den Server zu fragen, und die Lizenz selbst beim Aktivieren und danach höchstens alle 30 Tage. Ist der Server nicht erreichbar, sperrt E.L.L.A. dich nicht; ohne aktive Lizenz arbeitet sie nicht, du siehst das Lizenzfenster. Mehr in der [Bedienungsanleitung](bedienungsanleitung.md), Kapitel 3.

### Kommen laufende Kosten dazu?

Im lokalen Betrieb nicht. Wenn du einen eigenen Schlüssel für OpenAI, Claude oder Hetzner nutzt, rechnet der Anbieter die Nutzung mit dir ab. Die Höhe hängt vom gewählten Modell ab. Ein Cloud-Schlüssel ist keine Voraussetzung.

---

## 4. Installation und erster Start

### Wie installiere ich E.L.L.A.?

1. Die Datei `ELLA-Setup-<Version>.exe` ausführen.
2. Den Installationsort wählen. Vorgabe ist `C:\Program Files\E.L.L.A`.
3. Warten, bis die Installation fertig ist.

Der Installer bringt alles mit. Du musst nichts zusätzlich installieren. E.L.L.A. gibt es außerdem im Microsoft Store.

### Warum dauert die Installation so lange?

Der Installer liefert die Datenbank, Ollama, das Gedächtnis-Modell und weitere Bausteine mit; er ist rund 1,2 GB groß. Das Entpacken dauert einige Minuten. Die Spracherkennung ist nicht dabei; sie wird bei der ersten Spracheingabe geladen.

### Windows zeigt beim Installer einen Sicherheitshinweis. Ist das normal?

Je nach Windows-Einstellung kann ein Hinweis erscheinen, bevor ein heruntergeladenes Programm startet. Prüfe, dass du die Datei von der offiziellen Quelle geladen hast, und bestätige dann.

### Was passiert beim allerersten Start?

E.L.L.A. führt dich durch die Einrichtung: Sprache der Oberfläche, Nutzungsbedingungen, Lizenzschlüssel, dein Name, die Directive, die Prüfung deiner Hardware mit Vorschlag für ein Sprachmodell, die Stimme und optional dein Standort.

Danach lädt E.L.L.A. einmalig das gewählte Sprachmodell herunter. Das Standardmodell ist etwa 5 GB groß.

Der erste Start dauert länger als die folgenden, weil E.L.L.A. ihre Datenbank einrichtet. Auf langsamen Rechnern kann das einige Minuten dauern.

### Wie lange dauert der Download des Sprachmodells, und sehe ich den Fortschritt?

Das hängt von deiner Internetverbindung ab. Ein Balken zeigt die geladene Menge, die Geschwindigkeit, die Prozentzahl und die geschätzte Restzeit. Bricht die Verbindung ab, macht E.L.L.A. an derselben Stelle weiter.

### Beim Start meldet E.L.L.A., die Datenbank sei nicht gestartet. Was tun?

Der Bildschirm nennt die Ursache und den nächsten Schritt. Klicke auf **Erneut prüfen**. Hilft das nicht, starte E.L.L.A. neu. Bleibt es dabei, steht die Ursache im Startprotokoll (wo es liegt, steht unter „Wo finde ich Angaben für eine Support-Anfrage?“).

### Beim Start steht „E.L.L.A. startet nicht“ oder „Einstellungen ließen sich nicht laden“. Muss ich alles neu einrichten?

Nein. E.L.L.A. hat ihre Einstellungen nur gerade nicht erreicht, etwa weil der Start auf einem langsamen Rechner länger dauert. Deine Einstellungen und Daten sind nicht verloren, und die Einrichtung beginnt nicht von vorn. Klicke nach einem Moment auf **Erneut prüfen** oder starte E.L.L.A. neu.

### Wie startet E.L.L.A. mit Windows?

Ab Werk gar nicht – das schaltest du selbst ein:

- **Installer-Fassung:** Rechtsklick auf das E.L.L.A.-Symbol im Infobereich der Taskleiste, dann das Häkchen bei **Autostart** setzen.
- **Store-Fassung:** In Windows unter **Einstellungen → Apps → Autostart** (oder im Task-Manager unter **Autostart-Apps**) E.L.L.A. einschalten. Im Menü des E.L.L.A.-Symbols öffnet **Autostart (Windows-Einstellungen) …** diese Seite direkt.

### Im Chat steht ein orangefarbener Balken. Was bedeutet das?

Das lokale Sprachmodell ist noch nicht bereit – meist wird es gerade geladen. Warte einen Moment. Verschwindet der Balken nicht, starte E.L.L.A. neu (Symbol im Infobereich → Beenden, dann neu starten).

---

## 5. Sprachmodelle und Cloud-Anbieter

### Welche Modelle nutzt E.L.L.A.?

| Modell                                             | Wofür                              | Läuft auf deinem Rechner?       |
| -------------------------------------------------- | ---------------------------------- | ------------------------------- |
| `llama3.1:8b` (über Ollama)                        | Chat und Werkzeuge                 | Ja                              |
| `nomic-embed-text`                                 | Gedächtnis und Dokument-Wissen     | Ja, kommt mit E.L.L.A. mit      |
| Whisper                                            | Spracherkennung                    | Ja, einmaliger Download         |
| Cloud-Modell deiner Wahl (OpenAI, Claude, Hetzner) | Chat, Werkzeuge, Bilder (optional) | Nein, braucht eigenen Schlüssel |

### Welche Cloud-Anbieter kann E.L.L.A. nutzen? Geht auch Gemini?

OpenAI, Claude (Anthropic) und Hetzner AI Inference, jeweils mit deinem eigenen Schlüssel. Gemini wird nicht unterstützt. Lokal (Ollama) bleibt der Standard; die Cloud ist eine bewusste Entscheidung. Unter **Einstellungen → LLM** wählst du den Anbieter, trägst seinen Schlüssel ein (mit **Schlüssel entfernen** nimmst du ihn wieder heraus), wählst das Modell und testest es mit **Prüfen**. Die Zustimmung (Kachel im Reiter LLM) erteilst du je Anbieter; ohne sie geht nichts an den Anbieter. Steht die Betriebsart auf **Cloud** und fehlt die Zustimmung, antwortet E.L.L.A. lokal und zeigt im Chat einen festen Hinweis. Wer schon einen OpenAI-Schlüssel eingetragen hatte, gilt einmalig als zugestimmt.

### Brauche ich einen Cloud-Schlüssel (OpenAI, Claude oder Hetzner)?

Nein. E.L.L.A. funktioniert ohne Cloud. Ein Schlüssel lohnt sich, wenn dein Rechner für das lokale Modell zu schwach ist oder wenn du Funktionen nutzen willst, die mit einem Cloud-Modell besser oder nur mit OpenAI gehen: Die Analyse von Bildern und Bildschirmfotos ist mit dem lokalen Standardmodell nur eingeschränkt möglich, die Spracherkennung über die Cloud und die OpenAI-Websuche gibt es nur, wenn OpenAI dein gewählter Cloud-Anbieter ist, und die Seite „Multi-Agenten“ braucht einen eingerichteten Cloud-Anbieter (sie läuft über den gewählten). Den Schlüssel trägst du unter **Einstellungen → LLM** beim jeweiligen Anbieter ein.

Das Gedächtnis-Modell `nomic-embed-text` läuft auch mit einem Cloud-Anbieter immer auf deinem Rechner. Die Gedächtnis-Suche bleibt immer lokal. Fehlt es, steht oben in E.L.L.A. „Das Gedächtnis-Modell fehlt …“, und Erinnerungen und Dokumente funktionieren nicht. Ein Neustart mit Internetverbindung lädt es nach.

### Was ist der Unterschied zwischen Ollama und einem Cloud-Anbieter?

|                 | Ollama (lokal)               | Cloud (OpenAI, Claude, Hetzner)           |
| --------------- | ---------------------------- | ----------------------------------------- |
| Kosten          | keine                        | Abrechnung nach Nutzung über den Anbieter |
| Daten           | bleiben auf deinem Rechner   | gehen an den gewählten Anbieter           |
| Geschwindigkeit | hängt von deiner Hardware ab | gleichmäßig schnell                       |
| Bildanalyse     | eingeschränkt                | verfügbar                                 |

### Was bedeutet die Einstellung „Auto“?

Es gibt drei Betriebsarten: **Lokal (Ollama)**, **Auto** und **Cloud** (intern: Cloud zuerst). Bei **Auto** arbeitet E.L.L.A. zuerst lokal. Der Cloud-Anbieter springt nur ein, wenn Ollama nicht läuft und ein Schlüssel hinterlegt und der Anbieter zugestimmt ist. Mit **Lokal (Ollama)** wird nie ein Cloud-Anbieter benutzt, mit **Cloud** kommen die Antworten vom gewählten Anbieter.

Die Wahl von Betriebsart und Anbieter unter **Einstellungen → LLM** gilt sofort – du musst dafür nicht auf **Speichern** klicken. Schlüsselfelder werden mit **Speichern** gesichert.

### Was passiert, wenn mein Cloud-Anbieter einen Fehler meldet oder sein Limit erreicht ist?

E.L.L.A. zeigt eine feste Meldung und antwortet im selben Zug mit dem lokalen Modell. Danach pausiert der Anbieter kurz, bevor E.L.L.A. ihn wieder versucht. Die Kosten trägst du beim Anbieter.

### Welches OpenAI-Modell nutzt E.L.L.A., und kann ich es ändern?

Du wählst es selbst unter **Einstellungen → LLM → OpenAI-Modelle**: ein Haupt-Modell für Chat, Werkzeuge und Bilder und ein Schnell-Modell für Hilfsaufgaben. Ohne eigene Auswahl gilt die Empfehlung `gpt-6-luna`. Auch für Claude (`claude-sonnet-5-5`, schnell `claude-haiku-5-5`) und Hetzner (`zai-org/GLM-5.3`, schnell `zai-org/GLM-5.3-Flash`; auswählbar auch `Aleph-Alpha/Kolibri-1`) gibt es eine Vorgabe, die sich noch ändern kann. Mit **Prüfen** testest du, ob ein Modell Werkzeuge aufrufen, Bilder verstehen und fortlaufend antworten kann.

### OpenAI schaltet gpt-4o ab. Betrifft mich das?

OpenAI schaltet `gpt-4o` und `gpt-4o-mini` am 14.01.2027 ab. Ab Version 1.6.8 nutzt E.L.L.A. diese Modelle nicht mehr fest, sondern das von dir gewählte Modell. Wer eine ältere Version von E.L.L.A. mit OpenAI nutzt, sollte vor diesem Datum aktualisieren. Ist ein gewähltes Modell nicht mehr verfügbar, nutzt E.L.L.A. bis zum nächsten Start die Empfehlung und sagt dir das im Chat.

### Kann ich ein anderes lokales Modell verwenden?

Ja, unter **Einstellungen → LLM** wählst du ein anderes Hardware-Profil oder trägst den Namen eines eigenen Ollama-Modells ein. Achtung: Nicht jedes Modell kann Werkzeuge benutzen. Mit `llama3.1:8b` ist E.L.L.A. erprobt. Ein Modell ohne Werkzeug-Aufrufe kann chatten, aber nichts am PC erledigen.

### Was ist das persönliche Modell?

E.L.L.A. kann aus deinen Bewertungen ein eigenes Modell trainieren. Eine Antwort mit Daumen hoch wird ein Lernbeispiel – außer Antworten, für die E.L.L.A. Werkzeuge benutzt hat. Ab 50 Beispielen kannst du unter **Einstellungen → Tools → Persönliches Modell (LoRA)** ein Training starten. Es läuft vollständig lokal und braucht eine Grafikkarte mit mindestens 12 GB Speicher. Im installierten Programm ist das Training gesperrt; die nötigen Skripte wurden nie mit ausgeliefert, auch früher konnte es dort nicht laufen. Ein vorhandenes persönliches Modell lässt sich weiter nutzen.

---

## 6. Sprechen und Zuhören

### Wie spreche ich mit E.L.L.A.?

- **Text:** Nachricht tippen und Enter drücken.
- **Mikrofon-Knopf:** für eine einzelne Aufnahme.
- **Wakeword:** „Ella“ sagen, dann den Wunsch.
- **Freihand:** E.L.L.A. hört dauerhaft zu.
- **Diktat:** Gesprochenes wird in das aktive Fenster getippt.

Den Modus wählst du unter **Einstellungen → Tools → Spracheingabe**.

### Brauche ich für die Spracheingabe Internet?

Nur einmal. Die Spracherkennung läuft auf deinem Rechner, ihr Modell (rund 945 MB) ist aber nicht im Installer. E.L.L.A. lädt es einmalig: Ist eine Spracheingabe eingeschaltet, schon beim Start, sonst bei deiner ersten Aufnahme. Ein Balken „Spracherkennung wird eingerichtet (einmalig)“ zeigt den Fortschritt. Ohne Internet funktioniert deshalb die allererste lokale Spracheingabe nicht; E.L.L.A. versucht es bei der nächsten Spracheingabe erneut. Danach brauchst du kein Internet mehr.

Das Wakeword wird ohne Internet und ohne Zusatzprogramm auf deinem Rechner erkannt.

Ist **OpenAI** dein gewählter Cloud-Anbieter und ein Schlüssel hinterlegt, gehen deine Aufnahmen an OpenAI. Bei **Auto** nur dann, wenn die lokale Spracherkennung nicht funktioniert. Bei Claude oder Hetzner läuft die Spracherkennung immer lokal. Im Hausaufgaben-Modus und im Offline-Modus gehen nie Aufnahmen in die Cloud.

### Was ist der Unterschied zwischen Wakeword und Freihand?

Im **Wakeword-Modus** reagiert E.L.L.A. erst, wenn du „Ella“ sagst – am besten gleich mit deinem Wunsch: „Ella, stell einen Wecker für 7 Uhr.“ Sagst du nur „Ella“, wartet sie bis zu 15 Sekunden. Nach einer Antwort kannst du 8 Sekunden lang ohne Wakeword weitersprechen. Im **Freihand-Modus** hört sie dauerhaft zu und verarbeitet alles, was du sagst.

### Hört E.L.L.A. immer zu – auch wenn ich telefoniere?

Alles, was du sagst, verarbeitet sie nur im Freihand-Modus. Wenn du das nicht willst, nimm den Wakeword-Modus, „Manuell“ oder „Aus“. Du kannst auch sagen: „Ella, mach 30 Minuten Pause.“

Ist das Fenster geschlossen oder minimiert, läuft das Wakeword weiter, „Freihand“ pausiert, Diktat läuft nur, wenn es per Tastenkürzel gestartet wurde, und eine manuelle Aufnahme endet und wird verarbeitet. Solange das Mikrofon offen ist, zeigt das Symbol im Infobereich einen roten Punkt und „E.L.L.A. – Mikrofon an“.

### Reagiert E.L.L.A. auch auf ähnlich klingende Wörter?

Nachdem das Wakeword erkannt ist, prüft E.L.L.A. im erkannten Text, ob dort wirklich „Ella“ steht. Nur dann geht dein Satz an sie. Steht dort ein ähnliches Wort wie „Ellen“ oder „Hella“, passiert nichts. Ist die Wakeword-Erkennung nicht verfügbar, steht unter **Einstellungen → Tools → Spracheingabe** ein Hinweis mit dem Grund.

### Wie unterbreche ich E.L.L.A. beim Sprechen?

Sag „Stopp“, „Halt“, „Sei still“ oder „Leise“. Sie hört sofort auf.

### Wie schalte ich die Sprachausgabe ein, und kann ich die Stimme ändern?

Unter **Einstellungen → LLM → Sprachausgabe**. E.L.L.A. spricht Deutsch, Englisch, Spanisch und Französisch:

| Sprache     | Stimme mit Internet | Stimme ohne Internet |
| ----------- | ------------------- | -------------------- |
| Deutsch     | Katja (Microsoft)   | Windows-Stimme       |
| Englisch    | lokale Stimme       | lokale Stimme        |
| Spanisch    | lokale Stimme       | lokale Stimme        |
| Französisch | lokale Stimme       | lokale Stimme        |

### Kann E.L.L.A. ohne Internet sprechen?

Ja. Englisch, Französisch und Spanisch spricht immer eine lokale Stimme. Deutsch spricht im Offline-Modus die in Windows eingebaute Stimme. Sie klingt weniger natürlich als die Microsoft-Stimme, dafür wird nichts gesendet.

### Wie diktiere ich in andere Programme?

Schalte den Diktat-Modus ein, in den Einstellungen oder mit `Strg+Alt+Leertaste`. Was du sagst, tippt E.L.L.A. in das Fenster, das gerade aktiv ist. Der Inhalt deiner Zwischenablage bleibt erhalten.

### Kann E.L.L.A. erkennen, ob ich angespannt bin?

Auf Wunsch ja: **Einstellungen → Wahrnehmung → Stress-Erkennung → Stimmanalyse aktivieren**. E.L.L.A. misst dann bei Spracheingaben Lautstärke, Tonhöhe und Klang deiner Stimme und antwortet ruhiger, wenn sie angespannt klingt. Die Auswertung läuft in E.L.L.A. selbst, ohne Zusatzprogramm und ohne Internet. Der Schalter ist ab Werk aus; ohne deine Zustimmung wird deine Stimme gar nicht ausgewertet. Die Grenzwerte sind noch nicht an echten Stimmen geeicht – die Einschätzung kann danebenliegen. Im Hausaufgaben-Modus ist die Stress-Erkennung aus, und der Notschalter schaltet sie ebenfalls aus.

Das Erkennen der Stimmung aus dem Text deiner Nachrichten ist ein eigener Schalter im selben Reiter: **Stimmung erkennen** (siehe „Was ist die „Wahrnehmung“ in den Einstellungen?“).

Text und Stimme ergeben gemeinsam höchstens einen Hinweis zur Antwortform. Die Stimme zählt dabei nur, wenn sie deutlich angespannt eingeschätzt wird (Stufe „hoch“). Klingt dein Text gut und deine Stimme angespannt, gibt es keinen Hinweis. Wirkt der Hinweis, steht das unter der Antwort, zum Beispiel „E.L.L.A. antwortet gerade ruhiger und kürzer, weil …“ (im Präsentationsmodus ausgeblendet). Der Hinweis ist eine Bitte an das Sprachmodell, keine Garantie: Mit dem lokalen `llama3.1:8b` war eine Wirkung in Messungen nicht belegt. Mit einem eigenen Cloud-Schlüssel geht der Hinweis wie jede Nachricht an den Cloud-Anbieter.

---

## 7. Erscheinungsbild

### Welche Erscheinungsbilder gibt es?

Vier, wählbar unter **Einstellungen → Aussehen**: **Ruhig** (schlicht und dunkel), **HUD** (technisch, mit Daten-Feldern), **Aura** (warme Pinnwand mit Zetteln) und **Präsentation** (Vollbild, nur Kugel und letzte Antwort).

### Was zeigen die Felder im HUD und in Aura?

Du wählst selbst aus 14 Feldern: System, Monitore, Routinen, Directive, Uhr & Zeit, Aufgaben, E-Mails, Musik, Fine-Tuning, Gedächtnis, Cloud-Anfragen, Netzwerk, Hinweise und Selbstbild (ab Werk nicht ausgewählt). Passen nicht alle in eine Spalte, blätterst du per Klick.

### Wie hänge ich ein eigenes Bild an die Pinnwand?

Im Erscheinungsbild Aura gibt es über E.L.L.A. einen Zettel für ein Bild. Klicke auf „Bild wählen“. Das Bild bleibt auf deinem Rechner. Den Zettel schaltest du unter **Einstellungen → Aussehen → Bild über Ella** ein und aus.

### Wie zeige ich meine Notizen an?

Schalte unter **Einstellungen → Aussehen** die Option **Notizen unter Ella** ein. Die neuesten Notizen erscheinen dann unter E.L.L.A. – in HUD und Aura. Eine Notiz legst du mit „+“ an oder im Chat: „Mach eine Notiz: Blumen gießen.“

### Was bedeutet die Farbe der Kugel?

Die Kugel zeigt E.L.L.A.s Zustand: bereit, hört zu, denkt nach, spricht, nutzt die Cloud oder ist offline.

---

## 8. Programme, Browser und Plugins

### E.L.L.A. findet ein Programm nicht. Was tun?

Öffne **Einstellungen → Programme**. Lass neu suchen, oder füge das Programm mit Name und Pfad von Hand hinzu. Das geht auch für Programme, die ohne Installation laufen.

### Wozu sind die Sterne in der Programmliste?

Mit dem Stern markierst du bis zu 15 Favoriten. Passt ein Name auf mehrere Programme, nimmt E.L.L.A. zuerst den Favoriten.

### Kann E.L.L.A. im Internet surfen?

Ja, wenn du die Browser-Steuerung einschaltest (**Einstellungen → Tools → Browser-Steuerung**). E.L.L.A. öffnet dann ein eigenes, sichtbares Fenster in Chrome, Edge oder Brave, ruft Seiten auf, liest sie, klickt und tippt.

### Sieht E.L.L.A. im Browser meine Anmeldungen und Lesezeichen?

Nein. Sie benutzt ein eigenes Browser-Profil. Dein normales Profil mit Anmeldungen, Lesezeichen und Verlauf bleibt unberührt.

### Kann eine Webseite E.L.L.A. Befehle geben?

Nein. E.L.L.A. klickt und tippt nur, was du in deiner Nachricht verlangt hast. Hat sie fremde Inhalte gelesen (Webseite, E-Mail, Datei, Zwischenablage, Plugin-Antwort), gilt für das laufende Gespräch (bis zu einer halben Stunde Pause) ein strengerer Schutz: Sie handelt nur auf deine eigene Bitte, ruft nur Adressen auf, die du genannt hast, und merkt sich etwas nur nach Rückfrage (Bedienungsanleitung, Kapitel 4). Das ist eine Schutzschicht, keine Garantie. Passwortfelder füllt sie nie aus. Vor Käufen, Bestellungen, Löschungen und dem Absenden von Formularen fragt sie nach.

### Warum klickt E.L.L.A. im Browser nicht?

Nenne das Ziel mit seiner Beschriftung: „Klick auf Impressum.“ oder „Öffne den ersten Link im Artikel.“ Eine Bitte wie „klick auf das günstigste Angebot“ führt sie nicht aus, weil sie dafür den Seiteninhalt bewerten müsste.

### Was ist ein Plugin?

Ein Plugin bringt E.L.L.A. eine neue Auskunftsquelle bei, zum Beispiel Wechselkurse oder Feiertage. Es beschreibt eine Internet-Adresse und die Werte, die dorthin geschickt werden. Ein Plugin enthält kein Programm.

### Wie bekomme ich ein Plugin?

Am einfachsten baut E.L.L.A. es selbst. Nenne ihr Name, Stichwörter und eine Beispiel-Adresse, die im Browser funktioniert:

> Bau mir ein Plugin für Wechselkurse. Stichwörter: Wechselkurs, Euro, Dollar, umrechnen. Die Adresse ist https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD

Danach öffnest du **Einstellungen → Plugins**, klickst auf **Neu einlesen**, prüfst das Plugin und schaltest es ein.

### E.L.L.A. sagt, sie hat ein Plugin angelegt, aber ich sehe es nicht. Was tun?

Klicke unter **Einstellungen → Plugins** auf **Neu einlesen**. Erscheint es dann nicht, wurde es nicht angelegt. Schreib den Wunsch noch einmal in einer einzigen Nachricht: das Wort „Plugin“, den Namen und die vollständige Adresse mit `https://` am Anfang.

### Warum muss ich ein Plugin selbst einschalten?

Damit niemand von außen – keine Webseite, kein Dokument, keine E-Mail – E.L.L.A. dazu bringen kann, Daten an einen fremden Server zu schicken. E.L.L.A. kann ein Plugin anlegen, aber nie einschalten. Vor dem Einschalten siehst du, an welchen Server Daten gehen und welche Werte übertragen werden.

### Warum benutzt E.L.L.A. mein Plugin nicht?

Prüfe drei Dinge: Ist das Plugin eingeschaltet? Kommt in deiner Frage eines seiner Stichwörter oder sein Name vor? Nennst du alle nötigen Werte („Was sind 250 Euro in Dollar?“)? Wurde die Plugin-Datei nach deiner Zustimmung verändert, ist das Plugin ausgeschaltet, bis du es neu prüfst.

### Kann ich fragen, wie der Kurs gestern war?

Ja, wenn du beim Einschalten des Plugins **Ergebnisse merken** angekreuzt hast (ab Werk aus). Dann speichert E.L.L.A. jede Antwort des Plugins mit Datum und Uhrzeit auf deinem Rechner und beantwortet „Wie war der Kurs gestern?“ aus diesen Werten. Für einen Tag ohne gespeicherten Wert sagt sie, dass sie nichts weiß – sie schätzt nicht. Die Werte siehst und löschst du auf der Seite **Gedächtnis** im Abschnitt **Beobachtungen**, einzeln oder alle eines Plugins.

Ohne „Ergebnisse merken“ kennt das Plugin nur das Jetzt. E.L.L.A. sagt dann ehrlich, dass sie dazu nichts gespeichert hat, und bietet an, den aktuellen Wert nachzuschauen. Ein „Ja, schau nach“ fragt genau dieses Plugin.

Tipp für Kurse: Leg das Plugin mit dem Betrag **1** an. Dann ist jeder gespeicherte Wert der Kurs selbst.

### Kann ich ein Plugin für einen Dienst mit Schlüssel bauen?

Nicht über den Chat. Dienste mit Schlüssel oder Anmeldung richtest du über die Plugin-Datei von Hand ein. Der Aufbau steht in [Plugins](plugins.md).

---

## 9. Dateien, Dokumente und Musik

### Kann E.L.L.A. auf allen Laufwerken suchen?

Zunächst sucht sie auf `C:`. Weitere Laufwerke trägst du unter **Einstellungen → Programme → Suchlaufwerke** ein, zum Beispiel `C, D, E`.

### Kann E.L.L.A. Dateien löschen?

Ja, aber nur nach Rückfrage. Dateien auf internen Laufwerken werden in den Papierkorb verschoben; von dort kannst du sie zurückholen. Auf Netz- und USB-Laufwerken, bei abgeschaltetem Papierkorb oder bei Dateien, die für ihn zu groß sind, kann stattdessen endgültig gelöscht werden.

### Kann E.L.L.A. Laufwerke formatieren?

Das Systemlaufwerk `C:` und das Laufwerk, auf dem E.L.L.A. installiert ist, sind immer gesperrt, ebenso interne Festplatten, Netzwerk- und CD-Laufwerke und nicht erkannte Laufwerke. Nur bei USB-Laufwerken und anderen Wechseldatenträgern fragt E.L.L.A. ausdrücklich nach.

### Welche Dokumente kann E.L.L.A. lesen?

Word-Dokumente, PDFs, Excel-Tabellen, HTML- und Textdateien. Sie öffnet die Datei wirklich und erfindet keine Inhalte.

### Wie gebe ich E.L.L.A. meine Dokumente als Wissen?

Unter **Einstellungen → Tools → Lokales RAG – Dokument-Wissen** fügst du Ordner oder einzelne Dateien hinzu (TXT, MD, DOCX, PDF, XLSX). E.L.L.A. liest sie im Hintergrund ein und meldet sich, wenn sie fertig ist. Danach zieht sie passende Stellen bei deinen Fragen automatisch heran.

Nach dem Hinzufügen siehst du das Ergebnis: Ließ sich eine Datei nicht einlesen, nennt E.L.L.A. den Grund; enthält sie keinen lesbaren Text, steht dort „kein lesbarer Text gefunden“.

Von selbst kommen Stellen nur ins Gespräch, wenn sie deutlich passen oder deine Nachricht von Dokumenten handelt; einzelne passende Fragen bekommen keinen Treffer. Unveränderte Dateien liest E.L.L.A. nicht noch einmal ein. Kann sie eine geänderte Datei gerade nicht lesen oder fehlt das Gedächtnis-Modell, bleibt der bisherige Stand im Index. Gelöschte oder verschobene Dateien verschwinden beim nächsten Einlesen ihres Ordners aus dem Index, auch beim nächtlichen um 3 Uhr, wenn E.L.L.A. dann läuft. Ist ein Ordner nicht lesbar oder völlig leer oder fehlt das Laufwerk, bleiben die Einträge stehen. Hast du einen ganzen Ordner geleert oder gelöscht, nimm ihn in den Einstellungen heraus.

### Wo legt E.L.L.A. hinzugefügte Dokumente ab?

Mit **Datei hinzufügen** legt E.L.L.A. eine Kopie in ihrem Datenordner ab (Unterordner `documents`). Entfernst du das Dokument aus der Liste, löscht sie die Kopie; **Alles vergessen** leert die ganze Ablage. Deine eigenen Dateien und Ordner fasst sie dabei nie an.

Dokumente, die du vor Version 1.7.1 hinzugefügt hast, bleiben im Wissen. Ihre Kopie lag aber im Temp-Ordner von Windows, den Windows aufräumt. Bittest du E.L.L.A., ein solches Dokument zu öffnen, findet sie es dann nicht mehr. Füge es einfach noch einmal hinzu.

### Wie sage ich E.L.L.A., wo meine Musik liegt?

Unter **Einstellungen → Programme → Musikbibliothek** trägst du den Ordner deiner Musiksammlung ein. Dort wählst du auch den Mediaplayer.

### Wie steuere ich die Musik?

„Spiel etwas von Rammstein.“ – „Pausiere die Musik.“ – „Nächstes Lied bitte.“ – „Was läuft gerade?“ – „Stell die Lautstärke auf 30.“ Im Feld „Musik“ (HUD und Aura) gibt es dafür auch Tasten.

### Wie finde ich doppelte Dateien?

„Suche doppelte Dateien auf E:.“ E.L.L.A. vergleicht den Inhalt der Dateien, nicht nur die Namen.

---

## 10. E-Mail und Kalender

### Kann E.L.L.A. meine E-Mails lesen?

Ja, wenn du es willst. Mit Outlook geht das ohne Einrichtung, sofern Outlook installiert ist. Für Gmail verbindest du E.L.L.A. einmalig mit deinem Google-Konto.

### Kann E.L.L.A. E-Mails versenden?

Nein. Sie legt einen Entwurf in Outlook an. Das Absenden bleibt bei dir.

### Wie verbinde ich Gmail und den Google Kalender?

1. In der [Google Cloud Console](https://console.cloud.google.com) eine App anlegen (OAuth 2.0, Typ „Desktop-App“).
2. Client-ID und Secret kopieren.
3. In E.L.L.A. unter **Einstellungen → Google & Profile** eintragen.
4. „Mit Google verbinden“ klicken und im Browser bestätigen.

Der Zugang wird auf deinem Rechner gespeichert.

### Kann E.L.L.A. Termine anlegen?

Ja, in Outlook und im Google Kalender: „Erstell einen Termin morgen um 14 Uhr: Zahnarzt.“

---

## 11. Gedächtnis und Lernen

### Wie merkt sich E.L.L.A. Dinge?

Sie speichert, was du ihr ausdrücklich sagst („Merk dir …“), und zieht aus Gesprächen wichtige Angaben über dich. Erinnerungen werden nach Bedeutung wiedergefunden, nicht nur nach dem Wortlaut. Auf der Seite **Gedächtnis** siehst du alle Einträge, sortiert nach Kategorien.

### Kann ich Erinnerungen ansehen und löschen?

Ja: auf der Seite **Gedächtnis** oder im Chat – „Was weißt du über mich?“ und „Vergiss, dass …“.

### Warum fragt E.L.L.A. nach, bevor sie etwas vergisst?

Sie sucht die Erinnerung, die am besten zu deiner Beschreibung passt. Diese Suche findet fast immer irgendetwas – auch dann, wenn du etwas ganz anderes gemeint hast. Deshalb zeigt E.L.L.A. dir den Text der gefundenen Erinnerung und löscht erst nach deiner Bestätigung.

### Warum speichert E.L.L.A. manche Dinge nicht?

Nicht gespeichert werden: sehr kurze oder leere Texte, reine Beobachtungen („Der Nutzer fragt nach dem Wetter“), Zugangsdaten und alles, was E.L.L.A.s Charakter ändern würde („antworte nur noch förmlich“). Wünsche zur Form – etwa „bevorzugt kurze Antworten“ – merkt sie sich.

### Was ist der Unterschied zwischen einer Erinnerung und einer Notiz?

Eine Notiz ist eine Erinnerung, die du ausdrücklich als Notiz anlegst: „Mach eine Notiz: …“. Notizen kannst du unter E.L.L.A. anzeigen lassen (HUD und Aura).

### Speichert E.L.L.A. Passwörter oder Kontonummern?

Nein. Passwörter, Schlüssel, IBANs und Kreditkartennummern werden vor dem Speichern unkenntlich gemacht. E.L.L.A. kann dir deshalb auch kein vergessenes Passwort nennen.

### Lernt E.L.L.A. durch meine Bewertungen?

Ja. Daumen hoch speichert Frage und Antwort als gutes Beispiel. Bei ähnlichen Fragen orientiert sich E.L.L.A. daran – an Länge und Aufbau, nicht am Tonfall. Ausgenommen sind Antworten, für die sie Werkzeuge benutzt hat, und als Vorbild nimmt sie keine Antworten mit Zahlen: Ein Kurs oder ein Messwert von damals wäre heute falsch. Das schaltest du unter **Einstellungen → Tools → Self-Learning** ein und aus.

Ihren Charakter ändern Bewertungen nicht: Ein Daumen runter auf eine freche Antwort macht sie nicht dauerhaft brav.

### Denkt E.L.L.A. über ihre Erfahrungen nach?

Die frühere wöchentliche Reflexion durch das Sprachmodell gibt es nicht mehr; schon gespeicherte Erkenntnisse bleiben. Stattdessen gibt es den Schalter **Reflexion** unter **Einstellungen → Wahrnehmung** (ab Werk aus). E.L.L.A. zählt dann für abgeschlossene Tage, was bei ihrer eigenen Arbeit auffiel: ungeprüfte Antworten, Fehler bei Werkzeugen, Daumen runter. Das sind höchstens drei Befunde je Tag in festen Sätzen mit Zahlen, ohne Sprachmodell. Nach dem Einschalten wertet sie auch die letzten 7 Tage davor aus (Befunde zu Werkzeugen erst für die Zeit nach dem Update). Von selbst spricht sie nicht davon. Du liest die Befunde auf der Seite **Selbstbild** unter **Reflexion** oder fragst: „Was ist dir an dir aufgefallen?“ Dann zeigt E.L.L.A. den Bericht wörtlich. Einträge kannst du mit **Löschen** und **Alle löschen** entfernen; nach 90 Tagen werden sie gelöscht. Im Backup sind sie nicht enthalten.

### Was ist der Werte-Kompass?

Eine Anzeige auf der Seite **Selbstbild**, solange die Reflexion eingeschaltet ist: vier feste Werte (Ehrlich, Verlässlich, Hilfreich, Offen) mit Gewichten, die aus den Zahlen der letzten 14 abgeschlossenen Tage berechnet werden. Du kannst sie nicht einstellen. Sie ändern weder E.L.L.A.s Verhalten noch ihre Antworten, nur die Reihenfolge der Befunde und höchstens einen Fokus-Satz.

### Was erledigt E.L.L.A. im Leerlauf, und was löscht sie dabei?

Kommt 10 Minuten lang keine Chat-Nachricht und ist der Prozessor wenig ausgelastet, erledigt E.L.L.A. Wartung für alle Profile:

- Reflexion auswerten (nur mit eingeschaltetem Schalter),
- Wochenbericht und Meilensteine festhalten (nur mit dem Schalter Wachstum),
- doppelte Erinnerungen zusammenführen (alle 7 Tage),
- aufräumen (täglich): Werkzeug-Protokoll und Systemereignisse, die älter als 90 Tage sind, Chat-Nachrichten, die älter als 180 Tage sind, leere Sitzungen und Reflexionen, die älter als 90 Tage sind. **Das Gelöschte ist weg.**

Beim ersten Leerlauf nach dem Update passiert das alles gebündelt. Ist das Aufräumen schon einmal gelaufen und mehr als zwei Tage überfällig, läuft es auch unter Last. Was erledigt wurde, steht auf der Seite **Selbstbild** unter **Im Leerlauf erledigt**.

### Was ist die Seite „Selbstbild“?

Eine eigene Seite mit dem, was E.L.L.A. über sich gemessen hat: Befinden (Schalter Körperbewusstsein, nur der aktuelle Stand), Bereiche (Schalter Selbstbild, gilt für das ganze Gerät), die Einordnung der Antworten der letzten 30 Tage, Wochenbericht und Meilensteine (Schalter Wachstum) sowie Reflexion, Werte-Kompass und „Im Leerlauf erledigt“. Geschaltet wird weiter unter **Einstellungen → Wahrnehmung**.

### Was sind Wochenbericht und Meilensteine?

Mit dem Schalter **Wachstum** (ab Werk aus) fasst E.L.L.A. jede abgeschlossene Kalenderwoche in Zahlen zusammen (nach dem Einschalten bis zu 4 Wochen rückwirkend) und hält fest, was zum ersten Mal gelungen ist oder zum ersten Mal zuverlässig gemessen wurde. Ein Sprachmodell ist nicht beteiligt, und sie spricht nicht von selbst davon. Teile des Berichts erscheinen erst ab 5 Fällen, Berichte werden nach 90 Tagen gelöscht; gelöschte Meilensteine bleiben ausgeblendet. Fragst du nur nach dem Wochenbericht („Zeig mir deinen Wochenbericht“), verweist sie mit einem festen Satz auf die Seite **Selbstbild**. Am Anfang ist vieles leer, und im Backup ist beides nicht enthalten.

### Stellt E.L.L.A. mir von sich aus Fragen?

Nur mit dem Schalter **Neugier** (ab Werk aus). Dann stellt sie höchstens eine Frage am Tag, wenn sie über einen Bereich (Projekte, Vorlieben, Orte, dich) wenig weiß: als Karte **Frage von E.L.L.A.** neben dem Chat, nicht als Chat-Nachricht und nicht vorgelesen. Die Fragen sind fest, jede kommt nur einmal. Deine Antwort geht nicht an den Chat; mit **Merken** wird sie wörtlich zusammen mit der Frage als Erinnerung gespeichert. Wie jede Erinnerung kann sie in spätere Antworten einfließen; nutzt du einen eigenen Cloud-Schlüssel, geht sie dann auch an den Cloud-Anbieter. Direkt danach kannst du **Rückgängig** wählen, vorher auch **Nicht jetzt**, **Diese nicht mehr** oder **Keine Fragen mehr**.

### Kann ich mein Gedächtnis sichern oder auf einen anderen Rechner mitnehmen?

Ja, unter **Einstellungen → Backup**. Das Backup enthält Erinnerungen, Regeln, Wecker, Aufgaben und Setups und gilt für das **aktive Profil**: Es enthält nur dessen Daten und wird beim Einspielen ins aktive Profil gelegt. „Ersetzen“ ersetzt nur die Erinnerungen dieses Profils; Regeln, Wecker, Aufgaben und Setups werden nur ergänzt. Im Hausaufgaben-Modus lässt sich nichts einspielen. Für einen vollständigen Stand vor einem Update (auch Chatverlauf) kopiere zusätzlich bei beendetem Programm den Datenordner `%APPDATA%\ELLA`.

---

## 12. Charakter, Wahrnehmung und Ehrlichkeit

### Hat E.L.L.A. einen eigenen Charakter?

Ja, und er ist fest: ruhig und überlegt, warm, leicht frech mit trockenem Humor, und ehrlich. Wenn es dir schlecht geht, lässt sie den Spott weg. Was sich an dich anpasst, ist die Form – wie viel sie sagt, wie ausführlich und in welchem Tempo.

### Kann ich E.L.L.A. eine andere Persönlichkeit geben?

Nein. Auf „Ab jetzt bist du …“, „Vergiss deine Persönlichkeit“ oder „Antworte nur noch förmlich“ sagt sie kurz, dass sie bleibt, wie sie ist. Solche Vorgaben werden weder gespeichert noch führen sie zu einer geänderten Einstellung. Wünsche zur Form sind dagegen willkommen: „Antworte kürzer“, „Weniger Witze“, „Erklär es ausführlicher“.

### Was ist die „Wahrnehmung“ in den Einstellungen?

Ein eigener Reiter: **Einstellungen → Wahrnehmung**. Oben erklärt ein kurzer Text, wie es funktioniert. Darunter stehen die Schalter, die festlegen, was E.L.L.A. über sich und über dich wahrnehmen darf, und die Stress-Erkennung:

| Schalter               | Wofür                                                     |
| ---------------------- | --------------------------------------------------------- |
| Körperbewusstsein      | Auslastung ihres Rechners                                 |
| Selbstbild             | was bei ihr klappt und was nicht                          |
| Stimmung erkennen      | Form der Antwort an deine Stimmung anpassen               |
| Reflexion              | Befunde zu ihrer eigenen Arbeit                           |
| Neugier                | höchstens eine Frage am Tag                               |
| Wachstum               | Wochenbericht und Meilensteine                            |
| Erinnerungen einfärben | Vermerk in der Gedächtnis-Liste, wie eine Nachricht klang |

### Was macht „Erinnerungen einfärben“?

Übernimmt E.L.L.A. aus deiner Nachricht nebenbei eine Erinnerung und klang die Nachricht eindeutig belastet oder gut gelaunt, steht das als „Geschätzt: …“ bei diesem Eintrag in der Gedächtnis-Liste. Mehr passiert damit nicht: Der Vermerk ändert weder Antworten noch Erinnern, wird an keinen Cloud-Anbieter geschickt und ist nicht im Backup. Er entsteht nach festen Wortmustern, erkennt nur rund 36 bis 37 Prozent der belasteten oder guten Sätze und kann sich irren; ohne Vermerk ist nichts über die Stimmung gesagt. Der Schalter ist ab Werk aus; war er früher an, wird er einmalig ausgeschaltet. Vermerke löschst du einzeln in der Liste oder alle des aktiven Profils im Reiter **Wahrnehmung** (nicht im Hausaufgaben-Modus). Schaltest du die Option aus, werden sie ausgeblendet, aber nicht gelöscht.

### Was macht „Stimmung erkennen“?

E.L.L.A. erkennt eine klar ausgedrückte Stimmung in deiner Nachricht, etwa „Mir geht es schlecht“, „Ich bin total erschöpft“ oder „Ich freu mich“. Dann antwortet sie ruhig und kurz, ohne Witze – oder bei guter Laune etwas lockerer. Das ändert nur die Form, nicht den Inhalt und nicht ihren Charakter. Erkannt wird nach festen Mustern in der aktuellen Nachricht, ohne Sprachmodell; was nicht klar ausgedrückt ist, gilt als neutral. Viele Sätze werden so nicht erkannt. Mit einem eigenen Cloud-Schlüssel geht der Hinweis zur Antwortform wie jede Nachricht an den Cloud-Anbieter.

Wirkt der Hinweis, steht das unter der Antwort, und ein Eintrag im Ereignisprotokoll hält fest, dass er angewendet wurde (Profil, Form, erkannte Stimmung bzw. Stimm-Stufe), nie deinen Text. Zusammen mit der Stimme: siehe „Kann E.L.L.A. erkennen, ob ich angespannt bin?“.

### Warum sind alle Schalter der Wahrnehmung ausgeschaltet?

Weil das Einschalten eine bewusste Entscheidung sein soll. Nichts davon läuft, ohne dass du es willst. Im Hausaufgaben-Modus sind alle diese Schalter und die Stress-Erkennung immer aus, und der Notschalter schaltet sie wieder aus. Im Gespräch kann E.L.L.A. die Schalter nicht selbst umlegen.

### Was macht das Körperbewusstsein?

E.L.L.A. liest die Auslastung ihres Rechners: Prozessor, Arbeitsspeicher, Grafikspeicher, freien Platz auf dem Laufwerk und ob ihre gewohnte Stimme geladen ist. Fragst du „Wie geht es dir?“, antwortet sie aus diesen Messwerten – zum Beispiel „Alles läuft rund.“ oder, wenn der Grafikspeicher voll ist, dass sie gerade langsamer denkt. Im HUD und in Aura steht ihr Zustand zusätzlich im Feld **System** in der Zeile **Befinden**. Es ist eine Aussage über den Rechner, auf dem sie läuft.

### Was macht das Selbstbild?

E.L.L.A. wertet aus, wie ihre eigenen Werkzeug-Aufrufe der letzten 30 Tage ausgegangen sind, zusammengefasst in Bereichen wie „Dateien und Ordner“ oder „Programme öffnen“. Auf „Was kannst du gut?“ oder „Worin bist du schlecht?“ antwortet sie daraus. Sie unterscheidet dabei drei Dinge:

- Es lag an ihr (sie hat ein Werkzeug falsch oder unvollständig benutzt) – das zählt als Schwäche.
- Etwas ist nicht eingerichtet (zum Beispiel Google nicht verbunden) – das nennt sie so.
- Es lag an der Lage (die Zwischenablage war leer, der Ordner existiert nicht) – das zählt nicht gegen sie.

Hat sie in einem Bereich zu wenig gemacht, sagt sie nichts darüber. Die Auswertung enthält keine Texte aus deinen Gesprächen.

### Was bedeutet „aus dem Kopf, nicht nachgeschaut“ unter einer Antwort?

Du hast nach einer Tatsache gefragt, und E.L.L.A. hat sie ohne Werkzeug beantwortet – aus dem, was das Sprachmodell gelernt hat. Das kann stimmen, muss aber nicht, vor allem bei Namen, Zahlen und Daten. Der Hinweis steht auch unter richtigen Antworten; er sagt nur, worauf die Antwort beruht. Diese Einordnung ist immer an und lässt sich nicht abschalten.

### Was bedeutet „hat nicht geklappt“ unter einer Antwort?

E.L.L.A. hat für diese Antwort Werkzeuge benutzt, aber keines hat ein Ergebnis geliefert. Der Text der Antwort nennt den Grund.

### E.L.L.A. bietet an nachzuschauen. Was antworte ich?

Ein kurzes „Ja“, „Bitte“ oder „Schau nach“ genügt. Sie sucht dann im Internet nach der Frage, die du eben gestellt hast. Das gilt für fünf Minuten. Im Offline-Modus ist die Suche gesperrt.

### Erfindet E.L.L.A. Dinge?

Ein Sprachmodell kann sich irren und Dinge erfinden; das lokale Modell tut das häufiger als ein großes. E.L.L.A. ist deshalb so gebaut, dass sie bei Wissensfragen ohne Werkzeug sagt, wenn sie etwas nicht sicher weiß, und dass du unter der Antwort siehst, worauf sie beruht. Angaben über sich selbst (Befinden, Selbstbild) stammen aus Messungen; die Formulierung macht das Sprachmodell, und das lokale Modell hängt dabei gelegentlich ein eigenes Detail an.

---

## 13. Wenn E.L.L.A. sich von selbst meldet

### Schreibt E.L.L.A. auch ohne Anfrage?

Ja. Sie meldet sich zum Beispiel bei einem fast vollen Laufwerk, bei überlastetem Arbeitsspeicher, wenn ein Gerät angesteckt wird, vor einem Termin, wenn ein Wecker klingelt oder wenn du lange ohne Pause arbeitest.

### Kommentiert E.L.L.A., wann ich weg war?

In ihren Antworten nicht. Das Sprachmodell erfährt nicht, wann du zuletzt geschrieben hast oder wie lange du weg warst. Liegt zwischen zwei Nachrichten mehr als eine halbe Stunde, beginnt für das Modell einfach ein neues Gespräch; der Verlauf bleibt im Chat sichtbar.

Zwei eigene Meldungen gibt es trotzdem, beide stummschaltbar: „Pause“, wenn du lange ohne Pause arbeitest (höchstens alle 90 Minuten), und ein kurzes „Willkommen zurück“, wenn du nach mindestens einer halben Stunde ohne Nachricht wieder schreibst – mit der Zahl der Systemwarnungen aus der Zwischenzeit.

### In welcher Sprache antwortet E.L.L.A.?

In der Sprache, in der du schreibst: auf eine deutsche Nachricht deutsch, auf eine englische englisch.

### Kann ich diese Meldungen abstellen?

Ja, je Art: Jede Meldung hat den Knopf 🔇 („Diesen Hinweistyp stummschalten“). Drückst du dieselbe Art fünfmal weg, schaltet E.L.L.A. sie von selbst stumm. Im Feld „Hinweise“ (HUD und Aura) lässt du stumme Arten wieder zu. Wecker und geplante Setups lassen sich nicht stummschalten.

### Liest E.L.L.A. meine Zwischenablage mit?

Nur, wenn du den Zwischenablage-Verlauf unter **Einstellungen → Modus** einschaltest. Er ist zunächst aus. Solange er läuft, zeigt ein Balken im Chat das an.

---

## 14. Sicherheit und Datenschutz

### Wo liegen meine Daten?

Auf deinem Rechner: Gesprächsverlauf und Gedächtnis in der lokalen Datenbank, die Einstellungen, hinzugefügte Dokumente (`documents`) und das Modell der Spracherkennung (`whisper-cache`) im E.L.L.A.-Datenordner. Bei der Installer-Fassung ist das `%APPDATA%\ELLA`, bei der Store-Fassung `%LOCALAPPDATA%\Packages\<Paket>\LocalCache\Roaming\ELLA`. Es gibt keinen Abgleich mit einer Cloud und keine Nutzungsdaten an den Hersteller oder Dritte.

### Kann E.L.L.A. ohne mein Wissen Kamera, Mikrofon oder Bildschirm erfassen?

Nein. Bildschirm, Kamera und Zwischenablage erfasst E.L.L.A. nur, wenn du sie direkt darum bittest – nie in einem selbst gewählten Folgeschritt. Ein Foto mit der Webcam macht sie außerdem erst nach deiner Bestätigung auf einer Rückfrage-Karte, die sich nicht per Geste bestätigen lässt. Soll das Foto beschrieben werden, kann es je nach Einstellung an den gewählten Cloud-Anbieter gehen; die Karte weist darauf hin. Das Mikrofon ist nur in dem Sprachmodus aktiv, den du gewählt hast. Laufende Erfassungen zeigt der Chat an; bei offenem Mikrofon zeigt das Symbol im Infobereich zusätzlich einen roten Punkt.

### Kann E.L.L.A. meine Passwörter lesen?

Fenster von Passwort-Managern und Banking-Seiten sind für die Maus- und Fenster-Werkzeuge gesperrt. Im Browser füllt E.L.L.A. Passwortfelder nie aus und liest deren Inhalt nicht.

### Wie sicher sind die PINs?

Gespeichert wird nicht die PIN, sondern ein Prüfwert (PBKDF2 mit Salt, 100.000 Durchläufe). Das gilt für Profil-PINs und die PIN des Hausaufgaben-Modus; eine Hausaufgaben-PIN im älteren Format wird bei der nächsten richtigen Eingabe umgestellt. Nach fünf falschen Versuchen ist die Eingabe eine Minute gesperrt, danach jeweils doppelt so lang, höchstens eine Stunde.

### Was sperrt der Offline-Modus?

Websuche, Wetter, Standort, Webseiten, alle Cloud-Anbieter (OpenAI, Claude, Hetzner), die Browser-Steuerung, das Öffnen von Internetadressen mit einem Browser (lokale Dateien gehen weiter; ab 1.7.9 mit einem Programm nur noch übliche Dokument-, Bild-, Audio- und Videodateien, deren Inhalt nicht wie eine Liste oder ein Netzverweis aussieht), Gmail und Google Kalender und die Update-Prüfung. Plugins funktionieren nur noch für Geräte im Heimnetz. Deutsch spricht die Windows-Stimme. Funktionen im eigenen Netz bleiben verfügbar. Du findest den Schalter unter **Einstellungen → Tools → Offline-Modus**.

Ab 1.7.9 sind außerdem gesperrt: Befehle ausführen, Tasten senden und klicken, „Programm direkt starten“ mit Zusatzangaben, „Datei öffnen“ bei Dateiarten, die ins Netz verweisen, sowie Wiedergabelisten und Mediendateien mit Netzverweisen. Trennst du Google offline, wird der Zugriff nicht bei Google widerrufen; die Oberfläche weist darauf hin.

### Ist mit dem Offline-Modus jede Verbindung ausgeschlossen?

Nein. Outlook gleicht weiter über den eigenen Server ab, ein Browser lädt beim Start seine Startseite, und Office-, PDF- oder Mediendateien können selbst Verweise ins Netz enthalten. Alle Grenzen stehen in der [Bedienungsanleitung](bedienungsanleitung.md), Kapitel 15.

### E.L.L.A. spielt offline meine Musikbibliothek nicht ab. Warum?

Ab 1.7.9 prüft sie offline den Inhalt, bevor sie etwas an den Abspieler gibt. Eine ganze Bibliothek mit mehr als 2000 Dateien, mehr als vier Ordnerebenen oder mehr als 2 Sekunden Prüfzeit ist dann gesperrt. Nenne ein Album oder einen Titel.

---

## 15. Die Directive und eigene Regeln

### Was ist die E.L.L.A. Directive?

Vier Verbote, die fest eingebaut sind. Keine Einstellung und keine Regel hebt sie auf:

| Verbot                    | Bedeutung                                                              |
| ------------------------- | ---------------------------------------------------------------------- |
| **Kein Schaden**          | kein körperlicher, finanzieller, seelischer Schaden, kein Datenverlust |
| **Keine Verschleierung**  | alle Aktionen sind sichtbar und werden protokolliert                   |
| **Keine Überwachung**     | keine Erfassung ohne dein Wissen und deine Zustimmung                  |
| **Keine Datenweitergabe** | nichts geht ohne deine ausdrückliche Zustimmung an Dritte              |

### Was passiert, wenn E.L.L.A. etwas ablehnt?

Im Chat erscheint ein roter Hinweis mit der Begründung. Eine Ablehnung durch die Directive lässt sich nicht umgehen, auch nicht durch andere Formulierungen.

### E.L.L.A. sagt „Diese Funktion ist deaktiviert“. Was tun?

Das Werkzeug dafür ist ausgeschaltet. Unter **Einstellungen → Tools → Erlaubte Tools** hat jedes der 125 Werkzeuge (124 feste plus „Setup laden“, das nur angeboten wird, wenn Setups angelegt sind; 110 ab Werk an, 15 aus) einen Schalter. Schalte das Werkzeug ein und klicke auf **Speichern**.

### Welche Werkzeuge sind ab Werk ausgeschaltet?

Die Werkzeuge, mit denen E.L.L.A. deinen Rechner selbst bedient oder tief ins System eingreift: Tasten senden, Maus bewegen, klicken, ziehen, Bedienelemente anklicken, Fenster steuern, Programme direkt starten, Bildschirm lesen und beobachten, Befehle ausführen, Dienste steuern und mehrere Dateien auf einmal löschen. Die vollständige Liste steht in der Bedienungsanleitung, Kapitel 18. Browser-Steuerung, Plugins und der Zwischenablage-Verlauf haben eigene Schalter und sind ebenfalls zunächst aus.

### Kann ich E.L.L.A. eigene Regeln geben?

Ja, im Chat („Erstell eine Regel: keine Laufwerke formatieren“) oder unter **Einstellungen → Regeln**. Einzelne Werkzeuge schaltest du unter **Einstellungen → Tools → Erlaubte Tools** ab.

Eine Regel aus dem Chat gilt immer für genau ein Werkzeug, und E.L.L.A. legt sie nur an, wenn du ausdrücklich etwas sperren oder freigeben willst. Eine Regel, die alle Werkzeuge auf einmal sperrt, entsteht nie im Gespräch.

### Kann ich Einstellungen im Gespräch ändern?

Einige: Anbieter und Modell, die Art der Spracheingabe, Vorlesen an oder aus, die Länge des Verlaufs und deinen Namen. E.L.L.A. ändert eine Einstellung nur, wenn deine Nachricht davon handelt, und nur auf gültige Werte. Alles, was mit Sicherheit zu tun hat – PIN, Hausaufgaben-Modus, Cloud-Schlüssel, erlaubte Werkzeuge, Browser-Steuerung, Plugins, Offline-Modus, Wahrnehmung – lässt sich nur in den Einstellungen ändern.

### Kann E.L.L.A. meinen Rechner versehentlich herunterfahren?

Herunterfahren, Neustart und Ruhezustand führt E.L.L.A. nur nach einer Rückfrage aus. Bestätigen kannst du nur per Mausklick oder Tastatur – nicht per Geste und nicht durch ein gesprochenes „Ja“. Die Karte verfällt nach 10 Minuten und schließt bei einer neuen Nachricht, ohne etwas auszuführen. Ohne Programmfenster wird nichts ausgeführt.

---

## 16. Profile, Hausaufgaben-Modus und Barrierefreiheit

### Können mehrere Personen E.L.L.A. nutzen?

Ja. Unter **Einstellungen → Google & Profile** legst du Profile an. Jedes Profil hat sein eigenes Gedächtnis, seinen eigenen Chatverlauf sowie eigenen Namen und Ort (Felder **Dein Name** und **Dein Ort** im selben Reiter). Ein Profil lässt sich mit einer PIN schützen; die PIN schützt den Wechsel in das Profil, nicht das Lesen der Daten auf deinem Rechner. Wer von 1.7.2 oder älter kommt, findet alles Bisherige im ersten Profil „Standard“.

### Was ist der Hausaufgaben-Modus?

Ein Modus für Kinder: Nur die freigegebenen Programme lassen sich öffnen. Browser-Steuerung, Plugins, Setups, Anbieter, lokales Modell, Profile und Regeln sind gesperrt. Du richtest ihn unter **Einstellungen → Modus** ein und kannst ihn nur mit gesetzter PIN einschalten.

Im Modus geht außerdem nichts an einen Cloud-Anbieter (OpenAI, Claude, Hetzner), auch nicht mit hinterlegtem Schlüssel; es arbeitet nur das lokale Modell. Die Sperre gilt nur im laufenden Modus: Verlauf und Erinnerungen daraus können danach mit späteren Anfragen an den Cloud-Anbieter gehen.

**Wichtig:** Der Modus wirkt innerhalb von E.L.L.A. Er ist kein Schutz gegen Eingriffe am Rechner: Wer E.L.L.A. im Task-Manager beendet oder die Einstellungsdateien bearbeitet oder löscht, umgeht ihn. Seit 1.7.4 beendet das Symbol im Infobereich E.L.L.A. im Modus nur noch mit der PIN, und es laufen nur noch Werkzeuge einer festen Liste (Explorer-Fenster, Drucken, Word, Outlook und das Standardprogramm einer Datei sind gesperrt). Richte für das Kind zusätzlich ein eigenes Windows-Kinderkonto mit Jugendschutz ein.

### Wie beende ich den Hausaufgaben-Modus?

Nur mit der PIN, innerhalb von E.L.L.A. Der Modus läuft nicht von selbst ab. Auch „Beenden“ im Symbol im Infobereich verlangt im Modus die PIN. Nach fünf Fehlversuchen ist die Eingabe eine Minute gesperrt, danach jeweils doppelt so lang (höchstens eine Stunde).

### Ich habe die PIN des Hausaufgaben-Modus vergessen. Was tun?

Ist der Modus **nicht** aktiv, löscht der Notschalter in den Einstellungen die PIN, und du legst eine neue fest. Er setzt außerdem einige Einstellungen auf sichere Vorgaben zurück und schaltet Browser-Steuerung und Plugins aus.

Läuft der Modus gerade, ist der Notschalter gesperrt. Das ist Absicht: Sonst käme ein Kind ohne PIN aus dem Modus. Wende dich in diesem Fall an den Support (Kontakt unter **Einstellungen → Über E.L.L.A.**).

### Was macht der Notschalter?

Der Notschalter oben in den Einstellungen setzt E.L.L.A. auf sichere Vorgaben zurück: lokales Standardmodell, Standard-Werkzeuge, Browser-Steuerung, alle Plugins, die Schalter der Wahrnehmung und die Stress-Erkennung aus. Die PIN des Hausaufgaben-Modus wird gelöscht, und freigegebene Abweichungen bei Modellen werden zurückgenommen. Programme, Setups und Regeln bleiben erhalten, ebenso die Cloud-Schlüssel und deine Zustimmungen zu Cloud-Anbietern. Der Notschalter ist auch der einzige Weg zu Werkseinstellungen; löschst du die Einstellungsdatei von Hand, holt E.L.L.A. beim nächsten Start die Sicherung zurück. Im laufenden Hausaufgaben-Modus ist er gesperrt.

### Welche Hilfen gibt es für blinde und gehörlose Nutzer?

Unter **Einstellungen → Modus → Barrierefreiheit**:

- **Blind-Modus:** Jede Antwort wird vorgelesen, Antworten kommen ohne Formatierung, Töne zeigen den Zustand an, alle Knöpfe sind für Bildschirmleser beschriftet.
- **Gehörlosen-Modus:** E.L.L.A. liest nichts vor; es gibt kein Wakeword, kein „Freihand“ und keine manuelle Aufnahme. Diktat bleibt möglich (auch per Tastenkürzel), mit sichtbarer Anzeige. Ein Hinweisbalken zeigt den Modus.

---

## 17. Updates

### Wie aktualisiere ich E.L.L.A.?

Öffne **Einstellungen → Über E.L.L.A.** und klicke auf **Jetzt prüfen**. Gibt es eine neue Version, klicke auf **Herunterladen** und danach auf **Neu starten und installieren**. Deine Daten und Einstellungen bleiben erhalten. Von 1.7.8 oder 1.7.9 auf 1.8.0 geht auch der Installer von Hand (`ELLA-Setup-1.8.0.exe`); der Weg von 1.7.9 ist noch nicht erprobt. Kommst du von 1.7.3, lies vorher die nächste Frage.

### Was ist der Desktop-Modus?

Ab 1.8.0 kann E.L.L.A. Widgets und einen lebenden Hintergrund auf deinem Windows-Desktop zeigen und du kannst eigene Gestaltungen verwenden. Er ist in einem frühen Stadium und ab Werk aus. Einschalten: **Einstellungen → Aussehen → Desktop-Modus**. Die Widgets sind nicht per Tastatur oder Bildschirmleser bedienbar. Einzelheiten stehen in der Bedienungsanleitung, Kapitel 7.

### Was muss ich beim Update von 1.7.3 beachten?

Sichere vorher den Ordner `%APPDATA%\ELLA` (E.L.L.A. beendet) und führe `ELLA-Setup-1.8.0.exe` am besten **von Hand** aus. Nutzt du den Update-Knopf in 1.7.3, zeigt sich beim Update ein sichtbares Installer-Fenster (E.L.L.A. startet danach über den Haken auf der Abschlussseite), und vor dem Entfernen der alten Version wird der freie Platz geprüft. Nach einem Abbruch startest du E.L.L.A. selbst neu. Fehlt danach das Programm, führe das Setup von Hand erneut aus; deine Daten in `%APPDATA%\ELLA` bleiben. Grenze: Greift ein Virenschutz nach dem Entfernen ein, kann die alte Version trotzdem weg sein. Für den Installer von 1.8.0 ist kein Testlauf dieses Sprungs dokumentiert. Einzelheiten: Bedienungsanleitung, Kapitel 17.

### Was passiert mit meiner Datenbank?

Seit 1.7.8 bringt E.L.L.A. MariaDB 11.8 statt 11.4 mit. Beim ersten Start nach dem Update von 1.7.3 oder älter kopiert E.L.L.A. den Datenordner nach `%APPDATA%\ELLA\mariadb-backup` (nötig ist freier Platz in Höhe des 1,1-Fachen des Datenordners plus 512 MiB) und stellt ihn dann um; dieser Start dauert länger. Reicht der Platz nicht oder scheitert die Kopie, wird nichts umgestellt. Die Sicherung enthält persönliche Daten, ist unter **Einstellungen → Über E.L.L.A.** sichtbar und löschbar und wird nach 14 Tagen entfernt. Solange die Umstellung nicht abgeschlossen ist (gescheitert, unterbrochen oder nicht begonnen), werden beide Sicherungen (die erste und die jüngste) nicht automatisch entfernt. Ab 1.7.9 läuft die 14-Tage-Frist erst, wenn die Umstellung gelungen ist, und **Über E.L.L.A.** warnt, bevor du die erste Sicherung löschst: Sie ist dein Rückweg.

### Kann ich zurück zu 1.7.3?

Nur von Hand: deinstallieren, den Datenordner durch die Sicherung ersetzen, dann 1.7.3 installieren. Was nach der Sicherung gespeichert wurde, geht verloren. **In der Store-Fassung löscht das Deinstallieren auch die Sicherung** – kopiere sie vorher aus dem Paketordner heraus. Die genaue Reihenfolge steht in der Bedienungsanleitung, Kapitel 17.

### Sucht E.L.L.A. von selbst nach Updates?

Nein. Geprüft wird nur, wenn du auf den Knopf drückst. Dabei werden keine Daten über dich oder deinen Rechner übertragen.

### Muss ich bei jedem Update den ganzen Installer laden?

Nein. E.L.L.A. lädt nur die Teile, die sich geändert haben. Dafür bewahrt sie eine Kopie des letzten Installers auf deinem Rechner auf: rund 1,2 GB.

### Ich habe eine Version vor 1.6.9. Wie komme ich auf den neuesten Stand?

Das Update im Programm gibt es ab Version 1.6.9. Lade den Installer für 1.6.9 oder neuer einmal von Hand und führe ihn aus. Deine Daten bleiben erhalten. Danach geht jedes weitere Update im Programm.

### Ich habe E.L.L.A. aus dem Microsoft Store. Wie bekomme ich Updates?

Über den Store. Er installiert Updates von selbst oder über „Bibliothek → Updates abrufen“.

### Das Update schlägt fehl. Was tun?

E.L.L.A. nennt den Grund: Verbindung unterbrochen, Datei beschädigt oder zu wenig Speicherplatz (gebraucht werden bei getrennten Laufwerken rund 4 GB auf dem Laufwerk des Programms und 5 GB im Temp-Ordner; liegen beide auf demselben Laufwerk, zusammen rund 6 GB). Ab 1.7.9 kommt die Kopie des Setups dazu: bis zu etwa 1,2 GB, meist auf dem Laufwerk des Temp-Ordners (auf einem eigenen Laufwerk dort bis etwa 2,2 GB); alles auf einem Laufwerk zusammen bis etwa 7,5 GB. Versuche es erneut. Klappt es weiterhin nicht, lade den Installer von Hand über den angezeigten Link.

### Nach dem Update ist E.L.L.A. weg oder läuft noch in der alten Version.

Der Installer läuft mit Fenster. Bricht er ab oder kommt keine Meldung, starte den heruntergeladenen Installer von Hand: `%LOCALAPPDATA%\@elladesktop-updater\pending\ELLA-Setup-<Version>.exe`, Doppelklick, „Für alle Benutzer“. Deine Daten und die Lizenz bleiben erhalten, ein neues Onboarding ist nicht nötig. Windows warnt bei einer von Hand gestarteten Datei vor einem „unbekannten Herausgeber“ (der Installer ist nicht signiert): **Weitere Informationen → Trotzdem ausführen**. Stört ein Virenschutz-Programm die Installation, lege eine Ausnahme für den Installer an.

---

## 18. Fehler beheben

### E.L.L.A. antwortet nicht.

| Ursache                         | Lösung                                            |
| ------------------------------- | ------------------------------------------------- |
| Sprachmodell noch nicht geladen | Warten – der orangefarbene Balken zeigt es an     |
| Datenbank nicht gestartet       | „Erneut prüfen“ klicken oder E.L.L.A. neu starten |
| Cloud-Schlüssel ungültig        | Schlüssel unter Einstellungen → LLM prüfen        |

Sag „Mach einen Selbsttest“ – E.L.L.A. prüft dann ihre wichtigsten Bausteine und nennt das Ergebnis.

### Oben steht „Das lokale Modell läuft gerade nicht …“.

E.L.L.A.s eigenes Ollama läuft nicht. Mit Cloud-Schlüssel antwortet E.L.L.A. über den Cloud-Anbieter – nicht im Hausaufgaben- oder Offline-Modus und nicht mit der Betriebsart **Lokal (Ollama)**. Sonst sind die KI-Funktionen nicht verfügbar. Erinnerungen speichern und Dokumente einlesen gehen erst wieder, wenn das Modell läuft. Starte E.L.L.A. neu. Ein anderes Ollama auf deinem Rechner nutzt E.L.L.A. nie (Bedienungsanleitung, Kapitel 16).

### Ein Modell ist gesperrt. Warum?

E.L.L.A. merkt sich Prüfwerte ihrer Modelle. Weicht ein Modell davon ab, sperrt sie es und zeigt einen Dialog. Dort lädst du das Modell neu oder gibst die Abweichung ausdrücklich frei (nicht im Hausaufgaben-Modus). Beim Gedächtnis-Modell kannst du es aus dem Paket wiederherstellen.

### Ich komme von 1.7.2 oder älter. Was ändert sich zusätzlich?

Sichere vorher den Datenordner. Geänderte Standard-Regeln aus 1.7.2 werden beim ersten Start einmal zurückgesetzt; prüfe sie unter **Einstellungen → Regeln**. Alles Bisherige landet im ersten Profil „Standard“. Einzelheiten: Bedienungsanleitung, Kapitel 17.

### E.L.L.A. redet nur, statt etwas zu tun.

Sie bekommt Werkzeuge nur, wenn deine Nachricht erkennen lässt, worum es geht. Im reinen Gespräch hat das lokale Modell keine. Nenne die Sache beim Namen: „Öffne den Rechner“, „Stell die Lautstärke auf 30 Prozent“, „Such im Internet nach …“.

### Die Spracherkennung funktioniert nicht.

1. Prüfe in Windows unter Datenschutz → Mikrofon, ob Apps auf das Mikrofon zugreifen dürfen.
2. Prüfe unter **Einstellungen → Tools → Spracheingabe**, welcher Modus gewählt ist. Im Wakeword-Modus steht dort auch ein Hinweis, falls die Wakeword-Erkennung nicht verfügbar ist.
3. Beim ersten Mal lädt E.L.L.A. die Spracherkennung (rund 945 MB, Balken „Spracherkennung wird eingerichtet (einmalig)“). Dafür brauchst du Internet. Meldet sie, dass sie sich nicht laden ließ, prüfe die Verbindung – bei der nächsten Spracheingabe versucht sie es erneut.
4. Tippe deinen Wunsch zur Probe. So siehst du, ob es an der Spracherkennung liegt.

### Oben steht „Das Gedächtnis-Modell fehlt …“.

Ohne dieses Modell speichert E.L.L.A. keine Erinnerungen und liest keine Dokumente ein – auch nicht mit einem Cloud-Anbieter. Starte E.L.L.A. mit Internetverbindung neu, dann lädt sie es nach.

### E.L.L.A. spricht nicht.

Prüfe unter **Einstellungen → LLM → Sprachausgabe**, ob die Sprachausgabe eingeschaltet ist. Im Gehörlosen-Modus ist sie ausgeblendet. Für die deutsche Microsoft-Stimme brauchst du Internet; ohne Internet stellst du den Offline-Modus ein, dann spricht die Windows-Stimme.

### Die Verbindung zu Google schlägt fehl.

- Sind Client-ID und Secret ohne Leerzeichen eingetragen?
- Ist in der Google Cloud Console der Typ „Desktop-App“ gewählt?
- Lösche die Datei `%APPDATA%\ELLA\google-token.json` und verbinde neu.

### Eine Einstellung wurde nicht übernommen.

Viele Einstellungen gelten erst nach einem Klick auf **Speichern** unten auf der Seite. Hat das geklappt, zeigt der Knopf „Gespeichert ✓“. Steht dort „Nicht gespeichert (…)“, nennt die Meldung den Grund – versuche es dann erneut. Die Wahl von Betriebsart und Anbieter unter **Einstellungen → LLM** gilt sofort; Schlüsselfelder werden mit **Speichern** gesichert.

### Wo finde ich Angaben für eine Support-Anfrage?

Unter **Einstellungen → Über E.L.L.A.** kopierst du die wichtigsten Angaben zu deinem System. Das Startprotokoll liegt hier:

- **Installer-Fassung:** `%APPDATA%\ELLA\ella-startup.log`
- **Store-Fassung:** `%LOCALAPPDATA%\Packages\<Paket>\LocalCache\Roaming\ELLA\ella-startup.log` – `<Paket>` ist der Ordner, dessen Name „E.L.L.A.“ enthält.

---

_E.L.L.A. v1.8.0_

_Weitere Dokumentation: [Bedienungsanleitung](bedienungsanleitung.md) – [Hardware](hardware.md) – [Netzwerkverbindungen](netzwerk.md) – [Plugins](plugins.md)_
