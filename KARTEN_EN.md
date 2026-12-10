# sBikeBridge — Offline Maps

sBikeBridge shows your tours either on Apple Maps or on your own offline map. An offline map is a file on your Mac and works entirely without the internet. When it is the selected map source, displaying the map sends no request off your Mac.

## What is an MBTiles file?

MBTiles is an open map format: a single file that contains the whole map. sBikeBridge reads two kinds:

- **Raster maps** (PNG, JPG, WebP) – ready-made map images, for example with contour lines.
- **Vector maps** (PBF) in the OpenMapTiles schema – sBikeBridge draws them itself and shows places, peaks with their elevation, huts, water and road numbers.

## Ready-made maps

- **OpenAndroMaps** – maps for hiking and cycling, free of charge: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – vector maps per country or region, based on OpenStreetMap: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – maps with contour lines and shaded relief: [opentopomap.org](https://opentopomap.org)

## Create a vector map yourself (Planetiler)

If no ready-made map covers your area, you can create one from the free OpenStreetMap data. We recommend [Planetiler](https://github.com/onthegomap/planetiler). An Alps region takes 20–40 minutes and produces a file of 1.5–3 GB. Allow for about 8 GB of memory and enough free disk space.

### What gets downloaded

| What | Download |
|---|---|
| Java 25 (Eclipse Temurin) | 135 MB, 295 MB unpacked |
| Planetiler | 91 MB |
| Water polygons for coasts and lakes | ≤ 860 MB |
| Natural Earth for the low zoom levels | 42 MB |
| the region itself, e.g. the Alps | 2.35 GB (Bavaria 860 MB) |

For the Alps that adds up to about 3.5 GB at most. Everything except the region is downloaded only the first time; each further region costs only its own size. On top of that come the finished map and temporary files during the run.

### Where to create the map

Planetiler runs on the Mac, on Linux and on Windows. On the Mac, steps 1 and 2 guide you through it – without administrator rights. On another computer, install Java as described under “On another computer” and then copy the finished `.mbtiles` file to your Mac.

### 1. Download Java 25 (macOS, no administrator rights)

In the *Terminal* app. Java only goes into the `planetiler` folder in your home folder; nothing is installed, no password is needed, and neither is Homebrew:

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

The last line must show version 25. The second line picks the right build for Macs with Apple silicon or an Intel processor by itself.

### 2. Download Planetiler and the region, then create the map

Continue in the same Terminal window:

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

The example uses the Alps. Pick another area on [download.geofabrik.de](https://download.geofabrik.de) and put its address (ending in `-latest.osm.pbf`) into the second line. On the first run, `--download` also fetches the water polygons and Natural Earth.

When it finishes, `region.mbtiles` is in the `planetiler` folder in your home folder.

### On another computer

Planetiler runs wherever Java 25 runs. Install Java there, then enter the commands from step 2 – with `java` instead of `jdk/Contents/Home/bin/java`:

- **Linux** (Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. First run `mkdir ~/planetiler && cd ~/planetiler`.
- **Windows** (PowerShell as administrator): `winget install EclipseAdoptium.Temurin.25.JDK`, then open a new window. Use `Invoke-WebRequest -OutFile` instead of `curl -L -o`.

Then copy the finished `.mbtiles` file to your Mac.

## Using the map in sBikeBridge

1. Open **Settings › Map** (⌘,).
2. Choose **Add Map…** and select the `.mbtiles` file. The file stays where it is; sBikeBridge copies nothing.
3. Under **Map Source**, choose the offline map and restart sBikeBridge.

The trash button next to a map only removes it from the list – the file itself is kept.

## Hillshading and contour lines

On vector maps, sBikeBridge draws hillshading and labeled contour lines from a medium zoom level on, as soon as the elevation model for the area is available. No command is needed: in **Settings › Map**, **Load Tiles for All Tours…** downloads the elevation data (SRTM, 1° × 1° per tile, about 15 MB each) for the areas of all your tours once. After that it works offline.

## Notes

- Maps based on OpenStreetMap are licensed under the ODbL. If you show screenshots, please credit “© OpenStreetMap contributors”.
- Larger regions (such as the Alps up to zoom level 14) can be 2–8 GB in size.
