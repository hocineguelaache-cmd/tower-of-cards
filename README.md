# Tower of Cards

Jeu de cartes web : construisez des groupes, attaquez ceux des adversaires et défendez les vôtres. De 2 à 4 joueurs, contre l’ordinateur ou en ligne entre amis.

**Jouer : https://hocineguelaache-cmd.github.io/tower-of-cards/**

## Fonctionnalités

- Parties à 2, 3 ou 4 joueurs.
- Ordinateur adversaire, qui peut cibler le joueur en tête, avec 3 niveaux : Facile, Moyen, Difficile.
- Parties privées en ligne avec code secret, lien et QR code.
- Glisser-déposer, adapté au PC et au téléphone.
- Aperçu du contenu des groupes adverses.
- Règles intégrées, avec l’explication de chaque carte.
- Sauvegarde de la partie contre l’ordinateur.
- Guide pas à pas pour débutants.
- Avatars et réactions (👍 😂 😮 😡) en ligne.
- Musique et effets sonores réglables.
- Animations, mise en évidence des coups jouables et classement final avec revanche.
- Installable sur téléphone et PC (PWA), jouable hors ligne contre l’ordinateur après une première visite.

## Captures d’écran

| Accueil | Joueurs et difficulté |
|---|---|
| ![Accueil](captures/01-accueil.png) | ![Joueurs et difficulté](captures/02-nombre-joueurs.png) |

| Partie privée | Salle d’attente |
|---|---|
| ![Partie privée](captures/04-amis.png) | ![Salle d’attente](captures/05-salle-attente.png) |

| Règles | Paramètres |
|---|---|
| ![Règles](captures/03-regles.png) | ![Paramètres](captures/08-parametres.png) |

### Combat
![Combat](captures/06-partie-combat.png)

### Table à 4 joueurs
![Partie à 4 joueurs](captures/07-partie.png)

## Règles du jeu

Chaque joueur a **2 actions** par tour.

| Action | Effet |
|---|---|
| Construire | Poser au moins 2 cartes, dont une carte de base. On peut ajouter des cartes identiques, Silver ou Gold. |
| Attaquer | Viser le groupe du dessus d’un adversaire avec le même type, Silver ou Gold. |
| Défendre | Répondre avec une puissance au moins égale. |
| Brûler | Défausser 1 ou 2 cartes. |
| Récupérer | Reprendre une carte de la défausse avec une carte identique. |
| Piocher | Remonter sa main à 5 cartes, dans un délai de 7 secondes. |

**Points d’un groupe** de *n* cartes : `25 × (n × (n − 1) / 2 + 1)`, doublés avec Double Prix.

**Fin de partie** : la pioche est vide et plus personne ne peut jouer. Le meilleur score gagne.

## Les cartes

| Carte | Effet |
|---|---|
| Maison, TV, Lait, Voiture, Vélo, Téléphone | Cartes de base (4 types tirés au sort par partie). |
| Silver / Gold | Puissance 1 / 2, complètent un groupe. |
| Double Prix | Double la valeur d’un de vos groupes. |
| Double Action | 2 actions de plus, une fois par tour. |
| Stop | Bloque le prochain tour d’un adversaire. |
| Barrière | Protège un groupe ; on ne peut plus rien y ajouter. |
| Bolt Cutter | Casse une barrière. |
| Selector | Vole n’importe quel groupe adverse (Bolt Cutter requis si barrière). |
| Bouclier | Annule une attaque, un vol ou un Stop. |

## Jouer entre amis

1. Choisissez **Jouer avec des amis**, puis votre pseudo.
2. L’hôte crée la partie et partage le code, le lien ou le QR code.
3. Les invités rejoignent, puis l’hôte démarre. Les places libres sont jouées par l’ordinateur.

L’hôte doit garder sa page ouverte.

## Lancer le projet en local

```bash
git clone https://github.com/hocineguelaache-cmd/tower-of-cards.git
cd tower-of-cards
python3 -m http.server 8000
```

Puis ouvrez http://localhost:8000.

## Technologies

HTML, CSS et JavaScript sans framework, [PeerJS](https://peerjs.com) (connexion entre joueurs), [QRCode.js](https://github.com/davidshimjs/qrcodejs), Web Audio, Service Worker (PWA) et GitHub Pages.

## Limites connues

- Les mains circulent entre les navigateurs : un joueur technique pourrait voir les cartes des autres.
- Certains réseaux peuvent bloquer la connexion en ligne.
- En ligne, le Bouclier se joue automatiquement contre Stop.

## Auteur

**GUELACHE Hocine**, étudiant en Génie Logiciel à l’Université de Béjaïa.

## Licence

© 2026 GUELACHE Hocine. Tous droits réservés. Voir [LICENSE](LICENSE).
