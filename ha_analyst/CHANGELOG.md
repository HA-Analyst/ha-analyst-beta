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
