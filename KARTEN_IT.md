# sBikeBridge — Mappe offline

sBikeBridge mostra le tue uscite, a scelta, su Mappe di Apple oppure su una tua mappa offline. Una mappa offline è un file sul tuo Mac e funziona completamente senza internet. Quando è scelta come origine della mappa, la visualizzazione non invia alcuna richiesta al di fuori del tuo Mac.

## Che cos’è un file MBTiles?

MBTiles è un formato di mappa aperto: un unico file che contiene l’intera mappa. sBikeBridge legge due tipi:

- **Mappe raster** (PNG, JPG, WebP) – immagini di mappa già pronte, per esempio con curve di livello.
- **Mappe vettoriali** (PBF) nello schema OpenMapTiles – sBikeBridge le disegna da sé e mostra località, cime con la loro quota, rifugi, acque e numeri delle strade.

## Mappe già pronte

- **OpenAndroMaps** – mappe per escursionismo e ciclismo, gratuite: [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – mappe vettoriali per paese o regione, basate su OpenStreetMap: [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – mappe con curve di livello e rilievo ombreggiato: [opentopomap.org](https://opentopomap.org)

## Creare da te una mappa vettoriale (Planetiler)

Se nessuna mappa già pronta copre la tua zona, puoi crearne una a partire dai dati liberi di OpenStreetMap. Ti consigliamo [Planetiler](https://github.com/onthegomap/planetiler). Una regione delle Alpi richiede 20–40 minuti e produce un file di 1,5–3 GB. Prevedi circa 8 GB di memoria e abbastanza spazio libero su disco.

### Che cosa viene scaricato

| Che cosa | Download |
|---|---|
| Java 25 (Eclipse Temurin) | 135 MB, 295 MB decompresso |
| Planetiler | 91 MB |
| Poligoni d’acqua per coste e laghi | ≤ 860 MB |
| Natural Earth per i livelli di zoom bassi | 42 MB |
| la regione stessa, per esempio le Alpi | 2,35 GB (Baviera 860 MB) |

Per le Alpi si arriva in tutto al massimo a circa 3,5 GB. Tutto tranne la regione viene scaricato solo la prima volta; ogni regione successiva costa soltanto la propria dimensione. A questo si aggiungono la mappa finita e i file temporanei durante l’elaborazione.

### Dove creare la mappa

Planetiler funziona sul Mac, su Linux e su Windows. Sul Mac ti guidano i passi 1 e 2 – senza diritti di amministratore. Su un altro computer, installa Java come descritto in «Su un altro computer» e poi copia il file `.mbtiles` finito sul tuo Mac.

### 1. Scaricare Java 25 (macOS, senza diritti di amministratore)

Nell’app *Terminale*. Java finisce solo nella cartella `planetiler` della tua cartella Inizio; non viene installato nulla, non serve alcuna password e nemmeno Homebrew:

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

L’ultima riga deve mostrare la versione 25. La seconda riga sceglie da sola la versione giusta per i Mac con chip Apple o con processore Intel.

### 2. Scaricare Planetiler e la regione, poi creare la mappa

Continua nella stessa finestra di Terminale:

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

L’esempio usa le Alpi. Scegli un’altra zona su [download.geofabrik.de](https://download.geofabrik.de) e inserisci il suo indirizzo (termina con `-latest.osm.pbf`) nella seconda riga. Alla prima esecuzione, `--download` scarica anche i poligoni d’acqua e Natural Earth.

Al termine, `region.mbtiles` si trova nella cartella `planetiler` della tua cartella Inizio.

### Su un altro computer

Planetiler funziona ovunque funzioni Java 25. Installa lì Java, poi inserisci i comandi del passo 2 – con `java` al posto di `jdk/Contents/Home/bin/java`:

- **Linux** (Ubuntu/Debian): `sudo apt install openjdk-25-jdk-headless` · Fedora: `sudo dnf install java-25-openjdk` · Arch: `sudo pacman -S jdk-openjdk`. Prima esegui `mkdir ~/planetiler && cd ~/planetiler`.
- **Windows** (PowerShell come amministratore): `winget install EclipseAdoptium.Temurin.25.JDK`, poi apri una nuova finestra. Usa `Invoke-WebRequest -OutFile` al posto di `curl -L -o`.

Poi copia il file `.mbtiles` finito sul tuo Mac.

## Usare la mappa in sBikeBridge

1. Apri **Impostazioni › Mappa** (⌘,).
2. Scegli **Aggiungi mappa…** e seleziona il file `.mbtiles`. Il file resta dov’è; sBikeBridge non copia nulla.
3. In **Origine mappa**, scegli la mappa offline e riavvia sBikeBridge.

Il pulsante del cestino accanto a una mappa la toglie solo dall’elenco – il file stesso viene conservato.

## Rilievo ombreggiato e curve di livello

Sulle mappe vettoriali, sBikeBridge disegna a partire da un livello di zoom medio un rilievo ombreggiato e curve di livello con l’indicazione della quota, non appena è disponibile il modello di elevazione della zona. Non serve alcun comando: in **Impostazioni › Mappa**, **Carica tessere per tutte le uscite…** scarica una sola volta i dati altimetrici (SRTM, 1° × 1° per tessera, circa 15 MB ciascuna) per le zone di tutte le tue uscite. Dopo funziona offline.

## Note

- Le mappe basate su OpenStreetMap sono distribuite con licenza ODbL. Se mostri delle schermate, indica per favore «© collaboratori di OpenStreetMap».
- Le regioni più grandi (come le Alpi fino al livello di zoom 14) possono occupare 2–8 GB.
