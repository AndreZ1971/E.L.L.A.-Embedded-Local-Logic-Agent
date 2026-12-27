# E.L.L.A. – Häufig gestellte Fragen: Plugins

Diese Datei gehört zur allgemeinen [FAQ](faq.md) und zur Anleitung `bedienungsanleitung-plugins.md`. Hier stehen nur Fragen zu Plugins. Den technischen Aufbau einer Plugin-Datei beschreibt [Plugins](plugins.md).

> **Tipp: Gib diese Datei E.L.L.A. als Dokument, dann hilft sie dir.** Füge sie unter **Einstellungen → Tools → Lokales RAG – Dokument-Wissen → Datei hinzufügen** hinzu. Danach beantwortet E.L.L.A. Fragen dazu direkt im Chat. Welche Dateien es gibt und wie das geht, steht in der [Bedienungsanleitung](bedienungsanleitung.md), Kapitel 2.

---

## 1. Grundlagen

### Was ist ein Plugin?

Ein Plugin bringt E.L.L.A. eine neue Auskunftsquelle bei, zum Beispiel Wechselkurse oder Feiertage. Es beschreibt eine Internet-Adresse und die Werte, die dorthin geschickt werden. Ein Plugin enthält kein Programm.

### Wie bekomme ich ein Plugin?

Am einfachsten baut E.L.L.A. es selbst. Nenne ihr Name, Stichwörter und eine Beispiel-Adresse, die im Browser funktioniert:

> Bau mir ein Plugin für Wechselkurse. Stichwörter: Wechselkurs, Euro, Dollar, umrechnen. Die Adresse ist https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD

Danach öffnest du **Einstellungen → Plugins**, klickst auf **Neu einlesen**, prüfst das Plugin und schaltest es ein.

### Wie schalte ich ein Plugin ein?

Öffne **Einstellungen → Plugins** und klicke auf **Neu einlesen**. Das Plugin erscheint in der Liste. Klicke auf **Prüfen und einschalten**. Du siehst, an welchen Server Daten gehen und welche Werte übertragen werden. Bist du einverstanden, klicke auf **Zustimmen und einschalten**.

### Warum muss ich ein Plugin selbst einschalten?

Damit niemand von außen – keine Webseite, kein Dokument, keine E-Mail – E.L.L.A. dazu bringen kann, Daten an einen fremden Server zu schicken. E.L.L.A. kann ein Plugin anlegen, aber nie einschalten. Vor dem Einschalten siehst du, an welchen Server Daten gehen und welche Werte übertragen werden. Die Zustimmung gilt genau für den Stand, den du gesehen hast: Wird die Plugin-Datei später verändert, schaltet E.L.L.A. das Plugin sofort aus, und du musst es neu prüfen.

### Kann ich ein Plugin für einen Dienst mit Schlüssel bauen?

Nicht über den Chat. Dienste mit Schlüssel oder Anmeldung richtest du über die Plugin-Datei von Hand ein. Der Aufbau steht in [Plugins](plugins.md).

---

## 2. Benutzen und Ergebnisse merken

### Wie frage ich ein Plugin?

Stelle deine Frage mit allen nötigen Werten, zum Beispiel „Was sind 250 Euro in Dollar?“ oder „Rechne 80 Dollar in Euro um.“ Ein Stichwort des Plugins oder sein Name muss in der Frage vorkommen.

### Warum benutzt E.L.L.A. mein Plugin nicht?

Prüfe drei Dinge: Ist das Plugin eingeschaltet? Kommt in deiner Frage eines seiner Stichwörter oder sein Name vor? Nennst du alle nötigen Werte („Was sind 250 Euro in Dollar?“)? Wurde die Plugin-Datei nach deiner Zustimmung verändert, ist das Plugin ausgeschaltet, bis du es neu prüfst.

### Kann ich fragen, wie der Kurs gestern war?

Ja, wenn du beim Einschalten des Plugins **Ergebnisse merken** angekreuzt hast (ab Werk aus). Dann speichert E.L.L.A. jede Antwort des Plugins mit Datum und Uhrzeit auf deinem Rechner und beantwortet „Wie war der Kurs gestern?“ aus diesen Werten. Für einen Tag ohne gespeicherten Wert sagt sie, dass sie nichts weiß – sie schätzt nicht. Die Werte siehst und löschst du auf der Seite **Gedächtnis** im Abschnitt **Beobachtungen**, einzeln oder alle eines Plugins.

Ohne „Ergebnisse merken“ kennt das Plugin nur das Jetzt. E.L.L.A. sagt dann ehrlich, dass sie dazu nichts gespeichert hat, und bietet an, den aktuellen Wert nachzuschauen. Ein „Ja, schau nach“ fragt genau dieses Plugin.

Tipp für Kurse: Leg das Plugin mit dem Betrag **1** an. Dann ist jeder gespeicherte Wert der Kurs selbst.

---

## 3. Wenn etwas nicht klappt

### E.L.L.A. sagt, sie hat ein Plugin angelegt, aber ich sehe es nicht. Was tun?

Klicke unter **Einstellungen → Plugins** auf **Neu einlesen**. Erscheint es dann nicht, wurde es nicht angelegt. Schreib den Wunsch noch einmal in einer einzigen Nachricht: das Wort „Plugin“, den Namen und die vollständige Adresse mit `https://` am Anfang.

### Was passiert mit Plugins im Hausaufgaben-Modus, im Offline-Modus und beim Notschalter?

Im Hausaufgaben-Modus sind Plugins gesperrt. Im Offline-Modus funktionieren sie nur für Geräte im Heimnetz. Der Notschalter schaltet alle Plugins aus. Mehr dazu in der allgemeinen [FAQ](faq.md), Kapitel 14 und 16.

---

_Weitere Dokumentation: [FAQ](faq.md) – [FAQ Desktop-Modus](faq-desktop.md) – [Anleitung Plugins](bedienungsanleitung-plugins.md) – [Plugins](plugins.md)_
