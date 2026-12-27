# E.L.L.A. – Bedienungsanleitung: Plugins

Dieser Teil ist für dich, wenn E.L.L.A. Auskünfte aus einem Dienst im Internet oder im Heimnetz holen soll, zum Beispiel Wechselkurse oder Feiertage. Er gehört zur allgemeinen [Bedienungsanleitung](bedienungsanleitung.md), in der Installation, Einstellungen und Chat erklärt sind. Die Hinweise zu langen Antworten gelten ab 1.8.0.

> **Tipp: Gib diese Datei E.L.L.A. als Dokument, dann hilft sie dir.** Füge sie unter **Einstellungen → Tools → Lokales RAG – Dokument-Wissen → Datei hinzufügen** hinzu. Danach beantwortet E.L.L.A. Fragen dazu direkt im Chat. Welche Dateien es gibt und wie das geht, steht in der [Bedienungsanleitung](bedienungsanleitung.md), Kapitel 2.

## Plugins – E.L.L.A. etwas Neues beibringen

### Was ist ein Plugin?

Ein Plugin bringt E.L.L.A. eine neue Auskunftsquelle bei. Es beschreibt eine Internet-Adresse, an der es bestimmte Daten gibt, und welche Werte dorthin geschickt werden. Ein Plugin enthält kein Programm – es kann auf deinem Rechner nichts ausführen.

Viele Dienste im Internet bieten solche Adressen an, zum Beispiel für Wechselkurse oder Feiertage. Auch Geräte im eigenen Heimnetz haben oft eine.

### Beispiel: Wechselkurse

Der Dienst Frankfurter liefert Wechselkurse der Europäischen Zentralbank. Diese Adresse nennt den Kurs für 1 Euro in Dollar:

```
https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD
```

Öffnest du sie im Browser, siehst du das Ergebnis als Text. Genau so eine Adresse braucht E.L.L.A.

**Schritt 1 – E.L.L.A. baut das Plugin.** Schreib in den Chat:

> Bau mir ein Plugin für Wechselkurse. Stichwörter: Wechselkurs, Euro, Dollar, Franken, Pfund, umrechnen. Die Adresse ist https://api.frankfurter.dev/v1/latest?amount=1&base=EUR&symbols=USD

E.L.L.A. legt das Plugin an. Sie erkennt selbst, dass sich Betrag, Ausgangswährung und Zielwährung ändern können.

**Schritt 2 – Du prüfst und schaltest ein.** Öffne **Einstellungen → Plugins** und klicke auf **Neu einlesen**. Das Plugin erscheint in der Liste. Klicke auf **Prüfen und einschalten**. Du siehst, an welchen Server Daten gehen und welche Werte übertragen werden. Bist du einverstanden, klicke auf **Zustimmen und einschalten**.

**Schritt 3 – Fragen.**

- „Was sind 250 Euro in Dollar?“
- „Rechne 80 Dollar in Euro um.“
- „Wie viel sind 1000 Euro in Schweizer Franken?“

Der Reiter **Plugins** in den Einstellungen zeigt diese drei Schritte auch als Kurzanleitung, mit einem Beispiel zum Kopieren.

### Ergebnisse merken

Beim Einschalten kannst du **Ergebnisse merken** ankreuzen (ab Werk aus). Dann speichert E.L.L.A. jede Antwort des Plugins mit Datum und Uhrzeit auf deinem Rechner. Später kannst du nach Früherem fragen:

- „Wie war der Euro-Dollar-Kurs gestern?“
- „Was waren 250 Euro vor zwei Tagen in Dollar?“

Fragst du nach dem Jetzt, fragt E.L.L.A. das Plugin wie immer frisch. Für einen Tag ohne gespeicherten Wert sagt sie, dass sie nichts weiß – sie schätzt nicht. Die gespeicherten Werte siehst und löschst du unter **Gedächtnis → Beobachtungen**.

Tipp für Kurse: Leg das Plugin mit dem Betrag **1** an (wie im Beispiel oben). Dann ist jeder gespeicherte Wert der Kurs selbst. Mit einem anderen Betrag, etwa 250, gilt der gespeicherte Wert nur für diesen Betrag – auf „Wie war der Kurs gestern?“ nannte das lokale Modell dann den Betrag für 250 Euro als Kurs.

Ohne „Ergebnisse merken“ kennt ein Plugin nur das Jetzt. Auf „Wie war der Kurs gestern?“ sagt E.L.L.A. dann, dass sie dazu nichts weiß, und bietet an, den aktuellen Wert nachzuschauen.

### Warum du selbst einschalten musst

E.L.L.A. kann ein Plugin anlegen, aber **niemals selbst einschalten**. Das ist Absicht: Niemand von außen – keine Webseite, kein Dokument, keine E-Mail – kann E.L.L.A. dazu bringen, heimlich Daten an einen fremden Server zu schicken. Erst wenn du die Zustimmung gegeben hast, wird ein Plugin benutzt.

Die Zustimmung gilt genau für den Stand, den du gesehen hast. Wird die Plugin-Datei später verändert, schaltet E.L.L.A. das Plugin sofort aus, und du musst es neu prüfen.

### Zum Nachbauen

Nach demselben Muster baust du weitere Plugins:

**Feiertage** (Beispiel für Berlin im Jahr 2027):

> Bau mir ein Plugin für Feiertage. Stichwörter: Feiertag, Feiertage, frei. Die Adresse ist https://feiertage-api.de/api/?jahr=2027&nur_land=BE

Danach: „Welche Feiertage gibt es 2027 in Berlin?“ oder „Welche Feiertage hat Bayern 2028?“ – Die Kürzel der Bundesländer bestehen aus zwei Buchstaben, zum Beispiel BE für Berlin, BY für Bayern, NW für Nordrhein-Westfalen.

**Geräte im Heimnetz:** Hat eine Wetterstation, eine schaltbare Steckdose oder eine Heizungssteuerung eine Adresse im Heimnetz, die Messwerte liefert, funktioniert das genauso. Im Heimnetz sind auch Adressen erlaubt, die mit `http://` beginnen.

**Lange Antworten (ab 1.8.0):** Von der Antwort eines Dienstes gehen bis zu 6.000 Zeichen ans Sprachmodell, mit einem Cloud-Anbieter also an diesen. Ist die Antwort länger, erfährt das Modell, dass nur der Anfang vorliegt.

### Tipps

- **Nenne Stichwörter.** E.L.L.A. benutzt ein Plugin nur, wenn in deiner Frage eines seiner Stichwörter oder sein Name vorkommt. Nenne beim Bauen die Wörter, die du später benutzen wirst. Ab 1.7.9 genügt auch ein einzelnes passendes Wort, auch bei bereits zugestimmten Plugins; die Auslöser stehen auf der Zustimmungsseite.
- **Frag vollständig.** „Was sind 250 Euro in Dollar?“ funktioniert zuverlässig. Bei „Wie steht der Euro?“ fehlen Werte, und E.L.L.A. greift eher zur Websuche.
- **Die Adresse muss in deiner Nachricht stehen.** E.L.L.A. baut ein Plugin nur für eine Adresse, die du ihr selbst nennst, vollständig und mit `https://` am Anfang.
- **Am besten eignen sich Adressen mit Werten.** Eine Adresse, in der Betrag, Jahr oder Ort stehen, gibt E.L.L.A. eine klare Aufgabe. Liefert eine Adresse nur eine lange Liste ohne Auswahl, benutzt E.L.L.A. das Plugin seltener und findet den passenden Wert schlechter.
- **Doppelte Fähigkeiten vermeiden.** Wetter, Websuche und Uhrzeit kann E.L.L.A. schon. Ein Plugin für dasselbe wird selten benutzt.

### Grenzen

- Dienste, die einen Schlüssel oder eine Anmeldung verlangen, kann E.L.L.A. nicht selbst einrichten. Dafür gibt es die Plugin-Datei von Hand.
- Öffentliche Adressen müssen mit `https://` beginnen.
- Leitet ein Dienst auf eine andere Adresse um, schlägt die Abfrage fehl. Nimm dann die neue Adresse.
- Im Hausaufgaben-Modus sind Plugins gesperrt. Im Offline-Modus funktionieren nur Plugins für Geräte im Heimnetz.
- Antworten eines Plugins behandelt E.L.L.A. als reine Information. Sie können E.L.L.A. keine Anweisungen geben.

### Für Fortgeschrittene

Ein Plugin ist ein Ordner mit einer Datei `ella-plugin.json`. Mit **Ordner öffnen** in den Einstellungen gelangst du dorthin. Die Datei lässt sich von Hand schreiben und anpassen, zum Beispiel für Dienste mit Schlüssel oder mit festen Auswahllisten. Der genaue Aufbau steht in [Plugins](plugins.md).
