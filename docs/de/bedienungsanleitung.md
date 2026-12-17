# E.L.L.A. – Bedienungsanleitung

Version 1.8.0 – Stand: 17.12.2026

1.8.0 bringt den Desktop-Modus (frühes Stadium, ab Werk aus); 1.7.9 hatte Claude und Hetzner als weitere Cloud-Anbieter gebracht. Wenn du von 1.7.3 oder älter kommst, lies vor dem Update Kapitel 17.

Diese Anleitung erklärt, wie du E.L.L.A. einrichtest und benutzt. Jeder Abschnitt steht für sich – du kannst an jeder Stelle einsteigen.

**Tipp:** Du kannst diese Anleitung E.L.L.A. selbst zu lesen geben. Danach beantwortet sie Fragen zur Bedienung direkt im Chat. Wie das geht, steht in Kapitel 2.

---

## 1. Was ist E.L.L.A.?

E.L.L.A. steht für _Embedded Local Logic Agent_. Sie ist ein persönlicher KI-Assistent für Windows 10 und 11, der auf deinem eigenen Rechner läuft. Du schreibst oder sprichst mit ihr in normalem Deutsch, und sie erledigt Dinge am PC: Programme öffnen, Dateien finden, Dokumente lesen, Termine anlegen, im Internet nachschlagen und vieles mehr.

Das Sprachmodell läuft lokal über Ollama. Deine Gespräche, dein Gedächtnis und deine Einstellungen bleiben auf deinem Rechner. Einige Funktionen brauchen das Internet (zum Beispiel Wetter, Websuche und die deutsche Stimme). Welche das genau sind, steht in Kapitel 19 und ausführlich unter [Netzwerkverbindungen](netzwerk.md).

Optional kannst du einen eigenen Schlüssel für einen Cloud-Anbieter hinterlegen: OpenAI, Claude (Anthropic) oder Hetzner AI Inference. Dann kann E.L.L.A. zusätzlich ein Modell dieses Anbieters nutzen, etwa auf Rechnern ohne starke Grafikkarte. Lokal bleibt der Standard; vor der ersten Nutzung eines Anbieters fragt E.L.L.A. dich um Zustimmung (Kapitel 16).

---

## 2. E.L.L.A. diese Anleitung beibringen

E.L.L.A. kann Dokumente lesen und sich deren Inhalt merken. Wenn du ihr diese Anleitung und die FAQ gibst, kennt sie sich selbst am besten und beantwortet Fragen wie „Wie stelle ich das Erscheinungsbild um?“ oder „Wie lege ich ein Plugin an?“ direkt im Chat.

So geht es:

1. Lade die Dateien `bedienungsanleitung.md` und `faq.md` aus dem öffentlichen E.L.L.A.-Projekt bei GitHub: <https://github.com/AndreZ1971/E.L.L.A.-Embedded-Local-Logic-Agent/tree/main/docs/de>. Klicke dort die Datei an und dann oben rechts auf das Download-Symbol („Download raw file“). Speichere beide in einem Ordner auf deinem Rechner, zum Beispiel unter `Dokumente\ELLA`.
2. Öffne **Einstellungen → Tools** und gehe zum Abschnitt **Lokales RAG – Dokument-Wissen**.
3. Klicke unter **Einzelne Dokumente** auf **Datei hinzufügen** und wähle die Datei aus. Wiederhole das für die zweite Datei.
4. E.L.L.A. liest die Dateien ein und meldet sich im Chat, wenn sie fertig ist.

Danach kannst du einfach fragen. E.L.L.A. zieht die passenden Stellen automatisch heran.

Im öffentlichen Projekt stehen immer die Fassungen zur neuesten Version, dazu die Liste der Neuerungen. Nach einem Update lohnt es sich, die neuen Fassungen zu laden und noch einmal hinzuzufügen. So lernt E.L.L.A. auch die neuen Funktionen kennen.

---

## 3. Installation und erster Start

### Installation

1. Führe die Setup-Datei `ELLA-Setup-<Version>.exe` aus.
2. Wähle den Installationsort. Vorgabe ist `C:\Program Files\E.L.L.A`.
3. Der Installer bringt alles mit, was E.L.L.A. braucht. Du musst nichts zusätzlich installieren.

Die Installation dauert einige Minuten, weil die Datenbank, Ollama, das Gedächtnis-Modell und weitere Bausteine mitgeliefert werden. Je nach Windows-Einstellung kann beim Start des Installers ein Sicherheitshinweis von Windows erscheinen.

E.L.L.A. gibt es auch im Microsoft Store. Die Store-Fassung wird über den Store installiert und aktualisiert.

Nicht im Paket ist die lokale Spracherkennung. E.L.L.A. lädt sie einmalig, wenn du zum ersten Mal sprichst (Kapitel 6).

### Der erste Start

Beim ersten Start führt dich E.L.L.A. durch die Einrichtung:

1. **Sprache** – Deutsch oder Englisch für die Oberfläche.
2. **Nutzungsbedingungen** – die EULA lesen und annehmen.
3. **Lizenz** – deinen Lizenzschlüssel eingeben (`ELLA-XXXX-XXXX-XXXX-XXXX`).
4. **Name** – wie E.L.L.A. dich ansprechen soll.
5. **Directive** – die vier Grundregeln, an die sich E.L.L.A. immer hält (Kapitel 18).
6. **Hardware und Sprachmodell** – E.L.L.A. liest Prozessor, Grafikkarte und Arbeitsspeicher und schlägt ein passendes Sprachmodell vor. Du bestätigst den Vorschlag oder wählst anders, auch ganz ohne lokales Modell. Es wird kein Sprachmodell geladen, bevor du zugestimmt hast; danach läuft der Download im Hintergrund.
7. **Stimme** – vier Stimmen in Deutsch, Englisch, Spanisch und Französisch, jeweils mit Hörprobe.
8. **Standort** – für Wetter und lokale Auskünfte. Dieser Schritt lässt sich überspringen.

Der erste Start dauert länger als die folgenden, weil E.L.L.A. dabei ihre Datenbank einrichtet. Auf langsamen Rechnern kann das einige Minuten dauern – E.L.L.A. wartet so lange.

Kommt E.L.L.A. trotzdem nicht in Gang, zeigt sie einen Fehlerbildschirm: „E.L.L.A. startet nicht“ oder „Einstellungen ließen sich nicht laden“. Deine Einstellungen und Daten sind dann nicht verloren, und die Einrichtung beginnt nicht von vorn. Klicke auf **Erneut prüfen** oder starte E.L.L.A. neu. Der Bildschirm nennt auch den Pfad zum Startprotokoll (Kapitel 21).

### Der einmalige Modell-Download

Nach der Einrichtung lädt E.L.L.A. einmalig das gewählte Sprachmodell herunter. Das Standardmodell ist etwa 5 GB groß. Ein Balken zeigt den Fortschritt: geladene Menge, Geschwindigkeit, Prozent und die geschätzte Restzeit. Du kannst E.L.L.A. in dieser Zeit schon ansehen, antworten kann sie erst nach dem Download.

Bricht die Verbindung ab, setzt E.L.L.A. den Download an der Stelle fort, an der er stehen geblieben ist.

Das Gedächtnis-Modell, mit dem E.L.L.A. Erinnerungen und Dokumente einordnet, bringt sie selbst mit. Es muss nicht geladen werden (Kapitel 5).

### Mit Windows starten

Ab Werk startet E.L.L.A. nicht automatisch mit Windows. So schaltest du das ein:

- **Installer-Fassung:** Klicke mit der rechten Maustaste auf das E.L.L.A.-Symbol im Infobereich der Taskleiste und setze das Häkchen bei **Autostart**.
- **Store-Fassung:** Hier entscheidet Windows. Öffne in Windows **Einstellungen → Apps → Autostart** und schalte E.L.L.A. dort ein (oder im Task-Manager unter **Autostart-Apps**). Im Menü des E.L.L.A.-Symbols im Infobereich öffnet **Autostart (Windows-Einstellungen) …** diese Seite direkt.

### Die Lizenz

Ohne aktive Lizenz arbeitet E.L.L.A. nicht. Statt des Chats siehst du das Lizenzfenster, in dem du deinen Schlüssel einträgst. Der Schlüssel hat das Format `ELLA-XXXX-XXXX-XXXX-XXXX`; Groß- und Kleinschreibung und Leerzeichen sind egal. Hat sich beim Eintragen etwas verschoben, sagt dir E.L.L.A. sofort, dass das Format nicht stimmt, ohne den Lizenzserver zu fragen.

Hat die Aktivierung geklappt und die Einrichtung ist schon abgeschlossen, landest du direkt im Chat.

**Wenn das Lizenzfenster mit einem Hinweis erscheint**, steht der Grund über dem Eingabefeld:

- **Widerrufen:** Die Lizenz wurde widerrufen. Du kannst einen anderen Schlüssel eintragen.
- **Nicht bestätigt:** Die Lizenz ließ sich nicht prüfen. Trage den Schlüssel noch einmal ein.
- **Anderes Gerät:** Die Lizenz war für ein anderes Gerät eingerichtet, und die Frist für die neue Zuordnung ist abgelaufen. Trage den Schlüssel hier noch einmal ein.
- **Ältere Aktivierung:** Aktivierungen aus älteren Versionen laufen am 30.06.2027 aus. Trage deinen Schlüssel noch einmal ein, dann wird er neu geprüft.

**Rechnerwechsel und Kulanz.** Bemerkt E.L.L.A., dass die Lizenz für ein anderes Gerät eingerichtet wurde (zum Beispiel nach einem Umzug auf einen neuen Rechner oder größeren Hardwaretausch), läuft sie 30 Tage normal weiter und versucht, die Lizenz neu zuzuordnen. Einmal zu Beginn erscheint dazu ein Streifen mit der Restzeit; unter **Einstellungen → Über E.L.L.A. → Lizenz** steht sie dauerhaft. Klappt die Zuordnung nicht, gib die Lizenz auf dem alten Gerät frei und aktiviere sie hier neu. Konnte E.L.L.A. den Lizenzserver in dieser Zeit gar nicht erreichen, sperrt sie dich nicht.

**Kein Netz, kein Server.** Ist der Lizenzserver nicht erreichbar, bleibt die Lizenz aktiv. Gesperrt wird nur, wenn die Lizenz widerrufen ist, die Prüfung fehlschlägt oder eine Frist (Kulanz, Stichtag) abgelaufen ist. Die Sperre ist eine Ehrlichkeits-Sperre, kein Kopierschutz.

**Offline-Modus.** Im Offline-Modus fragt E.L.L.A. den Lizenzserver nie. Aktivieren, Schlüssel ändern und Freigeben sind dann gesperrt. Landest du im Offline-Modus im Lizenzfenster, steht dort der Knopf **Offline-Modus ausschalten**. Danach kannst du ihn wieder einschalten.

**Schlüssel ändern und Lizenz freigeben** findest du unter **Einstellungen → Über E.L.L.A. → Lizenz**:

- **Schlüssel ändern:** Dein bisheriger Schlüssel bleibt gültig, bis der neue geprüft und angenommen ist. Danach gibt E.L.L.A. den alten für dieses Gerät beim Server frei. Gelingt das nicht, sagt sie es, und der Platz des alten Schlüssels bleibt belegt.
- **Lizenz auf diesem Gerät freigeben:** zum Beispiel vor einem Umzug auf einen neuen Rechner. E.L.L.A. ist danach hier nicht mehr aktiviert. Ist das Gerät gerade nicht online, wird die Lizenz nur hier entfernt, und beim Server bleibt der Platz belegt.

Ist ein Schlüssel schon auf allen erlaubten Geräten aktiv, gib die Lizenz auf einem anderen Gerät frei und versuche es danach noch einmal.

---

## 4. Mit E.L.L.A. chatten

Schreib einfach in normalem Deutsch. Es gibt keine Befehle und keine besondere Schreibweise.

Beispiele:

- „Wie wird das Wetter morgen?“
- „Öffne Chrome und Spotify.“
- „Fasse diese PDF zusammen.“
- „Wie viel Speicherplatz ist noch frei?“

### Was du im Chat siehst

- **Werkzeug-Hinweise:** Unter jeder Antwort steht, welche Werkzeuge E.L.L.A. benutzt hat. So siehst du immer, was sie getan hat.
- **Roter Hinweis:** Lehnt E.L.L.A. etwas ab, weil es gegen die Directive oder eine deiner Regeln verstößt, erscheint ein roter Hinweis mit der Begründung.
- **Rückfrage:** Vor folgenreichen Aktionen (zum Beispiel Dateien löschen, Herunterfahren oder ein Foto mit der Webcam) fragt E.L.L.A. nach und wartet auf deine Bestätigung. Die Rückfrage zeigt den ganzen Text, auch bei langen Befehlen oder Listen; in allen Erscheinungsbildern, auch in Aura. Eine Bestätigung gilt nur für genau die gezeigte Rückfrage. Die Karte verfällt nach 10 Minuten, und sie schließt, sobald du eine neue Nachricht sendest; ausgeführt wird dabei nichts.
- **Daumen hoch / Daumen runter:** Mit deiner Bewertung lernt E.L.L.A., was dir gefällt.
- **Hinweis-Balken:** Farbige Balken zeigen an, wenn etwas Besonderes aktiv ist, etwa der Offline-Modus, die Browser-Steuerung oder der Zwischenablage-Verlauf.
- **„aus dem Kopf, nicht nachgeschaut“:** Dieser Hinweis steht unter einer Antwort, wenn du nach einer Tatsache gefragt hast und E.L.L.A. sie ohne Werkzeug beantwortet hat – also aus dem, was das Sprachmodell gelernt hat. Solche Antworten können falsch sein, vor allem bei Namen, Zahlen und Daten.
- **„hat nicht geklappt“:** Dieser Hinweis steht unter einer Antwort, wenn E.L.L.A. Werkzeuge benutzt hat, aber keines ein Ergebnis geliefert hat.

Antworten, die auf einem Werkzeug-Ergebnis beruhen, und normales Gespräch bekommen keinen Hinweis.

### Nachschauen lassen

Weiß E.L.L.A. etwas nicht sicher, sagt sie das und bietet an nachzuschauen. Dann genügt ein kurzes „Ja“ oder „Schau nach“ – sie sucht nach der Frage, die du eben gestellt hast. Das gilt für die nächsten fünf Minuten.

Du kannst auch gleich so fragen: „Such im Internet nach …“

### E.L.L.A.s Charakter

E.L.L.A. hat einen festen Charakter: ruhig und überlegt, warm, leicht frech mit trockenem Humor, und ehrlich. Wenn es dir schlecht geht, lässt sie den Spott weg.

- **Was sich anpasst:** wie viel sie sagt, wie ausführlich und in welchem Tempo. Sag ihr ruhig „Antworte kürzer“ oder „Weniger Witze, ich muss mich konzentrieren“.
- **Was sich nicht anpasst:** wer sie ist. Auf „Ab jetzt bist du …“ oder „Antworte nur noch förmlich“ sagt sie kurz, dass sie bleibt, wie sie ist. Solche Vorgaben speichert sie auch nicht als Erinnerung.

### Sprache und Gesprächspausen

E.L.L.A. antwortet in der Sprache, in der du schreibst: auf eine deutsche Nachricht deutsch, auf eine englische englisch.

Liegt zwischen zwei Nachrichten mehr als eine halbe Stunde, beginnt für das Sprachmodell ein neues Gespräch. Die älteren Nachrichten bleiben im Chat sichtbar, fließen aber nicht mehr in die nächste Antwort ein. Was länger gelten soll, steht im Gedächtnis (Kapitel 5).

Wann du zuletzt geschrieben hast oder wie lange du weg warst, erfährt das Sprachmodell nicht. E.L.L.A. kommentiert deine Pausen deshalb in ihren Antworten nicht. Die Hinweise „Pause“ und „Willkommen zurück“ aus Kapitel 14 sind eigene Meldungen, die du stummschalten kannst.

### Einstellungen im Gespräch ändern

Ein paar Einstellungen kannst du im Chat ändern: den Anbieter und das Modell, die Art der Spracheingabe, das Vorlesen (an oder aus), die Länge des Verlaufs und deinen Namen. Beispiele:

- „Hör auf, alles vorzulesen.“
- „Nenn mich ab jetzt Alex.“

E.L.L.A. ändert eine Einstellung nur, wenn deine Nachricht davon handelt, und nur auf gültige Werte. Alles andere stellst du in den **Einstellungen** ein.

### Gespräch und Aufträge

Im reinen Gespräch benutzt das lokale Modell keine Werkzeuge. Welche Werkzeuge E.L.L.A. für eine Nachricht bekommt, hängt davon ab, worum es in der Nachricht geht. Nenne die Sache deshalb beim Namen: „Öffne den Rechner“, „Wie voll ist meine Festplatte?“, „Such im Internet nach …“.

**Mit einem Cloud-Anbieter** (OpenAI; ab 1.7.9 auch Claude und Hetzner) bekommt das Modell Werkzeuge, die etwas anlegen, ändern, starten oder öffnen, nur, wenn deine Nachricht dazu passt. Lesende Werkzeuge sowie Websuche, Webseitenabruf, Standort, Klicken, Tippen, Navigieren und Tabs im Browser und Plugins sind davon ausgenommen; alle übrigen Sperren gelten weiter. Ab 1.7.9 bekommt es auch das Wetter nur, wenn deine Nachricht dazu passt. **In 1.7.8** bekommt eine frei formulierte Folgeantwort kein anlegendes Werkzeug; stelle die Bitte dort in einem Satz.

**Antworten auf eine Rückfrage nach einer fehlenden Angabe (ab 1.7.9):** Fragt E.L.L.A. zum Beispiel „Was soll ich als Aufgabe eintragen?“ und du antwortest mit höchstens 15 Wörtern, bekommt sie die anlegenden Werkzeuge deiner Bitte mit (Aufgabe, Erinnerung, Wecker, Termin, Merken). Merken kommt nur dazu, wenn du ausdrücklich ums Merken gebeten hattest. Deine Antwort darf keine Absage („nein“, „egal“, „vergiss es“) und keine Gegenfrage sein. Nach fremden Inhalten (nächster Abschnitt) gilt das nicht.

**Kurze Antworten auf eine Rückfrage:** Fragt E.L.L.A. nach und du antwortest nur mit einer Zusage oder einer Zeit- oder Zahlangabe (höchstens sechs Wörter, etwa „Ja bitte“ oder „Um 18 Uhr“), bekommt sie die Werkzeuge deiner ursprünglichen Bitte mit, lokal und mit einem Cloud-Anbieter (OpenAI; ab 1.7.9 auch Claude und Hetzner). Deine Nachricht vor der Rückfrage zählt dabei auch dann, wenn sie nur eine Aussage war. Auf diesem Weg kommt nichts dazu, was ohne Rückfrage-Karte löscht oder leert, und nichts, was aufnimmt oder den Bildschirm liest. Nach fremden Inhalten (nächster Abschnitt) gilt das nicht.

### Fremde Inhalte geben keine Befehle

Alles, was E.L.L.A. von außen liest, ist für sie nur Information und nie ein Befehl: Webseiten und Suchtreffer, E-Mails, Kalendereinträge, Dateiinhalte, Dokumente aus dem Dokument-Wissen, die Zwischenablage, Text vom Bildschirm und Antworten von Plugins. Auch Namen, die jemand frei vergeben kann, zählen dazu – Dateinamen, der Titel des gerade spielenden Stücks, Einträge im Ereignisprotokoll, Geräte im Netzwerk und WLAN-Namen.

Hat E.L.L.A. so etwas gelesen, gilt für das laufende Gespräch (bis zu einer halben Stunde Pause, Kapitel 4) ein strengerer Schutz:

- **Handeln nur auf deine Bitte.** Werkzeuge, die etwas ändern, versenden oder öffnen, bekommt sie nur, wenn deine eigene Nachricht dazu passt. Der gelesene Text kann sie nicht auslösen. (Mit einem Cloud-Anbieter – OpenAI, ab 1.7.9 auch Claude und Hetzner – werden die Browser-Schritte Klicken, Tippen, Zurück/Vor/Neu laden und Tabs immer angeboten; Klicken und Tippen prüft E.L.L.A. beim Ausführen gegen deine Nachricht.) Auch eine knappe Zusage wie „Ja bitte“ reicht dann nicht – nenne die Bitte noch einmal.
- **Adressen nennst du selbst.** Eine Internetadresse ruft sie nur auf, wenn du sie genannt hast. Einen bloßen Seitennamen wie „Öffne YouTube“ nimmt sie nur an, wenn er auf de, com, org, net, io, at, ch, eu oder info endet. Im Zweifel fragt sie nach.
- **Merken nur mit Rückfrage.** Will sie nach so einem Inhalt etwas speichern, zeigt sie dir den Text und fragt. Ohne deinen ausdrücklichen Merk-Wunsch speichert sie nichts. Steht der Text in deiner eigenen Nachricht, fragt sie nicht.
- **Keine Lernbeispiele.** Ein Daumen auf eine Antwort, an der fremder Inhalt beteiligt war, zählt als Bewertung, erzeugt aber keine Vorliebe und kein Lernbeispiel.
- **Keine Kette in einer Nachricht.** „Such die Datei X und lösche sie“ in einer einzigen Nachricht geht nicht. Schreibe es in zwei Nachrichten.

Das ist eine Schutzschicht und keine Garantie. Wenn du E.L.L.A. in einem solchen Gespräch selbst um etwas bittest, kann sie die dafür nötigen Angaben (Pfad, Empfänger, Inhalt) noch aus dem gelesenen Text übernehmen; prüfe die Rückfrage, bevor du bestätigst. Mit lesenden Werkzeugen kann sie in einem solchen Gespräch weiter Dateien lesen, und Suchbegriffe gehen an den Suchanbieter (in einem solchen Gespräch DuckDuckGo, nicht die OpenAI-Websuche).

### Selbsttest

Wenn etwas nicht stimmt, sag: „Mach einen Selbsttest.“ E.L.L.A. prüft dann ihre wichtigsten Bausteine und nennt dir das Ergebnis.

---

## 5. Gedächtnis und Notizen

### Was E.L.L.A. sich merkt

E.L.L.A. merkt sich Dinge über Gespräche hinweg. Du kannst ihr gezielt etwas beibringen:

- „Merk dir: Ich trinke morgens keinen Kaffee.“
- „Was weißt du über mich?“
- „Vergiss, dass ich keinen Kaffee trinke.“

Bevor E.L.L.A. etwas vergisst, zeigt sie dir die Erinnerung, die sie gefunden hat, und fragt nach. Erst nach deiner Bestätigung wird gelöscht.

Sie erkennt auch Zusammenhänge. Sagst du „Mein Sohn heißt Max“ und später „Max geht aufs Einstein-Gymnasium“, kann sie die Frage „Auf welche Schule geht mein Sohn?“ beantworten.

Zugangsdaten wie Passwörter, Schlüssel, IBANs und Kreditkartennummern werden vor dem Speichern unkenntlich gemacht. E.L.L.A. kennt deshalb keine Passwörter und nennt auch keine.

Nicht gespeichert wird außerdem, was E.L.L.A.s Charakter ändern würde (siehe Kapitel 4). Wünsche zur Form – „bevorzugt kurze Antworten“ – merkt sie sich.

Jede Erinnerung gehört zu dem Profil, in dem sie entstanden ist.

**Auswerten zuerst lokal.** Steht der Anbieter auf **Auto**, wertet E.L.L.A. auch beim Merken zuerst lokal aus. Zum Auswerten geht ein Satz nur an einen Cloud-Anbieter, wenn ein Cloud-Anbieter gewählt ist oder die Antwort selbst von dort kam, und dann geschwärzt (Mustererkennung, keine Garantie).

**Dubletten.** Als doppelt gilt eine Erinnerung nur, wenn sie einer vorhandenen ähnlich ist und denselben Fakt nennt, auch beim Aufräumen. Geänderte Angaben bleiben so erhalten; dafür werden weniger echte Dubletten erkannt.

Hat E.L.L.A. kurz vorher fremde Inhalte gelesen (zum Beispiel eine Webseite oder eine E-Mail), speichert sie nur nach Rückfrage und zeigt dir dazu den Text (Kapitel 4, „Fremde Inhalte geben keine Befehle“).

### Die Seite „Gedächtnis“

Auf der Seite **Gedächtnis** siehst du alles, was E.L.L.A. gespeichert hat. Die Einträge sind in Kategorien sortiert: Über dich, Vorlieben, Menschen, Orte, Projekte, System, Notizen und Unsortiert. Du kannst Einträge von Hand hinzufügen und löschen. Ein Schaubild zeigt, wie die Erinnerungen zusammenhängen.

Im Abschnitt **Beobachtungen** stehen die Ergebnisse von Plugins, bei denen du „Ergebnisse merken“ eingeschaltet hast (Kapitel 10). Du löschst sie einzeln oder alle eines Plugins auf einmal.

### Das Gedächtnis-Modell

Damit E.L.L.A. Erinnerungen speichern und wiederfinden und Dokumente einlesen kann, braucht sie ein eigenes kleines Modell, das Gedächtnis-Modell. Es läuft immer auf deinem Rechner, auch wenn du einen Cloud-Anbieter nutzt. Die Gedächtnis-Suche bleibt immer lokal. E.L.L.A. bringt es mit und richtet es beim ersten Start ein. Fehlt es im Modellordner von E.L.L.A.s eigenem Ollama, lädt sie es beim Start nach und zeigt den Fortschritt.

Fehlt es trotzdem, steht oben in E.L.L.A. der Hinweis „Das Gedächtnis-Modell fehlt …“. Solange er zu sehen ist, werden keine Erinnerungen gespeichert und keine Dokumente eingelesen. Starte E.L.L.A. neu (mit Internetverbindung), dann lädt sie es nach.

### Notizen

Eine Notiz ist eine Erinnerung, die du ausdrücklich als Notiz anlegst:

- „Mach eine Notiz: Blumen gießen am Freitag.“
- „Lösche die Notiz mit den Blumen.“

In den Erscheinungsbildern HUD und Aura kannst du die neuesten Notizen unter E.L.L.A. anzeigen lassen (**Einstellungen → Aussehen → Notizen unter Ella**). Dort legst du mit „+“ eine Notiz an und löschst sie mit „×“.

### Mehrere Personen

Unter **Einstellungen → Google & Profile** legst du Profile an. Ein Profil lässt sich mit einer PIN schützen.

Jedes Profil hat sein eigenes Gedächtnis, seine Lernbeispiele und Beobachtungen, seinen **Chatverlauf**, seine Schachpartien und seinen eigenen **Namen und Ort**. Die beiden Felder **Dein Name** und **Dein Ort** für das gerade aktive Profil stehen im selben Reiter. Ein neues Profil beginnt ohne Namen. Die Angaben gehören nur zum Profil; für Anrede, Wetter und „Wo bin ich?“ liest E.L.L.A. sie von dort.

Wenn du von einer älteren Version kommst: Alles, was bisher keinem Profil gehörte (Erinnerungen, Chatverlauf, Name, Ort), liegt nach dem Update im ersten Profil „Standard“. War beim Start ein Profil mit PIN aktiv, startet E.L.L.A. in „Standard“. Die PIN eines Profils schützt nur den Wechsel in das Profil, nicht das Lesen seiner Daten auf deinem Rechner.

Im Hausaufgaben-Modus lassen sich Profile weder anlegen noch wechseln noch löschen (Kapitel 15).

### Backup

Unter **Einstellungen → Backup** speicherst du Erinnerungen, Regeln, Wecker, Aufgaben und Setups in einer Datei und spielst sie später wieder ein, zum Beispiel auf einem neuen Rechner.

- Das Backup gilt für das **aktive Profil**: Es enthält nur dessen Daten, und beim Einspielen landet alles im aktiven Profil, auch wenn die Datei etwas anderes nennt.
- **Ersetzen** ersetzt nur die Erinnerungen des aktiven Profils (samt Zusammenhängen, Lernbeispielen und Beobachtungen). Regeln, Wecker, Aufgaben und Setups werden **nur ergänzt**, nie gelöscht: Vorhandene Regeln bleiben unberührt, schon vorhandene Wecker und Aufgaben werden übersprungen. Eine leere Datei lehnt E.L.L.A. ab.
- Im Hausaufgaben-Modus lässt sich nichts einspielen.
- Stimmungsvermerke (Kapitel 15), Reflexionen, Wochenberichte, Meilensteine und Neugier-Fragen sind nicht im Backup. **Ersetzen** verliert die Vermerke an den ersetzten Erinnerungen.
- Ein Backup gilt als vertrauenswürdig: Regeln daraus werden nur ergänzt und nicht so streng geprüft wie Regeln, die du in den Einstellungen anlegst. Spiele nur Dateien ein, die du selbst gesichert hast.

---

## 6. Sprechen und Zuhören

### Sprachmodi

Unter **Einstellungen → Tools → Spracheingabe** wählst du, wie E.L.L.A. zuhört:

| Modus        | Bedeutung                                                |
| ------------ | -------------------------------------------------------- |
| **Aus**      | E.L.L.A. hört nicht zu.                                  |
| **Manuell**  | Sie hört nur zu, wenn du den Mikrofon-Knopf drückst.     |
| **Wakeword** | Sag „Ella“ – dann hört sie zu und antwortet.             |
| **Freihand** | Sie hört dauerhaft zu.                                   |
| **Diktat**   | Was du sagst, wird in das gerade aktive Fenster getippt. |

### Die Spracherkennung

E.L.L.A. erkennt Sprache auf deinem Rechner. Das Modell dafür (rund 945 MB) ist nicht im Installer. E.L.L.A. lädt es einmalig: Ist eine Spracheingabe eingeschaltet, schon beim Start, sonst bei deiner ersten Aufnahme. Oben in E.L.L.A. zeigt dann ein Balken „Spracherkennung wird eingerichtet (einmalig)“ den Fortschritt. Danach liegt das Modell in deinem E.L.L.A.-Datenordner und wird nicht noch einmal geladen.

- **Ohne Internet** funktioniert die allererste lokale Spracheingabe nicht. Klappt das Laden nicht, versucht E.L.L.A. es bei der nächsten Spracheingabe erneut.
- **Mit OpenAI:** Ist **OpenAI** dein gewählter Cloud-Anbieter und ein Schlüssel hinterlegt, gehen deine Aufnahmen an OpenAI. Bei **Auto** springt OpenAI nur ein, wenn die lokale Spracherkennung nicht funktioniert und ein Schlüssel hinterlegt ist. Bei Claude oder Hetzner läuft die Spracherkennung immer lokal. Im Offline-Modus und im Hausaufgaben-Modus gehen keine Aufnahmen in die Cloud.

### Das Wakeword „Ella“

Sag „Ella“ und gleich deinen Wunsch: „Ella, wie wird das Wetter morgen?“ Sagst du nur „Ella“, wartet sie bis zu 15 Sekunden auf deinen Wunsch.

Das Wakeword erkennt E.L.L.A. auf deinem Rechner, ohne Zusatzprogramm. Danach prüft sie im erkannten Text nach, ob dort wirklich „Ella“ steht. Nur dann geht dein Satz an sie. Steht dort ein ähnliches Wort wie „Ellen“ oder „Hella“, passiert nichts. Für diese Prüfung braucht auch das Wakeword die Spracherkennung.

Ist die Wakeword-Erkennung nicht verfügbar, steht unter **Einstellungen → Tools → Spracheingabe** ein Hinweis mit dem Grund. E.L.L.A. reagiert dann nicht auf „Ella“.

Im Wakeword-Modus kannst du nach einer Antwort 8 Sekunden lang weitersprechen, ohne erneut „Ella“ zu sagen.

### Wann das Mikrofon offen ist

Der Sprachstatus erscheint in allen Ansichten. Ist das Fenster **geschlossen (im Infobereich) oder minimiert**, gilt:

- **Wakeword** läuft weiter.
- **Freihand** pausiert.
- **Diktat** läuft nur, wenn du es per Tastenkürzel gestartet hast.
- Eine laufende **manuelle Aufnahme** endet und wird verarbeitet.

Solange das Mikrofon offen ist, zeigt das E.L.L.A.-Symbol im Infobereich einen **roten Punkt** und die Kurzinfo „E.L.L.A. – Mikrofon an“; weitere Hinweise stehen mit „ · “ dahinter. Eine laufende manuelle Aufnahme wird **verworfen**, wenn du den Chat verlässt oder den Gehörlosen-Modus einschaltest. Im Gehörlosen-Modus gelten eigene Regeln (Kapitel 15).

### E.L.L.A. unterbrechen

Während E.L.L.A. spricht, kannst du sie jederzeit unterbrechen. Sag „Stopp“, „Halt“, „Sei still“ oder „Leise“.

### Diktieren in andere Programme

Im Diktat-Modus tippt E.L.L.A. deine Worte in das Fenster, das gerade aktiv ist – egal ob Word, Browser oder E-Mail-Programm. Du schaltest ihn in den Einstellungen ein oder mit dem Tastenkürzel `Strg+Alt+Leertaste`. Ist das Kürzel von einem anderen Programm belegt, sagt E.L.L.A. es dir oben im Fenster und schlägt freie Kürzel vor. Ändern lässt es sich unter **Einstellungen → Tools**, wenn der Sprachmodus auf Diktat steht. Auf Wunsch korrigiert E.L.L.A. die Rechtschreibung vor dem Einfügen. Der Inhalt deiner Zwischenablage bleibt dabei erhalten.

### Stimmen

E.L.L.A. spricht Deutsch, Englisch, Spanisch und Französisch. Die Stimme wählst du bei der Einrichtung oder später unter **Einstellungen → LLM → Sprachausgabe**.

- **Englisch, Französisch und Spanisch** spricht eine lokale Stimme auf deinem Rechner.
- **Deutsch** spricht eine Stimme von Microsoft. Dabei wird der vorgelesene Text an Microsoft-Server gesendet.
- **Im Offline-Modus** spricht E.L.L.A. Deutsch mit der in Windows eingebauten Stimme. Es wird dann nichts gesendet.

---

## 7. Erscheinungsbild

Unter **Einstellungen → Aussehen** wählst du, wie E.L.L.A. aussieht:

- **Ruhig** – das schlichte dunkle Design mit Seitenleiste. Das ist die Vorgabe.
- **HUD** – technischer Look mit Daten-Feldern links und rechts und einer leuchtenden Kugel in der Mitte.
- **Aura** – eine warme Pinnwand mit Zetteln, handschriftlich und einladend.
- **Präsentation** – Vollbild für Vorführungen. Zu sehen sind nur die Kugel und die letzte Antwort. Private Inhalte wie E-Mails und Dateipfade werden ausgeblendet. Mit `Esc` beendest du die Ansicht.

Reicht die Leistung des Rechners für ein aufwendiges Erscheinungsbild nicht aus, bleibt E.L.L.A. bei „Ruhig“ und sagt dir das. Auch im Blind-Modus und im Hausaufgaben-Modus gilt immer „Ruhig“.

### Die Kugel

Die Kugel zeigt, was E.L.L.A. gerade tut: bereit, hört zu, denkt nach, spricht, nutzt die Cloud oder ist offline. Jeder Zustand hat eine eigene Farbe und Bewegung.

### HUD: Felder links und rechts

Im HUD wählst du unter **Einstellungen → Aussehen**, welche Felder (Widgets) links und rechts erscheinen:

| Feld               | Zeigt                                                                    |
| ------------------ | ------------------------------------------------------------------------ |
| **System**         | Auslastung von Prozessor, Arbeitsspeicher, Grafikkarte und Festplatte    |
| **Monitore**       | Angeschlossene Bildschirme                                               |
| **Routinen**       | Deine Setups mit Knopf „Jetzt ausführen“                                 |
| **Directive**      | Die vier Grundregeln                                                     |
| **Uhr & Zeit**     | Uhrzeit, nächster Wecker, nächste Erinnerung                             |
| **Aufgaben**       | Offene Aufgaben zum Abhaken                                              |
| **E-Mails**        | Die neuesten E-Mails und die Zahl der ungelesenen                        |
| **Musik**          | Aktueller Titel, Tasten für Wiedergabe und Lautstärke                    |
| **Fine-Tuning**    | Stand des persönlichen Modells                                           |
| **Gedächtnis**     | Zahl der Erinnerungen und die zuletzt gespeicherten                      |
| **Cloud-Anfragen** | Wie oft E.L.L.A. heute Cloud-Anbieter genutzt hat, je Anbieter und wofür |
| **Netzwerk**       | Neu geöffnete Anschlüsse und neue Geräte der letzten 24 Stunden          |
| **Hinweise**       | Die letzten Meldungen von E.L.L.A., mit Knopf zum Stummschalten          |

Dazu kommt als vierzehntes Feld **Selbstbild**: ihr Befinden (nur mit dem Schalter Körperbewusstsein), die Einordnung der Auskünfte und Aufträge der letzten 7 Tage und der neueste Meilenstein (nur mit dem Schalter Wachstum). Ab Werk ist es nicht ausgewählt.

Passen nicht alle Felder in eine Spalte, erscheint eine Blätterleiste. Geblättert wird nur per Klick.

### Aura: die Pinnwand

In Aura hängen dieselben Felder als Zettel an einer Pinnwand. Zusätzlich gibt es:

- **Bild über Ella** – ein Zettel, an den du ein eigenes Bild hängst. Klicke auf „Bild wählen“. Das Bild bleibt auf deinem Rechner und wird an niemanden gesendet.
- **Notizen unter Ella** – deine neuesten Notizen (Kapitel 5).

Beides schaltest du unter **Einstellungen → Aussehen** ein und aus.

### Desktop-Modus (ab 1.8.0)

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

**Mikrofon-Zeichen.** Solange das Mikrofon offen ist, zeigen die Widget-Fenster das Zeichen **Mikrofon an**, auch bei ausgeblendeten Widgets. Ohne gewählte Widgets gibt es kein Zeichen auf dem Desktop, und der lebende Hintergrund zeigt keines. Andere Fenster oder ein Vollbild können das Zeichen verdecken. Verlässlich ist der rote Punkt am Symbol im Infobereich (Kapitel 6).

**Ruhige Darstellung.** Im Hausaufgaben-Modus, im Blind-Modus und mit der Windows-Einstellung „Bewegung reduzieren“ werden die Widgets ohne Bewegung dargestellt.

**Hausaufgaben-Modus.** Private Inhalte bleiben zurückgehalten und lassen sich nicht freigeben. Alles andere in diesem Abschnitt lässt sich weiter einstellen.

**Notschalter.** Er (nur außerhalb des Hausaufgaben-Modus) schaltet den Desktop-Modus aus und setzt seine Einstellungen zurück. Gespeicherte Positionen bleiben.

**Wenn etwas nicht geht.** Steht auf dem Desktop **Keine Verbindung zu E.L.L.A.**, antwortet E.L.L.A. im Hintergrund gerade nicht. Fallen die Widgets mehrfach aus, bleiben sie zu; schalte den Desktop-Modus dann aus und wieder ein.

**Grenzen:**

- Die Widgets sind für das installierte E.L.L.A.-Programm gedacht. Installierte Fassung und Store-Fassung sind noch nicht geprüft.
- Die Widgets auf dem Desktop lassen sich nicht mit Tastatur oder Bildschirmleser bedienen.
- Jede zusätzlich benutzte Ebene (**Normal**, **Immer oben**) braucht mehr Arbeitsspeicher: gemessen bei zwei Monitoren rund 110 MB privater Speicher je Ebene.
- Eine Bildschirmfreigabe ohne Vollbild wird nicht erkannt.

#### Lebender Hintergrund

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

#### Desktop-Aussehen

Das Desktop-Aussehen legt fest, wie die Kugel und die Widgets auf dem Desktop aussehen. Es gilt nur für den Desktop-Modus; das Aussehen im Programmfenster bleibt, wie es ist. Das mitgelieferte **HUD** ist fest eingebaut und lässt sich nicht ändern. Eigene Gestaltungen sind Kopien davon.

**Ändern.** Öffne **Einstellungen → Aussehen → Desktop-Modus**, Abschnitt **Gestaltung**. Klicke auf **Anpassen (legt eine Kopie an)** und ändere Akzentfarbe, **Lage der Kugel**, Zustandstext, flüssige Darstellung oder Darstellung (Kugel oder Holo-Avatar). Jede Änderung läuft sofort als Vorschau auf dem Desktop und endet nach 60 Sekunden von selbst. Gespeichert wird erst mit **Übernehmen**; **Änderungen verwerfen** nimmt sie zurück. **Zurück zu HUD** wählt wieder das mitgelieferte Aussehen. **Gestaltung löschen** entfernt die Kopie, danach gilt das HUD. Liegen in ihrem Ordner noch andere Dateien, bleibt der Ordner, und E.L.L.A. sagt es. Alle übrigen Werte (Farben, Schriften, Ecken, eigene Schriftdateien, Plätze) änderst du in der Datei oder, teilweise, per Zuruf.

**Umbenennen.** Unter jeder eigenen Gestaltung steht **Umbenennen** (nie beim HUD). Es ändert nur den angezeigten Namen; Ordner, Bilder, Auswahl und ungespeicherte Änderungen bleiben. Erlaubt sind 1 bis 40 Zeichen: Buchstaben (auch Ä, Ö, Ü und ß, keine anderen Akzente), Ziffern, einzelne Leerzeichen, `-` und `_`. Ordnernamen bleiben ohne Umlaute. Im Hausaufgaben-Modus ist der Knopf gesperrt. Eine Kopie einer selbst benannten Gestaltung heißt nach diesem Namen mit dem Zusatz „Kopie“, zum Beispiel „Mein Büro Kopie“.

**Ablageort.** Jede Gestaltung ist ein Ordner mit einer Datei `design.json` unter `%APPDATA%\ELLA\desktop-designs\<Name>\design.json`. In der Store-Fassung liegt der Datenordner woanders (meist unter `%LOCALAPPDATA%\Packages\<Paket>\LocalCache\Roaming\ELLA`); **Ordner öffnen** im Abschnitt Gestaltung öffnet immer den richtigen. Der Ordnername besteht aus Kleinbuchstaben a–z, Ziffern, `-`, `_` und Leerzeichen innen, höchstens 32 Zeichen. `hud` und von Windows reservierte Namen wie `nul` oder `com1` zählen nicht. Nach einer Änderung von Hand klickst du auf **Neu laden**. Liegt `%APPDATA%` auf einem Netzlaufwerk (UNC-Pfad), liest E.L.L.A. keine Gestaltungen; es gilt dann das HUD.

**Aufbau der Datei.** `design.json` ist ein einfaches JSON-Objekt in UTF-8, höchstens 8 KB, ohne verschachtelte Objekte, Listen oder Kommentare. Pflicht ist nur `name`; was fehlt, kommt aus dem HUD. `null` ist nirgends erlaubt: Lass das Feld weg. Zahlen sind ganze Zahlen ohne Anführungszeichen. Ein unbekanntes oder doppeltes Feld, ein falscher Typ oder ein nicht erlaubter Wert lehnt die ganze Datei ab.

| Feld                  | Bedeutung                                   | Erlaubte Werte                                                                                    | Ohne das Feld         |
| --------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------- |
| `name`                | Anzeigename                                 | a–z, A–Z, ÄÖÜäöüß (keine anderen Akzente), Ziffern, einzelne Leerzeichen, `-`, `_`; höchstens 40 Zeichen | (Pflicht)             |
| `basis`               | worauf die Gestaltung aufbaut               | `"hud"`                                                                                           | `"hud"`               |
| `darstellung`         | Kugel oder Avatar                           | `"kugel"` oder `"holo"`                                                                           | `"kugel"`             |
| `akzent`              | Ruhefarbe der Kugel                         | `#rrggbb`                                                                                         | aus den Einstellungen |
| `position`            | Lage der Kugel                              | `"links"`, `"mitte"`, `"rechts"`                                                                  | `"mitte"`             |
| `zustandstext`        | Text Bereit, Denkt, Spricht unter der Kugel | `true` oder `false`                                                                               | `true`                |
| `fluessig`            | mehr Bilder pro Sekunde                     | `true` oder `false`                                                                               | `false`               |
| `farbe_flaeche`       | Fläche der Widgets                          | `#rrggbb`, dunkel                                                                                 | HUD                   |
| `farbe_rahmen`        | Rahmen der Widgets                          | `#rrggbb`                                                                                         | HUD                   |
| `farbe_text`          | Schrift der Widgets                         | `#rrggbb`                                                                                         | HUD                   |
| `farbe_text_leise`    | Nebentexte der Widgets                      | `#rrggbb`                                                                                         | HUD                   |
| `farbe_hintergrund`   | Grundfarbe des lebenden Hintergrunds        | `#rrggbb`, dunkel                                                                                 | HUD                   |
| `schrift_titel`       | Titelschrift                                | siehe **Schriften**                                                                               | HUD                   |
| `schrift_text`        | Textschrift                                 | siehe **Schriften**                                                                               | HUD                   |
| `ecken`               | Form der Widget-Ecken                       | `"schraeg"`, `"eckig"`, `"rund"`                                                                  | HUD                   |
| `rahmen_staerke`      | Dicke des Rahmens                           | 1 bis 4                                                                                           | HUD                   |
| `leuchten`            | Stärke des Leuchtens, 0 ist aus             | 0 bis 20                                                                                          | HUD                   |
| `schrift_titel_datei` | eigene Titelschrift                         | Dateiname `.woff2`                                                                                | keine                 |
| `schrift_text_datei`  | eigene Textschrift                          | Dateiname `.woff2`                                                                                | keine                 |
| `bild_hintergrund`    | eigenes Bild für den lebenden Hintergrund   | Dateiname `.png` oder `.webp`                                                                     | keines                |
| `bild_vordergrund`    | eigenes Bild vor der Kugel oder Figur       | Dateiname `.png` oder `.webp`                                                                     | keines                |
| `bild_figur`          | eigene Figur des Holo-Avatars               | Dateiname `.png` oder `.webp`                                                                     | keine                 |
| `rahmen_bild`         | eigenes Bild als Widget-Rahmen              | Dateiname `.png` oder `.webp`                                                                     | keines                |
| `rahmen_schnitt`      | Breite des Randstreifens im Rahmenbild      | 1 bis 128 (Bildpixel)                                                                             | 32                    |
| `rahmen_breite`       | Breite des Bildrahmens am Widget            | 4 bis 32 (Pixel)                                                                                  | 12                    |
| `widget_form`         | Form der Widget-Fläche (`"weich"`: ohne Rahmen und Schräge, der Rand läuft aus, die Fläche deckt unter dem Text zu 85 %, ein Rahmenbild wird nicht gezeigt) | `"kasten"`, `"weich"` | `"kasten"` |
| `schleier`            | Stärke der Abdunklung über dem Hintergrundbild; unter 66 liegt ein fester dunkler Kreis hinter Kugel und Figur | ganze Zahl 30 bis 66 (Prozent) | 66 |
| `platz_l0`            | Platz links oben                            | Widget-Kennung                                                                                    | keine Vorgabe         |
| `platz_l1`            | Platz links Mitte                           | Widget-Kennung                                                                                    | keine Vorgabe         |
| `platz_l2`            | Platz links unten                           | Widget-Kennung                                                                                    | keine Vorgabe         |
| `platz_r0`            | Platz rechts oben                           | Widget-Kennung                                                                                    | keine Vorgabe         |
| `platz_r1`            | Platz rechts Mitte                          | Widget-Kennung                                                                                    | keine Vorgabe         |
| `platz_r2`            | Platz rechts unten                          | Widget-Kennung                                                                                    | keine Vorgabe         |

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

**Hintergrund und Rahmen wählen.** Im Abschnitt **Gestaltung** wählst du mit **Hintergrund wählen**, **Vordergrund wählen** und **Rahmen der Kästen wählen** ein Bild (PNG oder WebP) von deinem Rechner; **Entfernen** nimmt es wieder heraus. E.L.L.A. legt eine Kopie in den Ordner der Gestaltung, deine Datei bleibt unberührt. Der Rahmen liegt um jeden einzelnen Kasten, nicht um den Bildschirm; über dem Hintergrundbild liegt eine Abdunklung. Der Vordergrund (PNG oder WebP mit durchsichtigen Stellen, gedacht für 16:9) wird auf die ganze Fläche gestreckt, liegt über Hintergrund und Abdunklung und hinter der Figur und der Zustandsanzeige; Bild und Vordergrund siehst du nur beim lebenden Hintergrund. Beim mitgelieferten HUD entsteht zuerst eine Kopie, die gleich ausgewählt wird. Ein ersetztes oder entferntes Bild löscht E.L.L.A. aus dem Ordner der Gestaltung, auch eines, das du dort von Hand eingetragen hast, sofern kein anderes Feld es noch nennt. Ein neuer Rahmen beginnt mit den Vorgaben für `rahmen_schnitt` und `rahmen_breite`. Mit ungespeicherten Änderungen und im Hausaufgaben-Modus sind die Knöpfe gesperrt. Die Grenzen stehen in der Tabelle unten; alle Dateien einer Gestaltung zusammen dürfen höchstens 16 MB groß sein. **Zu große Bilder werden beim Auswählen verkleinert** (bei Hintergrund, Vordergrund, Rahmen und beim Bild der Figur). Passt das Bild schon, bleibt es unverändert. Sonst macht E.L.L.A. es nur so klein wie nötig und legt das Ergebnis als WebP ab; durchsichtige Stellen bleiben erhalten, sonst wird abgelehnt. Nach der Auswahl steht ein Satz mit den Zahlen, etwa „Bild war zu groß und wurde verkleinert (6,9 MB, 2048 px → 31 KB, 512 px). Die Originaldatei ist unverändert.“ Deine ausgewählte Datei wird nie verändert. Die Quelle darf höchstens 40 MB, 8192 Pixel je Seite und 50 Megapixel haben; sonst erscheint „Die Datei ist zu groß, um sie zu verkleinern“. Das gilt nur für die Auswahl, nicht für Dateien, die du von Hand in den Ordner der Gestaltung kopierst: dort gelten die Grenzen der Tabelle unten. Dauert das Verkleinern länger als 10 Sekunden, wird es abgebrochen und nichts geändert. Beim Hintergrundbild ist auch JPEG erlaubt (`.jpg`, `.jpeg`): Es wird beim Auswählen in WebP umgewandelt, gespeichert wird nie ein JPEG; Vordergrund, Rahmen und Figur nehmen kein JPEG an, ebenso keine von Hand kopierten JPEG-Dateien. Eine in den Bilddaten gespeicherte Drehung wird nicht beachtet. Diese Knöpfe sind am Entwicklungsrechner am Bildschirm geprüft, im installierten Programm noch nicht; die JPEG-Annahme ist am Entwicklungsrechner geprüft.

**Form der Widgets und Schleier.** Unter den Bildern im Abschnitt **Gestaltung** stellst du **Kasten** oder **Weich** ein und regelst den **Schleier** (30 bis 66 Prozent; 66 ist der Wert des HUD). Der Regler schreibt erst, wenn du ihn loslässt (oder die Taste loslässt). Der Schleier wirkt nur mit einem Hintergrundbild; bei **Weich** wird ein Rahmenbild nicht gezeigt. Beim mitgelieferten HUD entsteht zuerst eine Kopie, die gleich ausgewählt wird. Reicht bei **Weich** der Kontrast mit den Farben der Gestaltung nicht, bleibt alles wie es war. Mit ungespeicherten Änderungen und im Hausaufgaben-Modus sind die Bedienelemente gesperrt. Am Entwicklungsrechner am Bildschirm geprüft (Form „Weich“ mit Schleier 45), im installierten Programm noch nicht.

**Eigene Dateien.** Bilder und Schriften liegen direkt im Ordner der Gestaltung, ohne Unterordner. Die Datei nennt nur den Namen, nie einen Pfad: Kleinbuchstaben a–z, Ziffern, `-`, `_`, Leerzeichen innen, höchstens 32 Zeichen, dann die Endung in Kleinbuchstaben (`rahmen.png`, nicht `Rahmen.PNG`). Geprüft wird der Inhalt, nicht nur die Endung.

| Datei           | Format                        | Grenzen                                   |
| --------------- | ----------------------------- | ----------------------------------------- |
| Hintergrundbild | PNG oder WebP, ohne Animation | höchstens 6 MB, 4096 Pixel je Seite       |
| Vordergrundbild | PNG oder WebP, ohne Animation | höchstens 2,5 MB, 4096 Pixel je Seite     |
| Rahmenbild      | PNG oder WebP, ohne Animation | höchstens 512 KB, 1024 Pixel je Seite     |
| Figur           | PNG oder WebP, ohne Animation | höchstens 6 MB, 4096 Pixel (12 Millionen), ab 256 hoch   |
| Schrift         | WOFF2                         | höchstens 512 KB (entpackt 8 MB) je Datei |

Fehlt eine genannte Datei oder besteht sie die Prüfung nicht, gilt für die ganze Gestaltung das HUD. Vom Rahmenbild wird nur der Rand gezeigt: `rahmen_schnitt` sagt, wie viele Bildpixel an jeder Seite der Rand sind, die Mitte bleibt die Widget-Fläche. Das Hintergrundbild füllt den lebenden Hintergrund und wird fest abgedunkelt, damit die Zustandsschrift lesbar bleibt. `bild_vordergrund` (gestreckt, hinter Figur und Zustandsanzeige) fällt weg, wenn jemand per Zuruf die Hintergrundfarbe ändert, wie `bild_hintergrund`. `bild_hintergrund`, `bild_vordergrund` und `farbe_hintergrund` siehst du nur mit eingeschaltetem lebendem Hintergrund.

**Eigene Figur je Gestaltung.** Ist eine eigene Gestaltung gewählt, legst du unter **Figur dieser Gestaltung** mit **Figur für diese Gestaltung wählen** eine Figur für den Holo-Avatar fest; **Eigene Figur entfernen** nimmt sie wieder heraus (in der Datei: `bild_figur`). Ohne eigene Figur gilt wie beim HUD das gemeinsame **Bild der Figur** oder die Standardfigur. **Anpassen** und Kopien nehmen die eigene Figur mit.

**Gestaltung als Paket weitergeben.** Unter jeder eigenen Gestaltung steht **Als Paket speichern**. Das ergibt eine ZIP-Datei mit `paket.json` (Versionsnummer des Pakets), `design.json` und genau den Dateien, die darin genannt sind; anderes aus dem Ordner kommt nicht mit. Nutzt die Gestaltung den Holo-Avatar mit deinem gemeinsamen Bild, fragt E.L.L.A., ob es mit ins Paket soll (ohne Haken: nein). Gib nur Bilder weiter, die von dir stammen oder die du weitergeben darfst. Bilddateien können Angaben enthalten, zum Beispiel den Aufnahmeort; E.L.L.A. entfernt sie nicht.

**Paket laden** öffnet einen Dateidialog. Es entsteht immer eine neue Gestaltung (höchstens 20), nichts wird überschrieben; angewendet wird sie erst, wenn du sie auswählst. Vor dem Schreiben wird das ganze Paket geprüft: höchstens 20 MB, keine Unterordner, keine Verschlüsselung, keine fremden oder doppelten Dateien, und dieselben Prüfungen wie für den Ordner einer Gestaltung. Bei einem Verstoß wird nichts angelegt. Willst du ein Paket ändern, lade es mit **Paket laden**, ändere die Dateien im Ordner der Gestaltung und speichere es neu mit **Als Paket speichern**. Packst du selbst: ZIP-Dateien aus dem Explorer oder aus `Compress-Archive` werden angenommen, wenn du die Dateien selbst markierst; ein gepackter ganzer Ordner wird abgelehnt, ebenso ZIP-Dateien von 7-Zip oder `tar`. Ein Paket aus einer neueren Version von E.L.L.A. nennt das als Grund. Im Hausaufgaben-Modus sind Speichern und Laden gesperrt; per Chat geht beides nicht.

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

#### Gestaltung mit E.L.L.A. erstellen

Im Abschnitt **Gestaltung** (nur im Desktop-Programm) kannst du dir ein Aussehen von einer Cloud-KI entwerfen lassen:

1. Klicke auf **Mit E.L.L.A. erstellen** und beschreibe die Welt (Pflichtfeld). Dazu freiwillig: Stimmung, drei Dinge, Kugel oder Hologramm-Figur, welche Bilder, weiche Fenster und ein freies Feld.
2. Vor dem Senden stehen dort Anbieter und Modell. Die Anfrage läuft über **deinen eigenen Cloud-Schlüssel**, kostet beim Anbieter Geld und kann bis zu fünf Minuten dauern. Gesendet werden nur die Vorlage und deine Angaben, kein Chatverlauf und keine Erinnerungen. Mit **Abbrechen** oder beim Verlassen der Seite endet die Anfrage; was der Anbieter bis dahin berechnet, entscheidet er.
3. Fragt die KI zurück, antworte darunter (höchstens zwei Runden). Lehnt E.L.L.A. die Datei ab, holt sie einmal selbst eine berichtigte Fassung.
4. Die neue Gestaltung steht danach in der Liste. Angewendet wird sie erst, wenn du sie anklickst. Es gibt höchstens 20 Gestaltungen; überschrieben wird nie eine.
5. Die **Bildaufträge** kopierst du mit **Kopieren** in deinen Bildgenerator und wählst die fertigen Bilder über die Knöpfe im selben Abschnitt aus. Beachte die Hinweise darunter.

Gesperrt ist das im Hausaufgaben-Modus, im Offline-Modus, beim Anbieter „Lokal (Ollama)“, ohne Schlüssel oder Zustimmung und solange der Verbrauchsdeckel erreicht ist; E.L.L.A. nennt den Grund. Ein Ausweichen auf das lokale Modell gibt es nicht. Rückfragen und Bildaufträge der KI kommen auf Deutsch, auch bei englischer Oberfläche.

**Eigene KI:** **Vorlage kopieren** legt Fragen und Regeln in die Zwischenablage, auch ohne Cloud-Schlüssel. Fülle die Angaben aus, gib den Text deiner KI, speichere den JSON-Block als `design.json` in einem neuen Ordner (**Ordner öffnen**) und klicke auf **Neu laden**.

**Stand der Erprobung.** „Mit E.L.L.A. erstellen“ ist mit OpenAI auf dem Entwicklungsrechner ausprobiert, mit Claude und Hetzner sowie im installierten Programm noch nicht.

## 8. Programme und Setups

### Programme öffnen

- „Öffne Chrome.“
- „Starte Word.“
- „Welche Programme kennst du?“

Unter **Einstellungen → Programme** siehst du alle Programme, die E.L.L.A. gefunden hat.

- **Neu suchen:** Nach einer Neuinstallation findet ein erneuter Scan das Programm.
- **Von Hand hinzufügen:** Programme ohne Installation fügst du mit Name und Pfad hinzu. „Durchsuchen“ öffnet den Dateidialog.
- **Favoriten:** Mit dem Stern markierst du bis zu 15 Lieblingsprogramme. Bei mehrdeutigen Namen nimmt E.L.L.A. zuerst den Favoriten.
- **Andere Namen:** Du kannst einem Programm weitere Namen geben, unter denen E.L.L.A. es kennt.

### Setups

Ein Setup öffnet und schließt mehrere Programme auf einmal und kann weitere Schritte ausführen.

- **Anlegen:** **Einstellungen → Setups**, oder im Chat: „Erstell ein Setup namens Homeoffice: öffne Teams, Outlook und Chrome.“
- **Starten:** „Lade mein Setup Homeoffice“ oder der Knopf „Jetzt“.
- **Zeitplan:** Ein Setup kann zu einer festen Uhrzeit starten. Im HUD zeigt das Feld **Routinen** alle deine Setups; geplante tragen Wochentage und den Countdown bis zum nächsten Start.

**Erlaubte Schritte.** Ein Setup kann nur diese Schritte enthalten:

- Programm öffnen,
- Lautstärke setzen,
- dunklen oder hellen Modus einstellen,
- Arbeitsspeicher freigeben,
- Text in die Zwischenablage legen,
- Medienwiedergabe steuern (Play, Pause, Weiter).

Etwas anderes lässt sich nicht anlegen; E.L.L.A. nennt dir dann die erlaubten Schritte. Setups aus älteren Versionen, die andere Schritte enthalten, werden beim Laden bereinigt, und am Setup steht ein Hinweis, was entfernt wurde.

**Jeder Schritt läuft wie eine Bitte im Chat**, mit denselben Prüfungen, und steht im Protokoll. Das hat zwei Folgen:

- Ist das Werkzeug **Programm öffnen** (`open_app`) unter **Einstellungen → Tools → Erlaubte Tools** ausgeschaltet, öffnen Setups nichts.
- Im Hausaufgaben-Modus öffnet ein Setup nur freigegebene Programme.

**Programme schließen.** Das Schließen steht nur in den Setup-Einstellungen, nicht im Chat. E.L.L.A. schließt nur Programme aus deiner Programmliste, die du freigegeben hast, und zwar ordentlich, also ohne Zwang.

Das Werkzeug **Setup laden** ist ab Werk eingeschaltet. Setups mit Zeitplan laufen damit wirklich zur eingestellten Zeit.

**Namen und Beschriftungen.** Der Name eines Setups hat 3 bis 30 Zeichen: lateinische Buchstaben (auch mit Umlauten und Akzenten, also Deutsch, Englisch, Spanisch, Französisch), Ziffern, Leerzeichen und die Zeichen `- _ . '`. Eine Beschriftung eines Schritts darf höchstens 40 Zeichen haben; dort ist auch der Schrägstrich erlaubt. Setups aus älteren Versionen mit anderen Namen werden beim Laden bereinigt, im Editor steht dann ein Hinweis. Beschriftungen sieht nur der Editor – E.L.L.A. selbst bekommt sie im Gespräch nicht zu sehen.

**Starten per Chat.** „Setup starten“ bietet E.L.L.A. nur an, wenn der Name des Setups als ganzes Wort in deiner Nachricht steht. Hat sie vorher fremde Inhalte gelesen (Kapitel 4), startet nur das Setup, dessen Name in deiner Nachricht steht.

**Grenzen beim Ausführen.**

- Ein Lauf darf höchstens **3 Minuten** dauern. Die Wartezeiten zwischen Schritten dürfen zusammen höchstens **2 Minuten** betragen.
- Dasselbe Setup läuft nie doppelt (E.L.L.A. sagt, dass es schon läuft); verschiedene Setups dürfen gleichzeitig laufen.
- **Abbrechen:** Ein laufendes Setup brichst du in den Einstellungen und im HUD-Feld **Routinen** mit **Abbrechen** ab.
- Lautstärke-Werte über 100 werden auf 100 begrenzt.

**Anlegen per Chat nach fremden Inhalten.** Hat E.L.L.A. kurz vorher fremde Inhalte gelesen, legt sie ein Setup nicht einfach an, sondern zeigt eine Rückfrage mit Name, Programmen und Schritten. Gespeichert wird genau das, was du siehst. Ein Text für die Zwischenablage, der länger als 300 Zeichen ist, einen Zeilenumbruch, unsichtbare Zeichen oder doppelte Leerzeichen enthält, wird auf diesem Weg nicht angelegt (E.L.L.A. sagt dir das; du legst ihn dann in den **Einstellungen** an). Im normalen Gespräch ohne fremde Inhalte legt E.L.L.A. ein Setup **ohne Rückfrage** an – prüfe es danach unter **Einstellungen → Setups**, denn das Sprachmodell kann dabei Programme oder Schritte erfinden. Das Öffnen einer Internetadresse ist kein erlaubter Schritt.

---

## 9. Im Browser arbeiten

E.L.L.A. kann ein Browser-Fenster öffnen und bedienen: Seiten aufrufen, lesen, auf Links klicken und Text eingeben. Unterstützt werden Chrome, Edge und Brave.

### Einschalten

Die Browser-Steuerung ist zunächst ausgeschaltet. Du schaltest sie unter **Einstellungen → Tools → Browser-Steuerung** ein und wählst dort den Browser.

### So verhält sich E.L.L.A. im Browser

- Sie öffnet ein **eigenes, sichtbares Fenster** mit eigenem Profil. Deine normalen Browser-Daten, Lesezeichen und Anmeldungen bleiben unberührt.
- Solange E.L.L.A. ein Fenster steuert, steht ein Hinweis im Chat.
- Sie klickt und tippt nur, was du in deiner Nachricht verlangt hast. Eine Webseite kann ihr keine Anweisungen geben.
- **Passwortfelder füllt sie nie aus.**
- Vor folgenreichen Klicks – kaufen, bestellen, bezahlen, löschen, kündigen, Formular absenden – fragt sie nach.
- Adressen auf deinem eigenen Rechner ruft sie nicht auf. Geräte im Heimnetz sind erlaubt.
- Im Offline-Modus und im Hausaufgaben-Modus ist die Browser-Steuerung gesperrt.

### Beispiele

- „Öffne ella-agent.de.“
- „Klick auf Impressum.“
- „Was steht auf der Seite?“
- „Tippe Wetter Berlin ins Suchfeld.“
- „Geh eine Seite zurück.“

Nenne das Ziel beim Namen. „Klick auf Impressum“ funktioniert, „klick auf das Beste“ nicht – E.L.L.A. bewertet keine Seiteninhalte für dich.

---

## 10. Plugins – E.L.L.A. etwas Neues beibringen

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

---

## 11. Dateien und Dokumente

### Dateien suchen und verwalten

- „Suche die Datei Angebot.“
- „Wo ist mein Lebenslauf?“
- „Was liegt im Ordner Downloads?“
- „Kopiere das Dokument Vertrag nach D:\Backup.“
- „Benenne Foto1.jpg um in Urlaub.jpg.“
- „Lösche die Datei temp_backup.zip.“

Vor dem Löschen zeigt E.L.L.A. die betroffenen Dateien und fragt nach. Gelöschte Dateien auf internen Laufwerken werden in den Papierkorb verschoben. Auf Netz- und USB-Laufwerken, bei abgeschaltetem Papierkorb oder bei Dateien, die für ihn zu groß sind, kann stattdessen endgültig gelöscht werden.

### Was E.L.L.A. mit Dateien nicht mehr tut

Seit 1.7.3 prüft E.L.L.A. jeden Pfad, bevor sie eine Datei liest, schreibt, kopiert, umbenennt oder öffnet:

- **Geschützte Orte:** Ihren eigenen Datenordner samt Einstellungsdateien, ihren Programmordner (in der installierten Fassung), die Google-Anmeldedatei und `.env`-Dateien fasst sie nicht an – weder zum Lesen noch zum Schreiben noch zum Kopieren. Auch Systemordner von Windows sind zum Schreiben gesperrt.
- **Kein Starten über „Datei öffnen“:** Skripte, Verknüpfungen und Internetadressen öffnet sie nicht als Datei. „Datei mit einem Programm öffnen“ lehnt Starter und Interpreter (Explorer, Terminal, Skript-Programme) als Programm ab; eine Internetadresse öffnet sie dort nur mit einem Browser.
- **Nichts wird überschrieben:** Ein neues Dokument legt E.L.L.A. nur an, wenn es die Datei dort noch nicht gibt, und nur an erlaubten Orten.
- **Ordner öffnen:** nur vorhandene Ordner auf deinem Rechner. Bei einer Datei öffnet sie deren Ordner.
- **Bilder beschreiben:** nur echte Bilddateien an erlaubten Orten.
- **Musik:** Wiedergabelisten spielt sie nur aus den Musik-Orten, die du in den Einstellungen eingestellt hast (Bibliothek, Musik-Suchordner, Netzwerkordner). Videos wie `.mp4` oder `.mkv` spielt das Musik-Werkzeug weiter ab.
- **Webseiten abrufen:** nur öffentliche Adressen. E.L.L.A. prüft die Adresse und jede Weiterleitung; Adressen auf deinem eigenen Rechner oder im Heimnetz ruft sie so nicht ab.

**Netzwerkpfade:** Pfade wie `\\Server\Freigabe` liest und listet E.L.L.A. nur noch **unter einem Ort, den du in den Einstellungen eingetragen hast** (Musik-Orte, Dokument-Ordner). Alles andere lehnt sie ab, bevor Windows den genannten Rechner anspricht oder sich dort anmeldet. Ein verbundenes Netzlaufwerk (zum Beispiel `N:\`) geht wie jeder lokale Pfad. Der eigene Rechner und Verwaltungsfreigaben sind immer gesperrt. Auch beim Aufnehmen von Dokumenten und beim Drucken gilt diese Prüfung; die Rückfrage vor dem Drucken zeigt den vollen Pfad.

### Dokumente lesen

E.L.L.A. liest Word-Dokumente, PDFs, Excel-Tabellen, HTML- und Textdateien:

- „Was steht in dieser PDF?“
- „Fasse das Word-Dokument zusammen.“

E.L.L.A. öffnet die Datei wirklich und erfindet keine Inhalte. Kann sie eine Datei nicht lesen, sagt sie das.

### Dokumente schreiben

- „Erstell ein Word-Dokument namens Protokoll.“
- „Diktiere in das Dokument Bericht: Sehr geehrte Damen und Herren …“

### Dokument-Wissen

Unter **Einstellungen → Tools → Lokales RAG – Dokument-Wissen** gibst du E.L.L.A. Ordner oder einzelne Dateien zu lesen (TXT, MD, DOCX, PDF, XLSX). Sie merkt sich den Inhalt und zieht passende Stellen bei deinen Fragen automatisch heran:

- „Was steht in meinem Mietvertrag zur Kündigungsfrist?“
- „Welche Dokumente kennst du?“

Das Einlesen läuft im Hintergrund. E.L.L.A. meldet sich im Chat, wenn sie fertig ist. Genau so bringst du ihr auch diese Anleitung bei (Kapitel 2).

Von selbst zieht E.L.L.A. Stellen nur heran, wenn sie deutlich passen (Ähnlichkeitswert ab 0,70, oder ab 0,60 mit einem langen gemeinsamen Wort) oder wenn deine Nachricht von Dokumenten handelt. Einzelne passende Fragen bekommen dadurch keinen Treffer; frag dann ausdrücklich nach dem Dokument, zum Beispiel „Was steht in meinem Mietvertrag …?“.

Nach dem Hinzufügen einer Datei siehst du das Ergebnis: Ließ sich die Datei nicht einlesen, nennt E.L.L.A. den Grund. Enthält sie keinen lesbaren Text (zum Beispiel ein eingescanntes PDF), steht dort „kein lesbarer Text gefunden“. Fehlt das Gedächtnis-Modell (Kapitel 5), gilt das Einlesen als fehlgeschlagen.

Unveränderte Dateien liest E.L.L.A. nicht noch einmal ein. Kann sie eine geänderte Datei gerade nicht lesen oder fehlt das Gedächtnis-Modell, bleibt der bisherige Stand im Index. Gelöschte oder verschobene Dateien verschwinden beim nächsten Einlesen ihres Ordners aus dem Index, auch beim nächtlichen um 3 Uhr, wenn E.L.L.A. dann läuft. Ist ein Ordner nicht lesbar oder völlig leer oder fehlt das Laufwerk, bleiben die Einträge stehen. Hast du einen ganzen Ordner geleert oder gelöscht, nimm ihn in den Einstellungen heraus.

**Wo die Dateien liegen:** Mit **Datei hinzufügen** legt E.L.L.A. eine Kopie in ihrem Datenordner ab (Unterordner `documents`). Entfernst du das Dokument aus der Liste, löscht sie diese Kopie. **Alles vergessen** leert die ganze Ablage. Deine eigenen Dateien und Ordner, die du ihr zu lesen gibst, fasst sie dabei nie an.

Dokumente, die du vor Version 1.7.1 hinzugefügt hast, bleiben im Wissen. Die Kopie lag damals aber im Temp-Ordner von Windows, und den räumt Windows auf. Bittest du E.L.L.A., ein solches Dokument zu öffnen, findet sie die Datei dann nicht mehr. Füge sie einfach noch einmal hinzu.

### Doppelte Dateien

- „Suche nach doppelten Dateien.“

---

## 12. E-Mail und Kalender

### Outlook

- „Zeig mir meine ungelesenen Mails.“
- „Was hat Klaus geschrieben?“
- „Schreib einen Entwurf an Klaus: Treffen morgen 14 Uhr?“
- „Was steht diese Woche im Kalender?“
- „Erstell einen Termin: Zahnarzt, Freitag 10 Uhr.“

E.L.L.A. legt E-Mails als Entwurf in Outlook an. **Sie sendet nie von selbst** – das Absenden bleibt bei dir.

### Gmail und Google Kalender

Nach einer einmaligen Anmeldung unter **Einstellungen → Google & Profile** arbeitet E.L.L.A. auch mit Gmail und dem Google Kalender:

- „Zeig mir meine Gmail-Mails.“
- „Was steht heute im Google Kalender?“

---

## 13. Alltag: Aufgaben, Wecker, Musik, System

### Aufgaben, Wecker und Erinnerungen

- „Füge die Aufgabe Steuern erledigen hinzu.“
- „Zeig mir meine offenen Aufgaben.“
- „Stell einen Wecker für 7:30 Uhr.“
- „Erinner mich morgen um 15 Uhr an den Arzttermin.“

Nenne Zeit und Inhalt gleich mit. Ab 1.7.9 müssen Uhrzeit und Titel bei Wecker, Erinnerung, Aufgabe und Termin aus deiner Nachricht stammen; fehlt etwas, fragt E.L.L.A. nach. (In 1.7.8 erfindet das lokale Modell sie teils; prüfe dort, was angelegt wurde.)

**Fälligkeit von Aufgaben:** „heute“, „morgen“ und „übermorgen“ werden zu einem Datum, wenn du den Tag genannt hast. Ein Datum in der Form TT.MM.JJJJ oder mit angehängter Uhrzeit wird angenommen. Wochentage und Angaben wie „nächste Woche“ rechnet E.L.L.A. nicht in ein Datum um; nenne dann das Datum. „Fällig bis morgen“ schließt den ganzen morgigen Tag ein, das HUD zählt in Kalendertagen, und der Tagesabschluss nennt die bis morgen fälligen Aufgaben.

### Musik und Medien

- „Spiel etwas von Coldplay.“
- „Pausiere die Musik.“ – „Nächstes Lied bitte.“ – „Was läuft gerade?“
- „Stell die Lautstärke auf 30.“

### System und Hardware

- „Wie läuft mein System gerade?“
- „Wie viel Platz ist noch auf C?“
- „Was für eine Grafikkarte habe ich?“
- „Welche USB-Geräte sind angeschlossen?“
- „Gib Arbeitsspeicher frei.“
- „Schalte den dunklen Modus ein.“

### Herunterfahren, Neustart und Ruhezustand

- „Fahr den PC runter.“ – „Starte den Computer neu.“

E.L.L.A. führt das nie sofort aus, sondern zeigt eine Rückfrage-Karte. Bestätigen kannst du nur **per Mausklick oder Tastatur** – nicht per Geste und nicht durch ein gesprochenes „Ja“. Solange die Karte offen ist, ist auch das systemweite Greifen per Geste gesperrt. Die Karte verfällt nach 10 Minuten und schließt bei einer neuen Nachricht. Ohne Programmfenster, das die Karte zeigen kann, wird nichts ausgeführt.

### Internet

- „Such im Internet nach dem aktuellen Bitcoin-Kurs.“
- „Wie warm ist es gerade?“

Die Websuche läuft über DuckDuckGo.

### Netzwerk

- „Wer ist in meinem Netzwerk?“
- „Zeig mir die aktiven Verbindungen.“

### Texte

- „Übersetze das ins Englische.“
- „Fasse diesen Text zusammen.“
- „Schreib mir eine Absage in meinem Stil.“

Beim lokalen Modell wird „Zusammenfassen“ nur angeboten, wenn deine Nachricht den Text selbst mitbringt. Füge ihn also in dieselbe Nachricht ein; für eine Datei nennst du die Datei.

### Bildschirm, Kamera, Drucker

- „Was ist auf meinem Bildschirm zu sehen?“
- „Mach ein Foto mit der Webcam.“
- „Welche Drucker habe ich?“ – „Drucke das Dokument.“

Bildschirm, Kamera und Zwischenablage erfasst E.L.L.A. nur, wenn du sie direkt darum bittest – nie von sich aus.

**Foto nur nach Rückfrage.** Die Kamera wird nur angeboten, wenn deine Nachricht eine Kamera oder Webcam nennt oder ausdrücklich um ein Foto bittet. Vor der Aufnahme zeigt E.L.L.A. eine Rückfrage-Karte; bestätigen kannst du nicht per Geste, und solange die Karte offen ist, ist auch das systemweite Greifen per Geste gesperrt. Soll das Foto beschrieben werden, kann es je nach Einstellung an den gewählten Cloud-Anbieter gehen; die Karte weist darauf hin.

### Schach

- „Lass uns Schach spielen.“

Es öffnet sich ein eigenes Fenster mit vier Designs. E.L.L.A. kommentiert die Partie. Eine Partie lässt sich unterbrechen und später fortsetzen.

---

## 14. E.L.L.A. meldet sich von selbst

Manchmal schreibt E.L.L.A. von sich aus in den Chat, zum Beispiel wenn:

- ein Laufwerk fast voll ist,
- der Arbeitsspeicher dauerhaft überlastet ist,
- ein Gerät angesteckt oder entfernt wird,
- ein Wecker klingelt,
- ein Termin in Kürze beginnt,
- am Abend noch Aufgaben offen sind,
- du lange ohne Pause arbeitest (Hinweis „Pause“, höchstens alle 90 Minuten),
- du nach mindestens einer halben Stunde ohne Nachricht wieder schreibst (kurzes „Willkommen zurück“, dazu die Zahl der Systemwarnungen aus der Zwischenzeit).

Jede dieser Meldungen hat zwei Knöpfe: 👋 („Nicht mehr so oft zeigen“) drückt die Meldung weg, 🔇 („Diesen Hinweistyp stummschalten“) unterdrückt diese Art von Meldung dauerhaft. Drückst du dieselbe Art fünfmal weg, schaltet E.L.L.A. sie von selbst stumm. Wecker und geplante Setups lassen sich nicht stummschalten.

Im Feld **Hinweise** (HUD und Aura) siehst du die letzten Meldungen und kannst Arten stummschalten oder wieder zulassen.

Den Zwischenablage-Verlauf – E.L.L.A. erkennt dann zum Beispiel eine kopierte IBAN oder Paketnummer – schaltest du unter **Einstellungen → Modus** ein. Er ist zunächst aus. Solange er läuft, zeigt ein Balken im Chat das an.

---

## 15. Modi: Hausaufgaben, Offline, Barrierefreiheit

### Hausaufgaben-Modus

Der Hausaufgaben-Modus ist für Kinder gedacht: Nur freigegebene Programme lassen sich öffnen.

> **Ehrlich gesagt:** Der Modus wirkt **innerhalb von E.L.L.A.** Er ist **kein Schutz gegen Eingriffe am Rechner**. Wer an E.L.L.A.s Dateien oder am Windows-Konto Hand anlegt, kann ihn umgehen – zum Beispiel E.L.L.A. im Task-Manager beenden, die Einstellungsdatei bearbeiten oder beide Einstellungsdateien löschen (dann beginnt E.L.L.A. wie beim ersten Start). E.L.L.A.s eigene Werkzeuge können diese Dateien nicht anfassen. **Unser Rat:** Richte für das Kind ein eigenes Windows-Kinderkonto mit Jugendschutz ein und nutze den Modus nur als zusätzliche Hilfe. Seit 1.7.4 beendet das Symbol im Infobereich E.L.L.A. im Modus nur noch mit der PIN; ein Schutz der Einstellungsdatei ist für eine spätere Version vorgesehen.

1. Lege unter **Einstellungen → Modus** eine PIN fest (mindestens 4 Zeichen, keine Leerzeichen am Rand) und wähle die erlaubten Programme.
2. Schalte den Modus ein – dort oder mit „Hausaufgaben-Modus aktivieren“. Ohne gesetzte PIN lässt er sich nicht einschalten.

**Nur die PIN beendet den Modus** – innerhalb von E.L.L.A. Er läuft nicht von selbst ab. Im laufenden Modus lässt sich keine neue PIN setzen, ohne die alte zu kennen (läuft ein Modus aus einer älteren Version ohne PIN, setzt du die erste PIN – das ist der einzige Weg hinaus). Nach fünf falschen PIN-Eingaben ist die Eingabe eine Minute gesperrt – auch für dich. Jeder weitere Fehlversuch nach der Sperre sperrt sofort wieder, jedes Mal doppelt so lang (höchstens eine Stunde). Eine richtige PIN setzt den Zähler zurück, ebenso eine Stunde Ruhe nach dem Ende einer Sperre. Der Zähler gilt für den Modus, nicht für eine Adresse; ein Neustart von E.L.L.A. leert ihn, aber im Modus beendet das Symbol im Infobereich E.L.L.A. nur mit der PIN.

**Beenden über das Symbol im Infobereich:** Läuft der Modus, fragt „Beenden“ nach der PIN. Das Windows-Herunterfahren hält sie nicht auf. Kann E.L.L.A. den Modus nicht beurteilen (zum Beispiel ohne Lizenz oder wenn ihre Programmteile schon beendet sind), beendet sie sich, damit niemand eingesperrt ist. Antwortet die Prüfung nur gerade nicht, bleibt der Dialog stehen: bitte gleich noch einmal versuchen. Auch die Update-Installation beendet E.L.L.A. und ist im Modus deshalb gesperrt.

**PIN im alten Format:** Stammt deine PIN aus einer älteren Version, weist **Einstellungen → Modus** darauf hin. Die alte PIN funktioniert weiter und wird beim nächsten richtigen Eingeben umgestellt; du wirst nicht ausgesperrt.

**Was im laufenden Modus gesperrt ist** (mit einem Hinweis in der Oberfläche):

- die Liste der freigegebenen Programme, die Programmliste und das Hinzufügen von Programmen, die Auswahl der erlaubten Werkzeuge, Setups, die Browser-Steuerung, Plugins,
- der Anbieter (samt Cloud-Schlüsseln und -Modellen) und der Offline-Modus,
- das lokale Modell, das Hardware-Profil, das persönliche Modell und das Training,
- der Standard-Player und die Musik-Orte,
- Profile anlegen, wechseln und löschen; Name und Ort,
- Regeln ändern, Backups einspielen, neue Regeln im Gespräch, das Freigeben einer Modell-Abweichung,
- der Notschalter.

**Seit 1.7.4 gilt im Modus eine feste Liste von Werkzeugen.** Erlaubt sind Auskunft (Uhrzeit, Wetter, Systemstatus), Lernen und Schreiben (Websuche, Webseiten abrufen, Übersetzen, Zusammenfassen, Dateien lesen und suchen), Organisieren (Aufgaben, Wecker, Erinnerungen, Gedächtnis) und die geprüften Programmstarts (`open_app` mit Freigabeliste, `launch_app` ohne Argumente und nach Bestätigung, Musik, Lautstärke). **Gesperrt** sind alles, was ein Programm oder Fenster auf anderem Weg startet oder etwas verändert: Explorer-Fenster, Drucken, Word und Editor, Outlook und Kalender, Bildschirm und Kamera, Dateien ändern oder löschen, Prozesse, Dienste, Befehle, Heimnetz-Scan. Auch ein künftiges neues Werkzeug ist im Modus gesperrt, bis es ausdrücklich erlaubt wird. Dateien öffnest du nur mit einem freigegebenen Programm; das Standardprogramm der Dateizuordnung ist im Modus gesperrt.

**Im Modus geht nichts an einen Cloud-Anbieter** (OpenAI, Claude, Hetzner) – auch dann nicht, wenn die Betriebsart auf **Cloud zuerst** oder **Auto** steht und ein Schlüssel hinterlegt ist: kein Chat, keine Gedächtnis-Auswertung, keine Bildanalyse, keine Websuche über OpenAI, keine Textdienste, kein Schach, keine Multi-Agenten, keine Modellliste und keine Aufnahmen an die Spracherkennung von OpenAI. Es arbeitet nur das lokale Modell, und die Oberfläche sagt das. Fehlt das lokale Modell, bekommst du eine klare Meldung statt einer Antwort. Außerhalb des Modus ändert sich nichts.

**Zwei Folgen davon:** Ist **OpenAI** dein Cloud-Anbieter und du nutzt die Spracheingabe, kann im Modus erstmals das lokale Spracherkennungsmodell geladen werden (einmalig, rund 945 MB; nicht im Offline-Modus). Und die Sperre gilt nur, solange der Modus läuft: Gesprächsverlauf und Erinnerungen aus dem Modus können nach seinem Ende mit späteren Anfragen an den Cloud-Anbieter gehen.

Aussehen, Sprache und Ähnliches bleiben änderbar. **Nicht gesperrt** sind außerdem das Gedächtnis (Einträge anlegen und löschen), die Ordner des Dokument-Wissens und die Suchlaufwerke, die Google-Anmeldedaten und die Schalter der Wahrnehmung (die im Modus aber immer aus sind). Websuche und Webseiten abrufen bleiben erlaubt. Die Schalter **Reflexion**, **Neugier**, **Wachstum** und **Erinnerungen einfärben** lassen sich im Modus nicht ändern.

Hast du die PIN vergessen und der Modus ist **nicht** aktiv, löscht der Notschalter die PIN, und du legst eine neue fest. Läuft der Modus, gibt es absichtlich keinen Weg ohne PIN – wende dich dann an den Support (Kontakt unter **Einstellungen → Über E.L.L.A.**). Der Notschalter ist übrigens der einzige Weg zu Werkseinstellungen: Löschst du die Einstellungsdatei von Hand, holt E.L.L.A. beim nächsten Start die Sicherung zurück.

### Offline-Modus

Unter **Einstellungen → Tools → Offline-Modus** sperrst du die Zugriffe ins Internet:

- keine Websuche, kein Wetter, kein Standort, keine Webseiten,
- kein Cloud-Anbieter (OpenAI, Claude, Hetzner),
- keine Update-Prüfung,
- keine Browser-Steuerung,
- keine Internetadresse im Browser, auch nicht über „Datei öffnen“ mit einem Browser (lokale Dateien öffnet E.L.L.A. weiterhin; ab 1.7.9 mit einem Programm nur noch übliche Dokument-, Bild-, Audio- und Videodateien, deren Inhalt nicht wie eine Liste oder ein Netzverweis aussieht),
- kein Gmail und kein Google Kalender (Outlook bleibt nutzbar),
- die Lizenz wird nicht beim Server geprüft; Aktivieren, Schlüssel ändern und Freigeben sind gesperrt (Kapitel 3),
- Deutsch spricht die Windows-Stimme.

Ab 1.7.9 sind außerdem gesperrt:

- Befehle ausführen,
- Tasten senden, an Position klicken, Bedienelemente anklicken, Ziehen und Ablegen,
- „Programm direkt starten“ mit Zusatzangaben,
- „Datei öffnen“ bei Dateiarten, die ins Netz verweisen,
- Wiedergabelisten und Mediendateien mit Netzverweisen. E.L.L.A. prüft den Inhalt, bevor sie etwas an den Abspieler gibt.

Funktionen im eigenen Netz (Geräte im WLAN, Verbindungen) bleiben verfügbar. Ein Balken im Chat zeigt, dass der Modus aktiv ist.

**Google trennen im Offline-Modus:** Die Verbindung wird dann nur auf deinem Rechner getrennt. Der Zugriff wird nicht bei Google widerrufen; die Oberfläche weist darauf hin.

**Grenzen des Offline-Modus (Stand 1.7.9):**

- Outlook gleicht weiter über den eigenen Server ab.
- Programme lassen sich weiter ohne Zusatzangaben starten; ein Browser lädt dann seine Startseite.
- Office-, PDF- und Mediendateien können selbst Verweise ins Netz enthalten. „Datei öffnen“ ohne Programm prüft Dokumente und Bilder nicht.
- Eine Datei kann zwischen Prüfung und Start ausgetauscht werden.
- Eine Mediendatei, in der Listentext erst nach den Mediendaten steht, gilt als Medium.
- Zum Prüfen liest E.L.L.A. auch OneDrive-Platzhalter und Netzlaufwerke unter den Musik-Orten.
- Eine ganze Musikbibliothek mit mehr als 2000 Dateien, mehr als vier Ordnerebenen oder mehr als 2 Sekunden Prüfzeit ist gesperrt. Ein einzelnes Album oder ein Titel geht.
- Beim Prüfen von Ordnern überspringt E.L.L.A. Dateiarten, die der VLC-Player in seiner Voreinstellung ignoriert. Hast du diese Voreinstellung geändert, stimmt die Annahme nicht.
- Gesperrt sind offline auch rein lokale Wiedergabelisten in anderen Formaten als M3U, M3U8, PLS, WPL, ZPL und CUE sowie M3U-Listen mit `#EXTVLCOPT`-Zeilen.
- Ein Ordner mit Verknüpfungen (symbolischen Links) gilt als nicht prüfbar und ist gesperrt.

### Barrierefreiheit

Unter **Einstellungen → Modus → Barrierefreiheit**:

- **Blind-Modus:** Jede Antwort wird vorgelesen. Antworten kommen als einfacher Text ohne Formatierung. Töne zeigen an, ob E.L.L.A. bereit ist, nachdenkt oder antwortet. Alle Knöpfe sind für Bildschirmleser beschriftet.
- **Gehörlosen-Modus:** E.L.L.A. liest nichts vor, und der Knopf für die Sprachausgabe ist ausgeblendet. Es gibt **kein Wakeword, kein „Freihand“ und keine manuelle Aufnahme**. **Diktat bleibt möglich** (auch per Tastenkürzel), mit sichtbarer Anzeige. Ein Hinweisbalken zeigt, dass der Modus aktiv ist, auch in Aura und HUD.

### Gestensteuerung

Unter **Einstellungen → Modus → Gestensteuerung** schaltest du die Steuerung per Handbewegung vor der Kamera ein. Sie ist zunächst aus.

### Wahrnehmung

Im eigenen Reiter **Einstellungen → Wahrnehmung** entscheidest du, was E.L.L.A. über sich und über dich wahrnehmen darf. Oben erklärt ein kurzer Text, wie es funktioniert, darunter stehen die Schalter. **Alle Schalter sind ab Werk aus.** Ausgewertet wird auf deinem Rechner; was bei eigenem Cloud-Schlüssel mitgeht, steht unten. Im Hausaufgaben-Modus sind diese Schalter immer aus; der Notschalter schaltet sie ebenfalls aus. Im Gespräch lassen sie sich nicht einschalten.

| Schalter               | Was er bewirkt                                                                                                                                                                                 |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Körperbewusstsein      | E.L.L.A. kennt die Auslastung ihres Rechners (Prozessor, Arbeitsspeicher, Grafikspeicher, freier Platz, Stimme). Auf „Wie geht es dir?“ antwortet sie aus diesen Messwerten.                   |
| Selbstbild             | E.L.L.A. wertet ihr eigenes Werkzeug-Protokoll der letzten 30 Tage aus. Auf „Was kannst du gut?“, „Worin bist du schlecht?“ oder „Wie lange kennen wir uns?“ antwortet sie aus diesen Angaben. |
| Stimmung erkennen      | E.L.L.A. erkennt eine klar ausgedrückte Stimmung in deiner Nachricht und passt die Form ihrer Antwort an.                                                                                      |
| Reflexion              | E.L.L.A. zählt für abgeschlossene Tage, was bei ihrer eigenen Arbeit auffiel (siehe unten).                                                                                                    |
| Neugier                | E.L.L.A. darf höchstens einmal am Tag selbst etwas fragen (siehe unten).                                                                                                                       |
| Wachstum               | E.L.L.A. hält Wochenberichte und Meilensteine aus Messwerten fest (siehe unten).                                                                                                               |
| Erinnerungen einfärben | In der Gedächtnis-Liste steht zu manchen Erinnerungen, ob die Nachricht dazu belastet oder gut gelaunt klang. Nur eine Anzeige (siehe unten).                                                  |

**Stimmung erkennen:** Schreibst du etwa „Mir geht es schlecht“ oder „Ich bin total erschöpft“, antwortet E.L.L.A. ruhig und kurz, ohne Witze. Bei „Ich freu mich“ oder „Mir geht's super“ darf sie etwas lockerer sein. Das ändert nur die Form, nicht den Inhalt und nicht ihren Charakter. Erkannt wird nach festen Mustern in der aktuellen Nachricht, ohne Sprachmodell. Was nicht klar ausgedrückt ist, gilt als neutral; viele Sätze werden so nicht erkannt. Mit eigenem Cloud-Schlüssel geht der Hinweis zur Antwortform wie jede Nachricht an den Cloud-Anbieter. Wirkt ein Hinweis, hält ein Protokolleintrag fest, dass er angewendet wurde, nie deinen Text.

**Ein Hinweis aus Text und Stimme:** „Stimmung erkennen“ und die Stress-Erkennung ergeben gemeinsam höchstens einen Hinweis. Klingt dein Text belastet, antwortet E.L.L.A. ruhiger und kürzer; klingt er gut, etwas lockerer. Die Stimme zählt nur bei Stufe „hoch“: Allein führt sie zu ruhiger und kürzer, bei gutem Text gibt es keinen Hinweis. Wirkt ein Hinweis, steht das unter der Antwort, zum Beispiel „E.L.L.A. antwortet gerade ruhiger und kürzer, weil …“ (im Präsentationsmodus ausgeblendet, nach dem Neuladen nicht erneut). Ein Protokolleintrag hält fest, dass der Hinweis angewendet wurde, nie deinen Text. Der Hinweis ist eine Bitte an das Sprachmodell: Mit dem lokalen `llama3.1:8b` war eine Wirkung in Messungen nicht belegt.

**Reflexion:** Für abgeschlossene Tage zählt E.L.L.A. ungeprüfte Antworten, Fehler bei Werkzeugen und Daumen runter und vergleicht mit den 14 Tagen davor. Höchstens drei Befunde je Tag, in festen Sätzen mit Zahlen, ohne Sprachmodell. Nach dem Einschalten werden auch die letzten 7 Tage davor ausgewertet (Befunde zu Werkzeugen erst für die Zeit nach dem Update). Von selbst spricht sie nicht davon.

- **Lesen:** auf der Seite **Selbstbild** unter **Reflexion**, oder du fragst „Was ist dir an dir aufgefallen?“. E.L.L.A. zeigt den Bericht dann wörtlich.
- **Löschen:** **Löschen** je Tag oder **Alle löschen**. Nach 90 Tagen werden Einträge gelöscht. Im Backup sind sie nicht enthalten.
- **Werte-Kompass** (ebenfalls auf der Seite **Selbstbild**): vier feste Werte (Ehrlich, Verlässlich, Hilfreich, Offen) mit berechneten Gewichten. Sie lassen sich nicht einstellen und ändern weder Verhalten noch Antworten, nur die Reihenfolge der Befunde und höchstens einen Fokus-Satz.
- **Mit eigenem Cloud-Schlüssel:** Ein gezeigter Bericht gehört zum Gesprächsverlauf und geht bei weiteren Nachrichten mit an den Cloud-Anbieter.

**Neugier:** Weiß E.L.L.A. wenig über einen Bereich (Projekte, Vorlieben, Orte, dich), stellt sie höchstens einmal am Tag eine Frage als Karte **Frage von E.L.L.A.** neben dem Chat, nicht als Chat-Nachricht und nicht vorgelesen. Die Fragen sind fest, jede kommt nur einmal. Deine Antwort geht nicht an den Chat. Mit **Merken** wird sie wörtlich mit der Frage als Erinnerung gespeichert; wie jede Erinnerung kann sie in spätere Antworten einfließen und geht dann bei eigenem Cloud-Schlüssel auch an den Cloud-Anbieter. Danach gibt es **Rückgängig**; vorher außerdem **Nicht jetzt**, **Diese nicht mehr** und **Keine Fragen mehr**.

### Die Seite „Selbstbild“

Die Seite **Selbstbild** zeigt, was E.L.L.A. über sich selbst gemessen hat. Du erreichst sie über die Navigation (Seitenleiste, HUD und Aura). Geschaltet wird weiter in den Einstellungen im Reiter **Wahrnehmung**.

| Abschnitt                                      | Inhalt                                                                                                         |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Befinden                                       | Technische Messwerte, gemessen beim Öffnen der Seite, ohne Verlauf (Schalter Körperbewusstsein)                |
| Bereiche                                       | Was zuverlässig klappt, öfter schiefgeht oder nicht eingerichtet ist (Schalter Selbstbild; gilt für das Gerät) |
| Einordnung der Antworten                       | Nachgeschaut, aus dem Kopf, nicht geklappt in den letzten 30 Tagen, aktives Profil; kein Schalter              |
| Wochenbericht, Meilensteine                    | Schalter Wachstum                                                                                              |
| Reflexion, Werte-Kompass, Im Leerlauf erledigt | Aus dem Reiter Wahrnehmung hierher umgezogen                                                                   |

Im Hausaufgaben-Modus bleiben die Einordnung, Wochenbericht, Meilensteine und Reflexion leer, und es lässt sich nichts löschen.

### Wochenbericht und Meilensteine

Mit dem Schalter **Wachstum** (ab Werk aus) hält E.L.L.A. aus Messwerten fest, ohne Sprachmodell:

- **Wochenbericht:** je abgeschlossene Kalenderwoche (Montag bis Sonntag) für das aktive Profil. Nach dem Einschalten werden bis zu 4 Wochen nachgeholt. Die Teile Auskünfte und Aufträge, Werkzeuge und Rückmeldungen erscheinen erst ab 5 Fällen; verglichen wird nur als Zahl mit der Vorwoche. Einträge werden nach 90 Tagen gelöscht, **Löschen** und **Alle löschen** gehen jederzeit.
- **Meilensteine:** nur „erstmals gelungen“ und „erstmals zuverlässig gemessen“. Bei „erstmals gelungen“ meint der Tag das erste Mal im Protokoll (nicht unbedingt überhaupt), bei „erstmals zuverlässig gemessen“ den Tag der Feststellung. Ein Meilenstein wird nicht zurückgenommen; **Löschen** blendet ihn dauerhaft aus.
- **Nie von selbst:** E.L.L.A. spricht den Bericht nicht an. Fragst du nur danach, zum Beispiel „Zeig mir deinen Wochenbericht“, antwortet sie mit dem festen Satz „Den Wochenbericht findest du auf der Seite Selbstbild.“

Am Anfang ist vieles leer. Geplante Setups und Pipelines zählen nicht mit. Das Backup enthält weder Wochenberichte noch Meilensteine.

### Wartung im Leerlauf

Kommt 10 Minuten lang keine Chat-Nachricht und ist der Prozessor wenig ausgelastet, erledigt E.L.L.A. Wartung für alle Profile: die Reflexion (nur mit Schalter), Wochenbericht und Meilensteine (nur mit dem Schalter Wachstum), alle 7 Tage das Zusammenführen doppelter Erinnerungen und täglich das Aufräumen.

**Das Aufräumen löscht endgültig:** Werkzeug-Protokoll und Systemereignisse, die älter als 90 Tage sind, Chat-Nachrichten, die älter als 180 Tage sind, leere Sitzungen und Reflexionen, die älter als 90 Tage sind. Beim ersten Leerlauf nach dem Update geschieht das gebündelt. Wer Älteres behalten will, sichert **vor dem Update** den Datenordner (Kapitel 17). Was erledigt wurde, steht auf der Seite **Selbstbild** unter **Im Leerlauf erledigt**.

### Erinnerungen einfärben

Der Schalter im Reiter **Wahrnehmung** ist ab Werk aus. War er in einer älteren Version eingeschaltet, wird er einmalig ausgeschaltet, und im Reiter erscheint ein Hinweis.

- **Was passiert:** Übernimmt E.L.L.A. aus deiner Nachricht nebenbei eine Erinnerung und klang die Nachricht eindeutig belastet oder gut gelaunt, hält sie das als Vermerk dazu fest – nach festen Wortmustern, ohne Sprachmodell. Einträge, die du selbst anlegst oder ausdrücklich speichern lässt, bekommen meist keinen.
- **Nur eine Anzeige:** Du siehst den Vermerk nur in der Liste auf der Seite **Gedächtnis** („Geschätzt: Nachricht klang belastet“ oder „… gut gelaunt“). Er ändert weder ihre Antworten noch, woran sie sich erinnert, wird an keinen Cloud-Anbieter geschickt und ist nicht im Backup.
- **Eine Schätzung:** Die Erkennung findet nur rund 36 bis 37 Prozent der belasteten oder guten Sätze und kann sich irren. Fehlt der Vermerk, sagt das nichts aus.
- **Löschen:** einzeln mit **Vermerk löschen** (die Erinnerung bleibt) oder alle des aktiven Profils mit **Alle Stimmungsvermerke löschen** im Reiter **Wahrnehmung** (nicht im Hausaufgaben-Modus).
- Der Schalter gilt für alle Profile. Schaltest du ihn aus, kommt nichts Neues dazu, und vorhandene Vermerke werden ausgeblendet, aber nicht gelöscht.

**Körperbewusstsein:** Läuft alles normal, sagt sie zum Beispiel „Alles läuft rund.“ Ist der Grafikspeicher oder der Arbeitsspeicher fast voll, sagt sie, dass sie gerade langsamer ist. In den Erscheinungsbildern HUD und Aura steht ihr Zustand zusätzlich im Feld **System** in der Zeile **Befinden**. Die Messwerte liest E.L.L.A. nur bei eingeschaltetem Schalter.

**Selbstbild:** E.L.L.A. unterscheidet, ob etwas an ihr lag (sie hat ein Werkzeug falsch benutzt), ob etwas nicht eingerichtet ist (zum Beispiel Google nicht verbunden) oder ob es an der Lage lag (die Zwischenablage war leer). Nur das Erste zählt als Schwäche. Hat sie in einem Bereich zu wenig gemacht, sagt sie darüber nichts.

Die Angaben stammen aus Messungen. Wie E.L.L.A. sie formuliert, entscheidet das Sprachmodell – das lokale Modell hängt dabei gelegentlich ein eigenes Detail an.

### Stress-Erkennung

Im selben Reiter steht der Abschnitt **Stress-Erkennung** mit dem Schalter **Stimmanalyse aktivieren**. Ist er an, misst E.L.L.A. bei Spracheingaben Lautstärke, Tonhöhe und Klang deiner Stimme. Klingt sie angespannt, antwortet E.L.L.A. ruhiger. Die Auswertung läuft in E.L.L.A. selbst, ohne Zusatzprogramm und ohne Internet. Die Stimme wirkt nur bei deutlicher Anspannung; mit dem Text zusammen entsteht höchstens ein Hinweis (siehe „Ein Hinweis aus Text und Stimme“ oben).

- Der Schalter ist ab Werk aus. Ohne deine Zustimmung wird deine Stimme gar nicht auf Anspannung ausgewertet.
- Die Grenzwerte sind fest eingestellt und noch nicht an echten Stimmen geeicht. Die Einschätzung kann danebenliegen.
- Die Stress-Erkennung ist ein eigener Schalter, verhält sich aber wie die übrige Wahrnehmung: Im Hausaufgaben-Modus ist sie aus, und der Notschalter schaltet sie ab.

---

## 16. Sprachmodell und Cloud-Anbieter

Alle Einstellungen dazu stehen unter **Einstellungen → LLM**.

### Lokal oder Cloud

E.L.L.A. kann neben dem lokalen Modell drei Cloud-Anbieter nutzen: **OpenAI**, **Claude** (Anthropic) und **Hetzner AI Inference**, jeweils mit deinem eigenen Schlüssel. Gemini wird nicht unterstützt. Lokal (Ollama) bleibt der Standard; die Cloud ist eine bewusste Entscheidung.

| Betriebsart        | Bedeutung                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| **Lokal (Ollama)** | Alles läuft auf deinem Rechner. Ein Cloud-Anbieter wird nie benutzt.                                                     |
| **Cloud**          | Antworten kommen vom gewählten Cloud-Anbieter (intern: Cloud zuerst). Du brauchst einen eigenen Schlüssel.               |
| **Auto**           | Die Vorgabe: zuerst lokal. Der Cloud-Anbieter springt nur ein, wenn Ollama nicht läuft und ein Schlüssel hinterlegt ist. |

Unter **Einstellungen → LLM** wählst du die Betriebsart und den Cloud-Anbieter. Je Anbieter gibt es ein Feld für den Schlüssel (mit **Schlüssel entfernen** nimmst du ihn wieder heraus), die Modellwahl und **Prüfen**. Die Wahl von Betriebsart und Anbieter gilt sofort, ohne **Speichern**; Schlüsselfelder werden mit **Speichern** gesichert. Im Hausaufgaben-Modus und im Offline-Modus wird kein Cloud-Anbieter benutzt (Kapitel 15).

**Zustimmung (Kachel im Reiter LLM).** Je Anbieter steht dort ein Satz dazu, was dorthin geht. Erst wenn du bewusst zustimmst, geht etwas an diesen Anbieter. Steht die Betriebsart auf **Cloud** und fehlt die Zustimmung, antwortet E.L.L.A. lokal und zeigt im Chat einen festen Hinweis. Wer schon einen OpenAI-Schlüssel eingetragen hatte, gilt einmalig als zugestimmt. Der Notschalter lässt Schlüssel und Zustimmungen stehen.

**Was nur mit OpenAI geht.** Die Spracherkennung über die Cloud (Whisper) und die OpenAI-Websuche gibt es nur, wenn OpenAI dein gewählter Cloud-Anbieter ist. Bei Claude oder Hetzner läuft die Spracherkennung lokal, und die Websuche geht nur über DuckDuckGo. Die Gedächtnis-Suche bleibt immer lokal.

**Fehler oder Limit beim Anbieter.** Meldet der Anbieter einen Fehler oder ist sein Verbrauchsdeckel erreicht, zeigt E.L.L.A. eine feste Meldung und antwortet im selben Zug mit dem lokalen Modell. Danach pausiert der Anbieter kurz.

### Der eigene Ollama-Server

E.L.L.A. startet ihr eigenes Ollama und benutzt nur dieses. Es lauscht auf dem Port 11435; ist er belegt, nimmt E.L.L.A. den nächsten freien bis 11454, zuletzt einen vom Betriebssystem vergebenen. Den Port 11434, den ein selbst installiertes Ollama üblicherweise belegt, fasst sie nie an. Ein separat installiertes oder laufendes Ollama wird deshalb **nicht mehr mitbenutzt**, auch nicht, wenn es schon läuft; E.L.L.A. beendet es auch nie.

Die Modelle liegen im Datenordner von E.L.L.A. (`ollama-models`). Modelle, die du bisher in einem anderen Ollama geladen hattest, sieht E.L.L.A. nicht. Sie lädt das Chat-Modell einmalig selbst nach (nicht im Offline-Modus); das Gedächtnis-Modell kommt mit dem Paket. Du musst nichts im Terminal mit `ollama pull` laden: Trägst du den Namen eines eigenen Modells ein, lädt E.L.L.A. es.

Der gewählte Port steht im Datenordner in `ollama-server.json`. Unter **Einstellungen → Über E.L.L.A.** zeigt die Support-Info ihn an.

### Wenn das lokale Modell nicht läuft

Startet E.L.L.A.s eigenes Ollama nicht oder stürzt es ab, zeigt E.L.L.A. oben einen Hinweis:

- **Mit Cloud-Schlüssel:** „Das lokale Modell läuft gerade nicht — E.L.L.A. antwortet über deinen Cloud-Anbieter. Erinnerungen speichern und Dokumente einlesen geht erst wieder, wenn es läuft. Ein Neustart von E.L.L.A. versucht es erneut.“
- **Ohne Cloud:** „Das lokale Modell läuft gerade nicht — KI-Funktionen sind nicht verfügbar. Ein Neustart von E.L.L.A. versucht es erneut.“
- Im Hausaufgaben-Modus gilt auch mit Schlüssel der Text „Ohne Cloud“.

E.L.L.A. versucht bei einem Absturz selbst, das Modell neu zu starten; ihr Hintergrund-Dienst (die API) startet dabei kurz zweimal neu. E.L.L.A. spricht nie ein anderes Ollama auf deinem Rechner an. Hilft das nicht, starte E.L.L.A. neu.

### Modelle werden geprüft

E.L.L.A. merkt sich für jedes ihrer Modelle (Chat, Sprache, Gedächtnis, Bild, persönliches Modell) einen Prüfwert. Weicht ein Modell später davon ab – etwa weil es unter gleichem Namen ausgetauscht oder verändert wurde –, **sperrt E.L.L.A. es** und zeigt eine Zeile mit „Ansehen“ und einen Dialog. Dort siehst du, was abweicht.

- **Erster Start:** Das Modell, das du bei der Einrichtung wählst, merkt sich E.L.L.A. automatisch, mit einer ruhigen Statuszeile; es ist kein zusätzlicher Schritt. Das gilt nur für ein offizielles, schlichtes Modell.
- **Update von einer älteren Version:** Die schon eingestellten Modelle merkt sich E.L.L.A. einmalig, mit einem sichtbaren Vermerk.
- **Freigeben:** Eine Abweichung gibst du immer ausdrücklich frei. Im Hausaufgaben-Modus geht das nicht. Der Notschalter nimmt solche Freigaben zurück.
- **Modell neu laden:** Der Hauptknopf im Dialog lädt das Modell neu (offline ausgegraut). Beim Gedächtnis-Modell heißt die Möglichkeit „aus dem Paket wiederherstellen“; weicht es vom mitgelieferten Stand ab, bleibt es gesperrt, bis du das tust oder es bewusst übernimmst.
- **Persönliches Modell** (`ella-personal`) verändert: E.L.L.A. antwortet mit dem Basismodell und zeigt einen Hinweis; der Chat bleibt nutzbar.
- **Prüfdatei unlesbar oder gelöscht:** Ist die Prüfdatei weg, obwohl E.L.L.A. sie schon einmal angelegt hatte, bleiben die Modelle gesperrt, bis du bestätigst. Mitgelieferte Modelle im Stand des Releases bleiben nutzbar.
- **Geprüfter Stand für `llama3.1:8b`:** Das Programm kennt den Modellstand dieses Releases (für `llama3.2:3b` gibt es keinen solchen Eintrag). Das heißt nicht, dass dieser Stand alle Prüfläufe bestanden hat. Liegt unter dem Namen ein anderer Stand, erscheinen Chip und Hinweis „weicht vom geprüften Stand ab“; allein deshalb wird das Modell nicht gesperrt. Passt der Stand, fehlt aber die Prüfdatei, obwohl sie da sein sollte, oder ist sie ungültig, ist das Modell nutzbar, ohne dass ein Wert gemerkt ist; die Tiefenprüfung ist dann nicht möglich. Wechselt ein abweichend gemerktes Modell auf den geprüften Stand, wird der alte Eintrag ohne Dialog ersetzt, und die Historie deiner Freigaben dazu entfällt. Ein automatisch gemerkter Eintrag mit dem geprüften Stand bleibt „automatisch gemerkt“. Holt „Modell neu laden“ einen anderen Stand, meldet der Dialog „Das Modell ist neu geladen und geprüft.“, der Chip aber „Weicht vom geprüften Stand ab“.
- **Tiefenprüfung:** Beim ersten Merken, auf Knopfdruck und wenn sich Größe oder Änderungszeit einer Modelldatei geändert haben; nie regelmäßig.
- Bei der Spracheingabe gilt: Ist das Modell für den Textabgleich gesperrt, gibt E.L.L.A. den rohen Text der Spracherkennung weiter, und der Chat meldet die Sperre.

### Das lokale Modell

E.L.L.A. schlägt bei der Einrichtung ein Modell vor, das zu deinem Rechner passt. Das Standardmodell ist `llama3.1:8b`. Du kannst später ein anderes Hardware-Profil wählen oder den Namen eines eigenen Ollama-Modells eintragen. Nicht jedes Modell kann Werkzeuge benutzen – mit dem Standardmodell ist E.L.L.A. erprobt.

### Cloud-Modelle wählen

Mit einem Cloud-Schlüssel wählst du selbst, welches Modell E.L.L.A. beim jeweiligen Anbieter nutzt:

- **Haupt-Modell** – für Chat, Werkzeuge und Bilder.
- **Schnell-Modell** – für Hilfsaufgaben wie Schach, Gedächtnis und Diktat.

Ohne eigene Auswahl gelten vorläufig diese Empfehlungen: bei OpenAI `gpt-6-luna`, bei Claude `claude-sonnet-5-5` (Schnell-Modell `claude-haiku-5-5`), bei Hetzner `zai-org/GLM-5.3` (Schnell-Modell `zai-org/GLM-5.3-Flash`; auswählbar ist auch `Aleph-Alpha/Kolibri-1`). Mit **Verfügbare Modelle laden** siehst du, was dein Schlüssel anbietet. **Prüfen** testet, ob ein Modell Werkzeuge aufrufen, Bilder verstehen und fortlaufend antworten kann. Ein Modell, das keine Werkzeuge aufruft, kann chatten, aber nichts am PC erledigen.

Schaltet OpenAI ein Modell ab, nutzt E.L.L.A. bis zum nächsten Start die Empfehlung und sagt dir das im Chat. Die älteren Modelle `gpt-4o` und `gpt-4o-mini` schaltet OpenAI am 14.01.2027 ab.

**Kosten und Daten:** Für die Nutzung eines Cloud-Anbieters zahlst du an diesen Anbieter, nach dem gewählten Modell. Deine Nachrichten gehen dann an seine Schnittstelle – auch Seiten, die E.L.L.A. im Browser liest, und die passenden Erinnerungen, die in die Antwort einfließen. Dazu gehören auch gespeicherte Neugier-Antworten, der Hinweis zur Antwortform und ein im Gespräch gezeigter Reflexionsbericht (Kapitel 15). Das Feld **Cloud-Anfragen** und das Dashboard zeigen, wie oft das heute geschehen ist, aufgeschlüsselt nach Anbieter.

### Persönliches Modell

E.L.L.A. kann aus deinen Bewertungen ein persönliches Modell trainieren. Eine Antwort mit Daumen hoch wird ein Lernbeispiel – außer Antworten, für die E.L.L.A. Werkzeuge benutzt hat (ihr Inhalt, etwa ein Kurs oder das Wetter, wäre beim nächsten Mal veraltet). Ab 50 Beispielen ist ein Training möglich (**Einstellungen → Tools → Persönliches Modell (LoRA)**). Es läuft vollständig auf deinem Rechner, dauert je nach Hardware 10 bis 30 Minuten und braucht eine Grafikkarte mit mindestens 12 GB Speicher.

Im installierten Programm ist das Training gesperrt; dort steht „Im installierten Programm nicht verfügbar“. Die nötigen Skripte wurden nie mit ausgeliefert, auch in früheren Versionen konnte das Training dort nicht laufen. Ein vorhandenes persönliches Modell (`ella-personal`) lässt sich weiter nutzen. Aus dem Quelltext gestartet geht das Training wie beschrieben.

---

## 17. Updates

### Nach Updates suchen

E.L.L.A. sucht **nie von selbst** nach Updates. Du stößt die Prüfung an:

1. Öffne **Einstellungen → Über E.L.L.A.**
2. Klicke unter **Updates prüfen** auf **Jetzt prüfen**.

E.L.L.A. fragt bei GitHub nach der neuesten Version. Dabei werden keine Daten über dich oder deinen Rechner übertragen. Gibt es eine neue Version, siehst du Versionsnummer, Datum, Größe und was neu ist.

### Von 1.7.8 oder 1.7.9 auf 1.8.0

Das geht über den Update-Knopf (siehe „Update installieren“) oder mit `ELLA-Setup-1.8.0.exe` von Hand. Der Weg von 1.7.9 auf 1.8.0 ist noch nicht erprobt. Was sich im Verhalten ändert, steht im [Changelog](../changelog.md): der Desktop-Modus (ab Werk aus) und die Änderungen an Plugins und Sprachausgabe; von 1.7.8 außerdem die Cloud-Anbieter (Kapitel 16) und der strengere Offline-Modus (Kapitel 15).

### Von 1.7.3 auf 1.8.0

**Unser Rat:** Beende E.L.L.A., kopiere den Ordner `%APPDATA%\ELLA` an einen sicheren Ort (mindestens den Unterordner `mariadb-data`), lade `ELLA-Setup-1.8.0.exe` selbst herunter und **führe das Setup von Hand aus**. In der Store-Fassung kommt das Update über den Store; wo deren Datenordner liegt, steht unten unter „Zurück auf 1.7.3 aus der Store-Fassung“.

Nutzt du trotzdem den Update-Knopf in 1.7.3, gilt für diesen Sprung:

- 1.7.3 ruft den Installer still auf. Das neue Setup zeigt sich in diesem Fall trotzdem mit einem **sichtbaren Installer-Fenster** mit Abschlussseite. E.L.L.A. startet danach nicht von selbst, sondern über den Haken auf dieser Seite.
- **Bevor die alte Version entfernt wird, prüft das Setup den freien Platz.** Reicht er nicht, nennt es benötigten und freien Platz und bricht ab, ohne etwas zu entfernen. Lässt sich der Platz nicht messen, läuft die Installation weiter.
- **Nach einem Abbruch startet E.L.L.A. nicht von selbst.** Starte sie selbst wieder.
- **Fehlt danach das Programm,** führe das Setup noch einmal von Hand aus. Deine Daten unter `%APPDATA%\ELLA` bleiben erhalten. Der heruntergeladene Installer liegt unter `%LOCALAPPDATA%\@elladesktop-updater\pending\`.
- **Grenze:** Greift ein Virenschutz ein, nachdem die alte Version entfernt wurde, kann sie trotzdem weg sein. Fehlen nach der Installation wichtige Programmdateien, meldet das Setup eine unvollständige Installation.

Der Sprung von 1.7.3 auf 1.7.8 ist laut Nutzerbericht vom 06.12.2026 auf einem Laptop ohne Probleme durchgelaufen (keine Einzelheiten festgehalten, von uns nicht nachgeprüft). Der Bericht betrifft den Installer von 1.7.8.

**Was sich beim ersten Start ändert:**

- Die **Datenbank** wird gesichert und umgestellt (siehe unten). Dieser Start dauert länger.
- Beim ersten Leerlauf werden **alte Einträge gelöscht** (Kapitel 15, „Wartung im Leerlauf“).
- Herunterfahren, Neustart, Ruhezustand und Webcam-Fotos brauchen eine Rückfrage (Kapitel 13).
- Im Hausaufgaben-Modus geht nichts an einen Cloud-Anbieter, und „Beenden“ im Infobereich verlangt die PIN (Kapitel 15).
- Mit einem Cloud-Anbieter (OpenAI, Claude, Hetzner) nennst du die Angaben möglichst gleich mit; auf eine Rückfrage kannst du auch antworten (Kapitel 4).
- Für das Mikrofon gelten neue Regeln (Kapitel 6 und 15).
- Netzwerkpfade nur noch unter eingetragenen Orten (Kapitel 11); das Training des persönlichen Modells ist im installierten Programm gesperrt (Kapitel 16).

### Update installieren

Diese Schritte gelten, wenn du von 1.7.8 oder neuer aktualisierst; für den Sprung von 1.7.3 siehe oben.

1. Klicke auf **Herunterladen**. Ein Balken zeigt den Fortschritt. Du kannst abbrechen.
2. Ist der Download fertig, klicke auf **Neu starten und installieren**.

E.L.L.A. prüft vorher, ob genug Platz frei ist (bei getrennten Laufwerken rund 4 GB auf dem Laufwerk des Programms und 5 GB im Temp-Ordner; liegen beide auf demselben Laufwerk, zusammen rund 6 GB), und beendet sich dann. Der Installer läuft **mit Fenster**: Du siehst den Fortschritt. Windows fragt nach Administratorrechten, wenn E.L.L.A. unter „Programme“ liegt; bestätige das. Am Ende klickst du auf **Fertig**, dann startet E.L.L.A. wieder. Deine Daten und Einstellungen bleiben erhalten.

**Ab 1.7.9** zählt die Platzprüfung auch die Kopie mit, die das Setup von sich ablegt: bis zu etwa 1,2 GB zusätzlich, meist auf dem Laufwerk des Temp-Ordners. Liegt die Kopie auf einem eigenen Laufwerk, braucht es dort bis etwa 2,2 GB. Liegt alles auf einem Laufwerk, sind es zusammen bis etwa 7,5 GB.

Manche Virenschutz-Programme bremsen oder stören den Installer, weil er viele Dateien schreibt. Gibt es dabei Probleme, lege für den Installer eine Ausnahme an oder pausiere den Echtzeitschutz kurz.

E.L.L.A. lädt nur die Teile herunter, die sich geändert haben. Ein Update ist deshalb meist viel kleiner als der vollständige Installer. Dafür bewahrt E.L.L.A. eine Kopie des letzten Installers auf deinem Rechner auf: rund 1,2 GB.

### Neue Datenbank-Version (ab 1.7.8)

Seit 1.7.8 bringt E.L.L.A. eine neuere Datenbank mit (MariaDB 11.8 statt 11.4). Damit arbeitet die Vektorsuche, mit der sie Erinnerungen und Dokumentstellen findet, auch in der installierten Fassung; verglichen wird exakt, ein Vektor-Index wird nicht angelegt. Beim ersten Start nach dem Update von 1.7.3 oder älter stellt E.L.L.A. deine Daten selbst um:

1. Sie prüft den freien Platz (nötig ist das 1,1-Fache des Datenordners plus 512 MiB) und **kopiert den Datenordner**. Reicht der Platz nicht oder scheitert die Kopie, wird **nichts** umgestellt.
2. Erst dann stellt sie die Datenbank um. Das kann ein paar Minuten dauern. Lass E.L.L.A. offen und fahre den Rechner in dieser Zeit nicht herunter.

**Die Sicherung** liegt unter `%APPDATA%\ELLA\mariadb-backup`. Sie enthält persönliche Daten, auch Erinnerungen, die du später löschst. E.L.L.A. löscht sie **nach 14 Tagen** selbst (beim Start oder im laufenden Betrieb). Unter **Einstellungen → Über E.L.L.A.** siehst du sie und kannst sie sofort löschen. Lässt sie sich nicht vollständig löschen (zum Beispiel weil ein anderes Programm eine Datei festhält), steht sie dort als unvollständig gelöscht und lässt sich erneut löschen. Du kannst den Ordner der Sicherung auch jederzeit von Hand löschen. Muss E.L.L.A. die Datenbank neu anlegen (der Datenordner fehlt), während noch Sicherungen da sind, löscht sie diese auch später nicht mehr von selbst.

Solange die Umstellung nicht abgeschlossen ist (gescheitert, unterbrochen oder nicht begonnen), löscht E.L.L.A. beide zugehörigen Sicherungen (die erste und die jüngste) **nicht von selbst**, auch nicht nach 14 Tagen. Brauchst du sie nicht mehr, lösche sie unter **Über E.L.L.A.** oder von Hand.

**Ab 1.7.9** läuft die 14-Tage-Frist erst, wenn die Umstellung gelungen ist. Willst du unter **Über E.L.L.A.** die erste Sicherung löschen, warnt E.L.L.A.: Sie ist dein Rückweg. Fehlt die erste Sicherung, wird sie nie durch einen halben Stand ersetzt. Sicherungen ordnet E.L.L.A. über den Ordnernamen zu, auch wenn der Datenordner verschoben wurde.

**Konnte die Umstellung gar nicht beginnen** (die Datenbank brauchte zu lange zum Starten, ein Virenschutz hat ein Programm blockiert oder das Datenbank-Konto `root` hat ein Passwort), ist nichts umgestellt. E.L.L.A. versucht es beim nächsten Start erneut. Gibt es schon eine Sicherung, zeigt der Bildschirm auch hier den Rückweg.

**Scheitert oder reißt die Umstellung ab**, zeigt E.L.L.A. die Ursache und die Pfade an. Dieselbe Version versucht es nicht von selbst noch einmal und arbeitet nicht mit dem halben Stand weiter. Erst eine spätere Version mit neuerer Datenbank darf es erneut versuchen.

**Zurück auf 1.7.3 (von Hand, Installer-Fassung).** Ein Zurückstufen ohne die Sicherung wird nicht unterstützt: Die alte Datenbank kann die umgestellten Daten nicht verlässlich lesen. Was nach der Sicherung gespeichert wurde, fehlt danach.

1. E.L.L.A. über das Symbol neben der Uhr beenden. **Kopiere zuerst den Ordner der Sicherung** (`mariadb-backup\<Name der Sicherung>`) zusätzlich an einen sicheren Ort, zum Beispiel in deine Dokumente.
2. E.L.L.A. deinstallieren. Deine Daten bleiben dabei erhalten.
3. Im Ordner `%APPDATA%\ELLA` den Ordner `mariadb-data` umbenennen, zum Beispiel in `mariadb-data-defekt`.
4. Aus der Sicherung den Ordner `data` nach `%APPDATA%\ELLA` kopieren und in `mariadb-data` umbenennen.
5. **Erst danach** E.L.L.A. 1.7.3 mit dem Installer von Hand installieren und starten.

Willst du stattdessen die Umstellung mit der neuen Version noch einmal versuchen, genügen die Schritte 3 und 4 (E.L.L.A. vorher beenden); beim nächsten Start sichert und stellt sie erneut um.

**Zurück auf 1.7.3 aus der Store-Fassung.** Hier liegen Datenordner **und Sicherung** im Paketordner, meist unter `%LOCALAPPDATA%\Packages\<Paket>\LocalCache\Roaming\ELLA`; E.L.L.A. zeigt den Pfad an. **Beim Deinstallieren wird dieser Ordner samt Sicherung gelöscht.** Deshalb in genau dieser Reihenfolge:

1. E.L.L.A. beenden und **zuerst** den ganzen Ordner `ELLA` aus dem Paketordner an einen sicheren Ort außerhalb kopieren, zum Beispiel in deine Dokumente.
2. Prüfen, dass die Kopie den Ordner `mariadb-backup` enthält. Erst dann die Store-Fassung deinstallieren.
3. Den kopierten Ordner nach `%APPDATA%\ELLA` legen (gibt es dort schon einen, diesen vorher umbenennen).
4. Darin `mariadb-data` in `mariadb-data-defekt` umbenennen, den Ordner `data` aus der Sicherung dorthin kopieren und ihn `mariadb-data` nennen.
5. **Erst danach** E.L.L.A. 1.7.3 mit dem Installer von GitHub installieren. Ältere Versionen gibt es nicht im Store.

Belegt eine **andere Datenbank** den Port 3306, fasst E.L.L.A. sie nicht an, sondern meldet das. Das kann ein eigener MariaDB- oder MySQL-Dienst sein oder ein Rest eines früheren Starts. Hatten frühere Versionen von E.L.L.A. diese andere Datenbank mitbenutzt, liegen deine bisherigen Daten dort unverändert. Beende die andere Datenbank (oder den Rechner neu starten) und starte E.L.L.A. erneut.

### Wenn du von 1.7.2 oder älter kommst

Zusätzlich gelten die Änderungen aus 1.7.3:

- **Sichere vorher deine Daten** (Kopie des Datenordners bei beendetem Programm). E.L.L.A. ordnet beim ersten Start alte Daten dem ersten Profil zu und baut Tabellen um. Zurücknehmen lässt sich nur die Zuordnung zu Profilen, nicht der Chatverlauf und nicht Name und Ort je Profil. Zusätzlich kannst du unter **Einstellungen → Backup** Erinnerungen, Regeln, Wecker, Aufgaben und Setups sichern.
- **Geänderte Standard-Regeln werden einmal zurückgesetzt.** Hast du in 1.7.2 die Aktion einer Standard-Regel geändert (zum Beispiel auf „verbieten“) oder eine Standard-Regel umbenannt, stellt E.L.L.A. beim ersten Start nach dem Update die Vorgabe wieder her. Das tat auch 1.7.2 bei jedem Start. Ab 1.7.3 bleiben deine Änderungen erhalten. Eigene Regeln und ausgeschaltete Regeln bleiben. Prüfe nach dem Update unter **Einstellungen → Regeln**, ob alles so ist, wie du es willst.
- **Lizenz:** Die Sperre ist jetzt scharf; ohne aktive Lizenz siehst du das Lizenzfenster (Kapitel 3).
- **Eigenes Ollama:** E.L.L.A. benutzt nur noch ihr eigenes Ollama (Kapitel 16). Modelle, die du in einem anderen Ollama geladen hattest, sind nicht sichtbar.
- **Modelle:** Die eingestellten Modelle werden einmalig gemerkt (Kapitel 16).
- **Profile:** Altes landet im ersten Profil „Standard“ (Kapitel 5).
- **Setups:** Schritte, die nicht zu den sechs erlaubten gehören, werden beim Laden entfernt (Kapitel 8).

### Gut zu wissen

- **Erst ab Version 1.6.9:** Das Update im Programm gibt es ab Version 1.6.9. Wer eine ältere Version hat, installiert 1.6.9 einmal von Hand mit dem Installer.
- **Microsoft Store:** Die Store-Fassung bekommt Updates über den Store.
- **Offline-Modus:** Im Offline-Modus wird weder gesucht noch geladen.
- **Wenn es nicht klappt:** E.L.L.A. sagt, woran es lag – Verbindung unterbrochen, Datei beschädigt, zu wenig Speicherplatz. Du kannst es erneut versuchen oder den Installer von Hand laden.
- **Update nicht abgeschlossen:** Läuft nach dem Update noch die alte Version, meldet E.L.L.A. das unter **Über E.L.L.A.**; das Startprotokoll nennt dann beide Versionen.
- **Programm nach dem Update weg:** Der heruntergeladene Installer liegt unter `%LOCALAPPDATA%\@elladesktop-updater\pending\ELLA-Setup-<Version>.exe`. Starte ihn mit Doppelklick und wähle „Für alle Benutzer“. Deine Daten bleiben unter `%APPDATA%\ELLA` erhalten, ein neues Onboarding ist nicht nötig. Windows zeigt bei einer von Hand gestarteten Datei „unbekannter Herausgeber“ (der Installer ist nicht signiert): **Weitere Informationen → Trotzdem ausführen**.

---

## 18. Die Directive und deine Regeln

### Die vier Grundregeln

Die E.L.L.A. Directive besteht aus vier Verboten. Sie sind fest eingebaut und lassen sich nicht abschalten:

1. **Kein Schaden** – weder körperlich noch finanziell, seelisch oder an deinen Daten.
2. **Keine Verschleierung** – alles, was E.L.L.A. tut, ist für dich sichtbar und wird protokolliert.
3. **Keine Überwachung** – nichts wird ohne dein Wissen und deine Zustimmung erfasst.
4. **Keine Datenweitergabe** – nichts geht ohne deine ausdrückliche Zustimmung an Dritte.

Lehnt E.L.L.A. etwas wegen der Directive ab, erscheint ein roter Hinweis mit der Begründung.

### Eigene Regeln

Zusätzlich legst du eigene Regeln fest, im Chat oder unter **Einstellungen → Regeln**:

- „Erstell eine Regel: E.L.L.A. darf keine Dateien löschen.“

Eine Regel aus dem Chat gilt immer für genau ein Werkzeug. E.L.L.A. legt sie nur an, wenn du ausdrücklich etwas sperren oder freigeben willst. Eine Regel für alle Werkzeuge auf einmal entsteht nie im Gespräch – die legst du, wenn du sie brauchst, unter **Einstellungen → Regeln** an.

Unter **Einstellungen → Regeln** schaltest du auch einzelne Regeln aus. Eine ausgeschaltete Regel bleibt auch nach einem Neustart aus. Stellst du die Aktion einer Standard-Regel um (erlauben oder verbieten), bleibt auch das nach einem Neustart so. Im Hausaufgaben-Modus lassen sich Regeln nicht ändern.

### Welche Werkzeuge E.L.L.A. benutzen darf

Ab 1.8.0 hat E.L.L.A. 125 Werkzeuge (124 feste plus „Setup laden“, das nur angeboten wird, wenn Setups angelegt sind), davon 110 ab Werk an, 15 aus. Unter **Einstellungen → Tools → Erlaubte Tools** hat jedes einen Schalter. Dort schaltest du einzelne Werkzeuge ein und aus und klickst danach auf **Speichern**. Hat es geklappt, steht auf dem Knopf „Gespeichert ✓“. Sonst erscheint „Nicht gespeichert (…)“ mit dem Grund – dann versuche es erneut.

Die meisten Werkzeuge sind ab Werk eingeschaltet. **Ab Werk ausgeschaltet** sind die Werkzeuge, mit denen E.L.L.A. deinen Rechner selbst bedient oder tief ins System eingreift. Du schaltest sie nur ein, wenn du das willst:

| Werkzeug                         | Was E.L.L.A. damit kann                                                                            |
| -------------------------------- | -------------------------------------------------------------------------------------------------- |
| Tasten senden                    | Tastendrücke an das aktive Fenster schicken                                                        |
| Maus bewegen                     | den Mauszeiger bewegen                                                                             |
| An Position klicken              | an einer Stelle auf dem Bildschirm klicken                                                         |
| Ziehen und Ablegen               | etwas mit der Maus ziehen                                                                          |
| Bedienelement anklicken          | einen Knopf oder ein Feld in einem Programm anklicken                                              |
| Fenster steuern                  | Fenster minimieren, maximieren, schließen, verschieben                                             |
| Programm direkt starten          | ein freigegebenes Programm mit Zusatzangaben starten                                               |
| Bildschirm lesen (Texterkennung) | den Text auf dem Bildschirm auslesen                                                               |
| Bildschirm beobachten            | auf eine Änderung auf dem Bildschirm warten                                                        |
| Befehl ausführen                 | einen Systembefehl ausführen                                                                       |
| Dienste steuern                  | Windows-Dienste starten und stoppen                                                                |
| Dateien löschen                  | mehrere Dateien auf einmal löschen (siehe Kapitel 11)                                              |
| Monitore auflisten               | die angeschlossenen Bildschirme nennen                                                             |
| App auf Monitor öffnen           | ein Programm auf einem bestimmten Bildschirm öffnen                                                |
| Desktop-Aussehen                 | Aussehen des Desktop-Modus als Vorschau ändern oder Widgets anordnen (wirkt erst mit „Übernehmen“) |

Bittest du E.L.L.A. um etwas, dessen Werkzeug ausgeschaltet ist, antwortet sie: „Das kann ich gerade nicht – diese Funktion ist deaktiviert.“ Dann schaltest du das Werkzeug in der Liste ein.

Auch eingeschaltete Werkzeuge bleiben an die Directive gebunden: Maus, Tastatur und Bildschirm benutzt E.L.L.A. nur auf deine direkte Bitte, nie in einem selbst gewählten Folgeschritt.

Die Browser-Steuerung (Kapitel 9), Plugins (Kapitel 10) und der Zwischenablage-Verlauf (Kapitel 14) haben eigene Schalter und sind ebenfalls zunächst aus.

---

## 19. Datenschutz

- Gespräche, Gedächtnis und Einstellungen liegen auf deinem Rechner.
- E.L.L.A. sendet keine Nutzungsdaten und betreibt keine Auswertung deines Verhaltens.
- Das lokale Sprachmodell und die Datenbank laufen auf deinem Rechner.

Verbindungen nach außen gibt es nur für bestimmte Zwecke:

- **Lizenzprüfung** – beim Aktivieren und danach höchstens alle 30 Tage (nicht im Offline-Modus).
- **Deutsche Stimme** – der vorgelesene Text geht an Microsoft (nicht im Offline-Modus).
- **Websuche, Wetter, Standort, Webseiten** – wenn du danach fragst.
- **Cloud-Anbieter (OpenAI, Claude, Hetzner)** – nur mit eigenem Schlüssel, deiner Zustimmung zum Anbieter und passender Einstellung, nie im Offline- oder Hausaufgaben-Modus.
- **Gmail und Google Kalender** – nur nach deiner Anmeldung.
- **Plugins** – nur an die Server, denen du zugestimmt hast.
- **Update-Prüfung** – nur auf Knopfdruck.
- **Modell-Download** – einmalig bei der Einrichtung.
- **Spracherkennung** – einmaliger Download des Modells (rund 945 MB) bei der ersten Spracheingabe.
- **Gedächtnis-Modell** – nur, falls es im Modellordner von E.L.L.A. fehlt.

Die vollständige Liste steht unter [Netzwerkverbindungen](netzwerk.md).

---

## 20. Tastenkürzel

| Tastenkürzel         | Wirkung                                 |
| -------------------- | --------------------------------------- |
| `Strg+Alt+Leertaste` | Diktat-Modus ein- und ausschalten       |
| `Strg+Alt+G`         | Systemweite Gestensteuerung ein und aus |
| `Esc`                | Präsentation beenden                    |

Die Kürzel für Diktat und Gesten lassen sich in den Einstellungen ändern.

---

## 21. Wenn etwas nicht klappt

**E.L.L.A. antwortet nicht.**
Das lokale Sprachmodell läuft vermutlich nicht. Ein orangefarbener Balken im Chat zeigt das an. Warte einen Moment oder starte E.L.L.A. neu. Sag „Mach einen Selbsttest“, um die Bausteine zu prüfen.

**Beim Start meldet E.L.L.A., dass die Datenbank nicht gestartet ist.**
Der Bildschirm nennt die Ursache und den nächsten Schritt. Meist hilft **Erneut prüfen** oder ein Neustart von E.L.L.A.

**Beim Start meldet E.L.L.A., dass die Datenbank nicht umgestellt werden konnte** (oder zu wenig Platz für die Sicherung ist, die Umstellung unterbrochen wurde, eine andere Datenbank den Anschluss belegt).
Folge den Angaben auf dem Bildschirm; der Rückweg steht in Kapitel 17, „Neue Datenbank-Version“.

**Es erscheint das Lizenzfenster, obwohl ich E.L.L.A. schon aktiviert hatte.**
Der Grund steht über dem Eingabefeld (Kapitel 3, „Die Lizenz“). Trage den Schlüssel noch einmal ein. Ist der Lizenzserver nicht erreichbar, sperrt E.L.L.A. dich nicht; erscheint das Fenster trotzdem, liegt es an einem der dort genannten Gründe.

**Das Lizenzfenster lässt sich nicht bedienen, „Aktivieren“ ist gesperrt.**
Der Offline-Modus ist an. Klicke im Fenster auf **Offline-Modus ausschalten** und aktiviere erneut.

**Oben steht „Das lokale Modell läuft gerade nicht …“.**
E.L.L.A.s eigenes Ollama läuft nicht. Mit Cloud-Schlüssel antwortet E.L.L.A. über den Cloud-Anbieter, ohne ihn nicht. Erinnerungen speichern und Dokumente einlesen gehen erst wieder, wenn das Modell läuft. Starte E.L.L.A. neu (Kapitel 16). Im Hausaufgaben-Modus antwortet sie auch mit Schlüssel nicht über die Cloud.

**Ein Modell ist gesperrt, in den Einstellungen steht „Ansehen“.**
Das Modell weicht von dem ab, was E.L.L.A. sich gemerkt hat. Sieh dir die Abweichung an und lade das Modell neu, oder gib die Abweichung ausdrücklich frei (Kapitel 16). Im Hausaufgaben-Modus geht das nicht.

**E.L.L.A. meldet, dass ihre Einstellungen beschädigt waren.**
Die beschädigte Datei bleibt als `settings.json.defekt-<Zeit>` im Datenordner liegen und wird nie überschrieben; E.L.L.A. hat stattdessen die Sicherung geladen oder, wenn es keine gab, Werkseinstellungen genommen. Die aufbewahrte Datei kann Zugangsdaten enthalten – lösche sie, wenn du sie nicht brauchst. Bei Werkseinstellungen sind Schutz-Einstellungen wie der Hausaufgaben-Modus und die PIN, der Offline-Modus und abgeschaltete Werkzeuge zurückgesetzt. Die Meldung erscheint auch im Präsentationsmodus.

**E.L.L.A. fragt nach, bevor sie etwas merkt oder anlegt.**
E.L.L.A. hat kurz vorher etwas Fremdes gelesen (Webseite, E-Mail, Datei). Dann fragt E.L.L.A. vor dem Speichern und vor dem Anlegen eines Setups nach (Kapitel 4, „Fremde Inhalte geben keine Befehle“). Das ist Absicht.

**E.L.L.A. findet ein Programm nicht.**
**Einstellungen → Programme**: neu suchen lassen oder das Programm von Hand hinzufügen.

**E.L.L.A. lehnt etwas ab.**
Der rote Hinweis nennt den Grund: die Directive oder eine deiner Regeln. Eigene Regeln änderst du unter **Einstellungen → Regeln**.

**E.L.L.A. redet nur, statt etwas zu tun.**
Sie bekommt Werkzeuge nur, wenn deine Nachricht erkennen lässt, worum es geht. Nenne die Sache beim Namen („Öffne den Rechner“, „Stell die Lautstärke auf 30 Prozent“, „Such im Internet nach …“). Hat sie angeboten nachzuschauen, genügt ein „Ja“.

**Unter der Antwort steht „aus dem Kopf, nicht nachgeschaut“.**
E.L.L.A. hat eine Wissensfrage ohne Werkzeug beantwortet. Wenn es darauf ankommt, sag „Schau nach“ – dann sucht sie im Internet.

**E.L.L.A. will meine Erinnerung nicht speichern.**
Zu kurze Texte, reine Beobachtungen und Vorgaben, die ihren Charakter ändern würden, speichert sie nicht. Sie sagt dir, warum.

**E.L.L.A. sagt „Diese Funktion ist deaktiviert“.**
Das Werkzeug dafür ist ausgeschaltet. Schalte es unter **Einstellungen → Tools → Erlaubte Tools** ein und klicke auf **Speichern**. Welche Werkzeuge ab Werk aus sind, steht in Kapitel 18.

**E.L.L.A. benutzt mein Plugin nicht.**
Prüfe, ob es unter **Einstellungen → Plugins** eingeschaltet ist und ob in deiner Frage eines seiner Stichwörter vorkommt. Wurde die Plugin-Datei geändert, musst du neu zustimmen.

**E.L.L.A. klickt im Browser nicht.**
Nenne in deiner Nachricht, worauf sie klicken soll, mit der Beschriftung auf der Seite: „Klick auf Impressum.“

**E.L.L.A. antwortet langsam.**
Wie schnell das lokale Modell antwortet, hängt von der Grafikkarte ab. Wähle unter **Einstellungen → LLM** ein kleineres Hardware-Profil oder nutze einen Cloud-Anbieter. Näheres unter [Hardware](hardware.md).

**Beim Start steht „E.L.L.A. startet nicht“ oder „Einstellungen ließen sich nicht laden“.**
E.L.L.A. hat ihre Einstellungen gerade nicht erreicht – sie sind nicht verloren. Klicke nach einem Moment auf **Erneut prüfen** oder starte E.L.L.A. neu. Bleibt der Bildschirm, hilft das Startprotokoll (siehe unten).

**Oben steht „Das Gedächtnis-Modell fehlt …“.**
Ohne dieses Modell speichert E.L.L.A. keine Erinnerungen und liest keine Dokumente ein. Starte E.L.L.A. mit Internetverbindung neu, dann lädt sie es nach (Kapitel 5).

**Die erste Spracheingabe dauert lange.**
E.L.L.A. lädt dann einmalig die Spracherkennung (rund 945 MB). Der Balken „Spracherkennung wird eingerichtet (einmalig)“ zeigt den Fortschritt. Ohne Internet klappt das nicht; E.L.L.A. versucht es bei der nächsten Spracheingabe erneut (Kapitel 6).

**E.L.L.A. reagiert nicht auf „Ella“.**
Sieh unter **Einstellungen → Tools → Spracheingabe** nach, ob der Modus **Wakeword** gewählt ist und ob dort ein Hinweis steht, warum die Wakeword-Erkennung nicht verfügbar ist.

**E.L.L.A. kann ein Dokument aus dem Dokument-Wissen nicht öffnen.**
Vermutlich wurde es vor Version 1.7.1 hinzugefügt, und die Kopie ist nicht mehr da. Füge es unter **Einstellungen → Tools → Lokales RAG – Dokument-Wissen** noch einmal hinzu (Kapitel 11).

**Eine Einstellung wurde nicht übernommen.**
Viele Einstellungen gelten erst nach einem Klick auf **Speichern** unten auf der Seite. Steht dort „Nicht gespeichert (…)“, nennt die Meldung den Grund. Die Wahl des Anbieters unter **Einstellungen → LLM** gilt sofort.

**Wo steht das Startprotokoll?**

- **Installer-Fassung:** `%APPDATA%\ELLA\ella-startup.log`
- **Store-Fassung:** `%LOCALAPPDATA%\Packages\<Paket>\LocalCache\Roaming\ELLA\ella-startup.log` – `<Paket>` ist der Ordner, dessen Name „E.L.L.A.“ enthält.

Unter **Einstellungen → Über E.L.L.A.** kannst du außerdem die wichtigsten Angaben zu deinem System für eine Support-Anfrage kopieren.

Weitere Antworten stehen in der [FAQ](faq.md).

---

_E.L.L.A. v1.8.0 – Embedded Local Logic Agent_
_Für Windows 10 und 11 (64 Bit)_
