# Politique de confidentialité de sBikeBridge

Dernière mise à jour : 2026-12-09

## Résumé

sBikeBridge fonctionne sur votre Mac. Il n’y a ni compte, ni connexion à un cloud, ni service d’analyse, ni publicité. Vos sorties, vos parcours et vos réglages restent sur votre Mac. L’application ne se connecte à Internet que pour trois choses : l’affichage de la carte avec Plans d’Apple, le chargement de données d’altitude et – uniquement si vous l’activez – la recherche de lieux d’Apple pour nommer les parcours. Avec vos propres cartes hors ligne et sans données d’altitude provenant d’Internet, rien ne quitte votre Mac. Tout cela est décrit ci-dessous.

## Quelles données l’application traite

- **Les sorties de votre compteur vélo.** Lorsque votre appareil Garmin ou Bryton apparaît comme disque par USB et que vous en avez autorisé l’accès une fois dans la zone de dialogue d’ouverture, l’application lit les enregistrements (tracé, temps, altitude, fréquence cardiaque, cadence, puissance) et les copie dans votre bibliothèque des sorties.
- **Les fichiers que vous importez** (FIT, GPX, TCX et d’autres) et **les photos** que vous associez à une sortie. L’application n’accède à aucun fichier sans votre sélection ; macOS l’impose au moyen de l’App Sandbox.
- **Les données GPS des photos.** Lorsque vous attribuez à des photos la position issue d’une sortie, l’application écrit la position, l’altitude et l’heure GPS dans des copies des photos – dans les originaux uniquement si vous le choisissez.
- **Ce que vous saisissez dans « Mon profil » et « Mes vélos »** (par exemple poids, année de naissance, vélos). Ces informations servent uniquement à l’analyse sur votre Mac, par exemple pour la puissance estimée.

## Ce que l’application enregistre sur votre Mac

- **La bibliothèque des sorties** dans le dossier que vous avez choisi pour elle : les sorties, leurs notes, mots-clés et pièces jointes, vos vélos, les comparaisons et les parcours récurrents détectés. Tant que la bibliothèque est ouverte, elle contient en outre un petit fichier de verrouillage portant le nom de votre ordinateur, afin que deux ordinateurs n’écrivent pas en même temps dans la même bibliothèque.
- **Les réglages, les sauvegardes des réglages des appareils et les caches** dans le conteneur protégé de l’application. Les caches (parcours simplifiés pour la comparaison et la recherche) peuvent être recréés à tout moment.
- **Les données d’altitude**, si vous les chargez, dans le dossier que vous avez choisi pour elles.
- **L’autorisation de macOS de rouvrir votre bibliothèque, vos cartes et vos appareils au prochain démarrage.** Ce sont les chemins des dossiers qui sont enregistrés, pas leur contenu.

Tout cela est supprimé lorsque vous supprimez l’application, son conteneur et votre bibliothèque.

## Connexions à Internet

**Affichage de la carte avec Plans d’Apple.** Lorsque Plans d’Apple est la source de la carte, l’application charge les tuiles de carte de la zone que vous êtes en train de consulter. Apple reçoit la requête pour cette zone – pas votre sortie dans son ensemble ni aucune information sur les parcours que vous empruntez. Si vous choisissez vos propres **cartes hors ligne** dans les réglages, aucune carte n’est chargée depuis Internet.

**Données d’altitude.** Pour la correction d’altitude et pour les photos placées à côté du tracé, l’application peut utiliser un modèle d’altitude. Elle charge les parties manquantes depuis les « Terrain Tiles », librement utilisables, sur Amazon Web Services. Seul le nom d’une tuile est transmis – un carré de 1° × 1°, soit environ 100 × 100 km –, et non les lieux de vos sorties ou de vos photos. Les données ne sont chargées que si vous avez choisi un dossier pour le modèle d’altitude, et alors
- lors de l’attribution de données GPS à des photos et dans la correction d’altitude d’une sortie, chaque fois après vous l’avoir demandé,
- dans « Réglages » › « Carte », d’un clic sur un bouton,
- sans vous le demander uniquement si vous avez activé la correction d’altitude à l’importation et, avec elle, « Charger automatiquement les tuiles manquantes ».

Ensuite, le modèle d’altitude fonctionne sans Internet.

**Suggestions de noms pour les parcours.** Dans « Réglages » › « Général », vous choisissez d’où viennent les noms de vos parcours récurrents : uniquement saisis à la main, issus des cartes hors ligne (dans les deux cas sans Internet), ou issus des cartes hors ligne et, en dehors de celles-ci, de la recherche de lieux d’Apple. Ce n’est qu’avec le troisième choix que l’application envoie à Apple **des points isolés** d’un parcours sans nom – le point de demi-tour et, si nécessaire, le départ, l’arrivée et le point le plus haut – et reçoit en retour des noms de lieux. Les tracés, les temps et les autres données ne sont pas transmis ; chaque suggestion n’est appliquée qu’après votre confirmation. Si les cartes hors ligne sont choisies comme source de la carte, l’application n’interroge jamais Apple.

La politique de confidentialité d’Apple s’applique à Plans d’Apple et à la recherche de lieux ; selon Apple, ces requêtes ne sont pas associées à votre identifiant Apple (Apple ID). La déclaration de confidentialité d’Amazon Web Services s’applique aux données d’altitude. Comme pour toute connexion à Internet, le service concerné voit l’adresse IP de votre connexion.

## Autorisations

- **Fichiers et dossiers que vous sélectionnez** – bibliothèque, importations, photos, cartes, données d’altitude et votre compteur vélo en tant que disque. L’application n’a accès à aucun autre fichier.
- **Accès au réseau (sortant)** – uniquement pour les connexions décrites ci-dessus. L’application ne contacte aucune autre adresse et ne signale rien.

## Aucun partage, aucune analyse

Il n’y a ni publicité, ni service d’analyse, ni rapport de plantage envoyé à des tiers, ni compte. L’application ne partage vos sorties avec personne ; ce n’est que lorsque vous exportez vous-même qu’un fichier est créé, dont vous disposez.

## Contact

Andreas Heiligtag · support@swiftappsbavaria.com
