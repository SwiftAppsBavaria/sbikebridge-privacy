# sBikeBridge — Mapas sin conexión

sBikeBridge muestra tus salidas, a elegir, en Mapas de Apple o en tu propio mapa sin conexión. Un mapa sin conexión es un archivo en tu Mac y funciona completamente sin internet. Cuando está elegido como fuente del mapa, mostrar el mapa no envía ninguna solicitud fuera de tu Mac.

## ¿Qué es un archivo MBTiles?

MBTiles es un formato de mapa abierto: un único archivo que contiene el mapa completo. sBikeBridge lee dos tipos:

- **Mapas ráster** (PNG, JPG, WebP) – imágenes de mapa ya hechas, por ejemplo con curvas de nivel.
- **Mapas vectoriales** (PBF) con el esquema OpenMapTiles – sBikeBridge los dibuja por sí mismo y muestra localidades, cumbres con su altitud, refugios, ríos y lagos, y números de carretera.

## Mapas ya hechos

- **OpenAndroMaps** – mapas para senderismo y ciclismo, gratuitos: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – mapas vectoriales por país o región, basados en OpenStreetMap: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – mapas con curvas de nivel y relieve sombreado: [opentopomap.org](https://opentopomap.org)

## Crear tú mismo un mapa vectorial (Planetiler)

Si ningún mapa ya hecho cubre tu zona, puedes crear uno a partir de los datos libres de OpenStreetMap. Te recomendamos [Planetiler](https://github.com/onthegomap/planetiler). Una región de los Alpes tarda entre 20 y 40 minutos y genera un archivo de 1,5–3 GB. Cuenta con unos 8 GB de memoria y suficiente espacio libre en el disco.

### Qué se descarga

| Qué | Descarga |
|---|---|
| Java 25 (Eclipse Temurin) | 135 MB, 295 MB descomprimido |
| Planetiler | 91 MB |
| Polígonos de agua para costas y lagos | ≤ 860 MB |
| Natural Earth para los niveles de zoom bajos | 42 MB |
| la propia región, por ejemplo los Alpes | 2,35 GB (Baviera 860 MB) |

Para los Alpes, eso suma como máximo unos 3,5 GB. Todo salvo la región se descarga solo la primera vez; cada región adicional cuesta solo su propio tamaño. A eso se añaden el mapa terminado y los archivos temporales durante el proceso.

### Dónde crear el mapa

Planetiler funciona en el Mac, en Linux y en Windows. En el Mac, los pasos 1 y 2 te guían por el proceso, sin derechos de administrador. En otro ordenador, instala Java como se describe en «En otro ordenador» y después copia el archivo `.mbtiles` terminado a tu Mac.

### 1. Descargar Java 25 (macOS, sin derechos de administrador)

En la app *Terminal*. Java solo va a la carpeta `planetiler` de tu carpeta de inicio; no se instala nada, no hace falta ninguna contraseña y tampoco Homebrew:

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

La última línea debe mostrar la versión 25. La segunda línea elige por sí sola la versión adecuada para Mac con chip de Apple o con procesador Intel.

### 2. Descargar Planetiler y la región, y crear el mapa

Sigue en la misma ventana de Terminal:

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

El ejemplo usa los Alpes. Elige otra zona en [download.geofabrik.de](https://download.geofabrik.de) y pon su dirección (termina en `-latest.osm.pbf`) en la segunda línea. En la primera ejecución, `--download` descarga además los polígonos de agua y Natural Earth.

Al terminar, `region.mbtiles` está en la carpeta `planetiler` de tu carpeta de inicio.

### En otro ordenador

Planetiler funciona en cualquier sitio donde funcione Java 25. Instala Java allí y luego introduce los comandos del paso 2, con `java` en lugar de `jdk/Contents/Home/bin/java`:

- **Linux** (Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. Antes, ejecuta `mkdir ~/planetiler && cd ~/planetiler`.
- **Windows** (PowerShell como administrador): `winget install EclipseAdoptium.Temurin.25.JDK` y después abre una ventana nueva. Usa `Invoke-WebRequest -OutFile` en lugar de `curl -L -o`.

Después copia el archivo `.mbtiles` terminado a tu Mac.

## Usar el mapa en sBikeBridge

1. Abre **Ajustes › Mapa** (⌘,).
2. Elige **Añadir mapa…** y selecciona el archivo `.mbtiles`. El archivo se queda donde está; sBikeBridge no copia nada.
3. En **Fuente del mapa**, elige el mapa sin conexión y reinicia sBikeBridge.

El botón de papelera junto a un mapa solo lo quita de la lista; el archivo en sí se conserva.

## Relieve sombreado y curvas de nivel

En los mapas vectoriales, sBikeBridge dibuja un relieve sombreado y curvas de nivel con su altitud a partir de un nivel de zoom medio, en cuanto el modelo de elevación de la zona está disponible. No hace falta ningún comando: en **Ajustes › Mapa**, **Cargar teselas para todas las salidas…** descarga una sola vez los datos de altitud (SRTM, 1° × 1° por tesela, unos 15 MB cada una) de las zonas de todas tus salidas. Después funciona sin conexión.

## Notas

- Los mapas basados en OpenStreetMap tienen licencia ODbL. Si muestras capturas de pantalla, indica «© colaboradores de OpenStreetMap».
- Las regiones grandes (como los Alpes hasta el nivel de zoom 14) pueden ocupar entre 2 y 8 GB.
