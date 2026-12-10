# Cartos ECU

Éditeur de cartes moteur (avance à l'allumage, injection, ralenti…) sur fichier `.bin`, avec lecture des données en direct par la prise OBD.

C'est une seule page web autonome (`index.html`). Pas de serveur, pas d'installation : elle tourne entièrement dans le navigateur.

## Utiliser l'appli

- **En ligne** : une fois publiée sur GitHub Pages (voir plus bas), ouvre le lien dans **Chrome ou Edge sur ordinateur**. La connexion à un adaptateur OBD ne marche pas sur mobile ni dans Safari ou Firefox (ils ne gèrent pas le port série).
- **En local** : télécharge `index.html` et ouvre-le directement dans Chrome ou Edge.

## Ce que ça fait

- Charger un fichier `.bin`, définir des cartes (adresse, taille, facteur), les modifier en tableau ou en 3D, exporter le fichier modifié.
- Détection automatique du calculateur et recherche automatique des cartes dans le fichier.
- Connexion à un adaptateur ELM327 (USB ou Bluetooth apparié en port série) pour lire les données moteur en direct et tenter une lecture du calculateur en CAN.
- Calcul de l'ordre d'allumage, de la pompe à essence, et réglages hard cut / launch control / rolling antilag.

## Ce que ça ne fait pas

- Ça n'écrit pas dans le calculateur. Les cartes modifiées doivent être réinjectées avec un outil de programmation (Kess, K-TAG, MPPS, câble J2534…).
- Ça ne devine pas les adresses des cartes à l'aveugle : il faut un fichier réel, ou la détection automatique, ou tes propres définitions.
- Les sommes de contrôle du calculateur ne sont pas recalculées.

Garde toujours une copie du fichier d'origine avant toute modification.

## Licence

Voir [LICENSE](LICENSE).
