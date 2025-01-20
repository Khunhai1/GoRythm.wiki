# Programmation Go - Mini-projet Tic-Tac-Toe

- Auteurs : Elian Waeber & Valentin Roch
- Date : 20.01.2025
- Version : 1.1

# Table des matières

1. [Introduction](#introduction)
2. [Problèmes de l'application reprise](#problems)
3. [Mise à jour des dépendances](#update)
4. [Fonctionnalités](#features)
   1. [Génération d'images](#imagesgen)
   2. [WebAssembly](#wasm)
   3. [Modes de jeu](#modes)
   4. [Algorithme Minimax](#minimax)
   5. [GoRythm](#gorythm)
5. [Analyse statique](#staticcheck)
6. [Tests unitaires et coverage](#unittests)
7. [Pipeline Github CI/CD](#pipeline)
8. [Conclusion](#conclusion)

# Introduction

C'était long

# Problems

L'application initiale présentait plusieurs problèmes, notamment des dépendances obsolètes, un code peu lisible et non conforme aux bonnes pratiques, ainsi que des fonctionnalités limitées. Nous avons identifié les points suivants à améliorer :

1. Utilisation de versions obsolètes des dépendances.
2. Présence de "magic numbers" et de code dupliqué.
3. Manque de tests unitaires et de couverture de code.
4. Absence de génération dynamique des images.
5. Pas de mode de jeu contre l'ordinateur.
6. Structure de code monolithique.

Lors de la reprise du code sur github : https://github.com/LempekPL/GoTicTacToe \
Il y avait quelque problèmes, notamment une erreur de détection dans la victoire, des packages déprécié, des nombres magiques ou encore le faite que tout était dans un fichier. Dans un premier temps, il a fallu comprendre le code puis pouvoir l'adapter à nos besoin.

# Update

Vu que le repository git a eu sa dernière update il y a 4 ans, certain package devait être mis à jour. Notamment le `ebiten/v2/text` qui est maintenant `ebiten/v2/text/v2`

# Features

## ImagesGen

Les images du jeu, auparavant stockées sous forme de fichiers statiques, sont désormais générées dynamiquement lors de l'initialisation de la partie. Cela présente plusieurs avantages :

- Réduction du poids du projet.

- Meilleure compatibilité avec le mode WebAssembly.

- Flexibilité pour personnaliser les visuels sans modifier les ressources préexistantes.

## WASM

Le jeu a été compilé pour être exécuté directement dans un navigateur web grâce à WebAssembly (WASM). Cela permet de convertir du code Go en un format exécutable par les navigateurs, offrant la possibilité de jouer sans installation.

Une problèmatique était que certaines ressources (comme les images et fichiers audio) devaient être accessibles directement depuis le navigateur, même après la compilation en WASM. Pour résoudre ce problème, nous avons embarqué ces ressources dans le binaire du jeu sous forme d’un tableau binaire. Ces données sont ensuite décodées et chargées dynamiquement à l’exécution.

## Modes

Nous avons ajouté plusieurs modes de jeu :
1. PVP - Classic
2. EasyCPU
3. HardCPU
4. PVP - GoRythm

Il y a donc la possibilité de jouer soit contre une autre personne ou un ordinateur, il y a 2 difficultés d'ordinateur sur le mode classique de TicTacToe

Le mode GoRythm est uniquement contre un autre joueur, le principe est de pouvoir généré un score selon le timing à laquel on va placer notre symbole sur la grille, le gagnant est défini par le score mais la victoire rapporte aussi des points

## Minimax

L’algorithme Minimax a été implémenté pour permettre à l’ordinateur de jouer de manière optimale en explorant toutes les possibilités de jeu afin de déterminer le meilleur coup à chaque tour.

### Principe de fonctionnement
Le Minimax repose sur une représentation de la partie sous forme d’un arbre de décision, où :

- L’état actuel de la partie constitue la racine de l’arbre.
- Chaque branche représente un coup possible.
- Chaque nœud explore les conséquences de ces coups, jusqu’à une condition terminale (victoire, défaite ou match nul).

Pour chaque état de jeu :

1. Attribution d’un score :

- Un score positif (par exemple +10) est attribué si l’ordinateur gagne.
- Un score négatif (par exemple -10) est attribué si l’adversaire gagne.
- Un score nul (0) est donné en cas d’égalité.

2. Alternance des rôles :

- Lors du tour de l’ordinateur, l’algorithme maximise le score, cherchant à garantir la meilleure issue pour lui-même.
- Lors du tour de l’adversaire, l’algorithme minimise le score, cherchant à réduire les chances de victoire de l’ordinateur.

3. Recherche du coup optimal :

L’algorithme explore chaque possibilité et choisit le coup qui maximise le score final pour l’ordinateur, tout en minimisant les opportunités de l’adversaire. Après chaque coup, le processus est recalculé dynamiquement en fonction de la nouvelle situation.

## GoRythm

Notre idée principale était ce mode de jeu, permettre de pouvoir jouer avec une musique et de faire un score basé sur le timing à laquelle les symboles sont posées.

### Principe du mode

L’objectif est de placer ses symboles sur la grille au bon moment, en suivant un indicateur visuel synchronisé avec une musique. Trois fenêtres de timing sont disponibles :

- Timing parfait : Le placement le plus précis, rapportant le maximum de points.
- Timing correct : Une précision moyenne, offrant un score modéré.
- Timing imprécis : Un placement hors du bon moment, qui rapporte peu ou pas de points.

La victoire est définie par l'accumulation des points, mais un alignement de trois symboles (horizontalement, verticalement ou en diagonale) offre des points supplémentaire. L'alignement 

### Mécanique de jeu
Pour éviter des parties trop courtes, une mécanique spéciale est intégrée après 3 symboles d'un joueur :

- Chaque joueur ne peut avoir que trois symboles actifs sur la grille.
- Lorsqu’un joueur tente de placer un quatrième symbole, le plus ancien est automatiquement grisé, puis supprimé une fois le nouveau symbole posé.

Cette règle change la manière de jouer au TicTacToe pour atteindre la victoire.

# StaticCheck


# UnitTests

Des tests unitaires ont été ajoutés pour couvrir la majeure partie du code. Nous avons utilisé le framework de test intégré de Go pour écrire et exécuter ces tests, et nous avons vérifié la couverture de code pour nous assurer que les tests couvrent bien les différentes parties du projet.


# Pipeline


# Conclusion

:GopherHappy: