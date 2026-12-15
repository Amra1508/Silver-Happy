# Rob'Out

![C](https://img.shields.io/badge/Langage-C-00599C?logo=c&logoColor=white)
![Raylib](https://img.shields.io/badge/Graphismes-raylib-000000)
![Windows](https://img.shields.io/badge/Plateforme-Windows-0078D4)

## Présentation

**Rob'Out** est un jeu de labyrinthe en 2D développé en C avec la bibliothèque graphique [raylib](https://www.raylib.com/), dans le cadre d'un projet scolaire à l'ESGI.

Le joueur incarne un robot et doit trouver la sortie du labyrinthe tout en évitant les ennemis, en récupérant des soins et en collectant des pièces pour améliorer son score.

Les labyrinthes sont générés aléatoirement lors d'une nouvelle partie, ce qui renouvelle l'expérience de jeu.

## Fonctionnalités

- Six niveaux de difficulté progressive.
- Génération procédurale de labyrinthes par exploration récursive.
- Déplacements du robot et gestion des collisions avec les murs.
- Ennemis et projectiles, points de vie et bonus de soin.
- Collecte de pièces et système de score tenant compte du temps et des dégâts subis.
- Classement local des cinq meilleurs scores par niveau.
- Sauvegarde et reprise d'une partie.
- Menus interactifs, pause et écrans de victoire ou de défaite.
- Personnalisation de la couleur du robot et du volume sonore.
- Caméra 2D, effets d'ombre sur certains niveaux et fenêtre redimensionnable.

## Technologies utilisées

| Technologie | Utilisation |
| --- | --- |
| C (C99) | Logique du jeu et structures de données |
| raylib | Affichage 2D, audio, entrées utilisateur et collisions |
| GCC | Compilation du code source |
| Make | Automatisation de la compilation et du lancement |
| Fichiers locaux | Stockage des labyrinthes, sauvegardes et scores |
| Git / GitHub | Gestion de versions |

## Installation et lancement

### Prérequis

Le Makefile fourni est configuré pour Windows. Il nécessite :

- GCC (par exemple via MinGW-w64) ;
- GNU Make et un terminal compatible avec les commandes Unix (par exemple MSYS2) ;
- raylib installée et accessible au compilateur et à l'éditeur de liens ;
- Git pour cloner le dépôt.

### Cloner le projet

```bash
git clone https://github.com/Amra1508/Rob-Out.git
cd Rob-Out
```

### Compiler et lancer

Depuis la racine du dépôt, dans un terminal compatible :

```bash
mkdir -p maps save scores
make run
```

Pour compiler sans lancer le jeu :

```bash
make
```

Pour lancer le jeu après compilation :

```bash
./executable/robout.exe
```

Pour supprimer les fichiers de compilation :

```bash
make clean
```

> Lancez le jeu depuis la racine du dépôt afin que les ressources et fichiers locaux soient correctement accessibles. Une adaptation du Makefile est nécessaire pour compiler sur Linux ou macOS.

## Commandes du jeu

| Commande | Action |
| --- | --- |
| Flèches directionnelles ou W, A, S, D | Déplacer le robot |
| Clic gauche | Interagir avec les menus et activer la pause |

Dans le menu des paramètres :

| Commande | Action |
| --- | --- |
| Flèches gauche / droite | Modifier la couleur du robot |
| Flèches haut / bas | Régler le volume |
| Espace | Activer ou désactiver le son |

## Organisation du projet

```text
Rob-Out/
├── code/          # Code source C
├── include/       # Fichiers d'en-tête (.h)
├── resources/     # Ressources du jeu
├── scores/        # Classements locaux
├── menu.mp3       # Fichier audio
├── Makefile       # Compilation et lancement
└── .gitignore
```

Le code est organisé en modules dédiés à la logique de jeu (`gameplay`), au monde et aux labyrinthes (`world`), à l'affichage (`display`), aux menus (`components`) et aux éléments communs (`global`). Le point d'entrée est `code/main.c`.

Les dossiers `maps/` et `save/` servent respectivement aux cartes générées et aux parties sauvegardées. Le dossier `executable/` contient les fichiers de compilation générés par Make.

## Compétences mises en pratique

- Programmation en C et manipulation de structures de données.
- Algorithmique et génération procédurale de labyrinthes.
- Développement d'une interface graphique 2D et d'une boucle de jeu.
- Gestion des collisions, des événements et des états du jeu.
- Organisation modulaire du code et séparation des responsabilités.
- Lecture et écriture de fichiers, sauvegarde des données et gestion des scores.
- Automatisation de la compilation et gestion de versions avec Git.

## Contexte du projet

Projet réalisé dans le cadre de la formation en informatique à l'ESGI, en 2025-2026.

[Dépôt GitHub du projet](https://github.com/Amra1508/Rob-Out)

