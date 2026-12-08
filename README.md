# Concordia

**Zéro-Risque, Zéro-Offense, Zéro-Saveur, Zéro-Carbone.**

Concordia est un jeu de gestion de risques satirique dans le navigateur, dans la lignée de _Drug Wars_. Une IA gouvernante a banni le sucre, le café, la viande et le rock'n'roll. Toi, livreur de Catégorie C, tu les passes en fraude d'un district à l'autre.

En 30 jours, il faut rembourser la mafia, déjouer les contrôles de la Brigade de Répression Citoyenne et mettre ta fortune à l'abri avant l'Audit Mensuel.

- **Achète bas, vends haut :** six districts, chacun avec ses cours, sa police et ses clients.
- **Choisis tes risques :** barrages, fouilles, bluff, corruption, fuite, couvre-feu bravé la nuit.
- **Équipe ton camion :** véhicules, modules de dissimulation, équipiers aux talents douteux.
- **Vise une fin :** de la Bio-Brique au Haut-Commissaire, en passant par quelques fins bien cachées.
- **Partie libre ou partie classée :** une graine différente à chaque partie, ou la même pour tous chaque jour, avec un classement par mode de difficulté.

Le jeu est en français et en anglais, sur téléphone comme sur ordinateur, sans compte ni publicité.

**[Jouer à Concordia](https://concordia.jyhem.cloud/)**

![Un barrage de la BRC : fouille, bluff, corruption ou fuite, chaque chance affichée](docs/images/checkpoint.png)

|                                      La carte et les lieux                                      |                               Le marché noir                                |
| :---------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------: |
|  ![Carte des six districts, couvre-feu de 20h00 et studio de Karma-Cham](docs/images/map.png)   | ![Marché noir de Pastel-Heights, véhicule et soute](docs/images/market.png) |
|                                          **L'accueil**                                          |                             **Le bilan de fin**                             |
| ![Accueil : modes de difficulté, partie libre et partie classée du jour](docs/images/title.png) | ![Écran de fin : score, bilan et courbe du patrimoine](docs/images/end.png) |

Un bug, une idée ? [Ouvre un ticket](https://github.com/Jyhem2000/Concordia/issues).

Le jeu est gratuit. S'il t'a plu, tu peux laisser un don sur [Ko-fi](https://ko-fi.com/jyhem) : rien n'est débloqué en échange.

## Lancer le jeu en local

Il faut [Node.js](https://nodejs.org/) 26 (version fixée dans `.node-version`).

```bash
npm install
npm run dev
```

Le jeu s'ouvre sur l'adresse affichée par Vite. Sans serveur, le classement reste hors ligne ; tout le reste fonctionne.

## Documentation

- **[Game design](docs/README.md)** : l'univers, les règles, les produits, les districts, les véhicules, les contrôles, les événements et l'interface, chapitre par chapitre.
- **[Développement](docs/09-developpement.md)** : outils, organisation du code, règles de code, commandes, simulations d'équilibrage et mise en ligne.
