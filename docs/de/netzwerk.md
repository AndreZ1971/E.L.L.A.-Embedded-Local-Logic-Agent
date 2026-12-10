# Wann verbindet sich E.L.L.A. mit dem Internet?

Version 1.7.9 (10.12.2026).

**Keine Telemetrie. Kein Tracking. Kein Cloud-Zwang.**
E.L.L.A. sendet keine Nutzungsdaten, keine Fehlerberichte und keine Auswertungen an uns oder Dritte.

Verbindungen gibt es nur für Funktionen, die du nutzt oder einschaltest – und für die Lizenzprüfung (beim Aktivieren und danach im Regelfall höchstens alle 30 Tage; nach einem Rechnerwechsel oder einem Widerruf öfter).

---

## Übersicht aller Verbindungen

### Lizenzprüfung

| Verbindung        | Ziel         | Was wird gesendet                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Abschaltbar?                                                                                                                                                                                                                                                                                   |
| ----------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lizenzprüfung** | Lizenzserver | Bei der Aktivierung: Lizenzschlüssel, ein Hardware-Fingerabdruck (gekürzter SHA-256-Wert, vorrangig aus der Windows-Maschinenkennung MachineGuid; nur wenn sie nicht lesbar ist: aus Rechnername, Prozessorbezeichnung, Betriebssystem-Plattform und MAC-Adressen), die Nummer des verwendeten Verfahrens und die Programmversion. Bei späteren Prüfungen und beim Freigeben: das gespeicherte, signierte Lizenz-Token (nach einem Rechnerwechsel und beim Umstellen älterer Aktivierungen erneut die Angaben der Aktivierung) | Im Offline-Modus: ja — dann wird der Server nie gefragt (Aktivieren und Freigeben sind gesperrt). Sonst: beim Aktivieren und danach im Regelfall höchstens alle 30 Tage (nach einem Rechnerwechsel oder einem Widerruf öfter); ist der Server danach nicht erreichbar, bleibt die Lizenz aktiv |

### Deutsche Sprachausgabe

| Verbindung   | Ziel             | Was wird gesendet               | Abschaltbar?                                                                        |
| ------------ | ---------------- | ------------------------------- | ----------------------------------------------------------------------------------- |
| **Edge TTS** | Microsoft-Server | der Text, den E.L.L.A. vorliest | Ja: Sprachausgabe ausschalten, oder Offline-Modus – dann spricht die Windows-Stimme |

Englisch, Französisch und Spanisch spricht eine lokale Stimme (Kokoro) ohne Verbindung. Im Offline-Modus spricht E.L.L.A. Deutsch mit der in Windows eingebauten Stimme; es wird dann nichts gesendet.

### Einmalige Downloads

| Was                                                                          | Woher                                  | Größe ca.            | Wann                                                                                                         |
| ---------------------------------------------------------------------------- | -------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------ |
| Sprachmodell (Standard: `llama3.1:8b`)                                       | Ollama-Registry (`registry.ollama.ai`) | 5 GB, je nach Modell | nach der Modellwahl beim ersten Start                                                                        |
| Lokale Stimme Kokoro (EN/FR/ES)                                              | Hugging Face (`huggingface.co`)        | 80 MB                | beim ersten Start                                                                                            |
| Modell für die lokale Spracherkennung (`onnx-community/whisper-medium-ONNX`) | Hugging Face (`huggingface.co`)        | 0,9 GB               | bei der ersten Spracheingabe; ist die Spracheingabe eingeschaltet, schon beim Start. Mit Fortschrittsanzeige |

Das **Gedächtnis-Modell** `nomic-embed-text` liegt seit v1.7.1 im Installer und wird beim ersten Start ohne Verbindung übernommen. Nur wenn es trotzdem fehlt, lädt E.L.L.A. es einmalig aus der Ollama-Registry (`registry.ollama.ai`, 0,3 GB) in ihr eigenes Ollama nach.

Ohne Internet funktioniert die allererste lokale Spracheingabe nicht, weil das Modell dafür noch fehlt; ein gescheiterter Download wird bei der nächsten Aufnahme erneut versucht. Das Modell landet im Datenordner (`…\ELLA\whisper-cache`).

Das Modell für die Gestensteuerung und die Wakeword-Modelle liegen im Installer; dafür ist keine Verbindung nötig.

### Nur auf deine Anfrage

| Funktion                                                       | Ziel                            | Was wird gesendet                                                 | Im Offline-Modus |
| -------------------------------------------------------------- | ------------------------------- | ----------------------------------------------------------------- | ---------------- |
| Websuche                                                       | DuckDuckGo                      | der Suchbegriff                                                   | gesperrt         |
| Wetter                                                         | Open-Meteo                      | Ort bzw. Koordinaten                                              | gesperrt         |
| Standort                                                       | ip-api.com                      | deine Internet-Adresse (IP), unverschlüsselt – nur nach Rückfrage | gesperrt         |
| Webseite abrufen oder beschreiben                              | die genannte Adresse            | der Seitenaufruf                                                  | gesperrt         |
| Internetadresse im Browser öffnen („Datei öffnen“ mit Browser) | die genannte Adresse            | der Seitenaufruf                                                  | gesperrt         |
| Browser-Steuerung (falls eingeschaltet)                        | die Seiten, die du öffnen lässt | was ein Browser beim Surfen sendet                                | gesperrt         |
| Gmail und Google Kalender (falls verbunden)                    | Google                          | die jeweilige Abfrage                                             | gesperrt         |

### Plugins (nur eingeschaltete)

Ein Plugin fragt genau die Adresse ab, der du auf der Zustimmungsseite zugestimmt hast, und sendet nur die dort genannten Werte. E.L.L.A. kann ein Plugin anlegen, aber nie selbst einschalten. Im Offline-Modus funktionieren nur Plugins für Geräte im Heimnetz, im Hausaufgaben-Modus keine.

### Updates (nur auf Knopfdruck)

| Wann                                 | Ziel   | Was wird gesendet                                                             |
| ------------------------------------ | ------ | ----------------------------------------------------------------------------- |
| „Jetzt prüfen“ unter „Über E.L.L.A.“ | GitHub | eine Abfrage der neuesten Version – keine Daten über dich oder deinen Rechner |
| „Herunterladen“                      | GitHub | der Abruf der Update-Dateien                                                  |

E.L.L.A. prüft nie von selbst. Im Offline-Modus wird weder geprüft noch geladen. Die Fassung aus dem Microsoft Store wird über den Store aktualisiert.

### Cloud-Anbieter (nur mit eigenem Key und deiner Zustimmung)

Seit 1.7.9 kann E.L.L.A. drei Cloud-Anbieter ansprechen, jeweils mit deinem eigenen Key. Lokal (Ollama) bleibt die Vorgabe; die Cloud ist deine bewusste Entscheidung. Du wählst unter **Einstellungen → LLM** den Anbieter und das Modell je Anbieter.

| Anbieter             | Ziel                    | Hinweis                                                     |
| -------------------- | ----------------------- | ----------------------------------------------------------- |
| OpenAI               | `api.openai.com`        |                                                             |
| Claude (Anthropic)   | `api.anthropic.com`     | eigene Schnittstelle des Anbieters, Key im Kopf `x-api-key` |
| Hetzner AI Inference | `inference.hetzner.com` | OpenAI-kompatible Schnittstelle                             |

Die Betriebsart unter **Einstellungen → LLM** bestimmt, wann ein Cloud-Anbieter genutzt wird. Die Wahl von Betriebsart und Anbieter gilt sofort, ohne Speichern; Schlüsselfelder werden mit „Speichern“ gesichert.

- **Auto (lokal zuerst — Cloud nur, wenn Ollama nicht läuft)** (Vorgabe): zuerst lokal, die Cloud nur als Ausweichlösung – und nur, wenn für den gewählten Anbieter ein Key hinterlegt ist und du zugestimmt hast
- **Cloud** (intern: Cloud zuerst): Antworten kommen vom gewählten Cloud-Anbieter, unabhängig davon, welcher es ist
- **Lokal (Ollama)**: nur lokal, ein Cloud-Anbieter wird nie benutzt

Was wohin geht:

| Wann                                                                        | Was wird gesendet                                                                                                                          | Ziel                                                                                                                           |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| Chat (Betriebsart „Cloud“, oder Ausweichlösung bei „Auto“)                  | deine Nachricht samt Verlauf und dem, was E.L.L.A. dafür heranzieht: passende Erinnerungen, gelesene Dokumente, im Browser gelesene Seiten | der gewählte Anbieter                                                                                                          |
| Bildanalyse                                                                 | das Bild oder Bildschirmfoto                                                                                                               | der gewählte Anbieter                                                                                                          |
| Spracherkennung (nur bei Betriebsart „Cloud“ oder wenn die lokale ausfällt) | die Tonaufnahme                                                                                                                            | **nur OpenAI**, und nur wenn OpenAI der gewählte Anbieter ist; bei Claude und Hetzner erkennt E.L.L.A. die Sprache lokal       |
| Websuche über OpenAI                                                        | der Suchbegriff                                                                                                                            | **nur OpenAI**, und nur wenn OpenAI der gewählte Anbieter ist; bei Claude und Hetzner nur DuckDuckGo (auch als Ausweichlösung) |
| Seite „Multi-Agenten“                                                       | die Anfragen der Agenten (läuft über den gewählten Cloud-Anbieter)                                                                         | der gewählte Anbieter                                                                                                          |
| Modell-Liste laden, Modell prüfen                                           | eine Abfrage mit deinem Key                                                                                                                | der gewählte Anbieter                                                                                                          |

**Nie in die Cloud:** Die Einbettungen für Gedächtnis und Dokumente (Embeddings) rechnet immer das lokale Modell `nomic-embed-text`, bei jedem Anbieter.

Ohne hinterlegten Key und ohne deine ausdrückliche Zustimmung geht nichts an einen Anbieter. Die Zustimmung gilt je Anbieter. Wer schon vor 1.7.9 einen OpenAI-Key hinterlegt hatte, gilt für OpenAI einmalig als zugestimmt. Der Notschalter lässt Zustimmungen und Keys stehen. Keys werden in den Einstellungen verdeckt angezeigt und stehen nie im Protokoll.

Jede Anfrage an einen Cloud-Anbieter wird gezählt und im Dashboard sowie im Feld „Cloud-Anfragen“ angezeigt, aufgeschlüsselt nach Anbieter; ältere Zählungen gelten als OpenAI. Die Zustimmung erteilst du in einer Kachel im Reiter LLM. Fehlt sie bei Betriebsart „Cloud“, antwortet E.L.L.A. lokal und zeigt im Chat einen festen Hinweis.

**Bei Fehlern:** Meldet ein Anbieter einen Fehler (z. B. zu viele Anfragen, ein erreichtes Verbrauchslimit oder einen Ausfall), zeigt E.L.L.A. eine feste Meldung und antwortet im selben Zug mit dem lokalen Modell. Danach pausiert der Anbieter kurz. Die Antworttexte des Anbieters zeigt E.L.L.A. nicht an.

**Übersetzen und Zusammenfassen:** Mit der Betriebsart **Cloud** geht der Text direkt an den gewählten Cloud-Anbieter. Mit **Auto** rechnet zuerst das lokale Modell; scheitert das und ist ein Key hinterlegt (und zugestimmt), geht der Text an den Cloud-Anbieter. Mit **Lokal (Ollama)** nie. Ist das lokale Modell wegen einer Modell-Abweichung gesperrt, gibt es keinen Ausweg über die Cloud.

**Hausaufgaben-Modus:** Es gibt zu keinem Cloud-Anbieter eine Verbindung – kein Chat, keine Gedächtnis-Auswertung, keine Bildanalyse, keine Websuche über OpenAI, keine Textdienste, kein Schach, keine Multi-Agenten, keine Modellliste, keine Spracherkennung über OpenAI. Steht die Betriebsart auf **Cloud**, kann dann erstmals das lokale Spracherkennungsmodell von Hugging Face geladen werden (nicht im Offline-Modus). Nach dem Ende des Modus können Verlauf und Erinnerungen daraus mit späteren Anfragen an den Cloud-Anbieter gehen.

**Merken:** Auch beim Merken bleibt **Auto** zuerst lokal. Zum Auswerten geht dein Satz nur an einen Cloud-Anbieter, wenn „Cloud“ gewählt ist oder die Antwort selbst aus der Cloud kam. Dabei werden erkannte Passwörter, Zugangsschlüssel, Konto- und Kartennummern und E-Mail-Adressen vorher geschwärzt (Mustererkennung, keine Garantie). Der Chat selbst wird dadurch nicht geschwärzt.

**Mit Verlauf bzw. Erinnerungen** können außerdem an den Cloud-Anbieter gehen: der Hinweis zur Antwortform aus Text und Stimme, gespeicherte Neugier-Antworten und ein im Gespräch gezeigter Reflexionsbericht. Nicht an einen Cloud-Anbieter gehen die Stimmungsvermerke („Erinnerungen einfärben“). Wochenbericht und Meilensteine entstehen ohne Sprachmodell; die Seite „Multi-Agenten“ erhält den Reflexionsbericht nicht.

**Webcam:** Soll ein Foto beschrieben werden, kann es je nach Einstellung an den gewählten Cloud-Anbieter gehen; die Rückfrage-Karte vor der Aufnahme sagt das.

Alle Schutzprüfungen von E.L.L.A. (Werkzeug nicht angeboten, Überwachung, Automation, Fremdinhalt, Herkunft, Directive) laufen vor dem Versand und gelten für jeden Anbieter gleich.

---

## Was der Offline-Modus sperrt

Der Schalter unter **Einstellungen → Tools → Offline-Modus** sperrt:

- Websuche, Wetter, Standort und das Abrufen von Webseiten
- alle Anfragen an Cloud-Anbieter (OpenAI, Claude, Hetzner)
- die Browser-Steuerung
- das Öffnen einer Internetadresse (`http://`, `https://`) mit einem Browser über „Datei öffnen“ – lokale Dateien öffnet E.L.L.A. weiterhin; ab 1.7.9 mit einem Programm nur noch übliche Dokument-, Bild-, Audio- und Videodateien, deren Inhalt nicht wie eine Liste oder ein Netzverweis aussieht
- Gmail und Google Kalender (auch das Verbinden eines Google-Kontos)
- Plugins für Dienste im Internet
- die Update-Prüfung und den Update-Download
- die deutsche Microsoft-Stimme – stattdessen spricht die Windows-Stimme
- die Lizenzprüfung beim Server – der Server wird nie gefragt, eine bereits aktive Lizenz bleibt aktiv

Weiter verfügbar bleiben die Funktionen im eigenen Netz (Geräte im Netzwerk, Verbindungen) und Plugins für Geräte im Heimnetz.

**Ab 1.7.9 außerdem gesperrt:**

- Befehle (`run_command`)
- Tasten und Klicks (`send_keys`, `click_at`, `click_element`, `drag_drop`)
- Programme mit Zusatzangaben starten (`launch_app` mit Argumenten)
- „Datei öffnen“ bei Dateiarten, die ins Netz verweisen
- Wiedergabelisten und Mediendateien mit Netzverweisen (der Inhalt wird vor der Übergabe an den Abspieler geprüft)

In 1.7.8 waren diese Wege nicht gesperrt.

**Google trennen:** Im Offline-Modus gibt es dabei keinen Netzaufruf, der Zugriff wird also nicht bei Google widerrufen. Die Oberfläche weist darauf hin.

**Grenzen (Stand 1.7.9):**

- Outlook gleicht weiter über den eigenen Server ab.
- Programme lassen sich ohne Zusatzangaben starten; ein Browser lädt dann seine Startseite.
- Office-, PDF- und Mediendateien können selbst Verweise ins Netz enthalten. „Datei öffnen“ ohne Programm prüft Dokumente und Bilder nicht.
- Eine Datei kann zwischen Prüfung und Start ausgetauscht werden.
- Eine Mediendatei, in der Listentext erst nach den Mediendaten steht, gilt als Medium.
- Die Prüfung liest auch OneDrive-Platzhalter und Netzlaufwerke unter den Musik-Orten.
- Eine ganze Bibliothek mit mehr als 2000 Dateien, mehr als vier Ordnerebenen oder mehr als 2 Sekunden Prüfzeit ist gesperrt; Album oder Titel gehen.
- Die in Ordnern übersprungenen Dateiarten setzen die VLC-Voreinstellung `ignore-filetypes` voraus.

---

## Zusammenfassung

E.L.L.A. arbeitet im Kern lokal. Verbindungen nach außen gibt es nur für:

1. die Lizenzprüfung (beim Aktivieren und danach im Regelfall höchstens alle 30 Tage; nach einem Rechnerwechsel oder einem Widerruf öfter)
2. die deutsche Sprachausgabe (Microsoft), außer im Offline-Modus
3. Online-Funktionen, die du nutzt (Websuche, Wetter, Standort, Webseiten, Browser, E-Mail)
4. Plugins, denen du zugestimmt hast
5. Cloud-Anbieter (OpenAI, Claude, Hetzner) mit deinem eigenen Key und deiner Zustimmung
6. Updates auf Knopfdruck
7. einmalige Downloads der Modelle
