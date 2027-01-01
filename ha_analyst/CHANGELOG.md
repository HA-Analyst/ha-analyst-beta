## 0.1.00.02 – Gleiche Reihenfolge der Räume

### 👁️ Oberfläche

- **Räume auf Zuhause:** Die Raumreihe zeigt die Räume jetzt in derselben Reihenfolge wie „Alle Räume“. Angepinnte Räume stehen vorn, danach kommen die Räume, die du am häufigsten nutzt.

## 0.1.00.01 – Für alle Konten im Haus

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten, damit die Bridge 0.0.20.061 geladen wird.

### ✨ Neu

- **Alle Konten:** Jedes Konto von Home Assistant kann HA Analyst jetzt öffnen und alle Seiten bedienen. Ein Administrator-Konto brauchst du nur noch für Konfiguration und Gestaltung.
- **Schalten und Kameras:** Es gelten die Rechte, die das Konto in Home Assistant hat.

### ⚙️ Technik

- **Sicherung:** Sichern kann jedes Konto. Zurückspielen kann nur ein Administrator, weil dabei Konfiguration und Gestaltung ersetzt werden.
- **„Läuft ins Leere“:** Home Assistant verlangt dafür weiterhin ein Administrator-Konto.
- **Seitenleiste:** Der Eintrag erscheint bei allen Konten. Ausblenden lässt er sich in Home Assistant für jedes Konto einzeln.

## 0.1.00.00 – Erste Beta

### ✨ Neu

- **Beta:** Mit dieser Version beginnt die Beta von HA Analyst. Die Versionsnummern fangen dafür neu bei 0.1.00.00 an.

### ⚙️ Technik

- **Nach einem Neustart:** HA Analyst startet jetzt ab Werk mit dem Rechner. Hast du „Beim Systemstart starten“ in Home Assistant selbst ein- oder ausgeschaltet, bleibt deine Einstellung.
- **Beta-Lizenz:** Sie gilt unverändert bis 31. März 2027. Verlängern wir die Beta, kommt das neue Datum mit einem Update.

## 0.0.33.014 – Kameras schwenken nach einer Sicherung

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten, damit die Bridge 0.0.20.060 geladen wird.

### 🔧 Behoben

- **Steuerkreuz:** Nach einem Umzug oder einer zurückgespielten Sicherung fehlte bei schwenkbaren Kameras das Steuerkreuz. Dasselbe passierte, wenn eine Kamera in Home Assistant einen anderen Raum bekam. HA Analyst prüft die Steuerung jetzt direkt beim Öffnen der Kamera, du musst nichts mehr neu bestätigen.

## 0.0.33.013 – Beta-Lizenz mit drei Stufen

### ✨ Neu

- **Beta-Lizenz:** Sie ist eingebaut und schaltet Classic, Plus und Premium ohne Zusatzkosten frei. Du brauchst keinen Schlüssel.
- **Ablaufdatum:** Die Beta-Lizenz gilt bis 31. März 2027. Dauert die Beta länger, verlängern wir sie mit einem Update. Nach dem Ablauf läuft HA Analyst als Classic weiter, und was du eingerichtet hast, bleibt gespeichert.
- **Stufe wählen:** Unter „System & Wartung“ → „Lizenzen“ stellst du Classic, Plus oder Premium für alle Geräte im Haus ein.

### 👁️ Oberfläche

- **Testbereich:** Aus „Testvorschau“ wird „Stufe auf diesem Gerät“. Damit wechselst du die Stufe nur auf dem Gerät, das du gerade benutzt.
- **Lizenzen:** Die Seite ist kürzer und verständlicher. Die Verwaltung der Lizenzgeber-Schlüssel erscheint dort nicht mehr.

## 0.0.33.012 – Roadmap: „Warte auf Rückmeldung“

### 👁️ Oberfläche

- **Roadmap:** „Warte auf Rückmeldung“ ist jetzt eine eigene Kategorie mit eigenem Filter. Dort steht, was gebaut ist, wofür uns aber das passende Gerät fehlt. Jede Karte nennt, worum es genau geht.
- **Filter der Roadmap:** „Fertig“ steht jetzt ganz rechts.

## 0.0.33.011 – Schnellwahlen aufgeräumt

### 👁️ Oberfläche

- **Schnellwahlen:** Unter „Gestaltung“ entfällt „Altbelegungen übernehmen“. Der Bereich holte einmalig die Schnellwahlen aus dem früheren HA Analyst und wird nicht mehr gebraucht. Alle vorhandenen Schnellwahlen bleiben erhalten, auch beim Zurückspielen einer älteren Sicherung.

## 0.0.33.010 – Hilfe beim ersten Start

### ✨ Neu

- **Erster Start:** Nach einer neuen Installation führt dich HA Analyst in vier kurzen Schritten durch die Einrichtung. Du kannst sie jederzeit überspringen. Ist HA Analyst schon eingerichtet, öffnet sich nichts von selbst.
- **Startseite:** Auf Wunsch wird HA Analyst deine Startseite in Home Assistant, automatisch mit einem Tipp oder von Hand mit Anleitung. Das gilt nur für dein Konto und lässt sich zurücknehmen.
- **Nach einem Neustart:** Die Hilfe zeigt, ob HA Analyst mit dem Rechner startet, und schaltet es auf Wunsch ein.
- **Später ansehen:** Unter „Hilfe & FAQ“ öffnest du die „Einrichtung Schritt für Schritt“ jederzeit wieder.

## 0.0.33.009 – Fehler melden: auf Wunsch mit Dank

### ✨ Neu

- **Fehler melden:** Du kannst deinen Namen oder Spitznamen dazuschreiben. Das ist freiwillig.
- **Dank im Changelog:** Mit dem Häkchen „Mein Name darf im Changelog genannt werden“ erlaubst du uns, dir dort zu danken. Ohne Häkchen bleibt dein Name draußen. Beides steht in deinem E-Mail-Entwurf, den du vor dem Abschicken ansiehst.

## 0.0.33.008 – „Weitere Werte“ braucht weniger Platz

### 👁️ Oberfläche

- **Weitere Werte:** Die Kacheln sind auf allen Seiten deutlich flacher. Text und Zahl stehen nebeneinander, am PC und am Handy.

## 0.0.33.007 – Keine doppelten Werte mehr

### 👁️ Oberfläche

- **Beschattung:** Die „Weiteren Werte“ standen zweimal untereinander, jetzt nur noch einmal.
- **Weitere Werte:** Auf allen Seiten steht dort nur noch, was die Seite nicht schon zeigt. Bei Wetter und Familie bleibt nichts übrig, deshalb entfällt der Bereich dort.
- **Familie:** Die Angaben zu den Kalendern stehen nur noch auf der Kalenderseite.

## 0.0.33.006 – Alles aus: Licht, Medien und Ventilatoren

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Licht:** Auf der Lichtseite schaltest du mit einem Tipp alle Lichter in einem Raum, auf einer Etage oder im ganzen Haus aus.
- **Medien:** Auf der Medienseite geht das genauso mit Fernsehern, Receivern und Lautsprechern.
- **Ventilatoren:** Kennt Home Assistant Ventilatoren, stehen sie unten auf der Lichtseite und lassen sich dort je Raum, Etage oder im ganzen Haus ausschalten.

### 👁️ Oberfläche

- **Rückmeldung:** HA Analyst sagt dir, wie viele Geräte ausgeschaltet wurden. Ist eines nicht erreichbar, nennt es die Seite beim Namen, die übrigen schalten trotzdem.
- **Steckdosen bleiben an:** Steckdosen und andere Schalter gehören nicht dazu.
- **Info-Seite der App:** Der Status steht jetzt auf „Beta“.

## 0.0.33.005 – Szenen, Skripte, Automationen und Taster überall starten

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Schnellwahlen:** Szenen, Skripte, Automationen und Taster aus Home Assistant kannst du auf eine Schnellwahl legen. Ein Tipp startet sie. Ob HA Analyst vorher nachfragt, legst du je Schnellwahl fest.
- **Räume:** Was in Home Assistant einem Raum zugeordnet ist, erscheint dort als eigene Kachel und startet mit einem Tipp.
- **Automationen und Taster:** Beides steht jetzt auch in der Liste „Szenen & Skripte“ im Testbereich.

### 👁️ Oberfläche

- **Bedingungen gelten:** Eine Automation läuft nur, wenn ihre Bedingungen passen. Startet sie deshalb nicht oder läuft sie schon, sagt HA Analyst dir das.
- **Nur Nützliches:** Taster für Neustart, Diagnose und Ähnliches sowie ausgeblendete Taster zeigt HA Analyst nicht an.

## 0.0.33.004 – Termine für einzelne Personen

### ✨ Neu

- **Personen am Termin:** Einem Termin kannst du eine oder mehrere Personen zuordnen, beim Anlegen, beim Bearbeiten oder über den neuen Knopf „Personen“. Das geht auch in Kalendern, die sich nur lesen lassen. Bilder und Namen kommen aus Home Assistant.
- **Personen je Kalender:** Gehört ein ganzer Kalender einer Person, stellst du das einmal ein. Am einzelnen Termin kannst du davon abweichen.
- **Nach Person filtern:** Über dem Kalender wählst du eine oder mehrere Personen aus. Die Auswahl erscheint, sobald die erste Person zugeordnet ist.

### 👁️ Oberfläche

- **Erinnerung:** HA Analyst schlägt die Personen des Termins als Empfänger vor. Eine vorhandene Erinnerung bleibt, wie sie ist.
- **Serien:** Die Zuordnung gilt für einen einzelnen Termin oder die ganze Serie und bleibt beim Verschieben erhalten.

### ⚙️ Technik

- **Sicherung:** Die Zuordnungen sind in der Sicherung von HA Analyst enthalten. Dein Kalender in Home Assistant bleibt unverändert.

## 0.0.33.003 – Empfänger speichern wieder zuverlässig

### 👁️ Oberfläche

- **Empfänger & Zustellung:** Neben dem Knopf steht jetzt, ob gespeichert wurde und wie viele Zuordnungen aktiv sind. Klappt etwas nicht, steht der Grund an derselben Stelle.
- **Nach dem Zurückspielen einer Sicherung:** HA Analyst sagt unter „Benachrichtigungen“ und auf der Seite „Hinweise“ deutlich, wenn keine Meldungen verschickt werden. Die bisherigen Empfänger wählst du mit einem Knopf wieder aus. Eingeschaltet wird erst, wenn du bestätigst.

### 🔧 Behoben

- **Empfänger speichern:** Waren alle Empfänger ausgeschaltet, ließ sich die Auswahl nach gut einer Minute nicht mehr speichern. Jetzt hast du beliebig viel Zeit.
- **Nicht erreichbare Geräte:** Ein Handy, das Home Assistant gerade nicht meldet, verhindert das Speichern der übrigen nicht mehr. HA Analyst nennt es beim Namen.
- **Datei für die Fehlersuche:** Ausgeschaltete Empfänger stehen jetzt als „ausgeschaltet“ darin. Netzwerkadressen (MAC) in Gerätenamen werden unkenntlich gemacht.

## 0.0.33.002 – Mehr Antworten für die Fehlersuche

### ✨ Neu

- **Datei für die Fehlersuche:** Sie enthält jetzt auch die Namen aus Home Assistant, zum Beispiel von Automationen, dazu welche Meldungen über welchen Dienst gehen, abgewählte Geräte, deine Kameras mit Namen, „Angeschlossene Geräte“, angepinnte Räume, Lieblingsfarben und die Version der Bridge. Adressen von Nachrichtendiensten und Kamerazugänge sind nicht enthalten.

### 👁️ Oberfläche

- **Hinweis vor dem Download:** Er nennt jetzt auch die letzten Meldungen mit Uhrzeit.

### 🔧 Behoben

- **Datei für die Fehlersuche:** Lange Nummern in den Namen von Nachrichtendiensten wie Telegram werden unkenntlich gemacht.

## 0.0.33.001 – Dein Haus zum Nachstellen

### ✨ Neu

- **Datei für die Fehlersuche:** Unter „System & Wartung“ → „Beta- und Diagnoseexporte“ erstellst du eine Datei, mit der sich ein Fehler aus deinem Haus nachstellen lässt, ohne Verbindung zu dir. Sie ersetzt den bisherigen Haus-Snapshot und enthält jetzt auch die Namen deiner Räume, Geräte und Personen, Hersteller und Modelle und deine Schnellwahlen. Die Seite sagt dir vorher genau, was darin steht. Passwörter, Zugangsschlüssel, Alarm-PIN und Lizenz sind nicht enthalten.

## 0.0.33.000 – Die Familie zeigt, wo sie ist

### ✨ Neu

- **Familie:** Ist jemand in einer eigenen Zone aus Home Assistant, steht deren Name jetzt auch auf der Startseite und unter Familie, zum Beispiel „Arbeit“ statt „Unbekannt“. Wechselt die Zone, zieht die Anzeige nach wenigen Sekunden von selbst nach.

## 0.0.32.014 – Termine ohne Wartezeit

### 👁️ Oberfläche

- **Kalender:** Jeder Kalender erscheint, sobald seine Termine da sind. Fehlt noch einer, steht sein Name dabei.
- **Wenn es länger dauert:** Nach vier Sekunden sagt die Seite, dass Home Assistant noch braucht. Die Termine erscheinen dann von selbst.

### 🔧 Behoben

- **Kalender:** Wer ihn gleich nach dem Start öffnete, sah bis zu 15 Sekunden lang „Termine werden geladen“, obwohl die Termine schon da waren.
- **Blättern:** Die Termine warten nicht mehr, wenn der Browser gerade mit Bildern oder Kameras beschäftigt ist.

## 0.0.32.013 – Kameras ohne Altlasten

### ⚙️ Technik

- **Kameras:** Der frühere, langsame Weg für Bild und Video ist aus der Oberfläche entfernt. Bild, Video, Schwenken und Aufzeichnungen bedienst du wie bisher.

## 0.0.32.012 – Der Pfeil hält sich zurück

### 👁️ Oberfläche

- **Nach oben:** Der runde Pfeil auf langen Seiten ist kleiner, durchscheinend und ohne leuchtenden Rand.

## 0.0.32.011 – Mit einem Tipp wieder nach oben

### ✨ Neu

- **Nach oben:** Auf langen Seiten erscheint beim Scrollen unten rechts ein runder Pfeil. Ein Tipp führt zurück an den Anfang, dort verschwindet er wieder. Liegt unter ihm eine andere Taste, rückt er ein Stück höher.

## 0.0.32.010 – Der Schalter ist nicht mehr zu übersehen

### 👁️ Oberfläche

- **Vor dem Umschalten nachfragen:** Der Schalter steht unter „Konfiguration → Heizung“ jetzt ganz oben, größer und mit eigenem Rahmen.

## 0.0.32.009 – Die Bridge zeigt ihr Gesicht

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### 👁️ Oberfläche

- **Icon der Bridge:** Unter „Einstellungen → Geräte & Dienste“ trägt die Bridge jetzt das Icon von HA Analyst.
- **Name der Bridge:** Sie heißt dort nur noch „HA Analyst Bridge“, ohne den englischen Zusatz in Klammern.

## 0.0.32.008 – Heizprogramm: Nachfragen, wenn du willst

### ✨ Neu

- **Vor dem Umschalten nachfragen:** Unter „Konfiguration → Heizung“ stellst du ein, ob HA Analyst nachfragt, bevor es zwischen Automatik, Absenkung und Urlaub wechselt. Die Frage bleibt stehen, bis du antwortest, und vorher wird nichts geschaltet. Anfangs ist sie aus. Die Einstellung gilt nach einem Neustart von HA Analyst.

## 0.0.32.007 – Nicht erreichbar heißt nicht erreichbar

### 👁️ Oberfläche

- **Ohne Wert:** Die Kachel „Noch ohne Wert“ unter „System & Wartung → Zustand → Weitere Werte“ heißt jetzt „Ohne Wert“. Dort stehen auch einzelne Werte, die ein laufendes Gerät nicht liefert.
- **Rat zum Eintrag:** Die Listen geben keinen allgemeinen Rat mehr. Was hilft, steht bei jedem Eintrag selbst.

### 🔧 Behoben

- **Nicht erreichbar:** Fehlt nur ein einzelner Wert, etwa der letzte Neustart einer Kamera, zählt das laufende Gerät nicht mehr als nicht erreichbar.

## 0.0.32.006 – Heizprogramme zeigen sofort, was läuft

### 👁️ Oberfläche

- **Wird übernommen:** Nach dem Tippen steht das direkt auf der Kachel. Aktiv wird sie erst, wenn die Heizung das neue Programm meldet.

### 🔧 Behoben

- **Aktives Heizprogramm:** Wechselst du zwischen Automatik, Absenkung und Urlaub, zieht die Heizungsseite von selbst nach, ohne F5. Das gilt auch, wenn du direkt an der Heizung oder in Home Assistant umschaltest.
- **Kein aufblitzendes Fenster mehr:** Beim Umschalten ging kurz ein Fenster mit „Bestätigen“ und „Abbrechen“ auf und wieder zu. Es entfällt.

## 0.0.32.005 – Kaputte Verweise gleich korrigieren

### ✨ Neu

- **Korrigieren statt nur melden:** „Läuft ins Leere“ schlägt bei Automationen und Skripten einen Ersatz vor, wenn etwas umbenannt wurde. Du wählst aus, siehst vorher und nachher und bestätigst. Eine Zeile aus einer Nachricht oder ein Gerät aus einer Liste nimmst du dort auch heraus.
- **Rückgängig machen:** Unter „Gerade korrigiert“ holst du den alten Stand zurück, bis du HA Analyst neu lädst.

### 👁️ Oberfläche

- **Was daran hängt:** Zu jedem Verweis steht jetzt, ob nur der Text einer Nachricht betroffen ist oder auch Auslöser, Bedingung oder Aktion.

## 0.0.32.004 – Was hängt am Aktor?

### ✨ Neu

- **Angeschlossene Geräte:** Versorgt ein Aktor mehrere Geräte, zum Beispiel Subwoofer und Fernseher, schreibst du sie auf der Seite „Energie“ dazu. Tippe auf der Kachel auf „+ Angeschlossene Geräte“. So siehst du, wofür der gemessene Verbrauch steht. Die Namen gelten für das ganze Zuhause und stecken in jeder Sicherung.

## 0.0.32.003 – Leichter Einstieg

### ✨ Neu

- **Schnelleinstieg:** „Hilfe & FAQ“ beginnt mit fünf kurzen Schritten. Daneben steht, was für den Anfang reicht und was Zeit hat.
- **Einfach fragen:** Tippe deine Frage in eigenen Worten ein, zum Beispiel „Warum geht mein Licht nicht?“. HA Analyst zeigt die passendste Antwort und bis zu vier weitere. Das läuft ohne Internet, kleine Tippfehler stören nicht.
- **Für Betatester:** Was dich in der Beta erwartet, ein erster Testrundgang, was wir uns von dir wünschen und worum wir dich bitten.
- **Kleines Wörterbuch:** Entität, Bridge, Integration und andere Begriffe kurz erklärt.

### 👁️ Oberfläche

- **Hilfe neu geordnet:** Anleitungen und Fragen stehen nach „Für den Anfang“, „Für Betatester“, „Wenn du mehr willst“ und „Für Fortgeschrittene“. Dazu kommen 14 neue Fragen, wie sie am Anfang auftauchen.
- **Hinweise bei der Einrichtung:** HA Analyst sagt in einfachen Worten, was gerade fehlt und wo du Home Assistant neu startest.

## 0.0.32.002 – Meldungen führen zur Ursache

### ✨ Neu

- **Von der Meldung zur Ursache:** Unter „System & Wartung → Zustand“ und bei „Hinweise“ tippst du einen gemeldeten Eintrag an. Du siehst, was los ist und was hilft, und kommst mit einem Klick zur passenden Stelle in Home Assistant.
- **Hilfe & FAQ, Roadmap und Unterstützung:** Sie stehen jetzt in einem eigenen kleinen Menü links unter „Erkennen & Verstehen“, auf jeder Seite des Bereichs.

### 👁️ Oberfläche

- **Klare Namen:** Gemeldete Einträge tragen den Namen aus Home Assistant statt „Gerät ohne Namen“. Darunter steht kurz, warum sie gemeldet werden.
- **Nichts zu tun:** Einträge, bei denen alles in Ordnung ist, stehen in den Listen getrennt am Ende, zum Beispiel Szenen, die noch nie benutzt wurden.
- **Updates:** „Verfügbare Updates“ zeigt jetzt, welche es sind, mit alter und neuer Version.
- **Infotext in Home Assistant:** Oben gibt es einen Knopf, mit dem du das Projekt unterstützen kannst.

### 🔧 Behoben

- **Zahl und Liste:** Unter „Zustand“ zeigt die Liste jetzt genau so viele Einträge wie die Kachel. Einträge mit eigenem Text galten bisher in der Liste als unbekannt.

## 0.0.32.001 – Wetter genauer eingestellt

### ✨ Neu

- **Wetterdienst und Messwerte getrennt:** Unter „Konfiguration → Wetter“ wählst du den Wetterdienst für Wetterlage und Vorhersage und getrennt davon deine Wetterstation oder Sensoren in deiner Nähe.
- **Mehr Messwerte:** Neben Außentemperatur, Sonnenstrahlung und Helligkeit stellst du jetzt auch Luftfeuchte, Luftdruck, Wind, Böen, Regen pro Stunde, Regenmenge und UV-Index einzeln ein. Auf „Automatisch“ findet HA Analyst deine Wetterstation selbst. Was sie nicht misst, kommt vom Wetterdienst.

### 👁️ Oberfläche

- **Eine Außentemperatur:** Die gewählte Außentemperatur steht jetzt auch auf der Startseite und oben auf der Wetterseite. Bisher stand dort der Wert des Wetterdienstes.
- **Klare Namen:** Die Wettereinstellungen zeigen Namen und aktuelle Werte statt technischer Kennungen, dazu „Regen“ statt „rainy“.
- **Gerätebedienung:** Der Schalter ist weg, die Bedienung ist immer an.

### 🔧 Behoben

- **Beim Verlassen der Konfiguration:** Ein Fehler im Hintergrund, wenn du die Seite neu lädst oder schließt, ist behoben.

## 0.0.32.000 – Geprüft und aufgeräumt

### 👁️ Oberfläche

- **Englische Ansicht:** Einzelne Meldungen auf den Verwaltungsseiten erscheinen jetzt auch auf Englisch.
- **Kameras in der Konfiguration:** Das Hintergrundbild der Seite wird wieder geladen.

### ⚙️ Technik

- **Schlanker:** Der Kern ist in kleinere Teile gegliedert, doppelte und unbenutzte Teile sind weg. An der Bedienung ändert sich dadurch nichts.
- **Große Häuser:** Melden beim Start sehr viele Geräte gleichzeitig, muss das Einlesen nicht mehr von vorn beginnen.

### 🔧 Behoben

- **„Gerade nicht abrufbar“:** Beim Wechsel zwischen den Seiten der Konfiguration und Verwaltung wurden Abrufe abgelehnt, auch ohne Eile. Die Seiten warten jetzt kurz und laden dann.
- **Lange Vorgänge:** Während eine Sicherung hochgeladen oder das Haus neu eingelesen wird, bleiben die anderen Ansichten bedienbar.

## 0.0.31.000 – Konfiguration aufgeräumt

### ✨ Neu

- **Ein Bereich statt zwei:** „Konfiguration“ und die frühere Administration sind jetzt eins. Unter „Haus & mehr → Konfiguration“ stehen sieben Seiten: Allgemein, Wetter, Heizung, Energie & Zähler, Kameras, Benachrichtigungen und Zuordnungen im Detail.
- **Menü nur noch in der Konfiguration:** Links steht es aufklappbar nur dort. System & Wartung, Hausverstand, Hilfe und alle anderen Seiten kommen ohne das alte Menü aus.
- **Personen sortieren:** Unter „Gestaltung → Karten & Texte“ ziehst du die Namen an ihren Platz oder nutzt wie bisher die Pfeile.

### 👁️ Oberfläche

- **Zurück:** Der Knopf oben führt überall auf die Seite, von der du kommst.
- **Weniger doppelt:** „Haushalt & Personen“, „Funktionen“, „Design“ und die alte Übersicht „Haus & mehr“ sind weg. Was dort wirkte, findest du jetzt an einer Stelle, die Übersicht mit den erkannten Technologien zum Beispiel unter „Systemzustand & Diagnose“.
- **Verständlichere Texte:** Die Seiten der Konfiguration sagen kürzer und ohne Fachbegriffe, was du einstellst.
- **Bridge einrichten:** Der Hinweis ist deutlich kürzer und passt am Handy auf einen Bildschirm.

### 🔧 Behoben

- **Hilfe durchsuchen:** Das Suchfeld in „Hilfe & FAQ“ findet jetzt bei allen etwas. Bisher tat es nur mit Entwicklerzugang etwas.
- **Browser im Hintergrund:** Ein Fehler beim Wechsel des Browser-Tabs ist behoben, wenn gerade eine Seite der Konfiguration offen war.

## 0.0.30.002 – HA Analyst auch in Home Assistant

### ⚙️ Technik

- **Eigene App:** Auch Ordner, Adresse und Bridge heißen jetzt HA Analyst. Home Assistant behandelt es deshalb als neue App, die neben der bisherigen steht. Deine Daten ziehen über die Sicherungsdatei um.
- **Bridge:** Eigene Sendernamen und direkt gespeicherte Kameraverbindungen übernimmt sie von der bisherigen Bridge, solange die bisherige App noch installiert ist.

## 0.0.30.001 – Lieblingsfarben überall

### ✨ Neu

- **Lieblingsfarben und Lieblingseffekte:** Was du dir für eine Lampe merkst, gilt jetzt auf allen Geräten im Haus. Farben und Effekte, die du schon angelegt hast, übernimmt HA Analyst, sobald du es auf dem jeweiligen Gerät einmal öffnest. Je Lampe ist Platz für 16 Farben und 16 Effekte.
- **Sicherung:** Lieblingsfarben und Lieblingseffekte stecken jetzt mit in der Sicherungsdatei.

## 0.0.30.000 – Aus NEXT wird HA Analyst

### ✨ Neu

- **Der Name:** NEXT heißt jetzt HA Analyst, in der Seitenleiste von Home Assistant, auf allen Seiten, in der Hilfe und in den Meldungen. Deine Daten, Bilder, Schnellwahlen und Einstellungen bleiben, wie sie sind.

### ⚙️ Technik

- **Bridge:** Unter „Geräte & Dienste“ steht jetzt „HA Analyst Bridge“, sobald Home Assistant einmal neu gestartet ist.
- **Sicherungen:** Dateien, die du mit NEXT erstellt hast, nimmt HA Analyst weiter an. Auch neue Sicherungen behalten den gewohnten Dateinamen.

## 0.0.29.015 – Eine Sicherung für alles

### ✨ Neu

- **Alles in einer Datei:** Unter „System & Wartung → Backup & Wiederherstellung“ sicherst du mit einem Klick, was du in NEXT eingerichtet hast. Neu dabei sind deine eigenen Bilder, Terminmotive, Farben und Hintergründe, angepinnte Räume, importierte Designwelten, der Alarm-PIN und die Einstellungen der Konfigurationsseite.
- **Zurückspielen in einem Schritt:** Datei auswählen, prüfen, bestätigen, NEXT neu starten. Entpacken musst du nichts mehr, und die Schnellwahlen kommen gleich mit.
- **Ältere Sicherungen:** NEXT nimmt auch Dateien aus früheren Versionen an und passt sie an.
- **Stand von davor:** Vor dem Zurückspielen hebt NEXT deine bisherigen Daten auf. War es die falsche Datei, holst du sie mit einem Klick zurück.

### 👁️ Oberfläche

- **Erst sehen, dann entscheiden:** NEXT zeigt dir vor dem Zurückspielen, von wann die Datei ist und was darin steckt.

## 0.0.29.014 – Karten, Texte und eigene Namen

### ✨ Neu

- **Kartenstil:** Unter „Gestaltung → Karten & Texte“ gibst du allen Karten und Kacheln eine andere Form: Standard, Sanft, Rund, Kacheln oder Glas. Ein Klick genügt, und das ganze Haus sieht so aus.
- **Mehr auf einen Blick:** Abstände stellst du auf Komfortabel oder Kompakt, Kennzahlen stehen links oder mittig, Seitentitel lassen sich ausblenden.
- **Eigene Namen für Bereiche:** Aus „Medien“ wird „Kino“, aus „Beschattung“ werden „Rollos“. Der Name gilt auf der Startseite, in der Menüleiste und im Seitentitel.
- **Design sichern und einlesen:** Unter „Designwelten“ speicherst du dein Aussehen als Datei und holst es später zurück.

### 👁️ Oberfläche

- **Namen deiner Geräte:** Unter „Karten & Texte“ siehst du alle Geräte, die du umbenannt hast, und benennst dort weitere.
- **Reihenfolge der Personen:** Wer auf der Startseite und unter „Familie“ vorn steht, legst du jetzt in „Gestaltung“ fest.
- **HA-Classic:** Ein Klick darauf setzt auch Kartenstil, Abstände, Kennzahlen und Überschriften zurück. Deine Namen bleiben.

## 0.0.29.013 – Schnellwahlen beim Namen genannt

### 👁️ Oberfläche

- **Schnellwahlen:** Der Reiter „Kino-Design“ unter „Gestaltung“ heißt jetzt „Schnellwahlen“, denn genau die findest du dort.
- **Einheitliche Felder und Tasten:** Eingabefelder, Auswahllisten und Tasten auf dieser Seite sind nicht mehr grau, sondern richten sich nach deinem Aussehen.

## 0.0.29.012 – Ein Design, viele Hintergründe

### 👁️ Oberfläche

- **Wellen als Hintergrund:** Das feste Wellendesign ist in „Gestaltung → Stile & Canvas“ aufgegangen. Dort wählst du aus sechs Wellenmustern und kombinierst sie mit jeder Farbwelt. War das Wellendesign bei dir aktiv, stellt NEXT von selbst um.
- **Kopfzeile und Inhaltsflächen ziehen mit:** Sie richten sich jetzt nach Farbwelt, Karten und Hintergrund. Mit „Passend dazu“ nehmen auch die Karten den Ton deines Hintergrunds an, über Wellen und eigenen Bildern scheinen sie leicht durch.
- **Zurück zum Original:** Ein Klick auf HA-Classic unter „Designwelten“ stellt das ursprüngliche Aussehen wieder her.

### 🔧 Behoben

- **Farbfelder und Abdunklung:** Sie lassen sich gleich nach dem Öffnen der Seite bedienen, nicht erst nach dem ersten Klick auf eine Auswahl.

## 0.0.29.011 – Eigene Farben und Hintergründe

### ✨ Neu

- **Farbwelten:** Unter „Gestaltung → Stile & Canvas“ wählst du aus fünf Farbwelten, von HA-Analyst Blau bis Kupfer & Bernstein. Ein Klick färbt alle Seiten um, auf jedem Gerät im Haus.
- **Eigene Akzentfarbe:** Die Farbe für Symbole, Rahmen und ausgewählte Tasten bestimmst du selbst.
- **Karten:** Karten und Kacheln bekommen auf Wunsch eine eigene Farbe oder einen Verlauf aus zwei Farben, dessen Richtung du festlegst.
- **Hintergrund:** Zur Wahl stehen eine Farbe, ein Verlauf, sechs Wellenmuster oder ein eigenes Bild. Die Abdunklung stellst du von 0 bis 60 % ein.

### 👁️ Oberfläche

- **Lesbar bleibt es immer:** Ist eine Farbe zu hell oder zu dunkel für die Schrift, passt NEXT sie leicht an und sagt es dir.
- **Zurück zum Anfang:** „Alles auf Standard“ stellt das gewohnte Aussehen wieder her.

## 0.0.29.010 – Vorhandene Bilder nutzen

### 👁️ Oberfläche

- **Vorhandene Bilder wiederverwenden:** Für einen Kalender wählst du jetzt auch aus deinen Terminmotiven, deinen eigenen Bildern und den mitgelieferten Fotos. Bei Haus und Räumen stehen deine eigenen Bilder ebenfalls zur Auswahl.

## 0.0.29.009 – Eigene Bilder

### ✨ Neu

- **Eigene Haus- und Raumbilder:** Unter „Gestaltung → Bilder & Motive“ tauschst du das Hausbild und jedes Raumbild gegen ein eigenes Foto oder eines von 14 mitgelieferten. Den Ausschnitt verschiebst du selbst und siehst dabei, wie er am PC, am Handy und auf der Kachel wirkt. Ein Tipp bringt den Vorschlag von NEXT zurück. Sichtbar sind eigene Haus- und Raumbilder ab Plus.
- **Raumbilder aus Home Assistant:** Hast du dort Bilder für deine Bereiche hinterlegt, übernimmt NEXT sie auf Wunsch. Ein Bild, das du in NEXT gewählt hast, bleibt.
- **Bild je Kalender:** Jeder Kalender kann ein eigenes Bild bekommen. Es erscheint bei Terminen, zu denen kein Motiv passt.

### 👁️ Oberfläche

- **Designwelten:** HA-Classic und Wellendesign wählst du jetzt direkt in „Gestaltung“, ohne extra Fenster.
- **Terminmotive:** Die Verwaltung ist vom Kalender nach „Gestaltung → Bilder & Motive“ umgezogen. Deine Motive bleiben erhalten.
- **Gestaltung aufgeräumt:** Die leeren Bereiche Navigation, Allgemein und Zugriff sind weg.

## 0.0.29.008 – Läuft ins Leere

### ✨ Neu

- **Läuft ins Leere:** „Erkennen & Verstehen“ hat einen neuen Bereich. NEXT geht Automationen, Skripte, Szenen, Gruppen, Dashboards und das Energie-Dashboard durch und zeigt, wo etwas auf ein Gerät, einen Eintrag oder eine Aktion verweist, die es nicht mehr gibt. Ein Tipp öffnet die Stelle in Home Assistant.
- **Tote Reste löschen:** Einträge, die Home Assistant noch führt, obwohl nichts sie mehr liefert, kannst du dort anhaken und nach einer Bestätigung löschen. Was nur gerade ausgefallen ist, lässt sich nicht anhaken. Vorher siehst du, ob eine Automation, ein Skript oder eine Szene den Eintrag noch benutzt.
- **Außerdem dort:** Integrationen, die nicht laufen, Geräte ohne Einträge, leere Bereiche und deine Anpassungen zu Geräten, die weg sind.

### 👁️ Oberfläche

- **Erkennen & Verstehen:** In den technischen Ansichten haben alle Kacheln denselben Abstand, und der gemeldete Hauszustand steht auf Deutsch da (Auffällig, Warnung, Kritisch).
- **Hausverstand:** „Hausverstand / Knowledge“ heißt jetzt nur noch „Hausverstand“.

## 0.0.29.007 – Stromzähler erkannt, Fenster ohne unnötiges Scrollen

### ✨ Neu

- **Meldet sich nicht:** Einträge, die Home Assistant noch führt, aber keine Werte mehr liefern, stehen unter „Nachprüfen“ in einem eigenen Abschnitt. Dort steht auch, was du damit tun kannst.
- **Stromzähler mit Lesekopf:** Zählerstände und Phasen gehören jetzt zu „Energie & Wasser“ statt zur Technik, auch wenn sie ohne Einheit ankommen.

### 👁️ Oberfläche

- **Fenster unter „Erkennen & Verstehen“ und „Alarm & PIN“:** Kurze Inhalte sind ganz zu sehen. Ist ein Inhalt länger, scrollt nur er, Titel und X bleiben frei.

## 0.0.29.006 – CO-Melder und weitere Sensorarten

### ✨ Neu

- **CO-Melder:** NEXT ordnet Kohlenmonoxid-Melder jetzt überall als Gefahr ein, auch wenn der Name nichts verrät.
- **Allgemeine Gefahrenmelder:** Meldet ein Gerät eine Gefahr, ohne sie zu benennen, erscheint sie unter „Sicherheit“.
- **Mehr erkannte Sensoren:** Erschütterung, Hitze, Kälte, Schlosskontakte, Luftqualität, Windrichtung und einige technische Werte erkennt NEXT selbst. Unter „Nachprüfen“ wirst du danach nicht mehr gefragt.

### 🔧 Behoben

- **Rauch-, CO-, Gas- und Wassermelder:** Erkennt NEXT einen solchen Melder nur am Namen, zählt er jetzt als Gefahr und nicht mehr als Bewegung.

## 0.0.29.005 – Kamerameldungen im Regelwerk

### 👁️ Oberfläche

- **Einheitlich eingeordnet:** Alle Bereiche von NEXT ordnen die Meldungen einer Kamera nun gleich ein.

### 🔧 Behoben

- **Manipulation an Kameras:** Verdeckt oder verdreht jemand eine Kamera, zählt das jetzt überall in NEXT zur Sicherheit, auch bei den Meldungen.
- **Gerätefenster:** Auch die Schalter einer Kamera, etwa für LED oder Privatsphäre, sind jetzt eingeklappt.

## 0.0.29.004 – Testnachricht öffnet sofort, Kamera-Sensoren erklärt

### ✨ Neu

- **Kamera-Sensoren:** Was eine Kamera selbst meldet, etwa „Bereich betreten“, „Linie überquert“ oder „Fahrzeug erkannt“, erkennt NEXT jetzt und erklärt es. Unter „Nachprüfen“ wirst du danach nicht mehr gefragt.
- **Sicherheit ohne Frigate:** Diese Meldungen erscheinen unter „Sicherheit“. Wertet Frigate denselben Ort aus, gilt dessen Meldung.

### 👁️ Oberfläche

- **Testnachricht:** Sie öffnet sich direkt im Testbereich als kleines Fenster. NEXT lädt dafür keine weiteren Seiten mehr.
- **Nachprüfen:** Funktionen ohne eigenen Namen zeigen einen lesbaren Namen statt einer langen Kennung.
- **Gerätefenster:** Meldungen stehen vorn, Technik und Einstellungen sind eingeklappt. „Gespeichert“ überdeckt den Text darunter nicht mehr.
- **Ganzes Gerät ignorieren:** Es steht jetzt dabei, dass alle Funktionen des Geräts verschwinden, nicht nur einzelne Einträge.

## 0.0.29.003 – „Erkennen & Verstehen“ neu aufgebaut

### ✨ Neu

- **Überblick:** Du siehst, wie viele Geräte NEXT gefunden hat, wie viel davon eingeordnet ist und was NEXT daraus macht. Ein Klick auf einen Bereich wie Heizung oder Energie zeigt die Geräte dazu.
- **Warum:** Zu jeder Funktion steht, woran NEXT sie erkannt hat, zum Beispiel am Namen oder an der Einheit.
- **Nachprüfen:** Geräte, bei denen NEXT unsicher ist, stehen in einer Liste mit Empfehlung. Du bestätigst oder wählst selbst. Reine Technik ordnest du auf einmal ein.
- **Deine Anpassungen:** Eigene Namen, eine andere Art, Ignorieren und eigene Wörter für Gerätenamen stellst du jetzt direkt hier ein. Alles steht in einer Liste und lässt sich zurücknehmen. In Home Assistant ändert sich nichts.

### 👁️ Oberfläche

- **System & Wartung:** Die wichtigen Zahlen stehen vorn, der Rest ist eingeklappt.
- **Bridge-Hinweis:** Der Kasten oben erscheint nur noch, wenn bei der Bridge etwas zu tun ist.
- **Testnachricht:** Ziel, Testart und Knopf stehen sauber in einer Reihe.
- **Alarm & PIN:** „Hilfe & FAQ“ öffnet direkt das passende Thema.
- **Gerätebedienung testen:** Die Testseite ist weg. Geräte schaltest du in den normalen Ansichten.

### 🔧 Behoben

- **Seitenwechsel:** Beim Öffnen einer Seite aus „Haus & mehr“ blitzt keine andere Seite mehr auf.

## 0.0.29.002 – „Alarm & PIN“ als eigene Seite, mehr im Testbereich

### ✨ Neu

- **Alarm & PIN:** Unter „Haus & mehr“ öffnet sich jetzt eine eigene Seite. Dort siehst du, ob ein PIN eingerichtet ist, und kannst ihn prüfen, ändern oder entfernen.
- **Alarmkette als Schaubild:** Daneben steht, wie der Alarm später ablaufen könnte. „Gibt es schon“ und „Idee“ sind getrennt gekennzeichnet. Das Schaubild hat noch keine Funktion. Unter Premium läuft ein Lichtpunkt an den Linien entlang.
- **Deine Ideen:** Unter dem Schaubild kannst du aufschreiben, was dir bei der Alarmkette wichtig ist. NEXT bereitet den Text als E-Mail vor, abschicken musst du sie selbst.
- **Testbereich:** „Testnachricht“, „Gerätebedienung testen“ und die Testvorschau für Classic, Plus und Premium findest du jetzt hier. An ihren alten Plätzen in den Einstellungen und in „Gestaltung“ stehen sie nicht mehr.

### 👁️ Oberfläche

- **PIN-Fenster:** Fenster und Tasten sind kleiner. Jedes Fenster fragt nur noch, was es für diesen Schritt braucht.

### 🔧 Behoben

- **Benachrichtigungen:** Der Zustellstatus stand beim Öffnen manchmal auf „nicht verfügbar“, obwohl alles lief. NEXT fragt jetzt kurz nach.

## 0.0.29.001 – „Haus & mehr“ mit einheitlichem Aufbau

### 👁️ Oberfläche

- **Haus & mehr:** Alle Seiten sind jetzt aufgebaut wie „Gestaltung“: oben eine Kopfkarte, links die Bereiche, rechts dein Arbeitsbereich. Das gilt auch für die Einstellungen und die NEXT Administration.
- **Zurück:** Der Zurück-Knopf sitzt auf jeder Seite an derselben Stelle.
- **Kacheln:** Alle Kacheln haben dieselbe Form, ein Symbol und eine kurze Beschreibung.
- **NEXT Administration:** Kopfzeile und untere Leiste am Handy sind dieselben wie im übrigen NEXT.
- **Gestaltung:** Die doppelte Überschrift „Kino-Designstudio“ ist weg.

### 🔧 Behoben

- **Untere Leiste am Handy:** Sie bleibt auf den Seiten von „Haus & mehr“ beim Scrollen sichtbar.
- **Prozentwerte:** Auf „Erkennen & Verstehen“ steht überall ein Komma, und die Quote erscheint nur noch einmal.

## 0.0.29.000 – „Haus & mehr“ aufgeräumt, Zurück auf jeder Seite

### ✨ Neu

- **Testbereich:** Hier findest du Funktionen, die du schon ausprobieren kannst, die aber noch keinen festen Platz haben. Den Anfang machen „Szenen & Skripte“.

### 👁️ Oberfläche

- **Haus & mehr:** Statt sieben gibt es nur noch fünf Kacheln: Testbereich, Alarm & PIN, Gestaltung, Erkennen & Verstehen und Konfiguration.
- **Zurück:** Jede Unterseite führt oben links direkt zurück zu „Haus & mehr“. Aus den Einstellungen geht es dorthin zurück, wo du hergekommen bist.
- **Erkennen & Verstehen:** „System & Wartung“ mit Hilfe, Updates und Sicherung steht jetzt als zweiter Reiter daneben.
- **Konfiguration:** Die NEXT Administration öffnest du jetzt von hier.

### 🔧 Behoben

- **Einstellungen am Handy:** Die Kopfzeile überdeckt den Inhalt nicht mehr.

## 0.0.28.001 – Designwelt und Stufe an einer Stelle, kürzere Pumpennamen

### 👁️ Oberfläche

- **Roadmap:** „Warte auf Rückmeldung“ steht bei allem, was gebaut ist, aber noch jemanden mit dem passenden Gerät zum Testen braucht. Der Link darunter führt zu „Fehler melden“.
- **Heizungspumpen:** Am Anfang des Namens fällt jetzt auch „Schalter“ weg, bisher nur „Steckdose“.

### ⚙️ Technik

- **Designwelt und Stufe:** Welche Designwelten voll bedienbar sind und was Classic, Plus und Premium umfassen, ist jetzt zentral festgelegt. An Aussehen und Bedienung ändert sich nichts.

## 0.0.28.000 – Neues Icon, ein gemeinsamer Weg zum Schalten

### 👁️ Oberfläche

- **Icon:** NEXT hat ein eigenes Icon, in der App-Liste, auf der App-Seite und im Kopf der Einstellungen. In der Seitenleiste steht ein passendes Haus mit Diagramm.
- **Infotext:** Oben stehen Version, Status, nötige Home-Assistant-Version, Datenhaltung und Sprachen auf einen Blick.
- **App-Seite:** Der Hinweis „Experimentell“ ist weg.
- **Roadmap:** Fertige Themen bleiben stehen und tragen „✓ Fertig“.

### ⚙️ Technik

- **Schalten:** Schnellwahl, Gerätedialoge, Szenen, Skripte und Kamerasteuerung nutzen jetzt denselben Weg zu Home Assistant, mit gleichem Zeitlimit und gleichen Fehlermeldungen.

### 🔧 Behoben

- **Kamera schwenken:** Antwortet Home Assistant nicht, wird die Steuerung nach 30 Sekunden wieder frei.

## 0.0.27.008 – Heizungspumpe in Bewegung, Zigbee-Hinweise mit Namen

### ✨ Neu

- **Heizkreisverteiler:** Läuft die Pumpe, ist ihr Zeichen im Popup farbig hinterlegt. Ab Premium dreht sich das Rad darin.

### 👁️ Oberfläche

- **Heizkreisverteiler:** Pumpe und Öffnungsgrade aktualisieren sich auch im offenen Popup.
- **Roadmap:** Sie zeigt den aktuellen Stand und die nächsten Schritte: Aufräumen, „Haus & mehr“ und danach der Umstieg vom bisherigen HA Analyst.
- **Hinweise:** Bei einem offenen Zigbee-Interview rät NEXT jetzt zum erneuten Interview in Zigbee2MQTT statt zum Neuanlernen.

### 🔧 Behoben

- **Hinweise:** Bei Zigbee-Geräten fehlen die Namen nicht mehr, wenn gerade neue Meldungen eintreffen. Hat ein Gerät keinen eigenen Namen, stehen dort Hersteller, Modell und das Ende seiner Adresse.

## 0.0.27.007 – Heizkreise im Bild, kompakte Startseite

### ✨ Neu

- **Heizkreisverteiler:** Das Popup zeigt jeden belegten Heizkreis als Rohr mit Öffnungsgrad und Raum, dazu Vorlauf und Rücklauf.

### 👁️ Oberfläche

- **Startseite:** „Zuhause“ und „Alarm“ sind schmale Tasten, das Wetter braucht weniger Platz.
- **Sicherheit:** Unter „Bewegung & Geräusche“ steht je Ort nur noch eine Zeile, zum Beispiel „Carport: Person und Fahrzeug“. Tiere erscheinen erst, wenn du „Tiere anzeigen“ antippst.
- **Überschriften:** Die kleinen Zähler am Rand sind weg, zum Beispiel bei Heizung, Medien, Hinweisen und Rollos.

### 🔧 Behoben

- **Heizkreise:** Die Räume aus der OpenCCU stehen jetzt bei ihrem Heizkreis. Freie Anschlüsse zählen nicht mehr als fehlende Messwerte.

## 0.0.27.006 – Garagentor zeigt, was es tut, aufgeräumte Popups, einheitliche Schrift

### ✨ Neu

- **Garagentor auf der Schnellwahl:** Die Taste zeigt „Öffnet“, „Gestoppt“, „Schließt“, „Geöffnet“ oder „Geschlossen“. Bewegst du das Tor mit Handsender oder Wandtaster, zeigt sie „Geöffnet“ oder „Geschlossen“.
- **Entkalkungsfahrt:** Die Heizungsseite zeigt bei Heizkreisverteilern und Heizkörpern Wochentag und Uhrzeit, die in der OpenCCU eingestellt sind.
- **Falscher PIN:** Nach drei falschen Eingaben bei aktivem Alarm kommt ein Meldehinweis. Er ist ein Probelauf, es wird niemand verständigt und nichts geschaltet.

### 👁️ Oberfläche

- **Startseite:** „Zuhause“ und „Alarm“ stehen nebeneinander unter dem Wetter. Die Zahl am Warndreieck nennt die Hinweise.
- **Popups:** Geschlossen wird mit dem „X“ oben. Der Knopf „Schließen“ am Ende ist weg.
- **Schrift:** Titel, Namen, Zustände und Knöpfe sind auf allen Seiten fett, Beschreibungen, Orte und Zeiten normal.
- **Liste leeren:** Der Knopf steht jetzt oben an der Liste.
- **Weitere Werte:** Die doppelten Knöpfe darunter sind weg.

### 🔧 Behoben

- **OpenCCU:** Antwortet ein Gerät nicht, fehlen nicht mehr die Angaben aller anderen.

## 0.0.27.005 – Alarm mit PIN und Schloss

### ✨ Neu

- **Alarm-PIN:** Unter „Haus & mehr“ legst du einen PIN mit 4 bis 8 Ziffern an und wählst, wie viele Minuten Zeit zum Eingeben bleiben.
- **Alarm auf der Startseite:** Die neue Kachel „Alarm“ schaltet ihn mit dem PIN ein und aus. Nach dem Einschalten bleibt dir dieselbe Zeit zum Verlassen.
- **Schloss:** Ist der Alarm aktiv, liegt ein Schloss über der Startseite. Ansehen kannst du alles, schalten erst nach dem PIN. Home Assistant selbst bleibt ohne PIN bedienbar.
- **Tür, Fenster oder Garagentor geht auf:** Dann läuft die Zeit für den PIN. Ist sie um, zeigt NEXT bisher nur einen Hinweis. Es wird nichts gesendet und nichts geschaltet.

### ⚙️ Technik

- **PIN vergessen:** Schalte in der App-Konfiguration „Alarm-PIN zurücksetzen“ ein, speichere und starte NEXT neu. Danach wieder ausschalten.

## 0.0.27.004 – Letzte Sicherheitsmeldungen, schnellere Kameras, Garagentor

> 🔄 **Nach dem Update:** Starte Home Assistant einmal neu. Lege vorher eine Sicherung an, zurück auf eine ältere Version geht es nur mit ihr.

### ✨ Neu

- **Letzte Sicherheitsmeldungen:** „Sicherheit“ zeigt, was in den letzten 7 Tagen gemeldet wurde, mit Gerät, Raum und Uhrzeit.
- **Niemand zu Hause:** Die Prüfliste nennt dann, was bei Abwesenheit offen oder an ist und seit wann alle weg sind.

### 👁️ Oberfläche

- **Kameras:** Die Übersicht lädt kleinere Bilder, passend zur Kachel. Vor dem ersten Bild steht „Bild wird geladen“.

### 🔧 Behoben

- **Garagentor:** Der erste Klick öffnet das Tor auch dann, wenn es zuletzt per Handsender oder Wandtaster bewegt wurde.
- **Kennzeichen:** Ein in Frigate hinterlegtes Kennzeichen gilt nicht mehr als Gesicht.

## 0.0.27.003 – Auffälliges anklicken, Meldungen mit Gerätenamen

### ✨ Neu

- **Abwesenheit:** Meldungen nennen jetzt die Geräte mit Raum. Sind mehrere Lichter an oder mehrere Fenster offen, stehen alle in einer Nachricht. Das gilt auch für Türen, Garage und Beschattung.
- **Meldende Geräte:** Unter „Benachrichtigungen“ wählst du je Regel ab, was sich nicht melden soll, zum Beispiel Außenlichter mit Bewegungsmelder.
- **Was ist nicht erreichbar?** Ein Klick auf „nicht erreichbar“ zeigt, welche Geräte es sind, wo sie stehen und was hilft. Das geht unter „Sicherheit“, bei den Kameras und in „Weitere Werte“.

### 👁️ Oberfläche

- **Popups:** Jedes Popup mit Inhalt hat oben ein „X“, das beim Scrollen stehen bleibt. Der waagerechte Scrollbalken ist weg.
- **Zurück zur Sicherheit:** Öffnest du von dort „Fenster & Türen“, „Kameras“ oder „Hinweise“, führt ein Knopf wieder zurück.
- **Weitere Werte:** Die Kacheln sind schmaler, mehr Werte passen nebeneinander.

### ⚙️ Technik

- **Vor dem Update:** Lege eine Sicherung an und starte Home Assistant danach einmal neu. Zurück auf eine ältere Version geht es nur mit dieser Sicherung.

## 0.0.27.002 – Personen und Autos statt jeder Bewegung

### 👁️ Oberfläche

- **Bewegung:** Erkennen deine Kameras Personen oder Fahrzeuge, zeigt „Sicherheit“ nur noch diese. Regen, Äste oder Schatten vor der Kamera zählen nicht mehr als Bewegung.
- **Frigate:** Personen und Autos, die Frigate erkennt, stehen jetzt mit in der Liste. Zählt Frigate auch die fahrenden Autos, bleibt ein geparktes Auto außen vor.

## 0.0.27.001 – Hinweise mit Gerätenamen, Bewegung verständlicher

### ✨ Neu

- **Hinweise:** Jede Meldung nennt jetzt Anzahl und Geräte, zum Beispiel „2 Zigbee-Geräte offline“. Ein Klick zeigt alle Geräte mit Raum, Signal oder Version und sagt, was zu tun ist. Du öffnest die Seite über die Kachel „Zuhause“.

### 👁️ Oberfläche

- **Bewegung:** „Bewegung hält an · seit 14 Min.“ steht da, solange der Melder noch meldet. Danach bleibt eine halbe Stunde lang „Letzte Bewegung · vor 5 Min.“ stehen.
- **Sicherheit:** Unter „Meldungen“ steht nur noch, was mit Sicherheit zu tun hat. Zigbee, Updates und alles Weitere findest du unter „Hinweise“.

### 🔧 Behoben

- **Kameras:** Die Kachel zählt jede Kamera einmal, auch wenn sie mehrere Bildquellen hat.

## 0.0.27.000 – Sicherheit: was offen ist, wo und seit wann

### ✨ Neu

- **Lage auf einen Blick:** Startseite und Sicherheit sagen in einem Satz, was los ist, zum Beispiel „2 Öffnungen sind offen – Küche und Schlafzimmer“.
- **Vor dem Verlassen prüfen:** Jedes offene Fenster und jede offene Tür steht mit Name, Raum und Dauer da, dazu Garagentor, Türschlösser und eingeschaltete Lichter.
- **Gefahr & Manipulation:** Rauch, Kohlenmonoxid, Gas, Wasser, Manipulation und Sirenen haben einen eigenen Bereich. Angezeigt wird, was in deinem Zuhause vorhanden ist.

### 👁️ Oberfläche

- **Bewegung & Geräusche:** Erkannte Personen, Fahrzeuge und Bewegungen stehen mit Ort da, Geräusche sind eingeklappt.
- **Alarmanlage:** Ihr Zustand erscheint nur noch, wenn Home Assistant eine Alarmanlage kennt. NEXT zeigt ihn an und schaltet sie nicht.

### 🔧 Behoben

- **Aktuell ohne Neuladen:** Alle Angaben unter Sicherheit ändern sich von selbst, auch das Garagentor in der Prüfliste.
- **Ausgefallene Kontakte:** Meldet sich ein Fenster- oder Türkontakt nicht, steht das jetzt dabei.

## 0.0.26.004 – Mehr Messgeräte, Hausverbrauch von selbst

### 👁️ Oberfläche

- **Geräte:** Die Energie-Seite zeigt bis zu 64 Geräte mit eigener Messung statt 16. Alle zählen in der Summe mit.
- **Hausverbrauch:** Ist im Energie-Dashboard von Home Assistant nur der Netzbezug eingetragen, ohne Solar und Speicher, zeigt NEXT ihn von selbst als Hausverbrauch.

## 0.0.26.003 – Zisterne: grün ist leer, rot ist voll

### 👁️ Oberfläche

- **Zisterne:** Die Farben laufen jetzt von Grün bei leer bis Rot bei voll, auch in der Raumkachel.

## 0.0.26.002 – Zisterne in drei Farben

### 👁️ Oberfläche

- **Zisterne:** Die Füllstandsanzeige ist jetzt rot, gelb und grün, von leer bis voll. Das gilt auch für die Raumkachel.
- **Energie:** Der Block „Weitere Werte“ am Seitenende entfällt. Er zeigte interne Zählwerte wie „Fehlende ausgewählte Quellen“, die nichts über deinen Verbrauch sagen.

## 0.0.26.001 – Batterien, Zisterne, Wasser und Gas auf der Energie-Seite

### ✨ Neu

- **Batterien:** Eine aufklappbare Liste zeigt jedes Batteriegerät mit Etage, Raum und Ladestand. Die dringendsten stehen oben.
- **Zisterne & Wasser:** Füllstand, Wassertiefe und ob die Pumpe läuft. Das ersetzt die bisherigen Wasserkacheln und die Wasserdetails.
- **Wasser- und Gasuhren:** Sind sie in Home Assistant vorhanden, erscheinen sie von selbst mit Heute, Monat und Zählerstand.

### 🔧 Behoben

- **Stromzähler:** Er steht auch dann nicht mehr bei den Geräten, wenn der Hausverbrauch über einen Helfer läuft.

## 0.0.26.000 – Energie für das ganze Haus und jedes Gerät

### ✨ Neu

- **Hausverbrauch:** Heute und dieser Monat für das ganze Haus, dazu die aktuelle Leistung, wenn dein Zähler sie meldet.
- **Geräte:** Jedes Gerät mit eigener Messung zeigt aktuell, heute und Monat. Ordnen kannst du nach Verbrauch oder nach Etagen.
- **Energiefluss:** Bezug und Einspeisung, dazu Solar und Speicher, sobald sie zugeordnet sind.

### 👁️ Oberfläche

- **Laufend aktuell:** Die Werte ändern sich ohne F5.
- **Startseite:** Die Energiekachel zeigt zusätzlich den heutigen Hausverbrauch.
- **Batterien:** Die Energie-Seite nennt die Zahl der Batteriegeräte und wie viele davon bald leer sind.

### 🔧 Behoben

- **Stromzähler:** Er zählt nicht mehr als einzelner Verbraucher mit.

## 0.0.25.001 – Kalender mit Terminen, Serien, Erinnerungen und Motiven

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten, damit sich Termine anlegen und ändern lassen.

### ✨ Neu

- **Kalender:** Du siehst 7 bis 45 Tage, blätterst vor und zurück und wählst einzelne, mehrere oder alle Kalender. Ein Tipp auf einen Tag öffnet seine Termine.
- **Termine:** Anlegen, bearbeiten, verschieben und löschen, einzeln oder als Serie. Bei Serien wählst du, ob nur dieser Termin, auch alle folgenden oder die ganze Serie gemeint ist.
- **Erinnerungen:** Von 15 Minuten bis 3 Tage vorher, für eine oder mehrere Personen.
- **ICS:** Kalenderdateien importieren oder eine ICS-Adresse einrichten.
- **Motive:** Eigene Bilder für Termine. NEXT erkennt am Titel, welches Bild passt.

### 🔧 Behoben

- **Startseite:** Statt „Termine nicht verfügbar“ steht dort dein nächster Termin.

## 0.0.24.082 – Receiver bleibt bedienbar, nicht Unterstütztes ist ausgegraut

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten, damit die korrigierte Radiobedienung aktiv ist.

### 👁️ Oberfläche

- **Nicht unterstützte Funktionen:** Kann dein Receiver die Frequenzwahl oder den Suchlauf nicht, sind die Tasten ausgegraut. Beim Darüberfahren oder Antippen steht der Grund.

### ⚙️ Technik

- **Neuere Yamaha-Receiver:** Die Frequenz stellt NEXT im Heimnetz über die MusicCast-Schnittstelle des Receivers ein, bei älteren Geräten wie bisher.

### 🔧 Behoben

- **Receiver:** Bleibt die Bedienung im Mediendialog weg, holt NEXT sie ohne F5 selbst zurück.
- **Medienbericht:** „Kopiert“ erscheint erst nach dem Kopieren. Falls es nicht klappt, steht der Text zum Markieren darunter.

## 0.0.24.081 – Eine Roadmap mit Fortschritt, Radiofrequenz von Hand

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten, damit die neue Radiobedienung verfügbar ist.

### ✨ Neu

- **Roadmap:** Eine Seite für alle zeigt den Fortschritt jedes Vorhabens in Prozent, die einzelnen Schritte und warum etwas pausiert. Eigene Vorhaben und Meldungen von Nutzern lassen sich filtern.
- **Radio:** Bei Yamaha-Receivern stellst du die Frequenz von Hand ein: eintippen, mit − und + ändern, am Regler ziehen oder mit « und » suchen lassen.

### 👁️ Oberfläche

- **Entwicklungslisten:** Interne Roadmap, Mainpool und Backlog sind in der Roadmap aufgegangen.
- **Senderliste:** Die Sender der laufenden Quelle stehen zuerst. Gleichnamige Sender anderer Quellen tragen den Namen ihrer Quelle.

### 🔧 Behoben

- **Sender vor und zurück:** Beide bleiben in der laufenden Quelle. Bisher sprang der Receiver auf einer freien Frequenz von TUNER auf NET RADIO.

## 0.0.24.080 – Szenen und Skripte starten, übersichtliche Roadmap

### ✨ Neu

- **Szenen & Skripte:** Unter „Haus & mehr“ startest du Szenen und Skripte aus Home Assistant mit einem Tipp. Auch noch nie benutzte Szenen stehen in der Liste.

### 👁️ Oberfläche

- **Roadmap:** Die Seite zeigt oben die Zahlen und darunter Gruppen zum Aufklappen: was fertig ist, was getestet wird und was als Nächstes kommt.
- **Entwicklungslisten:** Interne Roadmap, Mainpool und Backlog zeigen denselben aktuellen Stand wie die Roadmap.

## 0.0.24.079 – Zuverlässige Warnungen bei Kälte und nach einem Neustart

### 👁️ Oberfläche

- **Kälteregel:** Bei der Regel stehen jetzt die aktuelle Außentemperatur und ihre Quelle. Steht die Quelle auf „Automatisch“, wählt NEXT sie selbst.
- **Listen leeren:** Mit erkannter Entwicklerdatei lässt sich jede Liste auf der Seite Benachrichtigungen einzeln leeren.

### 🔧 Behoben

- **Kältewarnung:** Sie kommt auch, wenn die Außentemperatur lange gleich bleibt oder ein anderes Fenster schon offen steht.
- **Neustart von NEXT:** Wartende Meldungen gehen nicht mehr verloren, auch bei Garage und Rauch. War NEXT länger als eine Stunde aus, beginnt es neu.

## 0.0.24.078 – Raumbilder warten nicht mehr auf die Live-Abfrage

### 👁️ Oberfläche

- **Zuhause:** Raumbilder laden vor der dauerhaften Live-Abfrage und warten nicht mehr auf sie.
- **F5:** Die laufende Live-Abfrage gibt ihre Verbindung sofort frei.

### ⚙️ Technik

- **Protokoll:** „Bilder im Browser“ nennt zusätzlich, wie viele eigene Anfragen höchstens zugleich liefen.

## 0.0.24.077 – Raumbilder laden sofort, Benachrichtigungen einklappbar

### 👁️ Oberfläche

- **Zuhause:** Alle Raumbilder laden sofort nach dem Öffnen, nicht erst beim Blättern, und bleiben im Speicher der Seite.
- **Benachrichtigungen:** Alle Bereiche der Seite lassen sich einklappen. Beim Öffnen sind sie zugeklappt.

### ⚙️ Technik

- **Protokoll:** Neue Zeilen „Bilder im Browser“ und „Rückkehr zu NEXT“ zeigen, wie lange der Browser für die Bilder braucht.

### 🔧 Behoben

- **Fernseher:** Die Tasten im Steuerkreuz überlappen nicht mehr und haben gleichmäßige Abstände.

## 0.0.24.076 – Schneller bereit nach einem Neustart

### 👁️ Oberfläche

- **Zuhause:** Nach einem Neustart der App blockieren sich die Auswertungen für Anzeige, Wetter, Familie und Bridge nicht mehr gegenseitig.
- **Benachrichtigungen:** Der Ereignisverlauf räumt sich auf. Meldungen bleiben 7 Tage, Ereignisse ohne Meldung einen Tag.

### ⚙️ Technik

- **Hintergrund:** Rechnet die App nebenbei, hält das die Anzeige kaum noch auf.
- **Protokoll:** Die Zeile „Oberfläche geöffnet“ nennt jetzt, wann die Gerätedaten fertig sind, und zählt die Weiterleitung nicht mehr als eigenes Öffnen.

### 🔧 Behoben

- **Sperrzeit:** Bei sehr vielen Ereignissen konnte eine Meldung vor Ablauf ihrer Sperrzeit erneut kommen.

## 0.0.24.075 – Zuhause lädt weniger, Familie und Wetter bleiben stehen

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### 👁️ Oberfläche

- **Zuhause:** Raumbilder bleiben im Browser, auch nach F5 und einem Neustart der App. Beim ersten Öffnen nach einem Update lädt die Oberfläche deutlich weniger Dateien.
- **Fernseher:** Nachrichten auf Android TV erscheinen 15 Sekunden groß oben rechts.
- **Benachrichtigungen:** Der Ereignisverlauf ist einklappbar.

### ⚙️ Technik

- **Mehrere Geräte:** Öffnen mehrere Geräte NEXT gleichzeitig, bremsen sie sich nicht mehr gegenseitig aus.
- **Protokoll:** Bei jedem Öffnen steht dort, wie viele Anfragen kamen und wie lange es bis zum letzten Bild dauerte.

### 🔧 Behoben

- **Familie und Wetter:** Beide behalten ihre Werte, wenn du den Tab oder das Fenster wechselst.

## 0.0.24.074 – Zuhause öffnet schneller, Empfänger aufgeräumt

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Nachrichten:** Es gibt den festen Empfänger „Zuhause“ für Geräte im Haus, etwa Wandtablet oder Fernseher.

### 👁️ Oberfläche

- **Zuhause:** Die Startseite öffnet schneller. Der Browser behält die Oberfläche und lädt nur noch die aktuellen Gerätedaten. Nach einem Update holt er sie einmal neu.
- **Empfänger & Zustellung:** Testprotokoll und Zustellversuche sind einklappbar und zeigen die letzten 7 Tage. Nicht zugeordnete Ziele stehen unten und beginnen mit „NA - “. Handys tragen ihren Namen und erscheinen nicht mehr doppelt.

### ⚙️ Technik

- **Lizenz:** Plus und Premium sind für die Zeit nach der Beta vorbereitet. In der Beta bleibt alles frei nutzbar.

### 🔧 Behoben

- **Testnachrichten:** Sie lassen sich direkt nacheinander senden, das Ergebnis steht neben dem Knopf.

## 0.0.24.073 – Nachrichten über jeden Dienst und freie Kopfzeile

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

> 💾 **Vor dem Update:** Bitte eine Home-Assistant-Sicherung anlegen. Ältere NEXT-Versionen können die Datenbank danach nicht mehr öffnen.

### ✨ Neu

- **Nachrichten:** Sie gehen über jeden Nachrichtendienst aus Home Assistant, etwa App, Telegram, WhatsApp, Signal oder E-Mail. NEXT zeigt ihn mit Namen, du ordnest ihn einer Person zu.

### 👁️ Oberfläche

- **Menüleiste:** Die obere Leiste entfällt am PC und Tablet. Auf Zuhause führen die Leiste unten und das Anzeigefeld rechts weiter, von Unterseiten bringt dich die Haustaste zurück.

### 🔧 Behoben

- **Abwesenheitsmeldungen:** Sie gelten, bis jemand heimkommt, nicht nur 15 Minuten.
- **Verbindung:** Ein kurz nicht erreichbares Handy löst keinen neuen Abgleich mit Home Assistant mehr aus.

## 0.0.24.072 – Quellenwechsel und verlässliche Meldungen

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### 👁️ Oberfläche

- **Medien:** Ist ein Gerät nach dem Umschalten kurz nicht erreichbar, bleiben seine Tasten blass stehen und werden von selbst wieder bedienbar.
- **Hilfe & FAQ:** Erklärt jetzt, wie du angepinnte Räume am PC, auf dem Handy und mit der Tastatur sortierst.

### 🔧 Behoben

- **Quellenwechsel:** Der Hinweis „Das Gerät schaltet gerade um …“ bleibt nicht mehr stehen, wenn das Gerät längst bereit ist.
- **Meldungen:** Sie gehen nicht mehr verloren, wenn die Verbindung zu Home Assistant kurz abbricht, Home Assistant neu startet oder ein Gerät dazukommt.
- **Meldungen nach einer Unterbrechung:** Löst ein Melder währenddessen aus und ist danach noch aktiv, kommt die Meldung nach.

## 0.0.24.071 – Radio mit Suchlauf und eigene Pin-Reihenfolge

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Suchlauf:** Langes Drücken auf „Sender zurück“ oder „Sender vor“ geht von Sender zu Sender. Ein Druck auf eine Taste hält ihn an.
- **Alle Räume:** Du legst die Reihenfolge deiner angepinnten Räume selbst fest, mit Maus, Finger oder Pfeiltasten.

### 👁️ Oberfläche

- **Radiosender:** Beim Umschalten siehst du, welcher Sender gerade eingestellt wird. Den Namen eines Speicherplatzes lernt NEXT, sobald der Sender dort einmal läuft.
- **Medien:** Fehlt nach dem Einschalten die Bedienung, kannst du einen kurzen Medienbericht ohne Gerätenamen kopieren.

### 🔧 Behoben

- **Medien nach dem Einschalten:** Erscheinen keine Tasten, baut NEXT den Dialog mit frischen Daten selbst neu auf.
- **Neue Geräte:** Ein Gerät, das neu dazukommt oder zurückkehrt, erscheint ohne F5 in der offenen Ansicht.

## 0.0.24.070 – Radio, Protokoll und Konfiguration

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Radio:** Der Mediendialog zeigt den laufenden Sender mit Frequenz und wechselt ihn direkt. Bei Receivern mit MusicCast kannst du auch die im Gerät gespeicherten Tunersender wählen.
- **Sendernamen:** NEXT merkt sich beim Hören, wie ein Sender heißt, und zeigt den Namen danach in der Senderliste.

### 👁️ Oberfläche

- **Medien:** Die Tasten für Fernseher und Receiver sind deutlich kleiner.
- **Hilfe & FAQ:** Neu geschrieben, kürzer und nach Themen gegliedert.
- **Konfiguration in Home Assistant:** Nur noch das Nötige, mit verständlichen Namen und Erklärungen. Räume, Geräte und Zustände liest NEXT jetzt immer von selbst, die vier Schalter dafür entfallen. Heizung und OpenCCU erscheinen nur, wenn du sie nutzt oder einblendest.
- **Protokoll:** Der Start ist jetzt auf einen Blick lesbar. Zeichen und Farben zeigen den Zustand, am Ende steht, ob NEXT bereit ist und ob du etwas tun musst.
- **Start:** Beim Öffnen erscheint eine ruhige Ladeansicht. Die technische Leiste blitzt nicht mehr auf.
- **Kameras:** „Qualität“ und der Live-Status stehen mittig über ihren Tasten.

### ⚙️ Technik

- **Bewertung in Home Assistant:** NEXT erreicht jetzt Stufe 8.

### 🔧 Behoben

- **Medien nach dem Einschalten:** Der offene Dialog holt sich die Bedienwerte selbst nach, auch wenn das Gerät sie erst später meldet oder NEXT gerade Geräte abgleicht.
- **Alle Räume:** Die Pins verschwinden nicht mehr hinter der Kachel. Freie Pins sind immer blass sichtbar.
- **Protokoll:** Nach einem normalen Neustart erscheint keine unnötige Warnung zur Bridge mehr.

## 0.0.24.069 – Medien, Kameras und Personen nachgebessert

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Radiosender:** Meldet dein Gerät gespeicherte Sender an Home Assistant, wählst du sie im Mediendialog direkt mit Namen aus.
- **Lautstärke:** Eine Pegelanzeige macht auch sehr kleine Änderungen sichtbar.

### 👁️ Oberfläche

- **Medien:** Eingänge, Radiosender und Klangmodus öffnen sich direkt unter den Tasten.
- **Kameras:** Der Dialog ist schmaler, das Steuerkreuz sitzt direkt am Bild. Oben steht der Name der geöffneten Kamera, die Auswahlliste entfällt.
- **Personen:** Name, Zone und Status stehen nebeneinander.
- **Alle Räume:** Die Pins sind deutlich kleiner.

### 🔧 Behoben

- **Medien nach dem Einschalten:** Die Bedienung kommt von selbst zurück, sobald das Gerät bereit ist. Andere Geräte bleiben bedienbar.
- **Wechsel des Browser-Tabs:** Mediensteuerung und Personendialog bleiben offen.

## 0.0.24.068 – Kamerasteuerung, Alle Räume, Haus & mehr

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Alle Räume lernt mit:** Räume, die du oft öffnest, rücken nach vorn. Die Gliederung nach Etagen entfällt.
- **Räume anpinnen:** Mit Plus bleiben bis zu 3 Räume fest vorn, mit Premium bis zu 8.

### 👁️ Oberfläche

- **Haus & mehr:** Die doppelte Knopfreihe unten ist weg, und jede Seite heißt so wie ihre Kachel.
- **Weniger Fachsprache:** Technische Hinweise ohne Nutzen für die Bedienung sind entfernt.

### ⚙️ Technik

- **Kameras:** NEXT findet zum angezeigten Bild selbst das Gerät, das sich schwenken lässt. Nur wenn das nicht eindeutig ist, wählst du es einmal aus.

## 0.0.24.067 – Personendetails mit Karte

### ✨ Neu

- **Karte:** Die Personendetails zeigen Person und Zonen auf einer Karte. Dafür braucht es Home Assistant 2026.9 oder neuer.

### 👁️ Oberfläche

- **Familie:** Ein Klick auf eine Person zeigt Zone, „Status seit“ und die zugeordneten Geräte.

### 🔧 Behoben

- **Personendialog:** Er schließt sich nicht mehr von selbst.
- **Zuhause:** Die Personen springen nicht mehr kurz auf „wird geladen“.

## 0.0.24.066 – Medien ohne Wartezeit

### 👁️ Oberfläche

- **Medien:** Ein/Aus ist eine einzige Taste, die Lautstärke ein Regler.

### ⚙️ Technik

- **Verbindung:** Nach einer kurzen Unterbrechung verbindet sich die Ansicht selbst neu.

### 🔧 Behoben

- **Medientasten:** Ein langsames Gerät blockiert keine anderen Tasten mehr.
- **Daten:** Beim Ein- und Ausschalten von Mediengeräten verschwinden die Daten in NEXT nicht mehr.

## 0.0.24.065 – Lichtregler und TV-Fernbedienung

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **TV-Fernbedienung:** Pfeiltasten, OK, Zurück und Startseite direkt im Mediendialog. NEXT erkennt die passende Fernbedienung selbst.

### 👁️ Oberfläche

- **Licht:** Helligkeit und Farbtemperatur stellst du direkt in der Kachel per Schieberegler ein.

### 🔧 Behoben

- **Lichteffekte:** Effekte und Blinken sind auch bei ausgeschaltetem Licht wählbar.

## 0.0.24.064 – Lichtdialog, Kameras und Garagentor

> 🔄 **Nach dem Update:** Home Assistant einmal neu starten.

### ✨ Neu

- **Garagentor:** Auf, Stopp und Zu, auch während das Tor fährt.

### 👁️ Oberfläche

- **Licht:** Der Lichtdialog ist kompakter aufgebaut.

### ⚙️ Technik

- **Kameras:** Schwenken, Neigen und Zoomen funktioniert unabhängig vom Hersteller, sofern die Kamera es in Home Assistant anbietet.

## 0.0.24.063 – Nacharbeit Retest 0.0.24.062

Lichteffekte mit deutschen Anzeigenamen (an HA geht weiter der Originalname), Effektbereich kompakter (alle Effekte aufklappbar, Lieblingseffekte und Blinken direkt). Kamera-Livebild: WebRTC bzw. HLS bekommen 5 bzw. 8 s, danach ohne Warten der nächste Weg; bis zum Livebild steht sofort ein Standbild. Mediathek-Button im Kameradialog nach Designvertrag. Garagentor mit Taster: Folge wie am Antrieb – zu → auf, während der Fahrt (25 s) → Stopp, nach Stopp aus dem Öffnen → zu, nach Stopp aus dem Schließen → auf; statt 60-s-Sperre nur 1,5 s Entprellung. Bridge 0.0.20.039, DB50 unverändert. Nur LOCAL/synthetisch geprüft; Live-Abnahme offen.

## 0.0.24.062 – Lichteffekte und schnelle Kameras

Licht: Geräteeffekte aus HA (z. B. Fading, Lauflicht, Regenbogen – je nach Leuchte), Blinken kurz/lang über das native HA-Flash und eigene Lieblingseffekte je Leuchte (nur im Browser gespeichert). Bridge 0.0.20.038 führt Effekt und Blinken als light.turn_on aus; der frühere Import des Add-on-Pakets core in der Bridge, an dem Effekte scheiterten, entfällt. Kameras nach Vorbild Advanced Camera Card: Übersicht mit nativen HA-Standbildern alle 2 s, Ansicht startet sofort live (WebRTC, sonst HLS, sonst MJPEG); der langsame Base64-/Ticketpfad über die Bridge wird nicht mehr genutzt. DB50 unverändert. Nur LOCAL/synthetisch geprüft; Live-Abnahme offen.

Garagentor schlank wie HA (Sven 21.12.2026): Die Bridge prüft nur noch HA-Recht, die Zuordnung des Auslösers und den aktuellen HA-Zustand des Torkontakts (Richtung). Geräte-/Zeitstempelvergleich und Statusbedingungen entfallen; die Doppelklick-Sperre gibt nach Zustandswechsel oder 60 s frei. Rückfrage bleibt per Schnellwahl-Einstellung.

Etagen-Taste auf allen Seiten mit Etagenbezug (Licht, Heizung, Medien, Beschattung, Fenster & Türen) einheitlich in eigener Zeile rechtsbündig unter den Kennzahlen, auch in der kompakten Kopfzeile.

## 0.0.24.061 – Schnellwahl schaltet wieder

Alle Schnellwahl-Tasten mit direktem Schalten (Licht, Schalter, Steckdose, Helfer) brachen im Browser beim Katalogschritt mit „Illegal invocation“ ab und meldeten „unknown“: Der Schnellschalter rief die Browser-Timer als Methode eines eigenen Objekts auf. Timer werden jetzt ungebunden aufgerufen. Neuer Regressionstest mit browserstrengen Timern; Browsertest INT161 an E1 angepasst. Bridge 0.0.20.037 und DB50 unverändert. Nur LOCAL/synthetisch geprüft; Live-Abnahme offen.

## 0.0.24.060 – Nacharbeit Retest 0.0.24.059

Etagensortierung rechtsbündig im Seitenkopf; Abschlusshinweis „HA-Aufruf abgeschlossen …“ im Gerätedialog entfällt (nur Browser-Protokoll); Schnellwahl-Fehlerhinweis nennt bei „unknown“ Schritt und Kurztext, vollständiger Fehler im Browser-Protokoll. Bridge 0.0.20.037 und DB50 unverändert. Nur LOCAL/synthetisch geprüft; Live-Abnahme offen.

## 0.0.24.059 – Korrekturlauf nach Live-Test 0.0.24.058

Zuhause ohne periodisches Neuaufbauen des Personenblocks; Schnellwahl verwirft Klicks bei Neuzeichnen nicht mehr und meldet Fehler sichtbar; Testansicht Classic/Plus/Premium bleibt nach Reload; Etagensortierung im Seitenkopf; Gerätedialoge ohne native-Bestätigung-Formular; Licht-Schnellfarben und Lieblingsfarben; Premium-Goldrahmen und farbige Kachelsymbole; Alle Räume ohne Unterseiten-Leiste und mit mehr Abstand; Fußleiste entfernt, NEXT Administration unter Haus / Mehr; Heizungsrahmen nur nach Hauptthermostat. Bridge 0.0.20.037 und DB50 unverändert. Nur LOCAL/synthetisch geprüft; Live-Abnahme offen.

## 0.0.24.058 – Paralleles Schalten und zentraler Designvertrag

Schnellwahlen ohne Rückfrage (Licht, Schalter, Steckdose, Helfer) schalten parallel mit eigenem Ticket je Gerät und zeigen sofort „schaltet …“. Heizprogramme werden per Klick ohne feste Rückfrage ausgelöst. Zentraler Design- und Farbvertrag für die festen Welten, einheitliche Kachelschrift, Heizung mit Thermostaten neben den Heizprogrammen. Bridge 0.0.20.037 und DB50 unverändert. Nur LOCAL geprüft; Live-Abnahme offen.

## 0.0.24.057 – Korrekturlauf: Live ohne F5, Schaltpfad ohne Bremsen

Nummer .056 ausgelassen: unter dieser Nummer war ein verworfener ChatGPT-Stand installiert. Live-Sitzungen bleiben bei Hinweisen, Kalender, Zigbee und entfernten Entitäten bestehen, Live gilt für alle Designwelten, unbegrenztes Wiederverbinden, Messpunkte api/live-metrics und window.nextLiveMetrics(). Schaltpfad: kein Host-Lock während der Projektion, kurzes Warten statt sofortigem 503, Aktionskatalog-Cache, eine Generationsprüfung je Klick, Ticket-Revision ohne flüchtige Werte, Live-Anzeige nach dem Schalten ohne Sitzungsabbruch. Bridge 0.0.20.037 (HA-Neustart nach Update), DB50 unverändert. Nur LOCAL geprüft; Live-Abnahme offen.

## 0.0.24.054 – INT205 Kamera und Rückkehr aus Vollbild

Nach dem Ausblenden im Vollbild gilt wieder die Qualität des Einzelbetrachters. Ein erneuter Livestart erfordert einen Klick. Die Öffnungssperre bleibt erhalten. Enthält die Änderungen INT193 bis INT204. Bridge 0.0.20.036 und DB50 unverändert. Reale Geräteprüfung offen.

## 0.0.24.053 – INT192 Kamera-Vollbild

Der Kameraviewer verwaltet die Vollbildtaste auch beim Starten und Beenden eines Streams. Private VM-Gegenprobe. Bridge 0.0.20.036 und DB50.

## 0.0.24.052 – INT171 (Popup-Reaktionszeit)

Sofortiger Dialog-Grundaufbau, parallele Leseabfragen, Ja erst nach nativer Prüfung. Bridge und DB50 unverändert. Reale Zeitmessung offen.

INT191 Entwicklungsquelle auf diesem Versionsstand. Fachvalidierung, technische Darstellung, Resident-Ereignisse und Kalender-HTTP modularisiert. Bridge, DB50 und Designreferenzen unverändert. Keine Installationsfreigabe.

## 0.0.24.051 – INT170 (Schnellwahlbestätigung)

Der Dialog passt sich der Frage an. Nein und Ja stehen in getrennten Spalten mit gleich großen Tasten. Keine Änderung an Schaltpfaden, Bridge, DB oder Etagenfolge.

## 0.0.24.050 – INT169 (Etagen)

Etagen ↑/↓ sortiert die Ansicht in Räume, Licht, Heizung, Beschattung, Fenster und Türen sowie Medien. Die Richtung gilt bis zum Neuladen. Außenbereich und weitere Räume bleiben unten. INT168 mit Ja/Nein ist enthalten. Bridge 0.0.20.036 und DB50 bleiben unverändert.

## 0.0.24.049 – INT168 (Schnellwahlen)

Bei aktivierter Rückfrage erscheint eine Frage mit Nein und Ja. Nein erhält den Fokus. Ja bestätigt die ausgewählte Aktion einmalig. Die Einstellung pro Taste, die Prüfung des Ziels und die Bridge 0.0.20.036 bleiben unverändert.

## 0.0.24.048 – INT167 (Garagentor)

Bei normaler Diagnose bestimmt der Torkontakt die Richtung auch bei bereits gesetztem Zielwert. Ein manueller Auftrag je Kontaktwechsel im laufenden Bridge-Betrieb. Keine automatische Wiederholung. Schnellwahl ohne allgemeinen Ladebutton oder Kalenderhinweis. NEXT-Bridge 0.0.20.036 benötigt nach dem Update einen manuellen HA-Neustart. DB50 bleibt erhalten.

## 0.0.24.047 – INT166 (Schnellwahl-Rückmeldung und freie Bestätigung)

INT165 VM-Nutzerbefund: Zustand erst nach F5; Checkbox ungünstig platziert und nicht bei jeder Belegung umschaltbar. Gezielter, begrenzter Ereignis-/Lese-Rückmeldeweg nach nativer Ausführung; jüngste bestätigte Beobachtung aktualisiert bestehende Schnellwahl ohne Reload. Freie boolesche Abfrage je Belegung einschließlich Garage, Seite und Gerätedialog. Garagenstandard bei fehlender Präferenz weiterhin an, explizites Aus tatsächlich wirksam. Native Garage-Interlocks/ACL/Tickets unverändert.

## 0.0.24.046 – INT165 (Schnellwahl: native Ausführung und Bestätigung)

INT164 VM-FAIL: alle Schnellwahlen reagierten nicht. Klickzulassung von Anzeigebeobachtung getrennt, Zielbindung exakt frisch bestätigt, Richtung aus nativem Einzelziel mit Einmal-Ticket. Garage immer mit expliziter Öffnen-/Schließen-Bestätigung, binäre Routine direkt oder optional pro Belegung bestätigen. Kompatible historische Toggle-/Garagenbelegungen behalten Identität. Redaktionelle Test-VM-Kennzeichnungen nicht mehr in der Oberfläche. Bridge .035, DB50 und ACL unverändert. Lokale Prüfung; private Gegenprobe, keine Ablösefreigabe.

## 0.0.24.045 – INT164 (Thermostat-Auswahlformular)

Native Einzelthermostat-Auswahl „Betriebsmodus“ / „Heizprofil“ im bestehenden Popup: aktueller Modus aus dem autorisierten Zielzustand, aktuelles Profil separat aus genau zugeordneter nativer Profilbeobachtung; unbekannter Wert bleibt unbekannt. Tatsächlich zugelassene Werte, aktuelle Auswahl markiert, Übernehmen erst bei gültiger abweichender Auswahl. Kompakte DE/EN-Beschriftung, thematisch passender Auswahl- und Übernehmen-Button, gestapelt auf engem Bildschirm; Zustands-/Fehlerhinweise und expliziter nativer Schaltweg bleiben erhalten. Keine Änderung an globaler Heizprogramm-Bestätigung, Sollwert-/Medien-/Garagensteuerung, ACL, Bridge 0.0.20.035 oder DB50. INT163 kumulativ enthalten; lokale Kausal- und Formularregression bestanden, visuelle/reale VM-Abnahme offen.

## 0.0.24.044 – INT163 (Schnellwahl-Zustand und Einzelgerätedialog)

VM-Rückmeldung INT162: Klick auf eine Schnellwahl setzte auch andere Zustände auf „Unbekannt“; Einzelwahl Fernseher zeigte zusätzlich den Receiver. Identische erneut bestätigte Schnellwahl-Ansichten behalten den gültigen Beobachtungscache, einschließlich Garagen-Statusalias. Schließen eines Dialogs verwirft den Cache nicht. Bei geänderter Bindung/Katalog, Rechteverlust oder abgelaufenen Beobachtungen keine ungeprüfte Zustands- oder Aktionserfindung. Einzelgeräte-Schnellwahlen und ausdrücklich ausgewählte Medienkarten bleiben auf genau das Ziel beschränkt, auch bei Live-Aktualisierung; Raumgruppen behalten ihre Auswahl. Keine Änderung an Dispatch, ACL, Garage-Bestätigung, Bridge 0.0.20.035, DB50, Wetter oder Kamera. Lokale Kausaltests grün; private Gegenprobe separat autorisiert, neue Browser-/Docker-/Gesamtregression offen.

## 0.0.24.043 – INT162 (Regressions- und Auslieferungskorrektur)

Projekt-Dokumentation wieder lesbar: feste 64-KiB-Grenze ausschließlich für die fünf bestehenden source-owned Dokumente, begrenzter Dateiabruf und identischer UTF-8-Bytecheck im Browser; ACL, Routen und Textdarstellung unverändert. Aktuelle Menüinventur-Version und vollständige Changelog-Auslieferung synchronisiert, historische Einträge unverändert erhalten. Keine Änderung an Schnellwahl-Dispatcher, Wetter, Kamera, Medien, Bridge 0.0.20.035 oder DB50. Reale VM-Abnahme und Docker-Build offen.

## 0.0.24.042 – INT161 (Schnellwahl-Klickpfad)

Direkte binäre Licht-Schnellwahl ohne eindeutigen aktuellen Zustand öffnet keinen Ersatzdialog; keine Ausführung. Reale Chromium-Klickpfade mit synthetischer HA-WS-Schnittstelle für Helfer, Schalter, Steckdose und Licht. Native ACL, Tickets, Garagenbestätigung, DB50 und Bridge 0.0.20.035 unverändert. Arbeitsliste NEXT_QUICKLINKS_001 aktualisiert; reale VM-Abnahme offen.

## 0.0.24.041 – INT160 (Schnellwahl und Popup-Korrekturen)

Kumulative Korrektur aus INT159 und den drei INT160-Arbeitsdeltas. Explizit gewählter binärer Hilfsschalter/Schalter/Steckdose: direkte native Bedienung mit frischem bestätigtem Zustand, exakter Bindung, ACL und Einmal-Ticket; Garagen-Sicherheitsbestätigung bleibt. Keine automatische Aktion beim Öffnen, kein erneuter Versand. Geräteauswahl aktualisiert bei gleicher Dialogtopologie ausschließlich Detailbereich und Auswahlstatus; der Rahmen, Scrollcontainer und das native Formular bleiben erhalten. Helfer-Gegenaktion wird anhand gemeldeter Zustände aktualisiert, bei Pending/Unbekannt kein aktiver Port. Schnellwahl-Konfiguration: tatsächliche gespeicherte Zuordnung, Titel, Funktion, Ziel und explizite Bearbeitung; belegte Plätze nacheinander prüfbar, Tausch explizit oder per Ziehen. Bridge 0.0.20.035, DB50, Wetter, Kamera, Medien und Designassets unverändert. Kein Live/Beta/Publish; reale Medien- und VM-Abnahme offen. Siehe INT160_BERICHT.md.

## 0.0.24.040 – INT159 (private VM-Gegenprobe)

Hilfsschalter: kontextbezogene Gegenaktion mit geschützter Bestätigung; Live-Status ohne Austausch der Auswahlzeilen. Bridge .035, DB50 unverändert. Bedingte private Testausnahme nach gezielten lokalen Nachweisen; vollständige Popup-VM-Prüfung offen.

## 0.0.24.039 – INT158 (private VM-Gegenprobe)

Kumulatives INT158-Delta und historische DB50-Testfixture-Korrekturen. Bridge 0.0.20.035, DB50 unverändert. Einmalige private Testausnahme; keine reguläre D5-/Live-/Beta-/Publish-Freigabe.

## 0.0.24.038 – INT157 (kumulative VM-Restkorrektur, private Gegenprobe)

Verifizierter INT156-SOURCE plus kumulative Restkorrektur M01/S01/K01/W01. Medienpopup mit stabiler Geometrie, frischem nativen Katalog für Power/Lautstärkeschritte und validierter Direktbedienung; Schnellwahl-Binding und Routinepfad korrigiert, gespeicherte Belegungen unverändert; Kamera-Initialisierung nach Layout, isolierte Bildfehler; Wetterbericht-Port in Wetterquellenkarte. Bridge 0.0.20.035 / DB50 unverändert. INT156 Nutzerprüfung 53 PASS/18 FAIL; keine Gesamtfreigabe. Einmalige rückfallgesicherte private Ausnahme für INT157, keine reguläre D5-/Live-/Beta-/Publish-Freigabe. Reale Medien-/Schnellwahl-/Kameraprüfung, vollständige Browsernavigation, Docker, Migrationen und Gesamtregression offen. Siehe INT157_PRIVATE_VM_GEGENPROBE.md.

## 0.0.24.037 – INT156 (kumulative Gestaltung und Direktbedienung, private VM-Gegenprobe)

Verifizierter INT155-SOURCE plus kumulatives Arbeitsdelta 08. Raumheader mit größerer Uhr und Bildfooter; kompakte Fachheader und Mediathekport, Wetterkacheln und Detail-/Berichtspopup, Medienfernbedienung sowie genehmigte Direktbedienung mit bestätigten Zuständen. Keine Erweiterung des Resident-Metadatenvertrags; Wiedergabe/Pause im Raumdialog WAIT. Bridge 0.0.20.035 und DB50 unverändert. Einmalige rückfallgesicherte private Ausnahme, keine reguläre D5-/Live-/Beta-/Publish-Freigabe. Docker, volle Browsernavigation, Migrationen, visuelle Gesamtparität und reale HA-/VM-Prüfungen offen. Siehe INT156_PRIVATE_VM_GEGENPROBE.md und Delta08-Nachweise.

## 0.0.24.036 – INT155 (K6–K9, einmalige private VM-Gegenprobe)

Kumulativer verifizierter INT154-INTEGRATION-Stand: kompakte Wettervorhersage, verschlankte Fachseitenheader, integrierte Mediathek-Toolbar und sitzungsgebundene ereignisorientierte SQL-Delta-Aktualisierung für wesentliche schaltbare Geräte, Raum-/Hauskennzahlen und Dialoge. Bestehende ACL-/Ticket-/Sicherheitsgrenzen und Rücklesefallbacks bleiben erhalten; keine künstliche Zustandsbestätigung. Bridge 0.0.20.035, DB50, RTSP und signierte Designpakete unverändert. Reale Latenz, Datenlast, Spezialaktionen, externe Designwelten, vollständige Regression, Browsernavigation und Docker/OCI offen. Ausschließlich neu erteilte private Ausnahme, keine reguläre D5-/Live-/Beta-/Publish-Freigabe. Siehe INT155_PRIVATE_VM_GEGENPROBE.md und Integrationsnachweise.

## 0.0.24.035 – INT154 (K1–K5, einmalige private VM-Gegenprobe)

Gebündelter Korrekturstand auf geschütztem INT153: Header-Altlast entfernt, Wettervorhersage verdichtet, kompakte Fachseitenkennzahlen einschließlich Beschattung, Medien-Lautstärke bei target_changed mit neuem autorisierten Katalog und ausschließlich erneuter bewusster Aktion. Gemeinsame Materialrollen, deckende Dialoge, responsive Geometrie und Touchflächen in den beiden eingebauten Welten korrigiert. Keine Änderung an Bridge 0.0.20.035, DB50, RTSP, PTZ, ACL oder signierten Designpaketen. INT153 Nutzer-PASS im Umfang seiner privaten Gegenprobe bleibt geschützt. Reale Lautstärke, vollständige visuelle Produktabnahme, individuelle Designwelten, vollständige Regression und Docker/OCI offen. Keine reguläre D5-/Live-/Beta-/Publish-Freigabe. Siehe INT154_PRIVATE_VM_GEGENPROBE.md und kumulative K1–K5-Nachweise.

## 0.0.24.034 – INT153 (Kamera-Einstellungsdialog, SOURCE ONLY / BLOCKED)

Echte lokale Zuordnungsänderungen aktivieren die Speicheraktion; Rückänderungen deaktivieren sie. Ausdrückliche Bestätigung an Revision/Generation und aktuellen Entwurf gebunden, keine permanente Checkbox. Lösch- und Auto-Migrationswarnung, separate RTSP-/Liveprofil-Eingaben, Verwerfungsabfrage und bestätigter Erfolg mit frischem Leseabruf. Bisher mögliche ausdrückliche Neuat­testierung unveränderter Zuordnungen bei HA-Identitätswechsel bleibt als getrennte Diagnoseaktion erhalten. Kein automatischer Schreib-Retry; bestehende Server-/Bridge-/ACL-/Vorschauverträge unverändert. Bridge 0.0.20.035 / DB50 unverändert; keine RTSP-Medien-, PTZ-, Aufnahme- oder Performanceänderung. INT152 Türklingel-Gegenprobe Nutzer-Teil-PASS, INT153 noch keine reale VM-Abnahme. Kein reguläres D5 / LIVE / BETA / PUBLISH. Siehe INT153_BERICHT.md.

## 0.0.24.033 – INT152 (Begrenzte RTSP-PLAY-Kompatibilität, SOURCE ONLY / BLOCKED)

Bridge 0.0.20.035: Nutzerbefund INT151 LOW/HIGH VM FAIL mit `play_early_media`. Frühdaten ausschließlich während gültigem ausstehendem PLAY auf exakt ausgehandelten Kanälen verwerfen (maximal 256 Frames / 1 MiB / 5 Sekunden pro Anfrage). Keine Weiterleitung oder Speicherung vor passender 200-Antwort; falsche Kanäle, fehlendes PLAY, Überlauf, verspätete Antwort, CSeq-Fehler, Redirect und Rechteverlust bleiben gesperrt. Kein Timer verlängert. Auth-Challenge und Ablehnung unverändert weitergereicht. Keine Änderung an Profilen, DB50, PTZ, Design oder Medienarchitektur; keine Performancearbeit. Reale Dekodierung/Keyframe und VM offen. Keine neue VM-/Releasefreigabe. Siehe INT152_BERICHT.md.

## 0.0.24.032 – INT151 (Bildquellenauswahl und PLAY-Diagnose, SOURCE ONLY / BLOCKED)

Bridge 0.0.20.034: feste differenzierte RTSP-PLAY-Fehlercodes, Ablehnung der Sitzung, Filterablehnung, vorzeitige Medien und fehlende Bestätigung getrennt; spätere TEARDOWN-Quittung löscht PLAY-Fehler nicht. Keine Änderung der zugelassenen Medien-/Netz-/Steuerpfade. Native Bildquellen verständlich nach Integration gruppiert; technische Details und zusätzliche Profile einklappbar; Auswahl, Rechteprüfung, Einzelstandbildprüfung und Speicherung unverändert. INT150 Nutzerbefund Türklingel LOW/HIGH VM FAIL; Ursache nicht nachgewiesen. INT141 Vergleich und Originalquellen belegen keinen vollständigen früheren Einzelnachweis. Keine Performanceoptimierung. DB50 und Aufnahmegrenzen unverändert. Keine neue VM-/Releasefreigabe. Siehe INT151_BERICHT.md.

## 0.0.24.031 – INT150 (RTSP-TCP-Kompatibilität und Profilprüfung, SOURCE ONLY / BLOCKED)

Bridge 0.0.20.033: TCP-Transportmetadaten nur für den bereits verbundenen exakten Quell-/Zielendpunkt, keine neue Verbindung und kein UDP/Fremdziel; eindeutig getrennte SETUP-Fehler. LOW/HIGH werden nach nachgewiesener Freigabe des vorherigen Vorschauworkers getrennt geprüft; bei Teilfehler kein Vorschauticket und keine Speicherung, erfolgreiche Bilder sichtbar. Keine Performanceoptimierung, DB50 und ACL unverändert. INT149 Close/Drain und INT148 PTZ bleiben erhalten. Reale Türklingel, Engine-/VM-Prüfung und Gesamtgates offen. Siehe INT150_BERICHT.md.

## 0.0.24.030 – INT149 (Einzelviewer-Close/Drain, SOURCE ONLY / BLOCKED)

Eng freigegebene Bridge-Korrektur 0.0.20.032: exakter Einzelviewer-Close invalidiert das Ticket synchron und quittiert erst nach Ende des zugeordneten Abrufs und eigener DirectViewer-Cleanup-Task. Doppelte eigene Close-Anfragen teilen denselben Drain; fremde Tickets/Sitzungen bleiben unverändert. Bestehende 24s Grenze, Shield gegen Abbruch des Wartenden, kein Polling/Retry, kein Stop gemeinsamer nativer HA-Streams. Timeout bleibt bis zur erfolgreichen Freigabe gesperrt; Fehler beim Abbau bleibt fail-closed bis Runtime-Neuladen. Keine Rechte-/Profil-/DB50-/PTZ-/Aufnahmeänderung. INT148 UI und Übersicht unverändert. Bridge-Versionsabgleich Kalender synchronisiert (keine Kalenderfachänderung). Reale VM-Gesamtsperre, Türklingel, Latenz, Docker, vollständige Regression und VM-Abnahme offen. Keine neue private Ausnahme, keine D5-/Live-/Beta-/Publish-Freigabe. Siehe INT149_BERICHT.md.

## 0.0.24.029 – INT148 (PTZ-Richtungscontroller und Übersicht-Lifecycle, SOURCE ONLY / BLOCKED)

Freigegebener PTZ-Richtungscontroller mit explizit sichtbaren 44px Tasten, SVG-Richtungssymbolen, dekorativer Mitte und Zahnrad für technische Details. Keine Änderung der nativen Aktionen, Autorisierung oder Zeitgrenzen. Low-Übersicht: neue Opens warten auch bei Sichtbarkeitswechsel auf bestätigte Slot-Freigabe; ungültige Bestätigung stoppt weitere Opens. Leere abgearbeitete Workspaces werden freigegeben, verspätete Workspace-Antworten und wiederholtes Stoppen teilen dieselbe End-Anfrage. Gemeinsame Sitzungssperre am Workspace-Start getrennt von Einzelstreamfehlern angezeigt. Reproduzierter Restbefund: Bridge-Einzelviewer quittiert Close vor Abschluss des direkten Worker-Abbaus; nachfolgendes Begin kann camera_busy liefern. Bridge-Änderung nicht freigegeben, daher nicht umgesetzt. Keine automatische Wiederholung, keine Rechteausweitung, keine Änderung an Bridge 0.0.20.031, DB50 oder Aufnahmegrenzen. Reale Ursache der VM-Gesamtsperre und Türklingel noch offen. Keine VM-/D5-/Live-/Beta-/Publish-Freigabe.

## 0.0.24.028 – INT147 (Kamera-Fehlerfreigabe, PTZ-Geometrie und lokale Diagnose, SOURCE ONLY / BLOCKED)

Fehlgeschlagene initiale Low-Open-Abrufe geben ihren Übersichts-Slot über den vorhandenen Cancel-Port bestätigt frei, bevor der nächste Open beginnt; bei unbestätigter Freigabe keine weiteren Starts bis zur bewussten Aktualisierung. Kein zusätzlicher Abruf für erfolgreiche Opens, kein Retry und kein Profilersatz. PTZ-Richtungstasten am Einzelvideo rechts bzw. bei geringer Breite darunter, 44 px, Quellenprüfung bei Bedarf; Einmalticket, Autorisierung, Live-Gate und 1000 ms nach Abschluss bleiben unverändert. Lokale, nicht persistierte Diagnose für Standbild, Open, Wiedergabesignal, ersten dargestellten Frame (falls verfügbar), Fehlerphase und PTZ-Ticket/Quittung; keine physische Bewegungsbestätigung, keine Rohfehler oder Zugangsdaten. Bridge 0.0.20.031, DB50, Designassets und Aufnahmegrenzen unverändert. Türklingel-Ursache und reale Latenz nicht bestätigt. Kein D5-/VM-/Live-/Beta-/Publish-PASS, keine neue private Ausnahme. Nachweise siehe INT147_BERICHT.md.

## 0.0.24.027 – INT146 (Low-Scope-Warteschlange und Live-PTZ, SOURCE ONLY / BLOCKED)

VM-Restbefund INT145: drei Kameras laden, danach gemeinsamer Reset; PTZ ohne Livebild und träge Wiedergabe. Lokal nachgewiesene Konkurrenz: dritter gleichzeitiger Scope-Abruf erhält bei zwei belegten Read-Slots sofort 503. Begrenzte Kamera-Scope-Admission maximal fünf aktive/wartende Anfragen (drei Video- plus zwei vorhandene Bildleser), höchstens zwei gleichzeitig laufende Projektionen wie bisher, maximal zwei Sekunden Wartezeit, erneute Token-/Readiness-Prüfung nach dem Warten und vor Antwort. Keine Berechtigungs-Caches, kein Retry und keine Veränderung der Bridge-Fences. In den eingebauten NEXT-Welten entfällt der separate native PTZ-Reiter; vorhandene PTZ-Komponente erst am tatsächlich spielenden geöffneten Einzelvideo, auch im Viewer-Vollbild-Bedienbereich. Bei Buffering/Stop/Wechsel keine neue Bewegungsaktion, veraltete Antworten und Listener bereinigen; explizite native Quellenwahl und alle vorhandenen Ticket-/ACL-Grenzen unverändert. Keine PTZ-Abfrage im Standbild oder auf Übersichtskacheln. Archivierte reine Fähigkeitsanzeige anderer Designkontexte bleibt. Bridge 0.0.20.031, DB50, go2rtc und Designassets unverändert. Kein Schreibport für Schnappschuss/Aufnahme, keine neue Recorder-Autorität, integrierte Wiedergabe BLOCKED. Reale Latenz, 1/2/3 Streams, PTZ, vollständige Regression, Docker, Browsernavigation, visuelle Gesamtparität und VM offen. Keine neue private Ausnahme oder Releasefreigabe.

## 0.0.24.026 – INT145 (Low-Übersicht und native Kamerasteuerung, SOURCE ONLY / BLOCKED)

Freigegebenes eng begrenztes Delta gemäß INT144_LOW_PTZ_VERTRAGSVORSCHLAG.md: bis zu drei sichtbare, autorisierte, ausdrücklich gespeicherte Low-Profile im exklusiven Übersichts-Workspace, kein High-Ersatz, Still-Fallback nur gemäß Präferenz. Sichtbarkeits-/Session-/Quell-/Detail-/Recording-Fences und bestehende Ressourcenlimits, keine automatische Wiederverbindung. Gemeinsame native PTZ-Rollen pan_left, pan_right, tilt_up, tilt_down über ActionGateway und Einmalticket, ausschließlich nachgewiesene Tapo Control 7.3.13 auf HA Core 2026.12.2, exakte Registry-/Objekt-/Geräte-/READ-/CONTROL-Prüfung. Bei nicht eindeutig gebundener nativer Quelle explizite sitzungsgebundene Auswahl. Kein generisches button.press, kein Repeat, kein Zoom/Preset, keine neue Netzfreigabe. Unklarer Dispatch sperrt das betroffene Gerät bis zur Bridge-Neuinitialisierung; HA-Quittung ist keine Bewegungsbestätigung. Steuerung am Livebild und im Kamerasteuerungsreiter, nicht im Konfigurationseditor. Bridge 0.0.20.031 mit notwendigem manuellem HA-Core-Neustart nach Update; DB50 und INT141-Medienengine unverändert. Kein neuer externer Abhängigkeitseintrag. Integrierte Aufzeichnungen bleiben BLOCKED. Keine VM-/D5-/Live-/Beta-/Publish-Freigabe. Lokale und isolierte Browserprüfungen siehe INT145_BERICHT.md; reale HA-/Last-/VM-Nachweise fehlen.

## 0.0.24.025 – INT144 (Kameraanzeige, SOURCE ONLY / BLOCKED)

Kameraübersicht und Aufzeichnungsreiter der eingebauten NEXT-Welten verwenden denselben festen HA-Mediathek-Tab-Handoff wie der Editor. Vertrauenswürdiger Klick, native Same-Origin-HA-Navigation, opener getrennt. Button und Beschriftung zentriert; doppelte Identität vor Livebild entfernt, Reiter mittig umbrechbar, Bildfläche auf verfügbare Breite und 48 vh begrenzt; Vollbild und semantische Ports unverändert. Kein Eingriff in Live-Engine, ACL, Bridge 0.0.20.030, DB50, externe Designpakete oder Medienautorität. Automatische parallele Low-Übersicht und native PTZ-Aktionen sind neue, gesondert zu genehmigende Vertragsdeltas, nicht implementiert; integrierte Aufzeichnungen bleiben offen. Keine neue VM-/Releasefreigabe.

## 0.0.24.024 – INT143 (Kamera-Bestandsanzeige und native Mediathek, SOURCE ONLY / BLOCKED)

Gespeicherte LOW-/HIGH-RTSP-Endpunktmetadaten werden im Bildquellenreiter einmalig aus der bestehenden nativen Operator-Leseschnittstelle geladen und unmittelbar oberhalb der jeweiligen Eingabe angezeigt. Anzahl gespeicherter Profile auch in der geschlossenen Überschrift; unbekannt, unzugeordnet, Identitätswechsel und Lesefehler getrennt. Keine Rückgabe oder Speicherung der Zugangsdaten im Browser; Eingaben bleiben beim reinen Lesen und bei Tabwechsel erhalten. Geänderte/veraltete Sitzungen und Vorschautickets bleiben nach bisherigem Vertrag gesperrt. Die HA-Mediathek des Editors öffnet aus dem vertrauenswürdigen Klick einen separaten Tab, ausschließlich festes same-origin-Ziel; Modulpfad aus /assets/config.js korrigiert, Modul vorab geladen, opener entfernt. Bestehende Resident-Mediathek-Aktion unverändert. „Aufzeichnungsquellen suchen“ prüft Metadaten, kein Medienzugriff. Integrierte Aufnahmezuordnung/Wiedergabe weiterhin BLOCKED; keine neue Providerfreigabe. Bridge 0.0.20.030, DB50, Kameraengine, ACL und Fachmodule unverändert. Kein neuer VM-/D5-/Live-/Beta-/Publish-PASS.

## 0.0.24.023 – INT142 (Kameraeditor und native Medienermittlung, SOURCE ONLY / BLOCKED)

Vier unabhängige, initial geschlossene Bildquellenbereiche, RTSP als empfohlen markiert; Entwurfsdaten bleiben bei Einklappen und Reiterwechsel im selben gültigen Dialog erhalten. Laufende direkte Prüfungen beim Schließen des zugehörigen Bereichs abbrechen, Vorschauticket bei Schließen des RTSP-Bereichs verwerfen. Medienreiter nutzt die bereits registrierte native Metadaten-Diagnose für unveränderte gespeicherte aktive Kameras; keine neue Providerfreischaltung. Gespeicherte Präferenzzustände bleiben lesbar, nicht funktionsfähige Zuordnungsaktionen entfallen aus der Oberfläche. Fester HA-Mediathek-Zugang über vorhandenes same-origin-Handoff. Integrierte NEXT-Medienzuordnung und -Wiedergabe bleiben bis zu unabhängig belegter produktiver Autorität und Transport BLOCKED. Bridge 0.0.20.030, DB50, direkter Medienclient und bestehende ACL unverändert. Keine neue private VM-Ausnahme oder Releasefreigabe.

## 0.0.24.022 – INT141 (Nativer go2rtc-Medienclient, SOURCE ONLY / BLOCKED)

Direkte RTSP-Vorschau und Viewer verwenden einen kurzlebigen, exakt versionsgebundenen go2rtc-Worker aus HA Core statt eigener RTSP-Authentifizierung. Lokale WebSocket-Zielbindung auf eine autorisierte Kamera, lesende RTSP- und TCP-Videogrenze, keine Redirects, keine neue Frigate-Pflicht, kein freier Proxy. Konfiguration nur im versiegelten anonymen Dateideskriptor; keine Zugangsdaten in Prozessargumenten. Native HA-Streamdekodierung und bestehende Profile/ACL/Store unverändert; Alt-Probe für ältere direkte Save-Aufrufe ohne Vorschauticket weiterhin vorhanden. INT139 Tabwechsel-Teil-PASS geschützt. Native go2rtc-Binärdatei hier nicht ausführbar/verfügbar: reale Engine-Integration, Browser, Docker, Kamera und VM nicht nachgewiesen. Keine neue VM-/Releasefreigabe. Bridge 0.0.20.030, DB50 unverändert.

## 0.0.24.021 – INT140 (RTSP-Anmeldekompatibilität, SOURCE ONLY)

INT139 Nutzer-Teil-PASS: Browser-Tabwechsel ohne Neuladen. Reale LOW-/HIGH-Anmeldefehler bleiben bis zur Gegenprobe offen. Der begrenzte RTSP-Relay verarbeitet Basic/Digest-Challenges (auch mehrere Angebote), nutzt implizites MD5 ohne zusätzlichen algorithm-Parameter, erhält SHA-256/qop=auth und begrenzt stale-Erneuerung. Keine schwächere Wiederholung nach Ablehnung; unvereinbare Challenges getrennt von RTSP 401 anzeigen. Bridge 0.0.20.029, DB50 unverändert. Kein Eingriff in Netzwerkziele, ACL, Store, Layout oder andere Provider.

## 0.0.24.020 – INT139 (Kamerakonfiguration bei Browser-Tabwechsel erhalten, SOURCE ONLY)

VM-Rückmeldung INT138: geladene Kameraliste fällt bei Tabwechsel auf „Kamerakonfiguration laden“ zurück. Geladene Liste und Editor bleiben im selben Workspace erhalten, auch ohne offenen Dialog; der Entwurf wird an die beim Laden belegte native Verbindung und Benutzeridentität gebunden. Beim Hintergrundwechsel keine neue Eltern-HA-Abfrage, laufende Medienprüfungen und Vorschau-Nachweise abbrechen, bei Rückkehr erneute Generations- und Sitzungsprüfung mit einem begrenzten Wiederholungsversuch bei temporärem Kontextfehler. Bei bestätigtem Sitzungs-/Workspace-Wechsel oder endgültig nicht bestätigbarer Sitzung vollständige Bereinigung; kein automatischer Schreib-Retry, unklarer Speicherstatus bleibt ungeklärt. Nur Frontend-Korrektur, Bridge 0.0.20.028 und DB50 unverändert. Kein neuer VM-/Release-PASS, realer Bildabruf weiterhin offen.

## 0.0.24.019 – INT138 (RTSP-Entwurf bei Tabwechsel erhalten, SOURCE ONLY)

VM-Rückmeldung INT137: vollständige RTSP-Adressen lesbar und kopierbar statt Passwortmaskierung. Browser- und Dialogreiterwechsel erhalten den lokalen Entwurf im selben offenen Kameradialog; keine Persistenz ungespeicherter Zugangsdaten, keine Hintergrundstreams. Laufende Prüfungen werden abgebrochen, nach Browser-Rückkehr wird die native Workspace-Sitzung erneut geprüft. Bei echtem Abbruch, Schließen, Identitäts-/Sitzungswechsel oder Routewechsel weiterhin Bereinigung. Bereits dekodierte Testbilder bleiben beim Wechsel interner Dialogreiter bis zur ursprünglichen Gültigkeitsgrenze; beim Browser-Hintergrundwechsel wird der Bildnachweis entwertet. Neue feste Low-/High-Fehlerstufen für RTSP und Bilddekodierung, keine Rohfehler oder Zugangsdaten in der Oberfläche. Unveränderte Endpunkt-, Rechte-, Speicher- und Ressourcenregeln. Bridge 0.0.20.028, DB50 unverändert. Reale Bildstörung unter INT137 noch nicht kausal bestätigt; keine neue VM-/Releasefreigabe.

## 0.0.24.018 – INT137 (RTSP-Adresse direkt einfügen, SOURCE ONLY)

Vollständige Low-/High-RTSP-Adressen im Bildquellenreiter statt Einzelparameter. Alternative ONVIF-Suche und native HA-Quellen aufklappbar. Tatsächlich dekodierte Teststandbilder vor Speichern; kurzlebiger serverseitiger Nachweis für exakt geprüfte Eingaben und erhaltene Rollen. Explizites Entfernen pro Rolle oder gesamt; bestehende nicht bearbeitete Rollen bleiben erhalten. Zugangsdaten maskiert, intern wie bisher im privaten verschlüsselten HA Store. Bridge 0.0.20.027, DB50 unverändert. Kein kontinuierliches Vorschauvideo im Editor, realer HA-/Kamera-/VM-Nachweis offen; keine neue VM-/Releasefreigabe.

## 0.0.24.017 – INT136 (direkte Kameraprofile, SOURCE ONLY)

Direkte IP-/ONVIF-/RTSP-Bildquellen für vorhandene HA-Kameraidentitäten. Native Admin-/READ-Prüfung, lokale Suche, explizite Low/High-Zuordnung, verschlüsselter privater HA-Speicher, eng gebundener RTSP/TCP-Relay zum bestehenden HA-Stream/MSE-Pfad. DB50 unverändert. Kein VM-Release.

## 0.0.24.016 – INT135 (automatische Versionsdiagnose, SOURCE ONLY)

Automatische go2rtc-Startversionsermittlung im vorhandenen Bildquellenreiter und in der privaten Diagnose. Nur exakt geprüfter Frigate-Zugang; keine manuelle Versionsangabe, keine Medienfreigabe. NEXT 0.0.24.016 / Bridge 0.0.20.025 / DB50.

## 0.0.24.015 – INT134 (Bildquellenreiter, SOURCE ONLY)

Bildquellenreiter mit nativer foreground Liveprofilermittlung, expliziter Low-/High-Auswahl und Bestätigung. Neue drei feste WS-Kommandos (discover/save/cancel); kein Provider zugelassen, unverified statt leerer Inventarannahme. Gemeinsame gespeicherte Rollen geschützt, doppelte Profilwahl abgewiesen. Keine neue Wiedergabe oder VM-Freigabe. NEXT 0.0.24.015 / Bridge 0.0.20.024 / DB50.

## 0.0.24.014 – INT133 (native Liveprofil-Transaktion, SOURCE ONLY)

- Native Bridge-Auswahltransaktion mit exakter Klassen-/Versionszulassung, opaken Referenzen und alten/neuen Autoritätsprüfungen. Private Diagnose für gespeicherte Serverversion und konfigurierten Auth-Modus. Kein produktiver Liveprofil-Adapter, keine neue Wiedergabeart; DB50 unverändert.

## 0.0.24.013 – INT132 (Liveprofil-Auswahltransaktion, SOURCE ONLY)

- Signierter, intern begrenzter NEXT-Prepare/Commit für DB50 mit erneuter Prüfung alter und neuer Profilbindungen, revisionsgebundenen Einmaltickets und geschlossenem Provider-Gate. Explizit leere Frigate-Mappingliste führt nicht zum Namensfallback. Native Provider-Autorität, Bedienung und neuer Wiedergabetransport weiterhin gesperrt/offen; keine neue Provideraktivierung oder VM-/Releasefreigabe. Bridge 0.0.20.022, DB50 unverändert.

## 0.0.24.012 – INT131 (Liveprofil-Persistenz, SOURCE ONLY)

- Additive DB50-Liveprofilbindung (Low/High), separates internes atomisches Speichern mit nativer und unabhängiger Provider-Attestierung, Revisions-/Generationsprüfung. Legacy-Kameraspeichern erhält Bindungen, Änderungen der Kameraidentität werden abgewiesen. Backup/Restore und Entwicklerexport berücksichtigt. Profilprojektion ohne Netzwerk; UI zeigt ausschließlich gesperrten Profilstatus. Keine produktive Providererkennung, Profilwahl, Profil-Speicherroute oder zusätzlicher Live-Transport. Bridge 0.0.20.021; keine Installations-/D5-/VM-/Releasefreigabe. Rückfall nach Migration ausschließlich über vollständigen vorherigen Snapshot, kein DB-Downgrade.

## 0.0.24.011 – INT130 (native Kamerafähigkeiten, SOURCE ONLY)

- Herstellerneutrale HA-Transportmetadaten, getrennte HLS-/WebRTC-/Keine-/Unbekanntanzeige und sichtbare nicht auswählbare Quellen; bestehender HLS-Port prüft native Fähigkeit zusätzlich zum Featurebit. Keine neue Wiedergabeart, keine Medienprovideraktivierung, DB49, Bridge 0.0.20.020. Kein VM-/D5-/Release-PASS.

## 0.0.24.010 – INT129 (vorgesehener privater GUI-Kandidat, SOURCE ONLY)

- Kumulativer B1.16–B1.18-Stand: kompakte Kameraverwaltung, getrennte Rollenstatusanzeige, interner noch nicht registrierter HA-Medienspeicheradapter. Bridge 0.0.20.019 / DB49. Exakte Bridge-Payload-Identität und Upgradepfad korrigiert. Keine Medienprovideraktivierung, keine Installations-, D5- oder Releasefreigabe.

## 0.0.24.009 – INT128 PRIVATE DIAGNOSTIC VMTEST

- B1.12 cumulative source plus explicit status-only native media diagnostic. Bridge 0.0.20.018 / DB49 unchanged schema; media review sets remain empty. No media activation or release approval.

## 0.0.24.008 – INT127 (Kamera-Bedienleiste, SOURCE ONLY)

- Kamera-Viewer: kompakte einzelne Buttonflächen und gemeinsame, bei Platzmangel umbrechbare Steuerzeile. Bestehende semantische Ports, Bild-/Videotransport, ACL, Bridge .017, DB49 und lokaler Build ohne GitHub unverändert. Recorder und PTZ bleiben getrennte offene Funktionsblöcke. Keine Installations- oder Releasefreigabe.

## 0.0.24.007 – INT126 (lokaler Build ohne GitHub)

- Gezielte Korrektur des INT125-Installationsblockers: offizielles Alpine 3.24.4 von Docker Hub statt GHCR, offizielle Alpine-Paketquellen, direkter Shell-Start und Supervisor-Docker-Init. Keine GitHub-Anmeldung, kein GitHub-CI/Registry-Zugriff. Kamerafunktionsstand INT125, Bridge .017, DB49 und Berechtigungen unverändert. Privater VM-Test, kein reguläres D5/Release; echter Containerbuild und VM-Gegenprobe noch offen.

## 0.0.24.006 – INT125 (Kamera-Performance, SOURCE ONLY)

- Kameraübersicht setzt nach bestätigter Generation einmalig fort. Standbilder nur flüchtig in derselben Sitzung bis zur ursprünglichen Frist (Übersicht 30 s, Viewer 15 s), mit erneutem nativem READ-/Scope-/Identitäts-/Revisionsbeleg und ohne neuen Bildabruf bei gültigem Nachweis. Keine Bildfreigabe bei Fehler oder verborgenem Tab. Kompakte Standbild/Low/High-Gruppe, klare beschriftete Aktionen. Identische fachliche Scope-Projektion ohne unnötige Berichtsberechnungen; effizientere Base64-Verarbeitung, native HLS- und Streamgrenzen unverändert. Bridge .017, DB49 unverändert. Kein neuer Provider, Recorder oder PTZ; kein D5 oder Release. Reale Performance noch offen.

## 0.0.24.005 – INT124 (Kamera-Viewer, SOURCE ONLY)

- Standbild/Low/High ohne sichtbare Auto-Auswahl, Start/Stop auch beim Verbindungsaufbau, kompakte Bedienleiste. Tabwechsel schließt den nativen Transport; nur ein zuvor ausdrücklich gestarteter, zeitlich noch gültiger Viewer darf beim sichtbaren Rückkehrereignis mit identischer Kamera/Qualität/Revision/Generation und identischem HA-Benutzer/Socket einmalig ein neues Ticket öffnen. Vorherigen Abruf beenden; keine Wiederwahl nach Fehler, Schließen, Stop, Seiten-/Sitzungswechsel oder Ablauf. Bestehende ACL, Ein-Viewer-Grenze und native Limits unverändert; kein neuer Provider-/Recorder-/PTZ-Port. Legacy-Auto-Werte lesbar; Umstellung erst bei explizit bestätigtem Speichern. Bridge .016, DB49 unverändert. Keine Installations-/Releasefreigabe.

## 0.0.24.004 – INT123 (Kameraverwaltung A, SOURCE ONLY)

- Persistente logische Kameras, additive DB49-Migration, autorisierte manuelle HA-Quellenbindung über Integrationen, Kontextprioritäten, explizite Standbild-Testvorschau und Einstellungseditor. Bestehende Scope-/READ-/Sitzungs- und Identitätsprüfungen, Ein-Viewer-Grenze, Standbildpfad und Medien-Handoff geschützt. Keine freie Proxy-/Service-Schnittstelle; keine neue Provider- oder Medienimplementation B/C. Veraltete leseberechtigte Bindungen nur explizit korrigieren; bei READ-Entzug keine blinde Löschung. Bridge .016, DB49; vollständiger VM-Snapshot als Rückfall, kein App-Downgrade. Kein reguläres D5, keine VM-/Releasefreigabe.

## 0.0.24.003 – INT122 (Kamera-Viewer, SOURCE ONLY)

- Geprüftes INT121-Viewer-QA integriert: Auto/Low/High, expliziter Wiedergabestart, Kamerawahl, kompakte semantische Controls; Low nur eindeutig gebunden und nativ READ-autorisiert, kein High-Fallback. Fester nativer HA-Medienbrowser-Handoff, keine integrierte Clip-API. Ein Viewer, bestehende Daten-/Ressourcengrenzen und Standbildpfad erhalten. Wetter-Dauerbetriebsregression mit Zeitdoubles, keine Wetterlogikänderung. Bridge .015, DB48. Keine VM-/Releasefreigabe.

## 0.0.24.002 – INT121 (Kameraqualität und nativer Videopfad, SOURCE ONLY)

- Begrenzte native Bildvorschau auch bei größeren Quellbildern; eindeutige direkte Ersatzrepräsentationen nur nach nativer READ- und Geräteprüfung. Viewer nutzt Hauptquelle. Begrenzter nativer fMP4-Videopfad (AVC/HEVC, ohne Audio, bei belegter STREAM-Fähigkeit); sitzungs- und READ-gebunden, keine Stream-URL im Browser, kein Steuerpfad. Tatsächliche Videoauflösung und Vollbild; kein HD-Limit, begrenzte Fragmentgröße und Sitzungsdauer. Bridge .014, DB48. Keine VM-/Releasefreigabe.

## 0.0.24.001 – INT120 (Kamerastandbilder, lokale Quellentwicklung)

- Autorisierte native Einzelbilder für integrierte Kameraseite und Popup; erneute Bildabfrage statt Videostream. Korrektur von idle-Text und Kartenfreigabe. Bindungs-/Sitzungs-/READ-Prüfung, keine Proxy-URL, keine neuen Steuerrechte oder Aufzeichnung. Bridge 0.0.20.013, DB48. SOURCE ONLY / NICHT INSTALLIEREN.

## 0.0.24.000 – INT119 (Kameras, lokale Vorprüfung)

- Kamera-Grundstufe: vorhandene physische Kameraprojektion im Raummodell korrigiert, kompakte integrierte Fachseite mit temporärer Layoutwahl, bestehende Lesedialoge. Kein Bild-/Stream-/PTZ-/Recorder-Zugriff, keine neuen Rechte oder DB-Änderung. Bridge 0.0.20.012, DB48 unverändert. SOURCE ONLY / NICHT INSTALLIEREN; keine VM- oder Releasefreigabe.

## 0.0.23.004 – INT117

- Medien: generischer nativer Senderlistenvertrag mit erstem bedingtem Philips-Browse-/Direktwahladapter. Exakte ziel- und sitzungsgebundene Optionen, aktueller Sender nur bei belegter Kennung. Keine freie Sendernummer, kein freier Dienst, keine zusätzlichen Android-/Betreiberpfade. Bridge 0.0.20.012, DB48; SOURCE ONLY, keine reale VM- oder Releasefreigabe.

## 0.0.23.003 – INT116B

- Medien: herstellerneutrale Standardfähigkeiten über zentralen Resolver; zielgebundene native Registry-/State-Evidenz, Lautstärkeschritte, Klangmodus, eng begrenzte Kanaladapter (Samsung, Philips, webOS nur bei eindeutiger Evidenz). Android-TV-Kanalschritte und direkte Senderwahl ohne nativen Nachweis gesperrt. Kein freier Service-/Remote-Pfad; Bridge 0.0.20.011, DB48. Keine reale VM- oder Releasefreigabe.

## 0.0.23.002 – INT115

- Medien: belegte aktuelle Quelle, exakte native Eingangs-/Quellenwahl und einzelne Quellen-Schritte ohne Umlauf; nach Quittung neue tatsächliche Quellenbeobachtung vor weiterem Schritt. Zwei neue native Einzelaktionen vorheriger/nächster Titel mit aktiver/pausierter kanonischer Audio-Wiedergabe und HA-Featureprüfung, direkter bewusster Klick. Keine pauschale Kanalaliasierung, keine Remote-Domain oder freie Dienste. Bridge 0.0.20.010, DB48; private Quellentwicklung, keine allgemeine Releasefreigabe. Reale Kanal-/TV-/GUI-Abnahme offen.

## 0.0.23.001 – INT114

- UI-Korrektur: gemeinsame Symbolgröße der eingebauten Kopfzeile auf allen Seiten; Medienpopup mit fachbezogener ausdrücklicher Aktionsbestätigung und lesender Katalogaktualisierung ohne sichtbare native Technikabfragen im Normalbetrieb. ACL/Tickets und tatsächliche Zustandsrückmeldung unverändert. Bridge .009, DB48; keine allgemeine Releasefreigabe.

## 0.0.23.000 – INT113

- Medien & Musik: kompakte Fachseite, semantische Geräteicons, Status und natives Katalog-/Bestätigungsformular im Medienpopup. Keine neue HA-Aktion, Bridge 0.0.20.009 und DB48 unverändert.

## 0.0.22.005 – INT112

- Beschattung: begrenzt freigegebene native Haus-/Etagen-Sammelsteuerung (Öffnen, Schließen, Stopp) mit exakter Zielauflösung, Katalog-/ACL-Prüfung, Einmalticket je Gerät, Abbruch ohne Wiederholung und getrennter Zustandsrücklesung. Bridge 0.0.20.009, DB48 unverändert. Private Gegenprobe; kein Release.

## 0.0.22.004 – INT111

- Beschattung: gemeinsame äußere Materialfläche mit Heizung; Hintergrund, Rahmen und Rundung vereinheitlicht. Keine Steuerungs- oder Größenänderung.

## 0.0.22.003 – INT110

- Beschattung: HA126-Maße, direkter Einzelbefehl unabhängig vom ausgeblendeten Formular, gemeldete Lamellenposition, Premium-Bewegungsindikator und begrenzte Zustandsrücklesung.

## 0.0.22.002 – INT109
- Beschattung: kompakte Darstellung und direkte Einzelbedienung über vorhandene native Tickets; keine Sammelsteuerung.

## 0.0.22.001 – INT108

- Beschattung: HA126-Fachseiten-/Dialogparität, zugeordnete Gerätenamen, originale Rollo-Icons, Hauswerte im Nachweisbereich. Keine neue Sammelsteuerung; Bridge .009, DB48 unverändert.

## 0.0.21.011 – INT107

- Heizprogramm: sichtbare Bestätigungsbuttons; Heizkreisverteiler: lesendes Popup statt Dropdown, bestehende Daten- und Aktionspfade unverändert. Bridge .009 und DB48 unverändert.

## 0.0.21.010 – INT106

- Heizprogramm: kompaktes natives Bestätigungspopup mit Abbrechen/Bestätigen, vorhandener Einmalaktion und erneuter Projektion nach HA-ACK. Keine neue Fachlogik, Bridge .009 und DB48 unverändert. Keine physische Bestätigung aus ACK.

## 0.0.21.009 – INT105

- Heizprogramme: gerenderte Kacheln im bestehenden Aktionsport zulassen, Statuszeilen trennen, exakte Profilzuordnung bei fehlender Aktivmarkierung erläutern. Heizkörper bei 0 % ohne Aktivitätsakzent. Keine neue Bridge, keine Änderung der HA-Rechte, DB48 oder Rückmeldeverträge. Private Gegenprobe nur nach Prüfgates.

## 0.0.21.008 – INT104

- Herstellerneutrale Heizprogramme: explizite button/scene/script-Bindung im bestehenden kanonischen Aktionskatalog, getrennte Profilbeobachtung und eindeutige Rollenbestätigung, optionale Rückmeldefelder. Vorhandene bestätigte Modi und HA-Rechte erhalten. Native Heizungsbedienung und Originalkacheln nach INT103-Folgekorrektur. NEXT 0.0.21.008, Bridge 0.0.20.009, DB48; SOURCE ONLY, keine Installations-/Releasefreigabe.

## 0.0.21.007 – INT103

- Private Heizungs-Gegenprobe: konsolidiertes INT102-QA-Delta, native Bestätigung im Fachdialog, begrenzter lesender Sollwert-Readback und sichtbare Programm-Rückmeldewerte. Keine Änderung der Bridge .008, DB48 oder Aktionsrechte. Keine Releasefreigabe.

## 0.0.21.006 – INT102

- Heizung: eindeutiger primärer Raumthermostat, kompakte native Bestätigung, erneutes Lesen nach bestätigtem Serviceaufruf, Pumpennamen und Kanalnachweise, Konfigurationszugang; gemeinsamer Cursor. Bridge .008, DB48 unverändert.

## 0.0.21.005 – INT101

- Heizung: gezielte native Temperaturbestätigung, eigenständige Pumpenprojektion und drei gebundene Heizprogrammrollen über vorhandenen Aktionsvertrag. Bridge .008, DB48. Keine freie Button-Ausführung.

## 0.0.21.004 – INT100

- Heizung: kompakter Originaldialog mit exakter Geräteauswahl, bevorzugtem belegtem Raumthermostat und individuellem Heizprofil aus vorhandener Core-Beobachtung; unbelegte Kanäle nicht als Raum-/Heizkreise listen. Unbekannte aktive Kanäle und widersprüchliche Belegungen kenntlich. Keine neue Programmsteuerung. Bridge .007, DB48.

## 0.0.21.003 – INT099

- Core: explizit gebundene generische Heizungs-Text-Rückmeldung getrennt von skalaren Gerätemesswerten; unabhängige Thermostat-/LEVEL-Projektion erhalten, fehlende echte Messwerte weiterhin abgesichert. Kein neuer Aktionsport. Bridge .007, DB48.

## 0.0.21.002 – INT098

- Freigegebene lesende Heizungsprojektion: Programmrolle, Systemstatus, Thermostatmodi, LEVEL-Werte und eigenständige Verteilerkanäle. Kein neuer Aktionsport, keine neue Fachlogik, kein Personenbezug. Bridge .007, DB48.

## 0.0.21.001 – INT096

- Heizung: gemeinsame Fachseiten-Zustandsfarben ohne eigene Farbpalette; originales MDI-Pumpensymbol, bestehende Kachelmaße und fachliche Nachweise unverändert. Kein neuer Lese-/Aktionsport. Bridge .007, DB48.

## 0.0.21.000 – INT095: Heizung / Beginn der seitenweisen Korrekturphase

- Neue Nutzer-Versionsregel: x. Hauptversion, x.x. große Updates, x.x.xx. Fachseitenwechsel und Patches, x.x.xx.xxx. Kleinpatches der aktuellen Fachseite; erster Heizungsstand .21.000. Historische Versionen bleiben unverändert.
- 3 CSS-px Abstand vor dem äußeren Nachweisfeld. Heizung: HA126-Kopf mit zwei Kennzahlen, kompakte gemeinsame Raumkarten und getrennte Heizprogramm-/Komponentenspalte; Fachwerte im vorhandenen Nachweisbereich. Original-MDI-Thermostat/Radiator/Flamme. Einzelthermostat-Bedienport unverändert. Pumpen nur aus exakt zugeordneten bereits freigegebenen Spezialdetails; keine physische Laufbestätigung. Keine neue Freigabe für Programme, interne Verteiler-/LEVEL-Daten, A/M-Badges oder Steuerung. Bridge .007, DB48 unverändert. Private Entwicklungsquelle, keine Releasefreigabe.

## 0.0.20.031 – INT094: Fachseiten-Trennlinien und Zwischenräume

- Gemeinsame, designfarbgebundene Trennlinien unter Fachseitenköpfen und zwischen Etagen-/Raumgruppen. Kachelzwischenraum 14px (schmale Ansichten 12px); bisherige kompakte Kachelmaße und Zustandsfarben unverändert. Bestehende Spezialflächen und Bedienpfade bleiben erhalten. Zuhause, Wetter, Bridge .007, DB48 und Update-Manager unverändert. Keine D5-/Live-/Releasefreigabe.

## 0.0.20.030 – INT093: Wetteraktualisierung und kompakte Fachkacheln

- Wetter: begrenzter Wiederholungsversuch bei belegtem Leseport, erneute Abfrage nach Abkühlzeit, keine identische DOM-Neumontage. Fachseiten: kompakte Raumkacheln, originale MDI-Licht-/Kontakticons, Classic neutral, Plus Iconfarbe, Premium zusätzliche Rahmen-/Flächenfarbe. Abwesenheit nur bei vollständig belegten Anwesenheitszählwerten. Keine neue Aktion oder Berechtigung. Bridge .007, DB48 unverändert. Keine D5-/Live-/Releasefreigabe.

## 0.0.20.029 – INT092: Technische Statusleiste aus regulären Fachseiten

- In Hauskino/Welle bei gespeicherter Projektion kein technischer Footer. Vorhandene Diagnose, Administration, Designverwaltung und Aktualisieren bleiben über System erreichbar; bei Lade-/Darstellungsfehlern bzw. nicht aktueller Quelle bleibt Rückfallzugang sichtbar. Vorhandener routengebundener Bedienbutton als kompakter Header-Zugang, unveränderte Berechtigung und Aktion. Mobile Navigation, Fachwarnungen, Wetter, Bridge .007, SQLite48 und externe Designs unverändert. Keine D5-/Live-/Releasefreigabe.

## 0.0.20.028 – INT091: Wetter-Fachprojektion und private Detailversorgung

- Gemeinsamer typisierter Wetterzustand; private, generationgebundene Leseprojektion für Hauskino/Welle. Tatsächliche Mess-/Zustandsquelle, Sonnenereignisse, regionaler Bericht, native HA-Vorhersagen und Recorder-Verläufe. Keine zusätzlichen HA-Rechte, keine DB-/Bridge-Änderung, kein Update-Manager-Ausbau.
- NEXT 0.0.20.028, Bridge 0.0.20.007, SQLite48. Keine D5-/Live-/Releasefreigabe.

## 0.0.20.027 – INT090: Wetterquellen und privater Delta-Quellordner

- INT089 unabhängige Wetter-/Heizungsabfragen, abgesicherte Auswahl. Wetter-Enum-Evidenz, automatische feldbezogene Ersatzquellen, gemessene Temperatur getrennt. Bestehende Schutzgrenzen unverändert.
- NEXT_UPDATE_MANAGER_001: lokaler GUI-Quellordner-Builder, keine automatische VM-Installation, keine neue Runtime-Berechtigung; vertrauenswürdig separat übermittelter SHA-256, keine Herausgebersignatur.
- NEXT 0.0.20.027, Bridge 0.0.20.007, SQLite48. Keine Gesamt-/Live-/Releasefreigabe.

## 0.0.20.026 – INT088: Export-Antwortabschluss und Versionsinventar

- Menüinventar auf den aktuellen Produktstand synchronisiert, Routen und Bedienelemente unverändert.
- Beide Haus-Snapshot-Endpunkte: gesperrte JSON-Validierungs-/Fehlerantworten verwenden den vorhandenen verbindungsgebundenen Abschluss, damit aufeinanderfolgende Anfragen nicht vor Freigabe der Sperre fortgesetzt werden. Fehlerhafte Eingaben 400, echter Konflikt 409. Kein zweiter Antwortversuch nach Schreibabbruch. Download-Format, Länge, Ingress, CSRF, Entwicklerrechte, Generation und Restore-Grenzen unverändert.
- INT087 Home-Korrekturen vollständig erhalten. NEXT 0.0.20.026, Bridge 0.0.20.007, SQLite48. Keine Gesamt-/Live-/Releasefreigabe.

## 0.0.20.025 – INT087: Wetterquellen, fachlicher Hausstatus, Home-Rollover

Gemeinsame zugelassene Wetter-Kandidatenmenge in bestehender Einstellungs- und Knowledge-Projektion; unveränderte Originalauswahl und Messwert-/Einheitengrenzen. Fachlicher Hausstatus aus original_summary als drei begrenzte Resident-Felder (positiver Befund, Hinweise, Öffnungen); keine Entwarnung aus Teilbestand, technische Diagnose bleibt separat. Nur natives Home-Karussell Plus/Premium: äußerer Rollover 2 px statt Skalierung und 5 px Versatz; Bildzoom und Aktivitätsrahmen geschützt. NEXT 0.0.20.025, Bridge 0.0.20.007, SQLite48 unverändert. Keine Live-/Release-/Gesamtfreigabe.

## 0.0.20.024 – INT086: belegungsabhängige Randspalten der Schnellwahl

- Home-Schnellwahlen entfernen vollständig leere führende Anzeigespalten. Die dargestellte Bankbreite folgt der kleinsten und größten tatsächlich belegten Spalte; interne Lücken, Zeilen und die Reihenfolge bleiben erhalten.
- Gespeicherte Slotkoordinaten, Editor, Aktion, Status-Leseport, Backup und CAP 0/6/36 bleiben unverändert. Kein Eingriff in Bridge 0.0.20.007, DB48 oder andere Designs.
- Lokale Gegenprobe erforderlich; keine reale VM-/Visuell-/Live-/Release-Abnahme.

## 0.0.20.023 – INT085: Schnellwahl-Editor, Zustandsanzeige und symmetrische Geometrie

- Editor: Buttoneinstellungen links, Icon-Auswahl rechts; schmale Container untereinander.
- Belegte Schnellwahlen: bestätigtes Ein/Aus und weitere eindeutige Zustände, aktiver grüner Rahmen, unbekannte/fehlende Beobachtung ohne Aktivitätsanzeige; nur vorhandener Leseport. Garagentor zeigt Statusreferenz, nicht Triggerimpuls.
- Linke und rechte Leiste nutzen dieselben intrinsischen, belegungsabhängigen Maße und erhalten die gespeicherten Positionen. CAP 36, Speicher-/Backupvertrag und Bridge .007 unverändert.

## 0.0.20.022 – INT084: Schnellwahl-Bearbeitung und dedizierte Garagensteuerung

- Kumulativ INT083: individuelle MDI-Icons und belegungsabhängige Schnellwahlgeometrie. INT084: bestehende Belegung in-place bearbeiten (Ziel, Titel, Icon); CAS, Zielkatalog, Position, Identität, CAP36 und Backupformat erhalten.
- Begrenzte Nutzerfreigabe zur Vorziehung von NEXT_GARAGE_CONTROL_001: nur eindeutig klassifizierte Status-/Kontakt-/Triggerbindung, dedizierte native Öffnen-/Schließen-Aktionen nach Betriebsart, aktuelle HA-Rechte und Zustandsprüfung, Einzelbestätigung. Keine generische Toggle-Freigabe, keine automatischen Retries oder behauptete physische Bestätigung. Runtime-Interlock ist kein physischer Schutz und überlebt keinen Bridge-Neustart.
- Bridge 0.0.20.007, exakte verwaltete Payload-Prüfsumme, historischer .006-Digest erhalten; manueller HA-Neustart nach Bridge-Update erforderlich. Hauptschema 48, Design-/Lizenz-/ACL-Grenzen unverändert. Kein regulärer Release, keine reale VM-/Sicht-/Aktionsabnahme.

## 0.0.20.021 – INT082: benannte Schnellwahlziele und exakte Zielbindung

- Auswahl aus den bereits autorisierten Registry-Namen und expliziten Analyst-Namen; Raum, Fachrolle und exakte Entity-ID unterscheiden gleichartige Geräte. Fehlende Namen werden nicht erfunden.
- Durchsuchbarer, rollenfilterbarer Zielkatalog im vorhandenen Belegungseditor. Unverändertes CAP 36, keine Migration von Titeln/Positionen, kein neues Backupformat.
- Neuauflösung vor Öffnung muss das ursprünglich gewählte Ziel bestätigen. Bedienung ausschließlich über die bestehende, exakt eingeschränkte native Aktion; kein gespeicherter Serviceaufruf.
- Hauptschema 48, Bridge 0.0.20.006, Design-/Lizenz-/ACL-Grenzen unverändert. Keine reguläre Release- oder VM-Abnahme.

## 0.0.20.020 – INT081: modulare Schnellwahl-Integration und Datensicherung

- Schnellwahlpräferenzen: eigene SQLite-Datei, exakt 0/6/36 sichtbare Plätze; bis zu 12 inaktive historische Positionen bleiben erhalten.
- Authentifizierter Host-Port, Gestaltung/Kino-Design und Home; aktuelle Zielprüfung und bestehende Fachdialoge statt gespeicherter HA-Serviceaufrufe.
- Datensicherungs-ZIP: bestehender SQLite-Snapshot, versionierter Schnellwahl-Zusatz und Hashmanifest. Wiederherstellung zweistufig, Hauptdatenbank mit Neustart, danach ausdrückliche revisionsgebundene Wiederherstellung der Präferenzen.
- Hauptschema 48 und Bridge 0.0.20.006 unverändert. Kein regulärer Release, keine VM-/Sichtabnahme.

## 0.0.20.019 – INT078: private GUI-Gegenprobe der drei VM075-Befunde

Kumulativ INT076–078: Kopfzeile mit HA-Menü und Zuhause, temporäre Ausstattungsvorschau Classic/Plus/Premium, F-Erweiterung für sichtbare Anwesenheitsaktualisierung und sicheren nativen Bildpfad. Verworfenes Personenlesen entsperrt die Ladeanzeige; neutrale Abrufdiagnose, Original-Silhouetten nach Anwesenheit. Keine neuen Rechte; Bridge .006, DB48, INT029 geschützt, G69 extern. Isolierte lesende GUI-Gegenprobe, kein reguläres D5 und keine Beta-/Live-/Publish-Freigabe. VM075-01/-02/-03 bleiben bis REAL offen.

## 0.0.20.018 – INT075: begrenzte private GUI-Gegenprobe

Kumulativ INT063–075 auf INT062: Home-, Raum-, Fachkarten-, Wetter-, Sicherheits-, Medien-, Kamera-, Dialog- und native Verwaltungsdarstellung einschließlich der Options-Lifecycle-Korrektur. Preview/Apply behalten sämtliche bisherigen Sperr-, Ticket-, Revisions-, CSRF-, ACL- und Restore-Grenzen; nach vollständig abgeschlossener Operation wird vor HTTP-Auslieferung entsperrt. Die Optionsvorschau bindet die explizite Bestätigung an den unveränderten geprüften Formularentwurf. Bridge 0.0.20.006, DB48, G69 extern, geschützter Rückfall INT029 unverändert. Nur ausdrücklich genehmigte, isolierte lesende GUI-Gegenprobe nach Verfahren INT062; kein reguläres D5, keine Release-/Beta-/Live-/Publish-Freigabe. Vollständige visuelle Originalparität, OCI, Laufzeit-SBOM und Herausgebersignatur nicht als nachgewiesen ausgeben. Reale VM-Abnahme ausstehend.

## 0.0.20.017 – INT062: privater VM-Gegenprobekandidat

Kumulativ INT055–061 einschließlich nativer Ein-DOM-Verwaltung (E), Bewohner-Leseport (F), Raum-/Wetter-/Beschattungs-/Heizungs-/Energieparität. Nur isolierte lesende private Gegenprobe; keine reguläre D5-/Releasefreigabe. Browserblockade, Gesamtregression und HTTP409-Restbefund offen. Bridge .006, DB48, G69 extern, INT029 geschützter Rückfall.

## 0.0.20.016 – INT054: privater VM-Gegenprobekandidat

Kumulativ INT046–053: Wohn- und Fachanzeigen, Lesedialoge, native Workflows, Navigation, Materialanschluss und generationengebundener nativer Workspace (E). Weiterhin Dokumentwechsel; gemeinsame Ein-DOM-Komposition, vollständige Daten-/Gestaltungsparität und reale Abnahme offen. Nur isolierte private Gegenprobe; kein reguläres D5, keine Release-/Live-/Beta-/Publish-Freigabe. Bridge 0.0.20.006, DB48, G69 extern, HA-Classic und Welle. INT029 bleibt geschützter Rückfall.

## 0.0.20.015 – INT045: privater VM-Gegenprobekandidat

Kumulativ INT042–044: Raum- und Fachwerte, Geräte-/Dialogparität und native Einzelbedienung in Kalender-, Heizungs- und Beschattungsworkflows. INT040 Nutzerbefund VISUAL/VM FAIL im dokumentierten Umfang; neue reale Gegenprobe ausstehend. Native Verwaltungsseiten öffnen weiterhin im Originaldokument. Bridge 0.0.20.006, DB48, Fachautorität, ACL, CSP, Trust, Plan und Designassets unverändert gegenüber INT044. G69 extern, HA-Classic und Welle. Nur isolierte private VM; keine reguläre D5-/Live-/Beta-/Publish-Freigabe.

## 0.0.20.014 – NEXT × DesignLab (privater kumulativer VM-Zwischenkandidat)

INT038 vollständig auf INT029 rekonstruiert: 19 native Seitenziele, 16 Kontextziele und Designmanager, HA-Ingress-Einstieg /resident/, quellengebundene Raum-/Fachwerte und Navigation in HA-Classic und Welle. Native Verwaltungsformulare öffnen weiterhin im geschützten Originaldokument; Formulareinbettung ausstehend. Bridge 0.0.20.006, DB48, Core, Trust, ACL, CSP, Fachlogik und Designassets unverändert gegenüber INT038. G69 extern. Externer Plan .105, eingebetteter Plan .104 unverändert. Nur ausdrücklich genehmigte private VM-Gegenprobe; kein reguläres D5, kein Release, keine Live-/Beta-/Publish-Freigabe. Reale VM-/Sicht-/Ingress-Gegenprobe für .014 ausstehend.

## 0.0.20.013 – Wohnoberfläche: semantische Fachgruppen (privater INT029-Korrekturkandidat)

VM-Befund INT026/027: HTTP 503 bei originalklassifizierten, in der Präsentationsliste fehlenden Gruppen. INT028 reproduziert lock, alarm, astronomy und water. INT029 bindet diese vier nach Originalbeleg ausschließlich lesend in die vorhandenen Raumkarten und Detailansichten beider Grunddesigns ein. Nicht darstellbare Gruppen bleiben im Fachkern erhalten, werden im begrenzten Wire-Vertrag nicht ausgegeben und als Teilprojektion mit Anzahl gekennzeichnet. Keine neue Steuerfreigabe, keine Änderung an Bridge 0.0.20.006, DB48, Klassifizierung, Core, CSP, Designassets oder Plan .105. Temporäre INT027-Diagnose entfernt. Reale VM-/Sichtgegenprobe ausstehend; kein Release.

## 0.0.20.012 – Drei unterschiedliche Planungssichten (privater VM-Korrekturkandidat)

Nutzerbefund .011: Roadmap, Mainpool und Backlog sehen gleich aus. Gleiche kanonische Quelle .104 beibehalten; Roadmap mit Meilensteinreihenfolge, Aufgabenfortschritt und kompakter Unteraufgabenliste, Mainpool mit vollständigem Aufgabenbestand pro Arbeitsbereich und Detailkarten, Backlog nach Status und Priorität mit Arbeitsbereich je Eintrag. Keine zweite Arbeitsliste, kein historischer Umschalter, kein Statuswechsel, keine Planrevision. Bridge 0.0.20.006, SQLite48 und Fachpfade unverändert. Keine reale .012-VM-/Design-/Live-/Releasefreigabe.

## 0.0.20.011 – Einheitliche NEXT-Arbeitsplanung (privater VM-Kandidat)

Auf Nutzerauftrag NEXT 012: Planrevision 2026-11-29.104 ersetzt die doppelte aktive Planung durch eine einzige NEXT-Quelle in Roadmap, Mainpool und Backlog. Historische .125-Quellen sind ausschließlich Herkunftsnachweise, keine zweite Arbeitsliste. 33 neue, blockierte Positionen bündeln Designintegration, erforderliche Funktionsparität, kontrollierte Ablösung/Rückbenennung und spätere modulare Weiterentwicklung. Keine vorzeitige Aktivierung der Fachaufgaben. Status aus .103 erhalten, Entscheidungsbegründung innerhalb bestehender Schemafeldgrenze. Bridge 0.0.20.006, SQLite48 und alle Fach-/Aktionspfade unverändert. Keine reale .011-VM-, Design-, Live- oder Releasefreigabe.

## 0.0.20.010 – Haus-Snapshot für Beta-Nutzer, Entwicklerwerkzeuge (privater VM-Kandidat)

Nutzer bestätigt .009 PASS und Gerätebedienung 4.1 PASS. Ausdrücklicher Wunsch: Nutzer sollen den Haus-Snapshot unter Beta- und Diagnoseexporte als vertrauliche lokale Datei selbst bereitstellen können. Vorhandener HA-Ingress (kein Entwicklerkey für diesen einen neuen Exportpfad), CSRF, POST mit expliziter Bestätigung, identischer Exportvertrag und Grenzen; keine automatische Übermittlung. Bestehender privater Entwickler-Endpunkt bleibt geschützt. Offline-Simulator bleibt mit bestehender Entwicklerfreischaltung direkt unter Entwicklungsbereich → Entwicklerwerkzeuge, mit Verweis auf die Exportseite. Reale .009-Datei erfolgreich validiert und netzlos im Python-Core wiedergegeben. HTML-Importer verweigerte ein gültiges Ziel ohne Zustandsfeld; fehlend/null bleibt lokal unbekannt (null), Reset stellt dies wieder her. Tatsächliche Datei im generierten HTML-Skript mit synthetischem DOM: Import, Simulation, Reset, Prüfsummenfehler bestanden. Keine Änderung an Bridge .006, SQLite48, C2/C4, Klassifizierung, HA-Reads, Simulator-Entitlement oder sonstiger Entwicklerfreigabe. Plan .101, reale .010-VM-/Browserabnahme offen. Kein Design-/Live-/Release-Gate.

## 0.0.20.009 – Bewohnerbezogene Warnempfänger (privater VM-Kandidat)

Nutzer bestätigt für .008: „Alles getestet. Pass.“ Neuer ausdrücklicher Wunsch: Zustellgeräte dauerhaft Bewohnern zuordnen; je Warnart nur noch die Namen auswählen, Versand an deren alle bestätigten Kanäle. Wiederverwendung des HA125-Prinzips person_target_assignments. Additive SQLite-Migration 47→48: eindeutig vorhandene exakte (Ziel,Person,Kanal)-Bindungen als unabhängige Zuordnung übernehmen, *keine* Versandaktivierung oder Ausweitung. Gerätezuordnung auch ohne Regeln speichern. Personenauswahl wird beim bestätigten Speichern atomar in bisherige exakte C4-Bindungen umgesetzt; ältere Teilzuordnungen bleiben bis zur ausdrücklichen Auswahl unverändert. Aktuelle noch nicht bestätigte Ziele/Personen/Kanäle und neue Offline-Ziele sperren, vorhandene exakte Offline-Freigabe nicht ausweiten. Neu registriertes Gerät ist unzugeordnet; weitere Kanäle erst nach bestätigter Konfiguration. Alte/abgelehnte/deaktivierte Gewährung nicht wiederbeleben, Restore deaktiviert weiterhin Sendungen, Not-Aus behält Zuordnung. Bestehendes separates Einzeltermin-Consent; dort stabile Zuordnung als unverbindlicher Namensvorschlag (keine Zielvorauswahl). Kein neuer Dispatch, keine Rechteverwaltung, keine HA-Reads. Developer-Snapshot Schema48 kompatibel, private Zuordnungstabelle ausgeschlossen. Bridge .006 byteidentisch, Plan .98. Reale .009-Abnahme offen.

## 0.0.20.008 – Einzeltermin: Zustellzeilen und bestehende Personenzuordnung (private VM-Korrektur)

Nutzerbefund 29.11.: versetzte Checkboxen, wechselnde Position der Personenauswahl und erneute manuelle Namensauswahl bei bereits eindeutig zugeordnetem Gerät. Eigene responsive Terminerinnerungs-/Zustellungszeilen mit fluchtenden Spalten, links stehenden Checkboxen, ausgerichteter Zeit-/Speicherleiste und getrenntem Bestätigungsblock. Klarnamen aus dem bestehenden C4-Anzeigebestand; Kanaldopplung vermeiden, Kurzreferenz nur bei nicht unterscheidbaren Gerätebezeichnungen. Nur eindeutige aktive gespeicherte Zuordnung mit exakt passendem Ziel/Kanal und aktuell verfügbarer HA-Person als Vorschlag vorausfüllen; fehlende, inaktive, widersprüchliche oder nicht aktuell belegte Zuordnungen bleiben leer. Kein vorausgewähltes Zustellziel, keine mitübernommene Versandfreigabe; Person für diesen Einzeltermin korrigierbar, erneute explizite Terminbestätigung und unveränderter POST-Vertrag. Keine Änderung der globalen C4-Konfiguration, Kalender-Fachlogik, Dispatch, Bridge, DB oder HA-Reads. App .008, Bridge .006, DB47, Plan .97; reale VM-Sicht-/Zustellabnahme offen.

## 0.0.20.007 – Klarnamen, Kalenderauswahl und Zustellung (private VM-Korrektur)

Realer .006-Befund: Räume der lokalen Meldungsregeln zeigen HA-Bereichs-ID; Kalender-Terminvorschau zeigt Entity-ID doppelt und Checkboxen versetzt. Vorhandene HA125-Raum-/Kalender-Namensfunktionen aus dem akzeptierten Registry-Namensbestand für die sichtbaren Auswahlfelder verwenden. Native Kalender-Originalnamen bei fehlender benutzerdefinierter/Registry-Bezeichnung ausschließlich transient für die Anzeige; lesbare ID-Fallbacks ohne erfundene Umlaute oder Semantik. IDs bleiben unverändert im Auswahl-/POST-Vertrag und als Tooltip; gleiche, links ausgerichtete Checkbox-Zeilen, responsive Kalender-Grid und ausgerichtete Aktionen. Keine neuen HA-Reads, keine DB-Schreib-/Schemaänderung, keine Kalender-/C2-/C4-Fach-, Bridge- oder Lizenzänderung. Bridge 0.0.20.006, DB47, Plan .96. VM-Sicht- und Neustartgegenprobe weiterhin offen. Reale .006-Zustellungsansicht: personenzentrierte Gerätezuordnung nach HA125 (person_target_assignments, separate Regelauswahl); NEXT erhält seine exakten bestehenden Bindungen, unzugeordnete Geräte bleiben ohne Regeln, pro Ziel Alle/Keine, Umzuordnung löscht nur dessen Entwurfsauswahl; Klarnamen, keine automatische Zuweisung/Freigabe. Bestehende DB47-, Versand-, Bestätigungs- und C4-Gates unverändert. Visuelle VM-Abnahme offen.

## 0.0.20.006 – VM-Befunde: Meldungsformular und Bridge-Nachweis

Real .005: Bridge .003 geladen, nach App-Neustart kein aktueller Katalognachweis; Nutzer bestätigt wiederhergestellten Geräteabruf nach nativem HA-Diagnoseexport. Bestehender 15-s-Repair-Metadatenpfad fordert bei passend installierter/geladener Bridge und bereiter Quelle einen einmaligen validierten read-only Katalogabruf, dann erneut Metadaten. Kein neuer Timer, keine Aufweichung der Runtime-/Opt-in-/HA-Rechte-/C4-Gates. Bridge 0.0.20.006, SQLite 47. Lokale Meldungsregeln: fest ausgerichtetes Raster, linksstehende Checkboxen, responsive Spalten, Bereichsauswahl aller aktuell bekannten Räume/aufheben, erneute Speicherbestätigung. Konkrete Gerätekatalog-Fehler statt Sammelmeldung. Plan .95. VM-Gegenprobe und reale Sichtabnahme offen.

## 0.0.20.005 – VM-Startfehler: WebSocket-Abonnements

Reale VM .20.004 meldete wiederholt subscription_refused und erreichte keinen HA-Datenabgleich. Home Assistant verlangt aufsteigende Befehls-IDs; der optionale Core-Start-Befehl (ID 5) wurde seit .17.004 vor dem State-Befehl (ID 1) gesendet. NEXT sendet jetzt 1–4 vor optionaler ID 5, weiterhin alle vor der vorhandenen GET-/Registry-Barriere. Optionaler Core-Start-Abo-Fehler blockiert State-/Registry-Abgleich nicht; native Startbelege bleiben quellengebunden. Bridge 0.0.20.003, SQLite 47 und alle Fach-/Dispatchpfade unverändert. Reale Gegenprobe NOT_RUN.

## 0.0.20.004 – Entwickler-Haussnapshot: Importkompatibilität

Korrektur der mit Schema47 eingeführten Lücke: Schema46-Exporte wurden im Python-Replay abgewiesen, obwohl der HTML-Simulator sie unterstützte. Beide lesen jetzt dieselbe explizite Importliste 42–47 im bestehenden Snapshot-Vertrag. Keine Erweiterung des Exportumfangs oder der Laufzeitrechte, keine Bridge- oder DB-Änderung (Bridge 0.0.20.003, DB47). Alarmkette/Sirene ausdrücklich bis eigenständiger Planung und Freigabe zurückgestellt. Reale VM-Abnahme weiterhin NOT_RUN.

## 0.0.20.003 – C4 · Garagen- und Kälte-Kontext

Neue explizit bestätigte C4-Regeln Garagen-Offendauer und Kältewarnung. Tatsächlich konfigurierte Mindestdauer, aktuelle Celsius-Belege und nachweislich offene Kontakte; optionale aktuelle Raumtemperatur. Eine Kältewarnung je zusammenhängendem Kontakt-Incident, auch über Neustart und fehlende Ziele. Kontext für Garagen-Abwesenheitsregeln und niedrige Raumtemperatur erst nach erneuter Bestätigung; bisherige Zuordnungen behalten ihren alten Festtext. SQLite 47, Bridge 0.0.20.003. Keine neue C2-Regel, kein Geräte-/Sirenenaufruf; reale Zustellung NOT_RUN. Siehe docs/C4_CONTEXT_20261129.md.

## 0.0.20.002 – C4 · Einzelterminbezogene Zustellung

Einzeln bestätigter Terminversand für vorhandene zeitgebundene und ganztägige lokale Erinnerungen über die drei registrierten C4-Zustellwege. Kein globaler Kalenderversand und keine Serienfreigabe. Unveränderte lokale Fälligkeitsentscheidung mit nativem Quellabgleich, atomare separate Zielbestätigung und C4-Claim, keine Klartext-Termintexte im Speicherbestand. Eigenständige Versandrücknahme, DE/EN und FAQ. SQLite 46, Bridge 0.0.20.002. Private VM; reale Zustellung NOT_RUN. Siehe docs/C4_CALENDAR_20261129.md.

## 0.0.20.001 – C4 · Notify-Entitäten, Telegram und Testnachrichten

Drei exakt registrierte Zustellwege (Companion-Dienst, native Companion-Entität und native Telegram-Entität) und separat bestätigte, einmalige HA125-Testnachrichten (Standard, Raumtemperatur, Garage). Transportwechsel nie stillschweigend übernehmen. SQLite 45, Bridge 0.0.20.001. Automatische Zustellung bleibt standardmäßig aus; kein Empfangsnachweis, keine Wiederholung, keine neue Benutzerrechteverwaltung. Nur privater VM-Kandidat; reale Zustellung NOT_RUN. Siehe docs/C4_CHANNELS_20261129.md.

## 0.0.20.000 – C4 · Companion-Zustellung (privater VM-Kandidat)

Originaler C4-Transport für ausgewählte lokale Regeln mit bestätigter HA-Person und nativ registriertem Companion-Dienst; standardmäßig aus, einmalige Zustellung, keine Wiederholung. Bridge 0.0.20.000, DB44 additiv; reale VM-Abnahme NOT_RUN. Weitere C4-Pfade offen.

[Details: C4_COMPANION_20261129.md]

## 0.0.19.000 – Abwesenheitsregeln (privater VM-Kandidat)

Sechs lokale HA125-Regeln mit echten primären Trackerübergängen, ausgewählten Bereichen, Warte-/Sperrzeit und Quellenlückenschutz. DB43 additiv; Bridge 0.0.16.000 unverändert. Zwei Pumpenregeln bleiben gesperrt; kein C4, keine reale Gesamtabnahme.

[Details: ABSENCE_NOTICES_20261129.md]

## 0.0.18.000 – Privater Entwickler-Haussnapshot und Offline-Simulation

Freigegebene neue Hauptbaustelle: tokenfreier fachlicher Snapshot, getrennte lokale Simulation und isolierter Knowledge-Replay. Keine Bridge-/DB-Schemaänderung, keine HA- oder C4-Aktion. Reale VM-Abnahme später; .15.006 bleibt Freeze.

[Details: DEVELOPER_SNAPSHOT_20261129.md]

## 0.0.17.004 – Lokale Systemereignisse (privater VM-Kandidat)

HA125-Core-Startregel mit nativem Startsignal auf bestehender Verbindung, Dedupe und Quellenlückenbehandlung. Pumpenevidenz fehlt; nicht aktivierbar. DB42 additiv, Bridge unverändert.

[Details: SYSTEM_NOTICES_20261129.md]

## 0.0.17.003 – Lokale Recorder-/Energiebefunde (privater VM-Kandidat)

Lokale Recorder-Monatsbefunde nach vorhandener Qualitätsprüfung, neue vollständige Abfrage nach Opt-in, deduplizierte historische Meldung und vorhandene Korrekturhilfe. DB41 additiv, Bridge unverändert, kein C4.

[Details: RECORDER_NOTICES_20261129.md]

## 0.0.17.002 – Lokale Temperaturereignisse (privater VM-Kandidat)

Lokale Hinweise auf zu niedrige Raumtemperatur und offene Fenster/Türen bei Kälte. Grenzwerte, Quellenprüfung, Warte-/Sperrzeit, Hysterese, lokale Historie. Kein C4. Bridge unverändert; DB40.

[Details: TEMPERATURE_NOTICES_20261129.md]

## 0.0.17.001 – Lokale Terminerinnerungen (privater VM-Kandidat)

Terminerinnerung pro eindeutigem Einzeltermin; originaler Vorlauf / Vorabend, lokale Fälligkeitsprüfung, Rücknahme und Verlauf. Keine neue HA-Abfrage im Leerlauf, kein C4. Bridge unverändert; DB39 additiv.

[Details: CALENDAR_REMINDERS_20261129.md]

## 0.0.17.000 – Lokale Ereignisse (privater VM-Kandidat)

Lokale C2-Beobachtungen mit HA125-Regeln, explizitem Opt-in, Wartezeit, Sperrzeit und belegt begrenzter Historie. Kein C4-Versand. Bridge 0.0.16.000 unverändert; DB38 additiv.

[Details: EVENT_NOTICES_20261129.md]

## 0.0.16.000 – Gerätebedienung (privater VM-Kandidat)

HA125-Original-Servicezuordnung, SQLite-Katalog, native HA-WebSocket-Ausführung, manuelle Bestätigung, Rückmeldung separat. Licht, Schalter, Beschattung, Klima, Medien, belegte Szenen/Skripte und native Kalenderanlage/-bearbeitung. Default read-only; opt-in. Kein C2/C4, keine Designintegration, keine Live-/Release-Freigabe. DB37; Bridge 0.0.16.000. Temporärer .006-Recovery-Anker entfernt, persistenter Trust und eigener Recovery-Code erhalten.

## 0.0.15.006 – Eigene Entwicklerkeys wiederherstellen (privater VM-Kandidat)

Realbefund .005: bisherige Kontobindung nicht prüfbar, Betreiber bestätigt eigenes HA-Konto. Exakt der bereitgestellte Signierer und gültiger Key ermöglichen einmalige ausdrücklich bestätigte Wiederherstellung. Separater einmal verwendbarer Recovery-Schlüssel für neue Studio-Signierer, nur über bestätigtes HTTPS/Loopback; keine HA-Rollen oder neue Hausdatenrechte. DB37/Bridge .101; Plan .77, VM-Abnahme offen.

## 0.0.15.005 – Private Betreiber-Recovery des Entwicklerzugangs (privater VM-Kandidat)

Realbefund .004: Entwickler-Signierer nicht vertrauenswürdig. Auf ausdrückliche Bereitstellung eines neuen öffentlichen Studio-Vertrauensbelegs private, einmalige Betreiber-Recovery durch vorhandenes gebundenes HA-Konto plus gültige Ed25519-Zugangsdatei. Nur exakt dieser öffentliche Signierer, kein automatisches Vertrauen, keine Neubindung, kein Wiederbeleben widerrufener Anker. Regulärer DB-Trust nach Aktivierung; Recovery-Hook im nächsten Normalbuild nach REAL PASS entfernen. DB37/Bridge .101; Plan .76, Realabnahme offen.

## 0.0.15.004 – Aussagekräftige Entwicklerkey-Diagnose (privater VM-Kandidat)

Realbefund .003: Entwicklerkey wird nicht als gültig bestätigt; Nutzer bestätigt noch nicht abgelaufene Freigabe und Funktion vor Menüumstellung. Bis .001 war das Menü stets sichtbar; erst .002 bindet seine Sichtbarkeit an die bestehende Signaturprüfung. Tatsächlicher VM-Ablehnungsgrund unbekannt. Einzelfehlerdiagnose ohne Schlüsselwerte oder Benutzer-IDs; bestehender Key-/API-Schutz bleibt unverändert, DB37/Bridge .101. Kein automatisches Rebinding. Plan .75.

## 0.0.15.003 – Entwicklerbereich bei vorübergehend nicht prüfbarem Zugang wiederherstellen (privater VM-Kandidat)

Realbefund .002: Entwicklerbereich trotz Key nicht sichtbar. Lokal reproduzierbar: einmaliger Session-HTTP-Fehler entfernt den Menübereich dauerhaft. Gesicherte Wiederholungsprüfung, maximal ein automatisches Neuladen bei bestätigtem Key und sichere manuelle Prüfung in Systemdiagnose. Key-/API-Schutz unverändert; tatsächliche VM-Ursache noch nicht bestätigt. Bridge .101, SQLite 37, Plan .74.

## 0.0.15.002 – Öffentliche Roadmap und geschützter Entwicklungsbereich (privater VM-Kandidat)

Roadmap unter System & Wartung: ausgewählte Projektinformationen aus einem gemeinsamen Plan. Interne Roadmap, Entwicklerdokumentation, Mainpool, Backlog und Entwicklungsübersicht nur mit gültigem bestehendem Entwicklerkey; normale Hilfe, Fehlermeldungen und Schlüsselaktivierung erhalten. SQLite 37, Bridge .101 unverändert. Plan .73; reale Abnahme offen.

## 0.0.15.001 – Separater Entwicklungsbereich (privater VM-Kandidat)

Entwicklungsübersicht, Entwicklerdokumentation, Roadmap, Mainpool und Backlog wieder separat in der Seitenleiste, außerhalb von Haus & Mehr. Vier Hauptgruppen und alle 25 Routen unverändert. Gemeinsames Inventar aktualisiert; keine Designintegration, Bridge .101 und Schema37 unverändert. .15.000 Nutzer bestätigt Menüanzeige; Plan .72; reale .001-Abnahme offen.

## 0.0.15.000 – Haus & Mehr: vier fachliche Menügruppen (privater VM-Kandidat)

Einheitliches Menüinventar für Seitenleiste und Startübersicht, 25 unveränderte Routen; vorhandene Faltungen, Formulare, Einstellungen, Querverweise und Funktionen erhalten. Erkennen & Verstehen, Konfigurationen, Gestaltung, System & Wartung. Systemübersicht bleibt einmal unter Haus & Mehr im Systembereich. Design Lab erhält statisches DE/EN-Inventar, keine Integration. SQLite 37, Bridge .101 unverändert; .14.001 Nutzer-Sichtabnahme PASS. Plan .71; VM-Abnahme offen.

## 0.0.14.001 – Originale Klima-Namensmerkmale und absolute Feuchte (privater VM-Kandidat)

Originale Namensprädikate aus HA-State-/Registry-Snapshot für Klima und Wetter; keine Rohtexte. Native absolute Feuchte g/m³, keine Umrechnung. Vorhandene Faltung kennzeichnet Nachweis. DB36→37, Bridge .101. .14.000 Nutzer-Teilabnahme PASS; Plan .68.

## 0.0.14.000 – Raumklima und Messquellen (privater VM-Kandidat)

Originale Klima-Messgruppen und primäre/weitere Raumquellen einzeln nachvollziehbar; getrennte Geräte-/Wettertemperaturen, Feuchte und Druck. Private Faltungen, typisierte Messwerte und Quellenzeit; keine neue Auswahlregel, HA-Abfrage oder Aktion. 0.0.13.000 Nutzer-Teilabnahme „pass“. DB36, Bridge .101; Plan .66.

## 0.0.13.000 – Anwesenheit und Belegungsquellen (privater VM-Kandidat)

Neue Hauptbaustelle: ursprüngliche HA125-Personen-/Tracker-Auswertung und technische Belegungsquellen konkret nachvollziehen, HA-Meldung, Zuordnungsgrund und Quellenzeit getrennt. Private Faltungen, keine neuen HA-Abfragen, Historie oder personenbezogenen Exporte. 0.0.12.138 Unterstützung Nutzer-PASS als Teilabnahme. Korrigiertes Versionsschema x.x.xx.xxx; DB36, Bridge .101. Plan .64.

## 0.0.12.138 – Projektunterstützung: PayPal-Spendenlink, QR und Layout (privater VM-Kandidat)

Realer .137-Screenshot: verschachtelte Spalten und Textumbrüche. Zahlungsdaten lokal als volle Textzeilen korrigiert. Bestätigter gehosteter PayPal-Spendenlink und mitgelieferter lokaler QR-Code; E-Mail als Rückfall. Kein Zahlungsauftrag in NEXT, kein automatischer externer Abruf. Lokaler Chromium-Test DE/EN auf fünf Breiten. DB36, Bridge .101; Plan .63.

## 0.0.12.137 – Projektunterstützung: kompakte Kopierdaten (privater VM-Kandidat)

Realer .136-Screenshot: Eingabefelder abgelehnt. PayPal und Bankverbindung als kompakte Textzeilen mit Kopier-Schaltflächen, lokaler Zwischenablage und klarer manueller Rückfallmeldung. Keine externe Zahlungsanbindung, keine neuen Datenquellen oder API-Pfade. DB36, Bridge .101. Plan .62.

## 0.0.12.136 – Projektunterstützung: Banküberweisung (privater VM-Kandidat)

Neben PayPal jetzt vom Projektinhaber bestätigte Bankverbindung mit kopierbaren Feldern für Kontoinhaber, IBAN, BIC und Verwendungszweck. Betrag frei wählbar, keine Zahlung in NEXT, kein PayPal.Me, keine zusätzliche externe Verbindung oder Zahlungs-/Lizenzlogik. DB36, Bridge .101 und vorherige Fachfunktionen unverändert. Plan .61.

## 0.0.12.135 – Projektunterstützung: PayPal-Empfänger (privater VM-Kandidat)

Vom Projektinhaber mitgeteilte Empfängeradresse, manuell zu kopieren; isolierter externer PayPal-Startlink. Kein Checkout, kein Zahlungsvorgang, kein SDK, keine Hausdatenübertragung. DB36/Bridge .101 und .134 UI/.133 Klassifikation erhalten. Plan .60.

## 0.0.12.134 – Core-Oberfläche: acht .132-VM-Rückmeldungen (privater VM-Kandidat)

Systemstand einmal zentral unter Haus & Mehr, Hilfe zuerst, Unterstützung dort untergeordnet; kompakte Faltungen, Innenabstände, Navigationsschaltflächen und beschriftete Suchfelder. Kein neues Zahlungsziel, .133 Klassifikation/DB36/Bridge .101 unverändert. Plan .59.

## 0.0.12.133 – Restklassifikation: Kontext, Diagnose, akustische Pegel (privater VM-Kandidat)

Native sun/zone als Astronomie/Standortzone. Vier exakte, zuvor unklassifizierte technische Endungen ohne widersprechende Metadaten als Diagnose/Backup; Frigate sensor.*_sound_level mit Registry-Provider separat unter Sicherheit, keine Detektion. 14 nachgebildete Fälle: acht erkannt, sechs offen; tatsächliche Restzahl nicht bestätigt. E_in/E_out/L1–L3 ohne belegte Dimension und unbestätigtes Haus-Template nicht erzwungen. Originalregeln, Korrekturen/Ausschlüsse, Fachaggregate, DB36, Bridge .101 und .132-Navigation geschützt. DE/EN-Hilfe, Plan .58. Reale VM-/Releaseabnahme offen.

## 0.0.12.132 – Core-Zwecknavigation (privater VM-Kandidat)

Erweitert gruppiert Hausverstand, Prüfen & korrigieren, Quellen & Dateien und Systemzustand & Diagnose. Kalender-Vorschau und optionale lesende HA-YAML-Abhängigkeitsprüfung getrennt von Knowledge. Prüfseite mit getrennten Befunden und direkten Links zu vorhandenen Fachprüfungen, keine automatische Auslösung manueller Aktionen. Bestehende Routen, Daten-/Prüfmechanismen, DB36 und Bridge .101 unverändert; DE/EN-Hilfe. .131 realer Screenshot: 14 unklassifizierte Prüfhinweise, 4 manuell klassifiziert; keine pauschale Reklassifizierung. Plan .57. Private .132 VM-/Design-/Releasefreigabe offen.

## 0.0.12.131 – Akustische Sicherheitsquellen und Klassifizierungsnachweis (privater VM-Kandidat)

Vorhandene sound-Geräteklasse herstellerneutral nach eindeutigen Endungen fire_alarm_sound, speech_sound und yell_sound verfeinert; allgemeiner Geräuschsensor bleibt sound, andere Klassen/Benutzerkorrekturen/Ausschlüsse geschützt. Eigene private Sicherheitsquelltypen, Zustand und belegte Beobachtungszeit, keine Alarm-/Brand-/Einbruchsfeststellung. Prüfseite: getrennte Klassifiziert/Unklassifiziert-Zahlen sowie explizite Suche aller aktiven Entitäts-IDs, einschließlich ausgeschlossener; max. 64 pro Suche, vollständige Trefferzahl und wirksame Klassifikation mit Begründung. Keine zusätzliche HA-Abfrage, keine neue Export-/Schreib-/Bedienfunktion. DE/EN-Hilfe/FAQ, DB36/Bridge .101, Plan .56. Reale .130/.131 GUI-Abnahme offen.

## 0.0.12.130 – Prüfen & korrigieren (privater VM-Kandidat)

Zentrale Prüfübersicht auf Startseite und vor den Einstellungen; bestehende Klassifizierungs-, Registry-, Energie-/Recorder-, Batterie-, Zigbee- und Updatebefunde. Filterbare konkrete Klassifizierungs- und Bereichshinweise; fehlende HA-Bereiche nicht automatisch Fehler. Doppelanzeige der Klassifizierungsgruppen korrigiert, direkter Quellensprung. Binärsensor device_class tamper → Sicherheit/Manipulation, eindeutiger _tamper-Namensfallback nur ohne belegte Klasse; Benutzerkorrekturen und andere Klassen bleiben vorrangig. DE/EN-Hilfe und FAQ. Keine neue HA-Abfrage durch die Prüfseite, keine Schreibaktion, keine neue Rechteverwaltung. DB36/Bridge .101; Plan .54; reale .130 VM-GUI offen.

## 0.0.12.129 – Native Zigbee-Prüfbefunde (privater VM-Kandidat)

Originale native Befunde zu LQI, Offline, Batterie, Interview und Unterstützung; konkrete native Gerätenamen und Messwerte ausschließlich in ausdrücklich geöffneten privaten technischen Details. Zwei direkte Quellensprünge, feste Befundquellen, Kennzeichnung nicht darstellbarer Namen und Snapshotzeit. Verbindungsabbruch, Neustart und Registrywechsel liefern keine alten Gerätebefunde. Keine zusätzliche Abfrage, keine Reparatur, keine neue Regel; SQLite enthält weiterhin nur Aggregate, Exporte unverändert. DB36, Bridge .101; Plan .50. Private VM-GUI offen.

## 0.0.12.128 – Originale Aktor-, Fahrzeug- und Kalenderquellen (privater VM-Kandidat)

Originale Licht-/Schaltergruppen (native und geschaltete Leuchten, Helligkeit, Hilfsquellen), Cover-Zustände und belegte Positionen, separate Bewegung/Hilfsquellen, Fahrzeug-Quellzähler und technische Kalenderverfügbarkeit. Fünf direkte private Knowledge-Quellensprünge, Fahrzeug-Quellenübersicht ohne eindeutige Population; keine Kennzeichen-/Termininhalte. Unveränderte Originalregeln, Aggregate, Diagnoseexporte, DB36, Bridge .101; keine neue HA-Abfrage, keine Steuerung, keine Kalenderaktion. DE/EN-Hilfe aktualisiert. Plan .48, private VM-Abnahme offen.

## 0.0.12.127 – Originale Öffnungs-, Sicherheits- und Situationsquellen (privater VM-Kandidat)

Konkrete Quellen aus den vorhandenen Originalanalysen: Kontakte, Garage, Warnungen, Detektionen, Sirenen, Frigate und weitere technische Gruppen; gemeldeter Zustand, belegter Zeitpunkt und zulässige Zählerwerte. Situationen mit Original-ID, Priorität, Bereich und tatsächlichen HA-Entitäten, fehlende Verweise kenntlich. Drei direkte Sprünge in unabhängige private Knowledge-Faltungen, DE/EN-Hilfe ergänzt. Keine neue Regel, keine Sicherheits-/Anwesenheitsfreigabe, keine Steuerung, kein neuer HA-Read; Aggregate, bestehende Exporte, DB36 und Bridge .101 unverändert. Plan .47, VM-Abnahme offen.

## 0.0.12.126 – Anwenderhandbuch und FAQ (privater VM-Kandidat)

Neue integrierte Hilfe & FAQ: 15 DE/EN-Fachanleitungen mit konkreten Schritten und 36 Fragen, Suche, Einzelfaltungen, direkte Hilfesprünge. Energie, Recorder, Heizung/Programme, Aktoren, Klima, Wasser, Sicherheit, Batterien/Funk, Haushalt, Sicherung und Diagnose. Technische Dokumentation bleibt separat. Keine Fachlogik-, DB- oder Bridge-Änderung (DB36, Bridge .101); keine HA-Schreiboperation. .125 realer Teilbeleg direkter Hauszähler, Periodenhistorie/GUI offen. Plan .46.

## 0.0.12.125 – Manuelle kWh-Hauszähler unabhängig vom HA-Energy-Dashboard (privater VM-Kandidat)

.124 Realdiagnose: neue cumulative kWh-Quelle und Recorder-Katalog erkannt; manuelle Hausrolle nur als W interpretiert, kein Recorder-Kandidat. Separate explizite W-/kWh-Rollen, vorhandene Revision/Import/Backup; DB35→36 erhält alte W- und Gerätezuordnungen. Nur qualifizierter direkt zugeordneter Hausenergiezähler unabhängig von HA-Energy auswählbar. Keine fehlenden Richtungen als Null, keine Rückrechnung, originales Recorder-/Periodenverfahren unverändert. Bridge .101, read-only HA. Plan .45; VM offen.

## 0.0.12.124 – Hausbilanz: konkrete Quellen ohne PIN-Voraussetzung (privater VM-Kandidat)

.123 Realexport bestätigt ein Richtungskanalpaar ohne Live-Energieeinheit; Katalog nicht angefordert. Beim Öffnen der Hausbilanz lädt die bestehende private Detailprojektion die vorhandenen Quell-IDs und Kandidaten direkt im Abschnitt. Neu: einzeln beobachtete Richtungskanäle auch ohne Gegenkanal getrennt prüfen; exakte Recorder-Metadaten und Rollen separat. Keine aus Nullwerten oder Abwesenheit abgeleitete Netz-/Hausrolle; keine neue Energie-/Periodenberechnung, keine PIN-/HA-Schreibaktion. DB35, Bridge .101 und drei Aggregatexporte unverändert. Plan .44, private VM-Abnahme offen.

## 0.0.12.123 – Knowledge-Fachbereiche ein-/ausklappbar (privater VM-Kandidat)

Alle bestehenden 24 Knowledge-Fachblöcke und die drei separaten Werkzeuge initial geschlossen, einzeln aufklappbar; Status/Aktualisieren oben, Prüffallzahl, Statistikprüfhinweis und fehlende Hausbilanz sichtbar am zugehörigen geschlossenen Titel. Technische flache Quellen-, Heizungs- und Raumdetailblöcke erhalten stabile native Faltungen; geöffnet/geschlossen bleibt bei validierter Aktualisierung erhalten, vorhandene Batterie-/Zähler-/Statistik-Sprünge bleiben wirksam. DE/EN, keine neue Faltungspersistenz, keine Fach-, Abfrage-, DB35-, Bridge-.101- oder HA-Änderung. Plan .43, reale GUI-/VM-Abnahme offen.

## 0.0.12.122 – Richtungszähler und fehlende Hausbilanz (privater VM-Kandidat)

.121 Realexport nach nutzerseitigem Löschen: unplausible 774,85 kWh nicht mehr verfügbar; Stand 7,02 kWh unverändert, W-Teilwert 2,439 kWh separat, 15/16 gemessene Monatsslots. Native Kurzzeit-/Korrekturhilfe REAL NOT_RUN. Neuer privater Zähler-/Quellenbefund aus derselben Registry-Geräteidentität, originalen Richtungshinweisen, komplementären Kanalstämmen und exakt zugeordneten Recorder-Katalog-Metadaten. Fehlende/abweichende Live-Energieattribute und vorhandene HA-Energiezuordnung getrennt; DE/EN Hinweise, Native-Links, Kandidaten niemals automatisch als Haus-/Netzrolle oder kWh interpretieren. Offline-Replay .121 ergibt ein Paar mit zwei unbestätigten Kanälen und belegtem W-Kanal; HA-Energiepräferenzen nicht konfiguriert. Keine neuen HA-Abfragen, Quell-/Periodenberechnung, DB35, Bridge .101, Originalmodule und drei Aggregatexporte unverändert. Plan .42, private VM-Abnahme offen.

## 0.0.12.121 – Auffällige Einzelzähler: Statistikbefund, native Korrekturhilfe und Neuprüfung

.120 private Realdatei plus unabhängige HA-Statistikabfrage bestätigen Tagesdeltas und ausgeschlossenen Monatsbeitrag. Zwei beobachtete Fünf-Minuten-Intervalle je 6,81 kWh bei unverändertem Endstand 5,52 kWh entsprechen jeweils 81.720 W mittlerer Leistung, nicht bestätigtem Verbrauch. Begrenzte native 5minute-Gegenprobe bei zwei konsekutiven positiven Stunden mit gleichem Endstand, maximal vier bereits geprüfte Quellen und zwei Stunden je Quelle; DE/EN Befund, HA-Lokalzeit, native Statistikseite, Sicherungs-/Korrekturhinweise und explizite cache-frische read-only Neuprüfung. Keine Resetbehauptung, kein Ersatzwert, keine HA-Schreib-/Löschfunktion. Originalauswahl, Perioden, DB35, Bridge .101 und drei Aggregatexporte unverändert. Plan .41, private VM-Abnahme offen.

## 0.0.12.120 – Einzelzähler: automatische Ursachen- und Qualitätsprüfung (privater VM-Kandidat)

Realer .119 Befund: 774,85 kWh Recorder-Monatsänderung bei 7,02 kWh Stand und 2,439 kWh W-Teilwert. Automatische, begrenzte read-only Gegenprüfung derselben Statistik mit nativen Tages- und Stundenfeldern state/sum/change, abgeschlossene Kalendertage, UTC/DST, Einheit und beobachtete Rücksprünge; keine behauptete Resetursache. Nur markierte Monatsbeiträge aus Teilsumme ausgeschlossen, Rohwerte erhalten, niemals Hausverbrauch oder Ersatzschätzung. Verständliche DE/EN Hinweise, private Herkunftsdetails und vierter Einwilligungsexport; übrige Originalperioden, Auswahl, Overrides, DB35 und Bridge .101 geschützt. Plan .40, private VM-Abnahme offen.

## 0.0.12.119 – Einzelzähler-Plausibilität (privater VM-Kandidat)

.118 Recorder/Katalog REAL PASS; 13/13 Recorder- und 3 native Periodenslots. Auffälliger Monatswert 774,85 kWh bei aktuellem kumulativem 7,02 kWh. Generische, nicht korrigierende Prüfung ausschließlich passend verknüpfter total_increasing-Zähler; vollständige bereits validierte Recorder-Tagesdeltas und Abfragegrenze im privaten Detail und vierten Einwilligungsexport, bestehender begrenzter W-Historienpfad zusätzlich als Gegenprobe, nicht als Ersatz oder Fallbacksumme. Kein Fehler-/Reset-Nachweis allein aus dem Vergleich. Originalmodule, Overridevorrang, Rechenwerte, DB35, Bridge .101 und Schreibgrenzen unverändert. Plan .36, private VM-Abnahme offen.

## 0.0.12.118 – Recorder-Metadatenformat (privater VM-Kandidat)

Realer .117 Export 12:30 MEZ belegt 13/13 historische Tageswerte, 13 Monatsteilwerte, Recorder unavailable und leeren gefilterten Katalog. HA-API-Metadatenfeld statistics_unit_of_measurement wird im bestehenden Adapter auf Originalvertrag normalisiert (älteres unit_of_measurement weiterhin unterstützt); Anzeigeeinheiten nie als Statistik-Einheit angenommen, explizit widersprüchliche Dimensionen abgewiesen. Originalauswahl, Summen, Overrides, Historienfallback, Exporte, Cache, DB35 und Bridge .101 bleiben unverändert. Plan .34; .118 Realtest offen.

## 0.0.12.117 – Automatische Einzelzähler-Kanalzuordnung

Nutzerpräzisierung: Automatik normal, Overrides für Sonderfälle/Korrekturen. Der reale .116-Fachdiagnoseexport belegt drei Geräte mit konkurrierenden periodischen und kumulativen Messkanälen. Bestehende HA125-Auswahl mit begrenzter, herstellerneutraler technischer Kanalfamilien-Evidenz für mehrdeutige Quellen erweitert: bestätigte Geräte-ID, qualifizierter Messdimension-/Periodenvertrag, exakter Leistungs-/Zählerstamm und mindestens zwei belegte Periodentypen. Keine Namensähnlichkeit, Wert-/Null-Auswahl, Richtungsvermutung oder automatische Persistenz. Originalauswahl/-Summen, gültige und ungültige Overrides, Recorder- und Historienfallback, vier Exporte unverändert bzw. zusätzlicher automatischer Herkunftsnachweis nur privat. Read-only-Replay des echten .116-Exports: drei Tages- und drei Monatsquellen statt 0/1, 13 Recorder-Kandidaten unverändert. Bridge .101, DB35, Plan .32; private VM-Abnahme offen.

## 0.0.12.116 – Einwilligungsgebundene Beta-Fachdiagnose

Vierte, getrennte vertrauliche JSON-Exportvariante für Beta-Fehlersuche mit ausdrücklicher Einwilligung, DE/EN. Originale elektrische Quellen, native Messwerte und Zählerstände, Tages-/Monatswerte mit Auswahl- und Auswertungsgründen, Recorder-Katalog/Cache-Status, Batteriewerte sowie Wetter-/Sonnenereignisse aus bestehenden privaten Knowledge-Projektionen; keine neuen HA-Abfragen oder Periodenrechnung. Technische IDs können persönliche Namensbestandteile enthalten; Sonnenzeiten können den ungefähren Standort erkennen lassen. Keine frei benannten Geräte/Räume, Personen-/Tracker-Datensätze, GPS, Rohattribute, Secrets oder Vollbackup. Die drei vorhandenen aggregierten Exporte bleiben unverändert; keinerlei automatischer Upload. .115 Realexport Teilnachweis und Planrevision .30. Bridge .101, DB35 unverändert. Private VM-Abnahme offen.

## 0.0.12.115 – Originale Wetter- und Sonnenhorizontdetails

Originale Wetter-/Außenmesswerte und Sonne & Horizont in der privaten Knowledge-Detailansicht; HA125-native nächste Sonnenauf-/untergangszeit, quellenzeitgebunden, UTC-Sekunden im bestehenden SQLite-Attributvertrag. Keine neuen HA-Reads, Prognosen, Ortsdaten oder Geräteaktionen. Berechnete Astronomie von gemessener Einstrahlung/Helligkeit getrennt; DE/EN, unbekannt/stale fail-closed, keine Eventzeiten im Diagnoseexport. Planrevision 2026-11-27.28 enthält .114-Realteilbefund; Recorder und aktueller Bridge-Katalogabruf unbestätigt. SQLite 35, native Bridge .101, HA125 Originalmodule unverändert; kein zusätzlicher HA-Core-Neustart allein für .115.

## 0.0.12.114 – Kumulative QA-Wiederaufnahme und Konfigurationsanalyse-Sperrfehler

Erste vollständige Pytest-Ausführung seit .110 wieder möglich; zwei Bridge-Cache-Testfehler durch wirklich frische Extraktion ohne Bytecode-Erzeugung beseitigt (Bridge unverändert). Deterministisch reproduzierter HTTP-Sperrfehler der expliziten Konfigurationsanalyse korrigiert: Sperre endet nach abgeschlossener Auswertung, vor Antwortzustellung. Laufende Analysen bleiben weiterhin gegen Parallelzugriff geschützt; explizite Bestätigung, CSRF, Quellenprüfung und Stale-Entwertung unverändert. .111–.113 vollständig enthalten, keine neue Datenquelle, Funktionserweiterung, Rechteverwaltung, Geräteaktion oder Migration. DB35, Bridge .101. Vollständige Pytest-QA 927/927 PASS und echte lokale Chrome-for-Testing-Headless-Shell-Desktop-/Mobilprüfung des kumulativen Fachblocks PASS. Private VM-Testabnahme offen; kein Live-/Design-/Release-PASS.

## 0.0.12.113 – Originale HA125-Batteriegeräteübersicht (QA BLOCKED)

Originale Geräte-Gruppierung aus unverändertem HA125-Referenzmodul; native Batterie-Prozentwerte, binäre HA-Batteriewarnungen und explizites numerisches Batterieattribut aus bestehender Zustandsquelle. Keine Ableitung aus Spannung, Namen, Gerätealter oder Verlauf. Konflikte, null Prozent und warnungsbasierte unbekannte Prozentwerte korrekt getrennt. DE/EN-Fachansicht mit Quellzeit, Gerätesuche, Originalstatusfiltern und direktem Energie-Einstieg; nur aggregierte Übersichtsdetails ohne private Geräte-/Entitätsnamen. Keine neue HA-Abfrage, Aktoraktion, Rechteverwaltung, Prognose oder Datenmigration. Schema 35/Bridge .101; .111/.112 kumulativ. Pytest/Chromium blockiert, .110 bleibt VM-Referenz.

## 0.0.12.112 – HA125 Recorder-Statistikkatalog und Zuordnungsdiagnostik (QA BLOCKED)

Originaler HA125-Katalogparser und Original-Zuordnungsprüfung unverändert übernommen: Energie-Summen-/Leistungs-Mittelwertstatistiken getrennt, bestätigte/fehlende/falsche Messgröße/mehrdeutige Energiezuordnungen sowie bereits gewählte kumulative Einzelzähler. Metadaten-only über bestehende Recorder-Transportgrenze, nur bei expliziter Knowledge-Detailansicht, keine Boot-/Export-/Standardabfrage. Ein begrenzter Worker auf bestehender Session-Cache-Technik (900/60 s); externe Roh-IDs/Namen/Digests nicht in Anzeige oder Export. Keine neue Bindung, Periodenrechnung, Persistenz oder Geräteaktion. .111 kumulativ enthalten, Schema 35 und Bridge .101 unverändert; .110 bleibt VM-Referenz. Pytest und Chromium weiterhin nicht verfügbar. Kein VM-/Design-/Live-/Release-PASS.

## 0.0.12.111 – Originale Einzelzähler-Zeitwerte und Quellenbelege (QA BLOCKED)

Anwender bestätigt am 26.11.2026 die .110-Systemstatus-Sichtabnahme mit PASS; keine pauschale Fach-/VM-Freigabe. Originale private Zählerzeitwerte pro Anzeigeslot mit tatsächlicher Quell-ID, gemessenen Perioden, Recorder-Kandidat und getrenntem Watt-Verlaufsfallback inkl. Teilabdeckung und Diagnosegrund. Hausbilanz zeigt verwendete Quellen ohne private opaque Statistik-ID. Originalauswahl, Summen, Rollen, Cache und HA-Read-Grenzen unverändert; kein neuer HA-Read/Write, keine neue Speicherung oder Rechteverwaltung. Schema 35, Bridge .101 unverändert. Reale Recorder-/Fachabnahme offen. Vollständiger Pytest-Runner und lokale Chromium-Sichtprobe durch fehlende Umgebungskomponenten blockiert; .111 nicht installieren. Design-Lab/Live/Release unverändert gesperrt.

## 0.0.12.110 – Kompakter Systemstatus nach Originalvorbild (privater VM-Kandidat)

Versionen erhält HA125-inspirierte Produktbadges, Statuskacheln, belegte unabhängige Komponenten-/Datenquellen-/Registry-Zahlen und Original-Technologiechips. Bridge-Dateiversion, HA-Eintrag und Core-Neustart getrennt. Original-Integrations-/Capability-Evidenz aus vorhandener aktueller SQLite-Generation, inklusive Unterscheidung Registry-Erkennung und Zigbee-Laufzeitbefund. Fehlende/stale Belege nicht als Null oder bereit ausgeben. DE/EN responsive, bestehender Aktualisierungspfad und Links unverändert. Keine neue HA-Quelle oder Aktion, DB35 und native Bridge .101 unverändert. .109 Versionsansicht real im Anwenderscreenshot sichtbar, weitere Fachabnahme offen. .110 VM-Sichtabnahme offen.

## 0.0.12.109 – Haushalts-, Medien- und Kameraobjekte mit Original-Quellennachweisen (privater VM-Kandidat)

Private, unabhängig klappbare Knowledge-Details aus denselben HA125-Originalgruppen wie bisherige Summen: Haushaltsaktivität mit tatsächlichen Mess-/Aktor-/Gerätezustandsquellen und Originalschwelle, Medien-Hauptentität und Mitglieder, Kamera-Haupt-/Ersatzstreams und Originalrang nur bei vollständiger Evidenz. Lesbare Quellzeit, max. 256 sichtbare Mitglieder pro Bereich bei echten Gesamtzahlen; fehlende Einheit/Ränge ehrlich nicht belegt. Keine Bilder, Titel, Rohattribute, neuen HA-Reads, Aktionen, Identitäten im Diagnoseexport oder neue Datenhaltung. DB35 und Bridge .101 unverändert. .108-Realbeleg: unabhängige Energiequellen/Einzelzählerslots bestätigt, Recorder-Zeitwerte und vollständige Hausbilanz offen. .109 VM-Abnahme offen.

## 0.0.12.108 – Energieauswertung ohne HA-Energy-Dashboard (privater VM-Kandidat)

Realer .107-Logbefund 26.11.2026 19:11:37: HA-Energiekonfiguration nicht vorhanden (not_found). Positiv bestätigte Abwesenheit generationengebunden von unbestätigtem Abruf und erfolgreicher leerer HA-Konfiguration unterscheiden (DB34→35, additiver Status). Originale Einzelzähler-/Perioden-/Recorder-/Historienauswertung auch ohne konfigurierte HA-Energy-Quelle; informative Teilsumme, nicht Hausverbrauch, Überlappung unbestätigt. Tatsächlich zugeordnete Haus-/Netz-/PV-/Batteriekanäle ausgeschlossen, kein implizites Null-/Namensmapping. Expliziter direkter Haus-Wattzähler bleibt unabhängig, abgeleitete Hausbilanz und Haus-kWh ohne Topologie weiterhin unbekannt. DE/EN klare Statusmeldung und keine Warnung bei not_found; unverifizierter Read bleibt fail-closed. Native .101 Bridge, Geräte-/HA-Schreibgrenzen und Design-Lab unverändert. Reale VM-Abnahme offen.

## 0.0.12.107 – HA-Energiequellen: robuster Abruf und direkte Messung (privater VM-Kandidat)

Realer .106-Export: 94/94 qualifizierte aktive Messquellen, HA-Energiepräferenzen unbestätigt, keine Rollen/Recorder-Auswahl. Konkrete Transportfehler lokal reproduziert: auf passende Antwort statt nächsten Frame warten (12 s Gesamtbudget, max. 16 Frames, ein read-only Request); feste DE/EN-Startmeldungen für erfolgreiche Übernahme, fehlende Konfiguration, Ablehnung, Timeout und invaliden Reply. Tatsächlicher VM-Fehlercode bisher unbekannt. Explizit gebundener, gültiger direkter Haus-Wattzähler unabhängig von optionalen Präferenzen; unbekannte Topologie blockiert weiterhin abgeleitete Bilanz, kWh/Recorder und aggregierte Gerätewerte. Sichtbarer HA-Energiequellenstatus und Link zur vorhandenen Zuordnung. Keine automatischen Bindungen, keine HA-Schreiboperation. DB34, native Bridge .101, Design-Lab unverändert; VM offen.

## 0.0.12.106 – Klappbare Fachblöcke unter Entwicklung (privater VM-Kandidat)

Alle acht bestehenden Fachblöcke der technischen Entwicklungsübersicht sind unabhängig auf- und zuklappbar und beim ersten Laden geschlossen. Native details/summary, vollständige Überschrift, sichtbarer Richtungspfeil, Tastatur/Fokus und schmale Darstellung. Bestehende Inhalte, Live-Datenfelder, Tabelle, Planungslinks und Quellpfade unverändert; keine neuen Abfragen, Speicherung oder Logik. Schema 34, Bridge .101 und übrige Fachansichten unverändert. Nur private VM, keine Design-Lab- oder Live-Freigabe.

## 0.0.12.105 – Originale Energiemessgeräte und Messkanäle (privater VM-Kandidat)

HA125-Gerätegruppierung nach tatsächlicher Geräte-ID; elektrische Leistung, Energie, Strom, Spannung, Diagnose und unbestätigte Zählerkanäle getrennt. Wirksame Klassifizierung statt zweiter Klassifizierung; native Einheiten und Werte ohne Verbrauchs- oder Verdrahtungsbehauptung. Fehlende/konfligierende Dimension, offline und Namens-Richtungshinweise ehrlich gekennzeichnet. Optionales privates Leaf mit Originalvalidierung und begrenzter Ausgabe, gleiche akzeptierte Generation, unabhängig von HA-Energy-Präferenzen; keine zusätzliche HA-Abfrage oder Schreiboperation. DB34 und native .101 unverändert. Keine Design-Lab-, Steuerungs-, Live- oder Releasefreigabe.

## 0.0.12.104 – Originales Raumverständnis und konkrete Klassifizierungsprüfung (privater VM-Kandidat)

HA125-Understanding mit deduplizierten erkannten Objekten, vorhandenen Raumfunktionen und getrennt belegter Klassifizierungsqualität. Private konkrete Kandidaten (unklassifiziert/niedrige Konfidenz), vollständige wirksame Nutzerkorrekturen nicht erneut als offen; separate Originalkategorie-Diagnose bleibt bestehen. Exakte Original-Klassifizierungsbegründungen aus dem bestehenden Classifier-Snapshot in DB34 (additiv); fehlende historische Begründungen unbekannt, automatische Begründung niemals als manuelle ausgeben. Bestehende schlichte Knowledge-Detailansicht mit direktem Zugang zur Klassifizierung; keine HA-Abfrage, Aktion, Rechteverwaltung oder Designänderung. Anwender bestätigt: native HA-Reparatur erscheint und verschwindet nach Core-Neustart; Bridge-Installations-/Neustartblock REAL PASS. Native .101 unverändert, übrige Fach-VM-Abnahmen und getrennte Freigaben offen.

## 0.0.12.103 – Zentrale Heizprogramme aus HA125 (privater VM-Kandidat)

Herstellerunabhängige, explizite Zuordnung vorhandener HA-button.* für Automatik, Absenkung und Urlaub; gemeinsame bestehende Heizprofil-Rückmeldung, exakte erwartete Zustände und Freitext nur als Hinweis. Sensorbestätigung oder bewusst ohne Bestätigung; Vorschläge aus aktuell kohärentem privatem Inventar, manuelle Zuordnung möglich. Supervisor-Vorschau und bestätigtes Speichern, Übernahme nach NEXT-Neustart. Knowledge zeigt nur unabhängig beobachtete Rollen; kein Tasterdruck, keine Aktivierungsfreigabe, keine eigene Nutzer-/Rechteverwaltung. DB33 und native .101 unverändert; reale VM-Abnahme offen. Design-Lab unberührt.

## 0.0.12.102 – Verständliche Heizungsrückmeldung und Inventar-Recovery (privater VM-Kandidat)

Reale .100-Teilabnahme: Installation, Neustartbenachrichtigung und HA-/NEXT-Neustart gemeldet; geladener .96-Eintrag und aktueller Katalog im Export belegt. Formularfelder für HA-Quellen, OpenCCU und Heizungsrückmeldung getrennt, responsive Abstände, DE/EN-Hilfe, Beispiel-Placeholder. Keine Konfigurationsänderung oder automatische Zuordnung. Realer stale-Befund 1337 aktive/1335 klassifizierte Entitäten: nach tatsächlicher Membership-Änderung bei aktiver Klassifizierung bestehenden GET/WS-Abgleich erneut auslösen; unvollständige gepufferte Startgeneration nicht ready. Kein Polling, keine Änderung normaler State-Updates. App .102, native .101 bytegleich, DB33 unverändert; reale kumulative Abnahme offen. Design-Lab unberührt.

## 0.0.12.101 – Originale native Kalendervorschau (privater VM-Kandidat)

Originale HA125-Kalendersemantik (sechs AST-identische Funktionen und Iconliste) und lesender CalendarEntity-Provider: ausdrückliche Quellenwahl, 7/14/30 Tage in HA-Zeitzone, begrenzte parallele Abfragen, echte Leer-/Teil-/Fehlbelege. Native Bridge .101; bestehender Reparaturheartbeat signalisiert nur angeforderte Vorschau, JSON unverändert. Exakte technische Credential-/Versions-/Scope-/Generation-Prüfung, flüchtige Anzeige, keine Terminpersistenz, keine HA-Aktion. DB33 unverändert. Einmaliger manueller HA-Core-Neustart nach Bridge-Update; kumulative reale VM-Abnahme .87–.101 offen. Design-Lab unverändert.

## 0.0.12.100 – Originale Räume, Smart Collections und Energiezuordnungen (privater VM-Kandidat)

HA125-Raumpresenter: 11 AST-identische Hilfsfunktionen, originaler Gruppierungsblock, originale Smart Collections byteidentisch. Private, lesende Detailansicht auf derselben akzeptierten Registry-/State-/Classifier-Generation; reale Räume, Etagen, Gerätezusammenhänge, Nutzerbezeichnungen, erkannte Gruppen, aktive Leuchten/offene Kontakte, Belegstatus. Namen nur flüchtig, keine Steuerreferenzen im Ergebnis, keine Detailidentitäten im Knowledge-Diagnoseexport. Energiefluss-Rollen und Geräte-Periodenzähler als explizite, revisionsgebundene Einstellungen; ursprüngliche Auswahl, gleiche Gerätebindung, Einheiten und Mehrdeutigkeitsprüfung; originale Zählerdiagnose. Importvorschau und Konfigurationsfelder, additive DB32→33. Kalendereinträge als Quellen erkannt; echte Termininhalte erfordern den originalen freigegebenen nativen Ingest und bleiben offen. Native Bridge .96, Design-Lab, HA-Aktionen, vorhandene HA-Konfiguration und Live unverändert. Kumulative private VM-Abnahme .87–.100 offen; Rückfall nur mit Vor-Migrations-Sicherung.

## 0.0.12.99 – Originale Klassifizierungsqualität (privater VM-Kandidat)

HA125-Original `status/quality.py` (nur stiller Loggerimport) und exakte Statuskategorie-Deklaration aus `status/entities.py` in bestehendem SQLite-Lesesnapshot. Eindeutige Union Registry/aktiver State, Original-Aufteilung klassifiziert/unklassifiziert/ausgeschlossen/ohne State, Quote, Konfidenz, Prüfkandidaten und sieben begrenzte Gruppen. Registry-only-Ausschlüsse nach allen vier bestehenden Originalregeln. Separates State-only-, unknown-/unavailable- und Registry-enabled/-disabled-Evidenzmodell, keine Defektbehauptung. Original-Statuskatalog als reine Diagnose; gültige NEXT-Korrekturen und fachliche Kategorien unverändert; tatsächliche effektive Klassifikation und Original-Prüfhinweis getrennt. Fehlende/wechselnde Registry- oder Klassifikationsevidenz liefert unbekannt. Normierte Plattform-Zuordnung nur in der akzeptierten flüchtigen Registry-Generation, keine neuen Rohdaten, DB-Migration, HA-Anfragen, Steuerung oder Rechtefunktionen. Historischer Vergleich 2763/1315/15/1433, 98,87 %, 7 Gruppen identisch nach Abgrenzung der astronomischen Zusatzquelle; 1 zusätzliche gültige effektive NEXT-Kategorie als Original-Prüfhinweis. DB32 und native Bridge .96 unverändert; VM .87–.99 offen. Design-Labor nicht betroffen.

## 0.0.12.98 – Originale Registry-Konsistenz und Konfigurationsreferenzen (privater VM-Kandidat)

HA125-Originale `configuration_health.py`, `consistency_base.py` und vorhandene Original-Gerätehierarchie. Reproduzierter .97-Fehlbefund: in Registry existierende Entität ohne State wurde als fehlende Override-Referenz gezählt. Vollständiger akzeptierter Registry-Snapshot plus aktiver State-Katalog im selben SQLite-Lesefenster: aktivierte Entity-/Device-Overrides und Entity-/Device-Ausschlüsse, getrennte fehlende IDs, Registry-only und State-only; kein automatisches Bereinigen. Strukturelle Area-/Device-/Parent-Referenzen, Selbstreferenzen/Zyklen, Mehrbereichs- und originale Namenshinweise beim bestehenden Registry-Abruf, begrenztes Aggregat ausschließlich im Prozess; keine privaten Namen gespeichert/ausgegeben. Keine neue Abfrage, Timer, Datenbankmigration, Rechte- oder Geräteaktion. Stale und Generationwechsel entwerten Prüfung, übergroße optionale Konsistenzquelle blockiert keine anderen Daten. Historischer Vergleich 20 Areas/198 Geräte/2763 Entitäten, zehn geprüfte Original-Kategorien und Hierarchietiefe identisch. Weitere reale/optionale Quellen (Person-Registry, Geräteklassen-Bereichsprüfung, HA-Laufzeit-YAML, zentrale Profilkonvergenz, Hydraulik, Versionshistorie) nicht behauptet. DB32 und Bridge .96 unverändert; .87–.98 kumulative VM-Abnahme offen. Design-Labor bleibt außen vor.

## 0.0.12.97 – Originale Szenen-/Templatebindungen, Heizprofilprüfung und Fenster-Heizungs-Lernen (privater VM-Kandidat)

CORE-013: exakte Registry-Unique-ID-Gleichheit für Template-Producer und Szenen; ausschließlich in-memory HMAC-Vergleichsnachweise aus der bestehenden Registry-Aufnahme, bei Stale/Reconnect entwertet, keine Roh-Unique-IDs oder Hashes in SQLite/API/Logs. Originale Licht-/Szenenbeziehungen einschließlich Snapshot-Gruppenmitgliedern und statischer gemeinsamer Switch-/Light-Ziele; keine physische Zuordnung oder Geräteaktion. Lesende Original-Heizprofil-Skriptprüfung und wörtliche Rückmeldereferenzen, keine erfundene Bindung oder Konvergenz. Fenster plus Thermostat im selben bestätigten Raum am Minimum: Originalhypothese mit typisierten Einheiten und aktuellen Beobachtungszeiten. Echtes HA-last_changed (nicht last_updated oder receipt time) für offene Kontakte; originaler Episodenreducer automatisch am vorhandenen GET/WS-Barrier und bei betroffenen State-Batches, maximal 128 cases x 32 Episoden, dedupliziert, quittierter Quellstand, kein Poll. DB31→32 additiv, aktuelle Marker bei Neustart gelöscht, Historie privat erhalten; alte Sicherung vor Update erforderlich. Keine automatische YAML-Speicherung oder HA-Mount-Lesung, kein Serviceaufruf, Bridge .96 unverändert, keine Design-Lab-Änderung. Reale VM-Sammelabnahme .87–.97, native HA-Updates-Sichtprüfung und echte Profilkonvergenz offen.

## 0.0.12.96 – Originaler Abhängigkeitsgraph und native HA-Neustartanzeige (privater VM-Kandidat)

Der bestehende .89-Reparaturmonitor nutzt zusätzlich den nativen HA-Systemstatus-Helper bei tatsächlich bestätigtem Neustartbedarf, sobald .96 geladen und die HA-Version kompatibel ist. Keine neue Update-Entität, kein Core-Neustartbefehl, kein weiterer Poll. Erstinstallation ohne geladene Integration: vorhandene persistente Benachrichtigung bleibt. Bridge .96, exakter .89-Payload weiter als Eigentumsreferenz zugelassen. Originale statische CORE-013-Quellreferenzen: leere Auswahl = Registry-Inventar; bis zu fünf ausdrücklich bereitgestellte YAML-Dateien, niemals HA-Mount lesen, Includes/Secrets/Aliase nicht auflösen. Einmalige lokale Auswertung über vorhandenen Ingress/CSRF; keine Rohdatenpersistenz, keine Aktion, nur belegte IDs und abgegrenzte Snapshot-Ausgabe. Originale Ventilschutz-Koordination nutzt denselben Graph-/Registry-Snapshot; beliebige Automationsnamen können literal belegte Pumpenziele liefern, keine physische Zuordnung. Historischer manueller Klassifizierungsimport: 5 Korrekturen, 1315/1315 effektive Klassen exakt, vier frühere Abweichungen beseitigt; keine automatische Übernahme fremder Konfiguration. Vollständiger Template-Producer-/Profilkonvergenznachweis, installierte Versionshistorie und reale VM/Anzeige offen. SQLite 31 unverändert, Rollback .95 nur mit konsistenter App-/Bridge-/Optionssicherung.

## 0.0.12.95 – Originale zentrale Heizprofil-Rückmeldung und technische Quellzeiten (privater VM-Kandidat)

HA125 Original-Readback `confirmed_reading` (AST-identisch), originale Rückmelde-Domainverträge; bis zu drei getrennte explizite, optionale HA-Entitätsbindungen in vorhandenen Supervisor-Optionen (Profil, Betriebsmodus, Aktivierung). Bestehende authentifizierte GET/WS-Aufnahme transportiert nur die gebundenen aktuellen Zustände (max. 80 Zeichen, tatsächliche Quellzeit, keine ungebundenen freien Texte). Additive SQLite-Migration 30→31, höchstens drei private aktuelle Texte; bei Neu-/Umbindung/Start löschen, Reconnect und Ausschlüsse beachten. Native Presets aus vorhandener HA-Options-Evidenz in originaler Thermostat-Rückmeldung, keine Abbildung auf zentrale Rollen. Aktuelle technische HA-Beobachtungszeit zu vorhandenen Detailwerten und Updateversionen, lesbar lokal; keine installierte Versions- oder Zustandsänderungshistorie erfunden. Kein HA-Schreibweg, keine neue Rechtefunktion, keine zusätzliche HA-Abfrage, keine Graph-/Ventil-/Profilkonvergenzbehauptung. Nativer Bridge-Payload .89 unverändert. Reale VM .87–.95 und native Updates-Neustartaufforderung offen; Rollback .94 nur mit konsistenter Vor-Migrations-Sicherung DB30.

## 0.0.12.94 – Originale Heizungsrückmeldung und Ventilschutz (privater VM-Kandidat)

HA125: drei unveränderte Originalmodule und extrahierte optionale Audit-Prüfung. Im bestehenden privaten Knowledge-Detailfenster: Thermostatmodus/HVAC-Aktion, Sollwert in explizit belegtem °C und lesbare Quellzeit; logische OpenCCU-Kanal-/Thermostatlinks mit gewahrt unvollständiger Quellenabdeckung, keine Aussage zur physischen Verdrahtung oder nicht belegten Kanalbelegung. Konfigurierte Ventil-/Pumpenschutztermine, ursprüngliche 5-Minuten-Vorlaufempfehlung und Pumpensimulation, kein bestätigtes Ende oder Abschaltzeitpunkt, keine HA-Aktion. Zentrale Profilbindung und native Preset-Texte sowie Original-YAML-Graph fehlen in NEXT; daher keine bestätigte Profilkonvergenz oder Automationszuordnung. Nur vorhandene SQL-/Provider-Evidenz, kein zusätzlicher Abruf, Export unverändert. Bridge .89/DB30 unverändert. Kumulative VM-Abnahme .87–.94, native HA-Updates-Neustartnotiz offen; Rückfall .93 mit konsistenter Sicherung.

## 0.0.12.93 – Originale Wasser-, Heizungs-, System-, Netzwerk- und Updatedetails (privater VM-Kandidat)

HA125: 23 bereits portierte Originalfunktionen erneut AST-identisch verifiziert; privates optionales Knowledge-Detailfenster zeigt echte Einzelquellen, mehrere Füllstands-/Tiefensensoren separat, Pumpen/Relais getrennt, Thermostat-Soll-/Istwerte, native Einheiten, Ventil-/Diagnose-/Profilzustände, System-/Netzwerkgruppen und HA-Updatestatus. Zwei explizite Update-Versionsattribute im vorhandenen begrenzten Attributspeicher (max. 24 Zeichen, unterstützte Zahlen-/Release-/Hexdarstellung; andere Formate unbekannt), keine Versionsableitung. Fehlende Quellzeit entwertet alte Detailbelege; unabhängige Quellen bleiben im Detail sichtbar. Bestehender GET-Read und Eventrefresh, keine zusätzlichen HA-Abfragen, keine Steuerung, Export weiterhin ohne Einzelwerte/IDs/Versionen. Bridge .89/Schema30 unverändert. Reale VM-Abnahme, Native-Updates-Neustartaufforderung sowie weitere Originalfachparität offen. Rückfall .92 mit konsistenter Sicherung.

## 0.0.12.92 – Originale Anwesenheitshistorie und Occupancy-/Öffnungsdetails (privater VM-Kandidat)

HA125: zwei AST-identische Recorder-Übergangsfunktionen; abgeleitetes „seit“ nur mit belegtem Wechsel aus anderem bekannten Zustand, keine Dauer aus Fenstergrenze oder HA-Zeitstempel. Ausschließlich aktuell klassifizierte, nicht ausgeschlossene person-Entitäten, 30-Tage-Abfrage, maximal 128 Personen / 16 pro Lesebatch, ISO und kompaktes HA-Format, Sitzungs-/Quellstandsprüfung. Privater lesender Detailpfad mit sichtbarem asynchronem Status, lokal lesbarer Zeit, keine Historienpersistenz; Diagnose nur aggregiert und Cache-only. Originale technische Raumbelegungs- und Gesichtserkennungsquellen als Zähler, Garagentorposition nur aus eindeutiger Kontakt-/Status-Evidenz, Öffnungswarnungen aktiv/unaufgelöst. Keine Hausabwesenheits- oder Steuerfreigabe. Bridge .89 und DB30 unverändert; kein zusätzlicher Core-Neustart allein wegen .92. Reale HA-Recorder-, Native-Updates- und kumulative VM-Abnahme offen. Rückfall .91 mit konsistenter Sicherung.

## 0.0.12.91 – Originale Hausenergiebilanz und Leistungsverläufe (privater VM-Kandidat)

HA125: zehn AST-identische Originalfunktionen für Hausverbrauch, unabhängige Recorder-Perioden und W-Historie. Direkter Hauszähler oder vollständige konfigurierte Richtungsbilanz; fehlende/mehrdeutige Quellen bleiben unbekannt. Externe Statistikreferenzen nur über exakten Abgleich der bereits gespeicherten opaken HA-Energy-Referenz; keine Roh-ID-Ausgabe. Separate historische Watt-Schätzung für fehlende Messperioden, Teilintervalle und Abdeckung; gemessene kWh haben Vorrang, keine Addition zur Hausbilanz. Fester GET-Lesepfad, bedarfsgesteuerte Wellen bis drei der maximal 16 ausgewählten Quellen, höchstens drei einzelne Monats-Retries, je Antwort 2 MB, sitzungs-/tagesgebundener Cache; keine Boot-/Export-Abfrage. Getrennte DE/EN-Anzeige. Bridge .89 und DB30 unverändert, kein zusätzlicher Core-Neustart allein wegen .91. Native Updates, reale VM-Abnahme und noch fehlende Original-Detail-/Occupancy-Ketten offen. Rückfall .90 mit konsistenter Sicherung.

## 0.0.12.90 – Originale Recorder-Einzelgeräteperioden (privater VM-Kandidat)

HA125-Original: Statistikmetadaten, vollständige HA-Ziviltagesintervalle (Zeitzone / Sommerzeit), unabhängiger Tageswert trotz Monatslücke, direkte Periodenzähler vor Recorder. Aus bestehenden eindeutigen Geräte-/Energiezuordnungen maximal 16 Kandidaten, zwei 8er-WS-Lesebatches, nur bei aktuellem Ereignisstream und normaler Knowledge-Abfrage; keine Boot-/Export-Abfrage, keine HA-Serviceaufrufe, keine Recorder-Spiegelung. Originaler 300-s-Erfolg-/60-s-Fehlercache, genau ein begrenzter Worker, Sitzung/Zuordnung/Ziviltag gebunden; Ausgabe nur Teilsummen/Abdeckung und DE/EN-Status, höchstens sechs sichtbare Ergebnis-Nachprüfungen. Keine Hausverbrauchssumme, Watt-Historien-Schätzung oder aktuelle REAL-Abnahme. Bridge .89 und SQLite 30 unverändert; kein zusätzlicher Core-Neustart allein wegen .90. Rollback .89 mit konsistenter Sicherung. Native Updates, weitere Original-Detailketten und VM-/CI-/Live-Freigabe offen.

## 0.0.12.89 – Originale Raum-, Ressourcen- und Situationsketten (privater VM-Kandidat)

HA125 Originale: Klima/Heizung/Öffnungen in einem Raumkontext, Fahrzeugaktivität und native Zigbee-Batteriewarnung mit originaler Bezugsgröße. 13 exakt extrahierte Definitionen aus energy_monitored und energy_device_counters: beobachtete Einzelzähler, direkte Tages-/Monatszähler, ursprüngliche Mehrdeutigkeits-/Auswahlregeln, nur informative Teilsummen, keine Hausverbrauchssumme. Neue Auswertung nur bei kohärenter HA-Energiepräferenz; fehlende Daten bleiben unbekannt. Recorder-Kandidaten ohne Abfrage. SQLite 30 additiv (battery_known nullable; keine erfundene Migration alter Werte); state_class streng typisiert in bestehender Attributtabelle. Bridge .89 übernimmt HA125 native Repairs (15-s-Statusprüfung mit authentifiziertem minimalem GET, nur bei bereits geladener Integration); eigene persistente Benachrichtigung bleibt für Erstinstallation/Upgrade von .85. Einmaliger manueller Core-Neustart für neuen eigenen Payload erforderlich. Installer akzeptiert den exakten .85-Payload, Schreibumfang und keine Geräteaktionen unverändert. Native Updates vor Laden, vollständige Originalparität, reale VM-/CI-/Design-/Live-Freigabe offen. Rollback .88 mit konsistenter Sicherung vor Migration und vor Bridge-Austausch.

## 0.0.12.88 – Bridge-Recovery und originale Raumkontexte (privater VM-Kandidat)

Neustartnotiz vor Discovery; ereignisgebundene, begrenzte Bridge-Nachprüfung nach HA-Reconnect. Alte laufende Probe wird nach Unterbrechung verworfen, Installationshistorie bleibt. Kein zusätzliches Hintergrundpolling. Originale Raum-Aktivitäts-, Öffnungs-/Sicherheits- und Komfortkontexte aus einer SQLite-Lesetransaktion; nur Aggregate, keine IDs, keine Vollständigkeitsbehauptung. Originale Niederschlags- und kombinierte System-/Update-Situationen bleiben im Backend und Browser erhalten. Bridge .85, Installer, DB29, Originalbuilder und Geräteausführung unverändert. Native HA-Updates-/Reparaturanzeige vor Bridge-Laden und reale Abnahme offen.

## 0.0.12.87 – HA-Neustartbenachrichtigung (privater VM-Kandidat, Teilumfang)

REAL .86: erfolgreicher Start, Deinstallation und Neuinstallation laut Betreiber; erneuter Katalogabruf im Diagnoseexport bestätigt. NEXT übernimmt die feste persistente HA-Benachrichtigung nach Bestandsvorbild mit eigener ID, lokalisiertem Hinweis, begrenztem Retry und Entfernung bei Versions-/Eintragsnachweis. Kein Core-Neustart durch die App. Native Updates-/Reparaturen-Anzeige vor dem Laden der Bridge nicht über dokumentierten externen API-Pfad verfügbar; dieser Teil bleibt offen. Bridge .85, Installer, SQLite 29 und Fachlogik unverändert. VM-Abnahme offen.

## 0.0.12.86 – Lesbares Start- und Wiederverbindungsprotokoll (privater VM-Kandidat)

VM-Befund .85: S6-Start und WebSocket-Warnungen ohne nachvollziehbare Aktivierungsfolge. Eigener Lifecycle-Logger in DE/EN mit INFO-Meilensteinen unabhängig vom Diagnose-Loglevel; nur bestätigte Datei-, Registry-, Inventar-, Klassifizierungs-, Discovery-, Integrations- und Lesestatus. Zustandswechsel statt wiederholter Probe-Meldungen; typisierte HTTP-/Close-Codes ohne Rohfehler/Secrets. Aktueller Versionsabruf, persistierter früherer Nachweis und ausstehende Bestätigung bleiben getrennt; kein vollständiger Knowledge-/Steuerungsnachweis. Bridge .85, SQLite 29, bestehende Setup-/Retry- und Rechtepfade unverändert. Kein zusätzlicher Core-Neustart allein durch dieses App-Update. VM-Abnahme offen; Rückfall .85 mit konsistenter Sicherung.

## 0.0.12.85 – Automatische NEXT-Bridge-Einrichtung (privater VM-Kandidat)

Realer .84-Befund: HA-Eintrag geladen, ISO-Zeitstempel unlesbar, Discovery-Rückmeldung unklar. Original Supervisor-ConfigFlow übernimmt automatische Einrichtung ausschließlich eigener NEXT-Einträge; keine Löschung oder Ersetzung fremder Einträge. Bridge .85 meldet ihre laufende Version über den vorhandenen authentifizierten Lesepfad; erfolgreiche Beobachtung generationengebunden gespeichert, kein behaupteter Core-Boot-Zeitpunkt. Begrenzte Nachprüfung nach Discovery einschließlich aktueller Datenbereitschaft und einmaliger Wiederveröffentlichung bei beobachteter Flow-Erholung; lesbare lokale Zeitstempel und sichtbare Rückmeldung. SQLite 29 und Mount/Rechte unverändert. Einmaliger manueller HA-Core-Neustart für neue Bridge-Dateien; kein NEXT-Neustart erforderlich. Reale VM-Abnahme offen. Rollback .84 mit konsistenter VM-/HA-/App-Sicherung.

## 0.0.12.84 – Bridge-Statusprüfung und persistente Erfolgsnachweise (privater VM-Kandidat)

Realer .83-Befund: Dateien .81 aktuell, Discovery veröffentlicht, HA-Eintrag und Neustart nicht bestätigt, kein Katalogabruf. Statusprüfung liest den eigenen nativen HA-Flow und den domänengefilterten HA-ConfigEntry. Zeitgebundene Erfolge persistent pro Installationsgeneration; aktueller Zustand und Historie getrennt. Kein Neustart-/Versionsbeweis aus Flow/Discovery. Statuschecks beim Öffnen, Fokuswechsel und auf Anforderung, ohne Timer; DE/EN-Rückmeldungen. Bridge .81, Installer, SQLite 29, Mount und Steuergrenzen unverändert; HA-/VM-Abnahme offen. Rückfall .83 mit konsistenter Sicherung.

