# sBikeBridge — Offline-Karten

sBikeBridge zeigt deine Touren wahlweise auf Apple Karten oder auf einer eigenen Offline-Karte. Eine Offline-Karte liegt als Datei auf deinem Mac und funktioniert ganz ohne Internet. Ist sie als Kartenquelle gewählt, verlässt beim Anzeigen keine Anfrage deinen Mac.

## Was ist eine MBTiles-Datei?

MBTiles ist ein offenes Kartenformat: eine einzige Datei, die die Karte vollständig enthält. sBikeBridge liest zwei Arten:

- **Rasterkarten** (PNG, JPG, WebP) – fertige Kartenbilder, etwa mit Höhenlinien.
- **Vektorkarten** (PBF) im OpenMapTiles-Schema – sBikeBridge zeichnet sie selbst und zeigt Orte, Gipfel mit Höhe, Hütten, Gewässer und Straßennummern. Namen erscheinen deutsch, wo der deutsche Name auch vor Ort gilt (Bozen), sonst so wie vor Ort (Roma).

## Fertige Karten

- **OpenAndroMaps** – Karten für Wandern und Radfahren, kostenlos: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – Vektorkarten je Land oder Region, auf Grundlage von OpenStreetMap: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – Karten mit Höhenlinien und schattiertem Relief: [opentopomap.org](https://opentopomap.org)

## Eine Vektorkarte selbst erzeugen (Planetiler)

Trifft keine fertige Karte deine Gegend, erzeugst du sie selbst aus den freien OpenStreetMap-Daten. Wir empfehlen [Planetiler](https://github.com/onthegomap/planetiler). Eine Alpen-Region braucht 20–40 Minuten und ergibt eine Datei von 1,5–3 GB. Plane rund 8 GB Arbeitsspeicher und genug freien Platz ein.

### Was dafür geladen wird

| Was | Download |
|---|---|
| Java 25 (Eclipse Temurin) | 135 MB, entpackt 295 MB |
| Planetiler | 91 MB |
| Wasserflächen für Küsten und Seen | ≤ 860 MB |
| Natural Earth für die kleinen Zoomstufen | 42 MB |
| die Region selbst, etwa die Alpen | 2,35 GB (Bayern 860 MB) |

Für die Alpen sind das zusammen höchstens rund 3,5 GB. Alles außer der Region kommt nur beim ersten Mal; jede weitere Region kostet nur noch ihre eigene Größe. Dazu kommen die fertige Karte und Zwischendateien während des Laufs.

### Wo du die Karte erzeugst

Planetiler läuft auf dem Mac, unter Linux und unter Windows. Auf dem Mac führen dich die Schritte 1 und 2 durch – ohne Administratorrechte. Auf einem anderen Rechner installierst du Java wie unter „Auf einem anderen Rechner“ beschrieben und kopierst die fertige `.mbtiles`-Datei danach auf den Mac.

### 1. Java 25 laden (macOS, ohne Administratorrechte)

Im Programm *Terminal*. Java landet nur im Ordner `planetiler` in deinem Benutzerordner; installiert wird nichts, ein Passwort braucht es nicht, und Homebrew auch nicht:

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

Die letzte Zeile muss eine Version 25 zeigen. Die zweite Zeile wählt von selbst die Fassung für Macs mit Apple-Chip oder mit Intel-Prozessor.

### 2. Planetiler und die Region laden, dann die Karte erzeugen

Im selben Terminal-Fenster weiter:

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

Das Beispiel nimmt die Alpen. Eine andere Gegend suchst du auf [download.geofabrik.de](https://download.geofabrik.de) aus und setzt ihre Adresse (endet auf `-latest.osm.pbf`) in die zweite Zeile ein. `--download` holt beim ersten Lauf die Wasserflächen und Natural Earth dazu.

Am Ende liegt `region.mbtiles` im Ordner `planetiler` in deinem Benutzerordner.

### Auf einem anderen Rechner

Planetiler läuft überall, wo Java 25 läuft. Dort installierst du Java und gibst dann die Befehle aus Schritt 2 ein – mit `java` statt `jdk/Contents/Home/bin/java`:

- **Linux** (Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. Vorher `mkdir ~/planetiler && cd ~/planetiler`.
- **Windows** (PowerShell als Administrator): `winget install EclipseAdoptium.Temurin.25.JDK`, danach ein neues Fenster öffnen. Statt `curl -L -o` nimmst du dort `Invoke-WebRequest -OutFile`.

Die fertige `.mbtiles`-Datei kopierst du dann auf den Mac.

## Die Karte in sBikeBridge verwenden

1. **Einstellungen › Karte** öffnen (⌘,).
2. **Karte hinzufügen …** wählen und die `.mbtiles`-Datei auswählen. Die Datei bleibt, wo sie liegt; sBikeBridge kopiert nichts.
3. Unter **Kartenquelle** die Offline-Karte wählen und sBikeBridge neu starten.

Der Papierkorb neben einer Karte nimmt sie nur aus der Liste – die Datei selbst bleibt erhalten.

## Relief und Höhenlinien

Auf Vektorkarten zeichnet sBikeBridge ab mittlerer Zoomstufe eine Schummerung und Höhenlinien mit Höhenangaben, sobald für die Gegend das Höhenmodell vorliegt. Dafür ist kein Befehl nötig: Unter **Einstellungen › Karte** lädt **Kacheln für alle Touren laden …** die Höhendaten (SRTM, je Kachel 1° × 1°, etwa 15 MB) für die Gegenden aller Touren einmal aus dem Internet. Danach geht es offline.

## Hinweise

- Karten auf Grundlage von OpenStreetMap stehen unter der Lizenz ODbL. Wenn du Bildschirmfotos zeigst, gib bitte „© OpenStreetMap-Mitwirkende“ an.
- Größere Regionen (etwa die Alpen bis Zoomstufe 14) können 2–8 GB groß werden.
