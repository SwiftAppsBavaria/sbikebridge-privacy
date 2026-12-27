# sBikeBridge — Support

sBikeBridge ist eine macOS-App für Radfahrer. Sie liest die gefahrenen Touren von Fahrradcomputern und aus Dateien – FIT, GPX, TCX und weitere, dazu Garmin BaseCamp und Garmin Training Center –, legt sie in einer eigenen Tour-Bibliothek ab und wertet sie aus: Karte, Höhenprofil und Grafik, Statistik über alle Jahre, Vergleiche und wiederkehrende Strecken. Fotos einer Tour bekommen auf Wunsch die GPS-Daten der Aufzeichnung.

## Hilfe in der App

sBikeBridge enthält eine vollständige Hilfe. Du öffnest sie über das Menü „Hilfe“ oder mit ⌘/ (Command-Schrägstrich).

Sie erklärt das Einrichten der Bibliothek, den Import, das Finden und Ansehen von Touren, die GPS-Daten für Fotos, Statistik, Vergleiche, Strecken, Räder und Profil, Karten, Einstellungen, das Anschließen von Geräten und die Tastaturkürzel.

## Häufige Fragen

**Mein Fahrradcomputer erscheint nicht in sBikeBridge.**
Garmin- und Bryton-Geräte, die am Mac als USB-Laufwerk erscheinen, gibst du einmal frei: Gerät anschließen, „Ablage“ › „Gerät öffnen …“ (⇧⌘E) wählen und im Dialog das Laufwerk des Geräts bestätigen. Danach erkennt sBikeBridge es bei jedem Anstecken von selbst. Geräte, die am Mac nicht als Laufwerk erscheinen, kann sBikeBridge nicht direkt lesen. Ihre Touren exportierst du als FIT-Datei (etwa aus dem Portal des Herstellers) und importierst sie mit „Touren importieren …“ (⇧⌘I).

**Welche Dateien kann ich importieren?**
FIT (Garmin, Bryton und viele andere Geräte und Dienste), GPX, TCX, HAC (.tur), Ciclosport Data Manager (.cdm) und GoldenCheetah (.json), dazu Bibliotheken aus Garmin BaseCamp und Garmin Training Center. Einzelne Dateien und ganze Ordner samt Unterordnern lassen sich auch auf das Fenster oder das Programmsymbol im Dock ziehen.

**Eine Tour wurde beim Import übersprungen.**
Liegt dieselbe Tour schon in der Bibliothek, lässt sBikeBridge sie aus. Liegt dieselbe Fahrt in einem anderen Format vor – etwa als GPX und als FIT –, fragt sBikeBridge vor dem Import, welche Fassung gilt. Oben im Import-Fenster steht, wie viele Dateien aus welchem Grund übersprungen wurden.

**sBikeBridge meldet „Tour-Bibliothek nicht erreichbar“.**
Die Bibliothek liegt auf einem Laufwerk, das gerade nicht angeschlossen ist, oder sie wurde verschoben. Schließe das Laufwerk an und wähle „Erneut versuchen“ – oder öffne mit „Andere Bibliothek öffnen …“ eine andere. Hältst du beim Start die Taste ⌥ gedrückt, kannst du die Bibliothek auswählen.

**Die Höhenmeter wirken zu hoch oder zu niedrig.**
Barometrische Höhenmesser driften mit dem Wetter. In der Tour unter „Messpunkte“ trägst du bei der Höhenkorrektur an Stellen, deren Höhe du kennst, die richtige Höhe ein; Anstieg, Grafik und Statistik rechnen dann damit. Die Originaldatei bleibt unverändert.

**Fotos bekommen keinen Ort.**
Zuerst muss die Uhr der Kamera abgeglichen sein: ein Foto auf die Stelle der Karte ziehen, an der es entstand, oder „Uhr ging richtig“ wählen. Fotos vor dem Start, nach dem Ende oder in einer Aufzeichnungspause bekommen keinen Ort; die Fotoauswahl sagt, warum. Gelesen werden JPEG, HEIC und TIFF.

**Wie bekomme ich eine Offline-Karte?**
Unter „Einstellungen“ › „Karte“ fügst du eine MBTiles-Datei hinzu und wählst sie als Kartenquelle; der Wechsel wirkt nach einem Neustart. Woher du eine Karte bekommst und wie du selbst eine erzeugst, steht auf der Seite [Offline-Karten](KARTEN_DE.html).

**Wie stelle ich die Sprache der App um?**
macOS erlaubt die Sprachwahl pro App: Systemeinstellungen → Allgemein → Sprache & Region → Abschnitt „Apps“. Dort sBikeBridge hinzufügen und die gewünschte Sprache wählen.

## Kontakt

SwiftAppsBavaria — support@swiftappsbavaria.com

Bei einem Fehler beim Import oder mit einem Gerät nenne bitte das Gerätemodell und lege, wenn möglich, die betroffene Datei bei. Das erleichtert die Ursachensuche erheblich.
