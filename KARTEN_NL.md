# sBikeBridge — Offline kaarten

sBikeBridge toont je tochten naar keuze op Apple Kaarten of op je eigen offline kaart. Een offline kaart is een bestand op je Mac en werkt volledig zonder internet. Is zij als kaartbron gekozen, dan stuurt het weergeven van de kaart geen enkel verzoek buiten je Mac.

## Wat is een MBTiles-bestand?

MBTiles is een open kaartformaat: één bestand dat de hele kaart bevat. sBikeBridge leest twee soorten:

- **Rasterkaarten** (PNG, JPG, WebP) – kant-en-klare kaartafbeeldingen, bijvoorbeeld met hoogtelijnen.
- **Vectorkaarten** (PBF) in het OpenMapTiles-schema – sBikeBridge tekent ze zelf en toont plaatsen, toppen met hun hoogte, hutten, water en wegnummers.

## Kant-en-klare kaarten

- **OpenAndroMaps** – kaarten voor wandelen en fietsen, gratis: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – vectorkaarten per land of regio, gebaseerd op OpenStreetMap: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – kaarten met hoogtelijnen en schaduwreliëf: [opentopomap.org](https://opentopomap.org)

## Zelf een vectorkaart maken (Planetiler)

Dekt geen kant-en-klare kaart jouw gebied, dan kun je er zelf een maken uit de vrije gegevens van OpenStreetMap. We raden [Planetiler](https://github.com/onthegomap/planetiler) aan. Een regio als de Alpen duurt 20–40 minuten en levert een bestand van 1,5–3 GB op. Reken op ongeveer 8 GB geheugen en voldoende vrije schijfruimte.

### Wat er wordt gedownload

| Wat | Download |
|---|---|
| Java 25 (Eclipse Temurin) | 135 MB, 295 MB uitgepakt |
| Planetiler | 91 MB |
| Waterpolygonen voor kusten en meren | ≤ 860 MB |
| Natural Earth voor de lage zoomniveaus | 42 MB |
| de regio zelf, bijvoorbeeld de Alpen | 2,35 GB (Beieren 860 MB) |

Voor de Alpen komt dat samen op hooguit ongeveer 3,5 GB. Alles behalve de regio wordt alleen de eerste keer gedownload; elke volgende regio kost alleen haar eigen grootte. Daar komen de kant-en-klare kaart en tijdelijke bestanden tijdens het maken nog bij.

### Waar je de kaart maakt

Planetiler draait op de Mac, op Linux en op Windows. Op de Mac leiden stap 1 en 2 je erdoorheen – zonder beheerdersrechten. Op een andere computer installeer je Java zoals beschreven bij ‘Op een andere computer’ en kopieer je het kant-en-klare `.mbtiles`-bestand daarna naar je Mac.

### 1. Java 25 downloaden (macOS, zonder beheerdersrechten)

In de app *Terminal*. Java komt alleen in de map `planetiler` in je thuismap terecht; er wordt niets geïnstalleerd, je hebt geen wachtwoord nodig en ook geen Homebrew:

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

De laatste regel moet versie 25 tonen. De tweede regel kiest zelf de juiste versie voor Macs met Apple silicon of een Intel-processor.

### 2. Planetiler en de regio downloaden en de kaart maken

Ga verder in hetzelfde Terminal-venster:

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

Het voorbeeld gebruikt de Alpen. Kies een ander gebied op [download.geofabrik.de](https://download.geofabrik.de) en zet het adres ervan (eindigt op `-latest.osm.pbf`) in de tweede regel. Bij de eerste keer haalt `--download` ook de waterpolygonen en Natural Earth op.

Als het klaar is, staat `region.mbtiles` in de map `planetiler` in je thuismap.

### Op een andere computer

Planetiler draait overal waar Java 25 draait. Installeer daar Java en voer dan de opdrachten uit stap 2 in – met `java` in plaats van `jdk/Contents/Home/bin/java`:

- **Linux** (Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. Voer eerst `mkdir ~/planetiler && cd ~/planetiler` uit.
- **Windows** (PowerShell als beheerder): `winget install EclipseAdoptium.Temurin.25.JDK`, open daarna een nieuw venster. Gebruik `Invoke-WebRequest -OutFile` in plaats van `curl -L -o`.

Kopieer daarna het kant-en-klare `.mbtiles`-bestand naar je Mac.

## De kaart gebruiken in sBikeBridge

1. Open **Instellingen › Kaart** (⌘,).
2. Kies **Voeg kaart toe…** en selecteer het `.mbtiles`-bestand. Het bestand blijft waar het staat; sBikeBridge kopieert niets.
3. Kies bij **Kaartbron** de offline kaart en start sBikeBridge opnieuw.

De prullenmandknop naast een kaart haalt die alleen uit de lijst – het bestand zelf blijft bewaard.

## Reliëf en hoogtelijnen

Op vectorkaarten tekent sBikeBridge vanaf een middelgroot zoomniveau schaduwreliëf en hoogtelijnen met hoogteaanduiding, zodra het hoogtemodel voor het gebied beschikbaar is. Daarvoor is geen opdracht nodig: in **Instellingen › Kaart** downloadt **Laad tegels voor alle tochten…** de hoogtegegevens (SRTM, 1° × 1° per tegel, elk ongeveer 15 MB) eenmalig voor de gebieden van al je tochten. Daarna werkt het offline.

## Opmerkingen

- Kaarten op basis van OpenStreetMap vallen onder de ODbL-licentie. Toon je schermafbeeldingen, vermeld dan ‘© OpenStreetMap-bijdragers’.
- Grotere regio’s (zoals de Alpen tot zoomniveau 14) kunnen 2–8 GB groot zijn.
