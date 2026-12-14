# Cosmic Blocks

Jeu de blocs qui tombent, sur le thème de l'espace. Une seule page HTML, sans dépendance.

Jouer : https://zebidule.github.io/cosmic-blocks/

## Modes

- **Mission solo** : flèches ou Z Q S D, Espace pour la chute libre.
- **Duel 2 joueurs** : joueur 1 en Z Q S D + Espace, joueur 2 en flèches + Entrée.
  Les lignes supprimées par un joueur ajoutent des lignes de débris chez l'adversaire :
  1 ligne → 0, 2 → 1, 3 → 2, 4 → 4. Le trou des lignes de débris est toujours dans la même colonne
  pour un joueur pendant une partie, tirée au hasard à chaque partie et pour chaque joueur.

Les noms des pilotes se saisissent dans le menu. Les 10 meilleurs scores sont gardés dans le navigateur (localStorage).

P met en pause dans les deux modes. Les touches lettres suivent leur position physique (Z Q S D en AZERTY, W A S D en QWERTY).

## Licence

GNU AGPL v3, voir [LICENSE](LICENSE).
