## 0.1.00.32 – Mit echten Geräten geprüft

> 📦 **In diesem Paket:** alle Änderungen von 0.1.00.32 bis 0.1.00.32.

### ✨ Neu

- **Mehr Messwerte erkannt**, auch wenn Home Assistant nicht sagt, was gemessen wird: Feinstaub, Luftqualität, Radon, Regen, Blindleistung, Stromtarif, Entfernung, Ladezustand und vieles mehr.
- **Genauere Bezeichnungen** unter „Erkennen & Verstehen“, zum Beispiel „Feinstaub“, „Stromtarif“ oder „Heizung im Gerät“.
- **Kürzere Liste unter „Nachprüfen“:** HA Analyst fragt nur noch, wenn Name und Einheit wirklich nichts verraten. Deine eigenen Zuordnungen gelten weiter und haben Vorrang.

### 🔧 Behoben

- **Erkennung bleibt nicht mehr hängen:** Bei Geräten mit Namen wie „Filter clean status“, zum Beispiel an manchen Zigbee-Klimaanlagen und Luftreinigern, wurde HA Analyst mit dem Einordnen nicht fertig.
- **Heizung im Gerät ist keine Heizung:** Die Beheizung eines Akkus oder einer Satellitenschüssel zählt nicht mehr als Heizung im Haus.
- **Werte einer Wärmepumpe** gelten nicht mehr als Pumpe, nur weil das Wort im Gerätenamen steckt.

## 0.1.00.31 – Geräte vieler Hersteller richtig erkennen

> 📦 **In diesem Paket:** alle Änderungen von 0.1.00.24 bis 0.1.00.31.

> 🔄 **Nach dem Update:** „Heizung“ heißt jetzt „Heizung & Klima“. Das Warmwasser findest du bei „Energie“, die Ventilatoren bei „Heizung & Klima“. Deine eigenen Zuordnungen und Namen bleiben erhalten.

### ✨ Neu

- **Wetterstationen vieler Hersteller:** Ecowitt, Netatmo, Tempest, Davis, Bresser, Ambient Weather, Homematic IP, Tuya, KNX und weitere liefern von selbst die richtigen Außenwerte, auch wenn die Station aus mehreren Geräten besteht. Ohne Station gilt ein Fühler auf Balkon, Terrasse oder im Garten als Außenwert.
- **Mehr Gefahrenmelder:** Melder für Rauch, Kohlenmonoxid, Gas, Hitze, Glasbruch und Wasser, die Home Assistant ohne Geräteklasse liefert, etwa über MQTT oder KNX, stehen jetzt unter „Sicherheit“. Bei Rauch, Kohlenmonoxid und Wasser kommt auch die Nachricht, wenn du sie eingeschaltet hast.
- **Tore und Markisen:** Garagentor, Hoftor und Einfahrtstor gelten nicht mehr als Rollo. Du öffnest, stoppst und schließt sie einzeln. Auch Markise, Dachfenster und Lüftungsklappe bedienst du einzeln, „Alle Rollos“ bewegt sie nicht mit.
- **Mehr aus dem Alltag erkannt:** Müllabfuhr, Feiertage, Pakete, Pollen, Heizöl, Pellets, Poolwerte, Toner, Filter, Saug- und Mähroboter, Fahrzeuge und vieles mehr bekommen unter „Erkennen & Verstehen“ einen Namen und einen Bereich. Die Liste unter „Nachprüfen“ wird dadurch kürzer.
- **Selbst zuordnen:** Unter „Erkennen & Verstehen“ kannst du jetzt auch Rollladen, Markise, Garagentor und Tor wählen, falls HA Analyst danebenliegt.

### 👁️ Oberfläche

- **Heizung & Klima:** Der Bereich „Heizung“ hat überall einen neuen Namen. Hast du ihn selbst benannt, bleibt dein Name. Die Ventilatoren stehen jetzt dort unter den Thermostaten und nicht mehr beim Licht.
- **Warmwasser bei der Energie:** Speichertemperaturen und Sollwert stehen auf der Seite „Energie“ im Bereich „Warmwasseraufbereitung“.

### 🔧 Behoben

- **Fehlende Lampen, Raumwerte und Thermostate:** Ein einziges Gerät mit einem ungewöhnlichen Wert konnte einen ganzen Bereich leeren. Das passiert bei Lichtfarben als Text, fremden Temperatureinheiten und Betriebsarten als Text nicht mehr.
- **Weniger Fehlalarme:** Schwache Batterie, Test oder Stummschaltung eines Melders, Gaszähler, Regensensoren, trockene Pflanzen und der Wassertank eines Saugroboters gelten nicht mehr als Gefahr. „Batteriestand kritisch“ kommt nicht mehr für Hausspeicher, Auto, Handy, Tablet, Saug- und Mähroboter.
- **Offene Fenster und Türen:** Autotüren, Kühlschrank, Backofen, Briefkasten, Paketbox und Schranktür zählen nicht mehr mit. Eine Haustür, die Home Assistant nur als „Öffnung“ meldet, zählt als Tür.
- **Status-LEDs sind keine Lampen:** Die Leuchtanzeige von Access Point, Steckdose oder Luftreiniger geht bei „Ganzes Haus aus“ nicht mit aus.
- **Der richtige Fühler im Raum:** Vorrang hat der echte Raumfühler. Sollwerte, Pufferspeicher, Druckerdüsen, Wechselrichter und Höchstwerte sprechen nicht mehr für einen Raum, und Bodenfeuchte zählt nicht als Luftfeuchte.
- **Wetterwerte:** Die höchste Böe des Tages oder der Regen der Woche stehen nicht mehr an der Stelle des aktuellen Werts. Luftdruck in Millibar wird jetzt angezeigt.
- **Am richtigen Platz:** Kühlschrank und Backofen stehen nicht mehr bei den Thermostaten, Kindersicherung und Autoschloss nicht mehr bei den Türschlössern.

## 0.1.00.23 – Datenschutz, Verläufe und stabile Verbindung

> 📦 **In diesem Paket:** alle Änderungen von 0.1.00.10 bis 0.1.00.23.

> 🔄 **Nach dem Update:** Hast du schon eine Datei für die Fehlersuche oder eine Fachdiagnose erstellt, lösche sie und erstelle bei Bedarf eine neue. Ältere Dateien enthalten noch persönliche Angaben.

### ✨ Neu

- **Verläufe & Trends:** Unter „Haus & mehr“ vergleichst du Temperatur, Luftfeuchte, Verbrauch und andere Messwerte über Tage, Wochen, Monate und Jahre, auch mit dem Vorjahr oder einem zweiten Messwert. Die Werte kommen direkt aus der Langzeitstatistik von Home Assistant.
- **Fehler melden ohne Umwege:** Unter „Fehler erkennen & melden“ hängt die Datei für die Fehlersuche schon am E-Mail-Entwurf, zusammen mit deinen Bildern. Möchtest du sie nicht mitschicken, nimmst du das Häkchen heraus. Gesendet wird weiterhin nichts von selbst.
- **Fühler je Raum wählen:** Unter „Konfiguration → Wetter & Raumwerte“ bestimmst du für jeden Raum, welcher Fühler für Temperatur und Luftfeuchte gilt.
- **Warmwasser:** Die Seite „Heizung“ zeigt Speicher- und Solltemperatur des Warmwassers, auch wenn die Heizung sie nur als einzelne Messwerte liefert.
- **Eigene Wörter:** Unter „Gestaltung → Karten & Texte“ benennst du jetzt auch Etage, Fenster, Tür, Garagentor, Rollo, Steckdose, Strom, Wasser und Gas selbst.

### 👁️ Oberfläche

- **Nur noch eine Datei für die Fehlersuche:** Sie steht ganz oben unter „Fehler erkennen & melden“ und enthält auch die Angaben zu Energie, Batterien und Wetter. Der Menüpunkt „Beta- und Diagnoseexporte“ mit seinen Einzeldateien ist entfallen. Was in der Datei steht und was nicht, klappst du dort auf.
- **Medien überall gleich:** Fernseher, Receiver und Lautsprecher öffnen auf der Raumseite und über die Schnellwahl dasselbe Fenster wie unter „Medien“.
- **Versionshistorie:** Die Seite zeigt die neuesten Versionen und wächst nicht mehr unbegrenzt.

### ⚙️ Technik

- **Ruhigeres Protokoll:** Voreingestellt ist jetzt „error“, im laufenden Betrieb stehen dort also nur noch Fehler. Hast du die Konfiguration schon einmal gespeichert, gilt dein bisheriger Wert weiter.
- **Protokoll verstehen:** In „Hilfe & FAQ“ steht jetzt, was die WebSocket- und Verbindungsmeldungen bedeuten.

### 🔧 Behoben

- **Persönliches in der Datei für die Fehlersuche:** Sie verrät nicht mehr, wer zu Hause ist, und enthält weder Standort noch Werte von Handys und Uhren oder Gesundheitsdaten. Die Namen deiner Personen und E-Mail-Adressen werden ersetzt, auch in Gerätenamen. Andere selbst vergebene Namen bleiben stehen, schau also vor dem Weitergeben hinein.
- **Verbindung bleibt bestehen:** Kommt ein Gerät dazu oder ändert sich etwas in Home Assistant, baut HA Analyst die Verbindung nicht mehr neu auf. Die Seiten bleiben gefüllt. Das hilft vor allem großen Häusern.
- **Zigbee2MQTT:** Die Abfrage startet nicht mehr bei jeder Geräteänderung neu. Ist Zigbee2MQTT nicht erreichbar, steht das nur noch einmal im Protokoll.
- **Raumwerte:** Taupunkt, Frostpunkt und Temperaturen von Warmwasser, Akkus oder Geräten gelten nicht mehr als Raumtemperatur. Meldet ein Feuchtefühler nichts, springt ein anderer aus demselben Raum ein.
- **Wetterstation:** Misst eine Station innen und außen, nimmt HA Analyst den Außenwert. Regen pro Stunde und Außenhelligkeit kommen ebenfalls an.
- **Wetterwarnungen:** Warnungen für die Region stehen unter „Sicherheit“ in einem eigenen Abschnitt und nicht mehr bei „Gefahr & Manipulation“.

### 💛 Danke

- An den Tester, der vor dem Verschicken in die Datei für die Fehlersuche geschaut und uns auf die persönlichen Angaben hingewiesen hat.
- An den Tester, der sein Haus Punkt für Punkt durchgegangen ist und die vielen Neuabgleiche im Protokoll bemerkt hat.

## 0.1.00.09 – Läuft gerade, Raumfotos und große Häuser

> 📦 **In diesem Paket:** alle Änderungen von 0.1.00.03 bis 0.1.00.09.

### ✨ Neu

- **Läuft gerade:** Das Fenster von Fernseher, Receiver und Lautsprecher zeigt jetzt, was gerade läuft. Beim Fernseher sind das App, Sendung und Bild, bei Receiver und Lautsprecher Titel, Interpret und Bild. Zu sehen ist, was das Gerät an Home Assistant meldet.
- **Raumfotos zuschneiden:** Unter „Gestaltung → Bilder & Motive“ ziehst du ein Raumfoto direkt im Rahmen zurecht und vergrößerst es mit Mausrad, zwei Fingern oder Regler. Raumansicht und Kachel haben je einen eigenen Ausschnitt. Dein Foto bleibt ganz erhalten, den Ausschnitt kannst du jederzeit ändern oder zurücksetzen.

### 👁️ Oberfläche

- **Bildfenster:** Regler und Knöpfe brauchen weniger Platz, und die Vorschau zeigt die Raumansicht für PC und Handy. Vorhandene Bilder klappen erst auf, wenn du sie antippst. Auch Hausbild und Hintergrund verschiebst du jetzt direkt im Bild.
- **Englische Oberfläche:** Steht die Sprache auf Englisch, sind jetzt auch die untere Leiste, alle Überschriften, die Statusmeldungen und die Namen von Geräten ohne eigenen Namen englisch.
- **Aufgeräumt:** Der Knopf „Medienbericht kopieren“ ist weg, und in der Roadmap stehen bei späteren Themen wieder die richtigen Gründe.

### ⚙️ Technik

- **Schneller eingelesen:** HA Analyst ordnet viele Geräte deutlich schneller ein. Das hilft vor allem großen Häusern beim Start.
- **Protokoll:** Lässt sich die Geräteliste nicht lesen, steht der Grund jetzt in verständlichen Worten da.

### 🔧 Behoben

- **Räume und Geräte fehlten:** In sehr großen Häusern war die Geräteliste von Home Assistant größer als eine feste Grenze. HA Analyst hat sie dann gar nicht gelesen. Die Grenze liegt jetzt achtmal so hoch.
- **Neustart-Hinweis:** „Bitte Home Assistant einmal neu starten“ erscheint nur noch, wenn ein Neustart wirklich hilft.
- **Raumbilder:** Räume namens „Garden“, „Terrace“ oder „Patio“ bekommen jetzt das passende Bild.
- **Datum:** Unter Familie und Sicherheit steht das Datum auf Englisch nicht mehr in deutscher Schreibweise.

### 💛 Danke

- An den Tester, der sein vollständiges Protokoll geschickt hat. Damit ließ sich der Fehler bei großen Häusern finden.

## 0.1.00.02 – Erste Beta

> 📦 **In diesem Paket:** alle Änderungen von 0.1.00.00 bis 0.1.00.02.

### ✨ Neu

- **Beta:** Mit dieser Version beginnt die Beta von HA Analyst.
- **Alle Konten:** Jedes Konto von Home Assistant kann HA Analyst öffnen und alle Seiten bedienen. Es gelten die Rechte, die das Konto in Home Assistant hat. Ein Administrator-Konto brauchst du nur für Konfiguration und Gestaltung und zum Zurückspielen einer Sicherung.

### 👁️ Oberfläche

- **Räume auf Zuhause:** Die Raumreihe zeigt die Räume in derselben Reihenfolge wie „Alle Räume“. Angepinnte Räume stehen vorn, danach kommen die Räume, die du am häufigsten nutzt.

### ⚙️ Technik

- **Nach einem Neustart:** HA Analyst startet ab Werk mit dem Rechner. Hast du „Beim Systemstart starten“ in Home Assistant selbst ein- oder ausgeschaltet, bleibt deine Einstellung.
- **Beta-Lizenz:** Sie gilt bis 31. März 2027. Verlängern wir die Beta, kommt das neue Datum mit einem Update.
