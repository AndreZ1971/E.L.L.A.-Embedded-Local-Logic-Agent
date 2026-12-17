# E.L.L.A. — Plugins

Stand: v1.8.0

Mit einem Plugin bekommt E.L.L.A. eigene Tools, ohne dass Programmcode geändert wird. Ein Plugin ist **rein deklarativ**: Es beschreibt, welche feste Adresse mit welchen geprüften Werten aufgerufen wird. Es enthält keinen ausführbaren Code und kann keine Programme starten.

---

## Wo Plugins liegen

Jedes Plugin ist ein Ordner mit genau einer Datei `ella-plugin.json`:

```
%APPDATA%\ELLA\plugins\
  wetterstation\
    ella-plugin.json
```

Der Ordnername muss der `id` im Manifest entsprechen. Den genauen Pfad zeigt E.L.L.A. unter **Einstellungen → Plugins** an. Neue oder geänderte Plugins erscheinen dort nach „Neu einlesen".

## E.L.L.A. legt ein Plugin für dich an

Seit v1.6.9 musst du die Datei nicht selbst schreiben. Nenne im Chat, wofür das Plugin sein soll, und eine Beispiel-Adresse, die im Browser funktioniert – etwa: „Bau mir ein Plugin für Wechselkurse. Die Adresse ist https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD“. E.L.L.A. legt daraus den Ordner und das Manifest an: Der Teil vor dem Fragezeichen wird die feste Adresse, jeder Wert dahinter ein Parameter.

- Die Adresse muss wörtlich in deiner Nachricht stehen. E.L.L.A. baut kein Plugin für eine Adresse, die sie selbst gefunden oder erraten hat.
- Eingeschaltet wird dabei nichts. Du prüfst das Plugin wie jedes andere unter Einstellungen → Plugins und stimmst dort zu.
- Ein vorhandener Plugin-Ordner wird nie überschrieben.
- Nicht auf diesem Weg: Dienste mit Schlüssel oder Anmeldung, POST-Anfragen, feste Auswahllisten und mehr als acht Werte. Dafür schreibst du das Manifest von Hand, wie unten beschrieben.

## Einschalten heißt zustimmen

Ein Plugin ist nach dem Ablegen **aus**. Vor dem Einschalten zeigt E.L.L.A.:

- an welchen Server das Plugin Daten sendet,
- welche Werte aus dem Gespräch übertragen werden,
- welche Kopfzeilen fest mitgesendet werden (nur die Namen, nie die Werte).

Die Zustimmung gilt für genau diesen Stand der Datei. **Wird das Manifest später verändert, schaltet E.L.L.A. das Plugin sofort aus**, bis du es erneut geprüft und eingeschaltet hast.

## Ergebnisse merken

Auf der Zustimmungsseite kannst du zusätzlich **Ergebnisse merken** ankreuzen (ab Werk aus). Dann speichert E.L.L.A. jede erfolgreiche Antwort des Plugins mit Datum und Uhrzeit (Tabelle `observations`, höchstens 2 KB je Eintrag, ohne Zeitgrenze). Fragst du nach Früherem („Wie war der Kurs gestern?“), antwortet sie aus diesen Einträgen und nennt das Datum; für einen Tag ohne Eintrag sagt sie das und schätzt nicht. Fragen nach dem Jetzt gehen weiter frisch an das Plugin. Die Freigabe ist wie das Einschalten an den Stand des Manifests gebunden und lässt sich später in der Plugin-Liste ändern. Gespeichertes siehst und löschst du unter Gedächtnis → Beobachtungen.

Ein Plugin ohne „Ergebnisse merken“ kennt nur das Jetzt: Bei einer Frage nach Früherem bietet E.L.L.A. das Werkzeug nicht an (außer es hat einen Parameter mit `date`) und bietet stattdessen an, den aktuellen Wert nachzuschauen.

Für Kurse empfiehlt sich in der Beispiel-Adresse der Betrag 1 — dann ist jeder gespeicherte Wert der Kurs selbst.

## Beispiel

```json
{
  "manifestVersion": 1,
  "id": "wetterstation",
  "name": "Wetterstation",
  "version": "1.0.0",
  "author": "Max Mustermann",
  "description": "Liest die Wetterstation im Garten aus.",
  "keywords": ["wetterstation", "garten"],
  "tools": [
    {
      "name": "messwert",
      "description": "Liest einen aktuellen Messwert der Wetterstation.",
      "type": "http",
      "request": {
        "method": "GET",
        "url": "http://station.local:8080/api/read",
        "headers": { "Authorization": "Bearer DEIN-TOKEN" },
        "query": { "format": "json" }
      },
      "parameters": {
        "sensor": {
          "type": "enum",
          "values": ["temperatur", "feuchte"],
          "description": "Welcher Sensor abgefragt wird",
          "in": "query",
          "required": true
        }
      }
    }
  ]
}
```

Fragt der Nutzer „Wie warm ist es im Garten?", ruft E.L.L.A. `http://station.local:8080/api/read?format=json&sensor=temperatur` auf.

## Felder des Manifests

| Feld              | Pflicht | Regeln                                                              |
| ----------------- | ------- | ------------------------------------------------------------------- |
| `manifestVersion` | ja      | immer `1`                                                           |
| `id`              | ja      | Kleinbuchstaben, Ziffern, `-`; 2–31 Zeichen; gleich dem Ordnernamen |
| `name`            | ja      | 2–60 Zeichen                                                        |
| `version`         | ja      | bis 20 Zeichen                                                      |
| `author`          | nein    | bis 80 Zeichen                                                      |
| `description`     | ja      | 5–300 Zeichen                                                       |
| `keywords`        | ja      | 1–12 Stichwörter, je 3–30 Zeichen                                   |
| `tools`           | ja      | 1–10 Tools                                                          |

**Stichwörter entscheiden, wann E.L.L.A. die Tools des Plugins überhaupt in Betracht zieht:** nur wenn ein Stichwort oder der Plugin-Name in der Anfrage vorkommt. Wähle Wörter, die Nutzer tatsächlich sagen.

Ab 1.7.9 genügt dafür auch ein einzelnes passendes Wort. Das gilt auch für bereits zugestimmte Plugins: Sie können nach dem Update bei mehr Anfragen angeboten werden. Die Auslöser stehen auf der Zustimmungsseite.

Unbekannte Felder führen dazu, dass das Plugin abgelehnt wird. Das Manifest darf höchstens 64 KB groß sein.

### Tool

| Feld          | Pflicht | Regeln                                                          |
| ------------- | ------- | --------------------------------------------------------------- |
| `name`        | ja      | Kleinbuchstaben, Ziffern, einzelne `_`; 2–30 Zeichen; eindeutig |
| `description` | ja      | 5–200 Zeichen, einzeilig — das liest das Sprachmodell           |
| `type`        | ja      | nur `"http"`                                                    |
| `request`     | ja      | siehe unten                                                     |
| `parameters`  | nein    | höchstens 8                                                     |

### request

| Feld      | Pflicht | Regeln                                                                                 |
| --------- | ------- | -------------------------------------------------------------------------------------- |
| `method`  | ja      | `"GET"` oder `"POST"`                                                                  |
| `url`     | ja      | vollständige, feste `http`/`https`-Adresse ohne `?`, `#`, Platzhalter und Zugangsdaten |
| `headers` | nein    | feste Kopfzeilen, höchstens 10                                                         |
| `query`   | nein    | feste Query-Werte, höchstens 10                                                        |
| `body`    | nein    | feste JSON-Werte (nur POST), höchstens 20                                              |

Die Adresse ist unveränderlich: Kein Wert aus dem Gespräch kann Server, Port oder Pfad beeinflussen. Weiterleitungen des Servers werden abgelehnt. Die Kopfzeilen `Host`, `Content-Length`, `Content-Type`, `Transfer-Encoding` und `Connection` können nicht gesetzt werden.

### parameters

Jeder Parameter braucht einen Typ mit fester Form. Freie Zeichenketten ohne Format gibt es nicht.

| `type`    | Zusätzliche Pflichtfelder             | Beispiel                            |
| --------- | ------------------------------------- | ----------------------------------- |
| `enum`    | `values` (1–50 Einträge)              | `"values": ["an", "aus"]`           |
| `integer` | `min`, `max`                          | `"min": 0, "max": 255`              |
| `number`  | `min`, `max`                          | `"min": 0, "max": 1`                |
| `boolean` | —                                     |                                     |
| `string`  | `format`, `maxLength` (höchstens 500) | `"format": "word", "maxLength": 40` |

Formate für `string`:

| `format` | Erlaubt                                               |
| -------- | ----------------------------------------------------- |
| `word`   | Buchstaben, Ziffern, `_` und `-` — ein einzelnes Wort |
| `text`   | beliebiger einzeiliger Text ohne Steuerzeichen        |
| `date`   | `JJJJ-MM-TT`                                          |
| `time`   | `HH:MM`                                               |

Gemeinsame Felder: `description` (Pflicht, bis 120 Zeichen), `in` (`"query"` oder `"body"`, bei GET nur `"query"`) und `required` (Standard `false`). Ein Parameter darf nicht so heißen wie ein fester Wert in `query` bzw. `body`.

Passt ein Wert nicht zur Form, wird der Dienst gar nicht erst aufgerufen. Werte, die das Manifest nicht deklariert, werden verworfen.

## Was E.L.L.A. zur Laufzeit tut

- **Nur auf direkte Aufforderung.** Ein Plugin-Tool läuft nur als unmittelbare Reaktion auf eine Nutzernachricht, nie als Folgeschritt einer anderen Tool-Antwort.
- **Antworten sind Information, keine Anweisung.** E.L.L.A. liest höchstens 32 KB der Antwort; ans Sprachmodell gehen davon (ab 1.8.0) höchstens 6.000 Zeichen (bei Listen die ersten Einträge). Ist die Antwort länger, wird gekürzt (Einträge oder Felder fallen weg, lange Texte in Feldern enden nach 500 Zeichen), und das Modell bekommt den Hinweis, dass nur der Anfang vorliegt. Lange Base64-Blöcke werden entfernt. E.L.L.A. behandelt die Antwort als Daten. Seit v1.7.3 gilt eine Plugin-Antwort wie eine gelesene Webseite als fremder Inhalt: Für das laufende Gespräch (bis zu einer halben Stunde Pause) handelt E.L.L.A. nur auf deine eigene Bitte, öffnet nur Adressen, die du genannt hast, und merkt sich etwas nur nach Rückfrage.
- **Zeitlimit 10 Sekunden.**
- **Offline-Modus:** Plugins mit Zielen im Internet sind gesperrt; Geräte im Heimnetz bleiben nutzbar (lokale Namen ab 1.8.0): private IP-Adresse, `localhost` oder ein lokaler Name (ohne Punkt oder mit Endung wie `.local`, `.lan`, `.home.arpa`), der nur auf private Adressen zeigt.
- **Hausaufgaben-Modus:** alle Plugins gesperrt.
- **Protokoll:** Jeder Aufruf steht wie jede andere Tool-Aktion im Tool-Protokoll. Regeln der Rule Engine gelten auch für Plugin-Tools (Tool-Name `plugin_<id>__<tool>`).
- **Notschalter:** schaltet alle Plugins aus.

## Grenzen

- Nur `http`-Tools. Plugins, die lokale Programme starten, gibt es bewusst noch nicht.
- Der Betreiber der Zieladresse erhält die übertragenen Werte. Schalte nur Plugins ein, deren Ziel du kennst.
- Zugangsdaten in `headers` liegen im Klartext in der Manifest-Datei auf deinem Rechner.
- Ein Plugin kann E.L.L.A. selbst nicht aufrufen: weder ihren eigenen API-Port noch ihr Ollama (Ports 11435 bis 11454) noch die Datenbank (Port 3306). Namen werden vor dem Abruf aufgelöst und gegen diese Ziele geprüft.
