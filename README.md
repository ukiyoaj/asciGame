# Ukiyo — monde ASCII

Un petit monde ouvert de nuit, entièrement dessiné en caractères ASCII, jouable dans le navigateur.
Un ronin au chapeau de paille explore un village, un lac, un sanctuaire et des forêts, et affronte des bandits, des brutes et un boss, l'Oni des marais.

**[Jouer en ligne](https://ukiyoaj.github.io/asciGame/)**

![Le village de Kirihama](apercu.jpg)

## Lancer le jeu

Aucune installation : joue directement [en ligne](https://ukiyoaj.github.io/asciGame/), ou ouvre `index.html` dans un navigateur (Chrome, Firefox, Edge, Safari).

## Commandes

**Clavier et souris**

| Action | Touches |
| --- | --- |
| Marcher | ZQSD / WASD / flèches |
| Dash (invincible pendant le dash) | Espace ou Shift |
| Attaquer | J, K ou clic gauche (vise la souris) |
| Combo tourbillon | 3 attaques d'affilée |
| Jour / nuit | N |
| Carte | M |
| Zoom | molette ou + / − |

**Mobile** : glisse sur la moitié gauche de l'écran pour marcher, ⚔ pour attaquer, » pour le dash. Touche la moitié droite pour frapper dans une direction.

## Contenu

- Régions : village de Kirihama, lac du Miroir, sanctuaire du Vent, bosquet des cerisiers, forêt de bambous, prairie fleurie, terrain d'entraînement, clairière de l'Oni.
- Ennemis : bandits (rapides), brutes (résistantes, parent parfois), Oni des marais (boss).
- 10 cœurs de vie, régénération hors combat, réapparition au village.
- Herbe et bambous coupables, arbres qui tremblent, lucioles, pétales, cycle jour/nuit, mini-carte, bruitages générés en direct.

## Technique

- Un seul fichier HTML, sans dépendance ni build.
- Le monde est généré de façon procédurale (bruit de valeur et graine fixe), puis rendu à chaque image dans une grille de caractères.
- Chaque case calcule sa lumière (lune, lanternes, fenêtres), choisit un caractère selon sa luminosité et sa matière, puis l'ensemble est dessiné sur un `<canvas>` à partir d'un atlas de glyphes.
- Les sons sont synthétisés avec la Web Audio API.

## Auteur

Amine Jebali, [ukiyoaj.github.io](https://ukiyoaj.github.io)
