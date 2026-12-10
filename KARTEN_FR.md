# sBikeBridge — Cartes hors ligne

sBikeBridge affiche vos sorties au choix sur Plans d’Apple ou sur votre propre carte hors ligne. Une carte hors ligne est un fichier sur votre Mac et fonctionne entièrement sans Internet. Lorsqu’elle est choisie comme source de la carte, l’affichage de la carte n’envoie aucune requête hors de votre Mac.

## Qu’est-ce qu’un fichier MBTiles ?

MBTiles est un format de carte ouvert : un seul fichier qui contient toute la carte. sBikeBridge en lit deux types :

- **Cartes raster** (PNG, JPG, WebP) – des images de carte toutes prêtes, par exemple avec des courbes de niveau.
- **Cartes vectorielles** (PBF) au schéma OpenMapTiles – sBikeBridge les dessine lui-même et affiche les localités, les sommets avec leur altitude, les refuges, les cours et plans d’eau ainsi que les numéros de route.

## Cartes toutes prêtes

- **OpenAndroMaps** – cartes pour la randonnée et le vélo, gratuites : [openandromaps.org](https://www.openandromaps.org)
- **OpenMapTiles** – cartes vectorielles par pays ou par région, basées sur OpenStreetMap : [openmaptiles.com](https://openmaptiles.com)
- **OpenTopoMap** – cartes avec courbes de niveau et relief ombré : [opentopomap.org](https://opentopomap.org)

## Créer soi-même une carte vectorielle (Planetiler)

Si aucune carte toute prête ne couvre votre région, vous pouvez en créer une à partir des données libres d’OpenStreetMap. Nous recommandons [Planetiler](https://github.com/onthegomap/planetiler). Une région des Alpes demande 20 à 40 minutes et produit un fichier de 1,5 à 3 Go. Prévoyez environ 8 Go de mémoire vive et suffisamment d’espace libre sur le disque.

### Ce qui est téléchargé

| Quoi | Téléchargement |
|---|---|
| Java 25 (Eclipse Temurin) | 135 Mo, 295 Mo une fois décompressé |
| Planetiler | 91 Mo |
| Polygones d’eau pour les côtes et les lacs | ≤ 860 Mo |
| Natural Earth pour les petits niveaux de zoom | 42 Mo |
| la région elle-même, par exemple les Alpes | 2,35 Go (Bavière 860 Mo) |

Pour les Alpes, cela fait au plus environ 3,5 Go au total. Tout, sauf la région, n’est téléchargé que la première fois ; chaque région supplémentaire ne coûte plus que sa propre taille. S’y ajoutent la carte terminée et les fichiers temporaires pendant l’opération.

### Où créer la carte

Planetiler fonctionne sur le Mac, sous Linux et sous Windows. Sur le Mac, les étapes 1 et 2 vous guident pas à pas – sans droits d’administrateur. Sur un autre ordinateur, installez Java comme décrit sous « Sur un autre ordinateur », puis copiez le fichier `.mbtiles` terminé sur votre Mac.

### 1. Télécharger Java 25 (macOS, sans droits d’administrateur)

Dans l’app *Terminal*. Java est placé uniquement dans le dossier `planetiler` de votre dossier de départ ; rien n’est installé, aucun mot de passe n’est nécessaire, et Homebrew non plus :

```
mkdir ~/planetiler && cd ~/planetiler
curl -L -o jdk.tar.gz "https://api.adoptium.net/v3/binary/latest/25/ga/mac/$(uname -m | sed -e s/arm64/aarch64/ -e s/x86_64/x64/)/jdk/hotspot/normal/eclipse"
mkdir jdk && tar -xzf jdk.tar.gz -C jdk --strip-components 1
jdk/Contents/Home/bin/java -version
```

La dernière ligne doit afficher la version 25. La deuxième ligne choisit d’elle-même la bonne version pour les Mac avec puce Apple ou avec processeur Intel.

### 2. Télécharger Planetiler et la région, puis créer la carte

Continuez dans la même fenêtre de Terminal :

```
curl -L -o planetiler.jar https://github.com/onthegomap/planetiler/releases/latest/download/planetiler.jar
curl -L -o region.osm.pbf https://download.geofabrik.de/europe/alps-latest.osm.pbf
jdk/Contents/Home/bin/java -Xmx8g -jar planetiler.jar --osm-path=region.osm.pbf --download --area=region --output=region.mbtiles
```

L’exemple utilise les Alpes. Choisissez une autre région sur [download.geofabrik.de](https://download.geofabrik.de) et placez son adresse (qui se termine par `-latest.osm.pbf`) dans la deuxième ligne. Lors de la première exécution, `--download` télécharge en plus les polygones d’eau et Natural Earth.

À la fin, `region.mbtiles` se trouve dans le dossier `planetiler` de votre dossier de départ.

### Sur un autre ordinateur

Planetiler fonctionne partout où Java 25 fonctionne. Installez-y Java, puis saisissez les commandes de l’étape 2 – avec `java` au lieu de `jdk/Contents/Home/bin/java` :

- **Linux** (Ubuntu/Debian) : `sudo apt install openjdk-25-jdk-headless` · Fedora : `sudo dnf install java-25-openjdk` · Arch : `sudo pacman -S jdk-openjdk`. Exécutez d’abord `mkdir ~/planetiler && cd ~/planetiler`.
- **Windows** (PowerShell en tant qu’administrateur) : `winget install EclipseAdoptium.Temurin.25.JDK`, puis ouvrez une nouvelle fenêtre. Utilisez `Invoke-WebRequest -OutFile` au lieu de `curl -L -o`.

Copiez ensuite le fichier `.mbtiles` terminé sur votre Mac.

## Utiliser la carte dans sBikeBridge

1. Ouvrez **Réglages › Carte** (⌘,).
2. Choisissez **Ajouter une carte…** et sélectionnez le fichier `.mbtiles`. Le fichier reste où il est ; sBikeBridge ne copie rien.
3. Sous **Source de la carte**, choisissez la carte hors ligne et redémarrez sBikeBridge.

Le bouton Corbeille à côté d’une carte la retire seulement de la liste – le fichier lui-même est conservé.

## Relief ombré et courbes de niveau

Sur les cartes vectorielles, sBikeBridge dessine un relief ombré et des courbes de niveau cotées à partir d’un niveau de zoom moyen, dès que le modèle d’altitude de la région est disponible. Aucune commande n’est nécessaire : dans **Réglages › Carte**, **Charger les tuiles pour toutes les sorties…** télécharge une seule fois les données d’altitude (SRTM, 1° × 1° par tuile, environ 15 Mo chacune) pour les régions de toutes vos sorties. Ensuite, cela fonctionne hors ligne.

## Remarques

- Les cartes basées sur OpenStreetMap sont sous licence ODbL. Si vous montrez des captures d’écran, veuillez indiquer « © les contributeurs d’OpenStreetMap ».
- Les grandes régions (comme les Alpes jusqu’au niveau de zoom 14) peuvent atteindre 2 à 8 Go.
