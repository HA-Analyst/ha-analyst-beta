# HA Analyst

HA Analyst zeigt dein Zuhause auf einen Blick und bedient es über Home Assistant: Räume, Licht, Heizung, Medien, Kameras und Energie.

> 📖 Ausführliche Anleitungen und häufige Fragen findest du in HA Analyst unter **Haus & mehr → Erkennen & Verstehen → Hilfe & FAQ**.

## 🚀 Schnelleinstieg

1. **Sichern:** Lege in Home Assistant eine vollständige Sicherung an.
2. **Starten:** Auf dieser Seite im Reiter **Info** den Schalter **In Seitenleiste anzeigen** einschalten, dann **Starten** wählen. **Beim Systemstart starten** ist schon eingeschaltet, damit HA Analyst nach einem Neustart des Rechners von selbst wieder da ist.
3. **Home Assistant einmal neu starten,** sobald die Meldung dazu erscheint: **Einstellungen** öffnen, oben rechts auf die drei Punkte tippen, **Home Assistant neu starten** wählen. HA Analyst verbindet sich danach von selbst.
4. **Öffnen:** **Benutzeroberfläche öffnen** wählen. Beim ersten Mal führt dich eine Hilfe durch die Einrichtung: Verbindung prüfen, HA Analyst auf Wunsch als Startseite festlegen, den Start nach einem Neustart prüfen. Sieh danach nach, ob alle Räume da sind. Sie kommen aus den Bereichen in Home Assistant.
5. **Ausprobieren:** Einen Raum öffnen und ein Licht schalten.

Mehr brauchst du am Anfang nicht. Gestaltung, Energie, Benachrichtigungen und Alarm richtest du ein, wenn du sie nutzen willst. Unter **Hilfe & FAQ** kannst du eine Frage in eigenen Worten eintippen, zum Beispiel „Warum geht mein Licht nicht?“.

## 🏠 HA Analyst als Startseite

Home Assistant kann beim Öffnen gleich HA Analyst zeigen, am PC und am Handy. Das gilt je Konto und nur, wenn du es möchtest.

- **Automatisch:** In HA Analyst unter **Hilfe & FAQ → Einrichtung Schritt für Schritt öffnen** bis zur Frage nach der Startseite gehen und **Automatisch** wählen.
- **Von Hand:** Dort zeigt **Von Hand** die Adresse für den Browser und wie HA Analyst in der Seitenleiste nach oben kommt.
- **Zurück:** In Home Assistant unten links auf deinen Namen tippen und bei **Dashboard** die Einstellung **Auto** wählen, oder in der Einrichtung **Zurücknehmen** antippen.

## 👁️ Das findest du in HA Analyst

| Bereich | Inhalt |
|---|---|
| 🏠 **Zuhause** | Wetter, Familie, Termine, Sicherheit, Alarm, Energie und Räume |
| 🚪 **Räume** | Alle Räume mit ihren Geräten; häufig genutzte stehen vorn |
| 👨‍👩‍👧 **Familie** | Personen, Anwesenheit mit dem Namen der Zone und Karte |
| 🛡️ **Sicherheit** | Was offen ist, Gefahrenmeldungen, Wetterwarnungen, Bewegung, Garagentor und Kameras |
| ⚙️ **Haus & mehr** | Verläufe & Trends zum Vergleichen von Messwerten über Tage, Monate und Jahre, Testbereich mit Szenen, Skripten, Automationen, Tastern und Testnachricht, Alarm & PIN, Gestaltung mit eigenen Farben, Hintergründen, Bildern, Terminmotiven, Kartenstil, eigenen Namen für Bereiche und Wörter wie Etage oder Tür, Schnellwahlen und Designwelten, Erkennen & Verstehen (was HA Analyst erkennt, nachprüfen und anpassen) mit System, Hilfe und Sicherung, Konfiguration |

Licht, Heizung & Klima, Beschattung, Medien und Kameras erreichst du auch direkt über die Tasten unten auf der Startseite. Mit „Alles aus“ schaltest du auf den Seiten Licht und Medien einen Raum, eine Etage oder das ganze Haus aus. Auf langen Seiten bringt dich der runde Pfeil unten rechts wieder nach oben.

## ⚙️ Optionen

| Option | Bedeutung |
|---|---|
| 🌐 **Sprache** | Sprache der Oberfläche: `de` oder `en` |
| 📋 **Umfang des Protokolls** | Voreingestellt ist `error`, dann stehen dort nur Fehler. Zur Fehlersuche `debug`. Die Startmeldungen erscheinen immer |

Weitere Optionen blendet Home Assistant erst ein, wenn du unter der Liste die ungenutzten optionalen Einstellungen anzeigen lässt:

- 🔥 **Heizung:** Heizprogramme und Rückmeldungen. Einfacher geht es in HA Analyst unter **Konfiguration → Heizung & Klima**.
- 🔒 **Alarm-PIN zurücksetzen:** Nur bei vergessenem PIN einschalten, speichern und die App neu starten. Danach wieder ausschalten.
- 🔗 **OpenCCU:** Geräteverknüpfungen und Termin der Entkalkungsfahrt lesen, nur für Nutzer einer OpenCCU. Der Termin steht dann auf der Seite „Heizung & Klima“.

Stehen nach einem Update noch leere 🔥- oder 🔗-Felder in der Liste, sind sie mit leerem Inhalt gespeichert. Sie stören nicht. Zum Ausblenden im Menü oben rechts die Bearbeitung als YAML wählen, die leeren Zeilen löschen und speichern.

Geänderte Optionen gelten nach einem Neustart der App.

## 📋 Protokoll beim Start

Der Reiter **Protokoll** zeigt, wie weit HA Analyst ist. Jede Zeile nennt Zeit, Zustand, Bereich und Meldung:

| Zeichen | Bedeutung |
|---|---|
| ✓ grün | erledigt |
| … blau | läuft noch oder wartet |
| ! gelb | **Achtung**, bitte ansehen |
| ✗ rot | **Fehler** |

Am Ende steht ein Block mit dem Ergebnis: **HA Analyst ist bereit** in Grün oder in Gelb, was noch fehlt. Unter **Zu tun** steht der nächste Schritt. Muss Home Assistant neu gestartet werden, erscheint dafür gleich beim Start ein eigener gelber Block.

### Verbindungsmeldungen im laufenden Betrieb

HA Analyst hält eine dauerhafte Verbindung zu Home Assistant offen, einen sogenannten WebSocket. Darüber kommen alle Änderungen sofort an. Dazu stehen diese Meldungen im Protokoll:

| Meldung | Bedeutung |
|---|---|
| **Verbunden, Änderungen kommen live an** | Alles in Ordnung |
| **Verbindung unterbrochen … neuer Versuch in … s** | Home Assistant war kurz nicht erreichbar, zum Beispiel bei einem Neustart oder Update. HA Analyst verbindet sich selbst wieder |
| **Verbindung steht, Bestand neu abgeglichen** | Die Verbindung ist zurück und alle Werte sind wieder aktuell |
| **Inventory updated on the open connection** | Nur ab `info`: Geräte sind dazugekommen, verschwunden oder geändert. Die Verbindung blieb bestehen |
| **Native Zigbee source unavailable** | Nur ab `warning`: Zigbee2MQTT antwortet nicht. Das kostet nur die Zusatzwerte zum Zigbee-Netz, deine Geräte funktionieren weiter |

Einzelne Unterbrechungen sind normal. Wiederholen sie sich alle paar Minuten, obwohl Home Assistant durchläuft, melde es uns mit dem Protokoll. Bei `debug` erscheint zusätzlich jede einzelne Nachricht auf der Verbindung (`websockets.client`), in großen Häusern viele pro Sekunde. Stelle den Umfang nach der Fehlersuche wieder auf `error`.

## 💾 Sicherung

Lade vor einem Update unter **System & Wartung → Backup & Wiederherstellung** mit **Jetzt sichern** eine Sicherung herunter. Die eine Datei enthält alles, was du in HA Analyst eingerichtet hast: Zuordnungen, Einstellungen, Schnellwahlen, Farben, Alarm-PIN und deine eigenen Bilder. Bewahre sie privat auf.

Zum Zurückspielen wählst du dort dieselbe Datei aus, lässt sie prüfen, bestätigst und startest HA Analyst neu. Das klappt auch mit Sicherungen aus älteren Versionen. Home Assistant selbst sicherst du getrennt.

## 🔧 Wenn etwas nicht stimmt

- **Keine Räume oder Geräte:** Starte die App neu und prüfe im Reiter **Protokoll**, ob sie Home Assistant erreicht.
- **Es erscheint ein Schloss:** Der Alarm ist aktiv. Mit dem PIN auf der Startseite ist die Bedienung wieder frei.
- **Schalten geht nicht:** Prüfe, ob Home Assistant nach dem letzten Hinweis neu gestartet wurde und das Gerät dort verfügbar ist.
- **Gerät im falschen Raum:** Ändere den Bereich in Home Assistant.
- **Gerät falsch erkannt:** Korrigiere es in HA Analyst unter **Erkennen & Verstehen**.
- **Anzeige wirkt alt nach einem Update:** Lade die Seite mit Strg+F5 neu.
- **HA Analyst ist nach einem Neustart weg:** Schalte im Reiter **Info** **Beim Systemstart starten** ein.

Fehler kannst du unter **System & Wartung → Fehler erkennen & melden** festhalten. Daraus entsteht ein fertiger E-Mail-Entwurf mit allen Anhängen, den du in deinem Mailprogramm öffnest und abschickst. Von selbst verschickt HA Analyst nichts. Deinen Namen kannst du freiwillig dazuschreiben, im Changelog nennen wir ihn nur mit deinem Häkchen.

## 🧪 Für Betatester

HA Analyst läuft im Alltag, ist aber noch nicht fertig. Rechne mit Fehlern, häufigen Updates und Geräten, die HA Analyst noch nicht richtig erkennt.

- Melde auch, was du nicht verstanden hast. Schreib zu jedem Fehler die einzelnen Schritte auf, was du erwartet hast und was passiert ist.
- Verlass dich bei Sicherheit nicht auf HA Analyst. Es ersetzt keinen Rauchmelder und keine Alarmanlage.
- Stell Sicherungen und ausführliche Diagnosen nicht öffentlich ins Netz. Darin stehen Namen und Kennungen aus deinem Haus.
- Schreib den Bericht, solange der Fehler zu sehen ist, und lass das Häkchen **Datei für die Fehlersuche anhängen** gesetzt. Sie hängt dann schon am E-Mail-Entwurf. Einzeln lädst du sie ganz oben auf derselben Seite herunter. Damit lässt sich dein Haus nachstellen, ohne Verbindung zu dir. HA Analyst entfernt vorher, wer zu Hause ist, Standort, Entfernung und Fahrzeit, die Werte von Handys, Uhren, Bewegungsmeldern und Alarmanlage sowie Gesundheitsdaten. Namen deiner Personen und E-Mail-Adressen werden ersetzt. Räume, Geräte, andere selbst vergebene Namen und die letzten Meldungen mit Uhrzeit bleiben stehen, schau deshalb kurz hinein. Passwörter, Zugangsschlüssel, Alarm-PIN und Lizenz sind nie darin. Schick sie nur direkt an uns, nie in ein Forum.

**Deine Beta-Lizenz** ist eingebaut und schaltet Classic, Plus und Premium ohne Zusatzkosten frei. Unter **System & Wartung → Lizenzen** wählst du die Stufe für alle Geräte im Haus und siehst das Ablaufdatum. Dauert die Beta länger, verlängern wir die Lizenz mit einem Update. Nach dem Ablauf läuft HA Analyst als Classic weiter, und was du eingerichtet hast, bleibt gespeichert.

Einen Testrundgang und alles Weitere findest du in HA Analyst unter **Hilfe & FAQ → Für Betatester**.
