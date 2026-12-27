# sBikeBridge — Assistance

sBikeBridge est une application macOS pour les cyclistes. Elle lit vos sorties depuis les compteurs vélo et depuis des fichiers – FIT, GPX, TCX et d’autres, ainsi que Garmin BaseCamp et Garmin Training Center –, les range dans sa propre bibliothèque des sorties et les analyse : carte, profil d’altitude et graphique, statistiques sur toutes les années, comparaisons et parcours récurrents. Si vous le souhaitez, les photos d’une sortie reçoivent les données GPS de l’enregistrement.

## L’aide dans l’application

sBikeBridge contient une aide complète. Vous l’ouvrez depuis le menu « Aide » ou avec ⌘/ (Commande–Barre oblique).

Elle explique la création de la bibliothèque, l’importation, la recherche et la consultation des sorties, les données GPS des photos, les statistiques, les comparaisons, les parcours, les vélos et le profil, les cartes, les réglages, le branchement des appareils et les raccourcis clavier.

## Questions fréquentes

**Mon compteur vélo n’apparaît pas dans sBikeBridge.**
Les appareils Garmin et Bryton qui apparaissent sur votre Mac comme disque USB doivent être autorisés une fois : branchez l’appareil, choisissez « Fichier » › « Ouvrir un appareil… » (⇧⌘E) et confirmez le disque de l’appareil dans la zone de dialogue. Ensuite, sBikeBridge le reconnaît de lui-même à chaque branchement. Les appareils qui n’apparaissent pas sur votre Mac comme disque ne peuvent pas être lus directement. Exportez leurs sorties en fichiers FIT (par exemple depuis le portail web du fabricant) et importez-les avec « Importer des sorties… » (⇧⌘I).

**Quels fichiers puis-je importer ?**
FIT (Garmin, Bryton et de nombreux autres appareils et services), GPX, TCX, HAC (.tur), Ciclosport Data Manager (.cdm) et GoldenCheetah (.json), ainsi que les bibliothèques de Garmin BaseCamp et de Garmin Training Center. Vous pouvez aussi faire glisser des fichiers isolés ou des dossiers entiers, sous-dossiers compris, sur la fenêtre ou sur l’icône de l’application dans le Dock.

**Une sortie a été ignorée lors de l’importation.**
Si la même sortie se trouve déjà dans la bibliothèque, sBikeBridge la laisse de côté. Si la même sortie existe dans un autre format – par exemple en GPX et en FIT –, sBikeBridge vous demande avant l’importation quelle version fait foi. Le haut de la fenêtre d’importation indique combien de fichiers ont été ignorés et pour quelle raison.

**sBikeBridge affiche « Bibliothèque des sorties inaccessible ».**
La bibliothèque se trouve sur un disque qui n’est pas branché en ce moment, ou elle a été déplacée. Branchez le disque et choisissez « Réessayer » – ou ouvrez-en une autre avec « Ouvrir une autre bibliothèque… ». Si vous maintenez la touche ⌥ enfoncée au démarrage de l’application, vous pouvez choisir la bibliothèque.

**Le dénivelé paraît trop élevé ou trop faible.**
Les altimètres barométriques dérivent avec la météo. Dans la sortie, sous « Points de mesure », saisissez l’altitude exacte dans la « Correction d’altitude » aux endroits dont vous connaissez l’altitude ; la montée, le graphique et les statistiques en tiennent alors compte. Le fichier d’origine reste inchangé.

**Les photos ne reçoivent pas de position.**
Il faut d’abord accorder l’horloge de l’appareil photo : faites glisser une photo à l’endroit de la carte où elle a été prise, ou choisissez « L’horloge était à l’heure ». Les photos prises avant le départ, après l’arrivée ou pendant une pause de l’enregistrement ne reçoivent pas de position ; la liste des photos en indique la raison. Les formats pris en charge sont JPEG, HEIC et TIFF.

**Comment obtenir une carte hors ligne ?**
Dans « Réglages » › « Carte », ajoutez un fichier MBTiles et choisissez-le comme « Source de la carte » ; le changement prend effet après un redémarrage. Où trouver une carte et comment en créer une vous-même est expliqué sur la page [Cartes hors ligne](KARTEN_FR.html).

**Comment changer la langue de l’application ?**
macOS permet de choisir la langue application par application : Réglages Système → Général → Langue et région → section « Applications ». Ajoutez-y sBikeBridge et choisissez la langue souhaitée.

## Contact

SwiftAppsBavaria — support@swiftappsbavaria.com

En cas de problème lors d’une importation ou avec un appareil, indiquez le modèle de l’appareil et joignez si possible le fichier concerné. Cela facilite grandement la recherche de la cause.
