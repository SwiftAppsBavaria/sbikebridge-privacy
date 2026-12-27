# Datenschutzerklärung für sBikeBridge

Stand: 2026-12-09

## Kurzfassung

sBikeBridge arbeitet auf deinem Mac. Es gibt keine Konten, keine Cloud-Anbindung, keine
Analysedienste und keine Werbung. Deine Touren, Strecken und Einstellungen bleiben auf deinem
Mac. Ins Internet geht die App nur für drei Dinge: die Kartenanzeige mit Apple Karten, das
Laden von Höhendaten und – nur wenn du es einschaltest – die Apple-Ortssuche für
Streckennamen. Mit eigenen Offline-Karten und ohne Höhendaten aus dem Netz verlässt nichts
deinen Mac. Alles ist unten beschrieben.

## Welche Daten die App verarbeitet

- **Touren von deinem Fahrradcomputer.** Erscheint dein Garmin- oder Bryton-Gerät per USB als
  Laufwerk und hast du es einmal im Öffnen-Dialog freigegeben, liest die App die Aufzeichnungen
  (Strecke, Zeiten, Höhe, Puls, Trittfrequenz, Leistung) und kopiert sie in deine
  Tour-Bibliothek.
- **Dateien, die du importierst** (FIT, GPX, TCX und andere), und **Fotos**, die du einer Tour
  zuordnest. Ohne deine Auswahl greift die App auf keine Datei zu; macOS setzt das über die
  App-Sandbox durch.
- **GPS-Daten für Fotos.** Weist du Fotos die Position aus einer Tour zu, schreibt die App
  Position, Höhe und GPS-Zeit in Kopien der Fotos – in die Originale nur, wenn du das wählst.
- **Deine Angaben in „Mein Profil“ und „Meine Räder“** (z. B. Gewicht, Geburtsjahr, Räder).
  Sie dienen nur der Auswertung auf deinem Mac, etwa der geschätzten Leistung.

## Was die App auf deinem Mac ablegt

- **Die Tour-Bibliothek** im Ordner, den du dafür gewählt hast: die Touren, ihre Notizen,
  Stichwörter und Anhänge, deine Räder, Vergleiche und die erkannten bekannten Strecken.
  Solange die Bibliothek geöffnet ist, steht darin außerdem eine kleine Sperrdatei mit dem
  Namen deines Rechners, damit nicht zwei Rechner zugleich in dieselbe Bibliothek schreiben.
- **Einstellungen, Sicherungen der Geräteeinstellungen und Zwischenspeicher** im geschützten
  App-Ordner. Die Zwischenspeicher (vereinfachte Strecken für Vergleich und Suche) lassen sich
  jederzeit neu erzeugen.
- **Höhendaten**, falls du sie lädst, im Ordner, den du dafür gewählt hast.
- **Die Erlaubnis von macOS, deine Bibliothek, Karten und Geräte beim nächsten Start wieder zu
  öffnen.** Gespeichert werden Ordnerpfade, keine Inhalte.

Alles davon wird entfernt, wenn du die App, ihren App-Ordner und deine Bibliothek löschst.

## Internetverbindungen

**Kartenanzeige mit Apple Karten.** Mit Apple Karten als Kartenquelle lädt die App
Kartenausschnitte für den Bereich, den du gerade ansiehst. Apple erhält dabei die Anfrage für
diesen Ausschnitt – nicht deine Tour als Ganzes und keine Angaben darüber, welche Strecken du
fährst. Wählst du in den Einstellungen eigene **Offline-Karten**, werden keine Karten aus dem
Internet geladen.

**Höhendaten.** Für die Höhenkorrektur und für Fotos neben dem Track kann die App ein
Höhenmodell nutzen. Fehlende Teile lädt sie aus den frei nutzbaren „Terrain Tiles“ bei Amazon
Web Services. Übertragen wird dabei nur der Name einer Kachel – ein Feld von 1° × 1°, also
rund 100 × 100 km –, nicht die Orte deiner Touren oder Fotos. Geladen wird nur, wenn du einen
Ordner für das Höhenmodell gewählt hast, und dann
- beim Zuweisen von GPS-Daten an Fotos und in der Höhenkorrektur einer Tour jeweils nach einer
  Rückfrage,
- in Einstellungen › Karte auf Knopfdruck,
- ohne Rückfrage nur, wenn du die Höhenkorrektur beim Import eingeschaltet hast und dazu
  „Fehlende Kacheln dafür automatisch laden“.

Danach arbeitet das Höhenmodell ohne Internet.

**Namensvorschläge für Strecken.** In Einstellungen › Allgemein wählst du, woher die Namen für
deine bekannten Strecken kommen: nur von Hand, aus den Offline-Karten (beides ohne Internet)
oder aus den Offline-Karten und außerhalb davon über die Apple-Ortssuche. Nur bei der dritten
Wahl sendet die App für eine Strecke ohne Namen **einzelne Punkte** an Apple – den Wendepunkt,
bei Bedarf Start und Ziel und den höchsten Punkt – und erhält Ortsnamen zurück. Tracks, Zeiten
und andere Daten werden nicht übertragen; jeder Vorschlag wird erst mit deiner Bestätigung
übernommen. Sind Offline-Karten als Kartenquelle gewählt, fragt die App Apple nie.

Für Apple Karten und die Ortssuche gilt die Datenschutzrichtlinie von Apple; laut Apple sind
solche Anfragen nicht mit deiner Apple-ID verknüpft. Für die Höhendaten gilt die
Datenschutzerklärung von Amazon Web Services. Wie bei jeder Verbindung ins Internet sieht der
jeweilige Dienst die IP-Adresse deines Anschlusses.

## Berechtigungen

- **Dateien und Ordner, die du auswählst** – Bibliothek, Importe, Fotos, Karten, Höhendaten und
  dein Fahrradcomputer als Laufwerk. Auf andere Dateien hat die App keinen Zugriff.
- **Netzwerkzugriff (ausgehend)** – nur für die oben genannten Verbindungen. Die App ruft keine
  weiteren Adressen auf und meldet nichts.

## Keine Weitergabe, keine Analyse

Es gibt keine Werbung, keine Analysedienste, keine Absturzberichte an Dritte und keine Konten.
Die App teilt deine Touren mit niemandem; nur wenn du selbst exportierst, entsteht eine Datei,
über die du verfügst.

## Kontakt

Andreas Heiligtag · support@swiftappsbavaria.com
