# Programmation Go - Mini-projet Tic-Tac-Toe

- Auteurs : Elian Waeber & Valentin Roch
- Date : 20.01.2025
- Version : 1.1

# Table des matières

- [Programmation Go - Mini-projet Tic-Tac-Toe](#programmation-go---mini-projet-tic-tac-toe)
- [Table des matières](#table-des-matières)
- [Introduction](#introduction)
- [Problèmes](#problèmes)
- [Update](#update)
- [Features](#features)
  - [Génération d'images](#génération-dimages)
  - [WASM](#wasm)
  - [Modes de jeu](#modes-de-jeu)
  - [Minimax](#minimax)
    - [Principe de fonctionnement](#principe-de-fonctionnement)
  - [GoRythm](#gorythm)
    - [Principe du mode](#principe-du-mode)
    - [Mécanique de jeu](#mécanique-de-jeu)
- [Analyse statique](#analyse-statique)
- [Test unitaires](#test-unitaires)
- [Pipeline](#pipeline)
- [Améliorations](#améliorations)
- [Conclusion](#conclusion)

# Introduction

Le projet GoRythm implémente un jeu basé sur le rythme en utilisant le langage de programmation Go et la bibliothèque de jeu 2D Ebitengine. La logique du jeu est compilée en WebAssembly et peut être jouée dans un navigateur web. Le projet comprend plusieurs fonctionnalités avancées telles expliquée par la suite.

# Problèmes

L'application initiale présentait plusieurs problèmes, notamment des dépendances obsolètes, un code peu lisible et non conforme aux bonnes pratiques, ainsi que des fonctionnalités limitées. Nous avons identifié les points suivants à améliorer :

1. Utilisation de versions obsolètes des dépendances.
2. Présence de "magic numbers" et de code dupliqué.
3. Manque de tests unitaires et de couverture de code.
4. Absence de génération dynamique des images.
5. Pas de mode de jeu contre l'ordinateur.
6. Structure de code monolithique.

Lors de la reprise du code sur github *https://github.com/LempekPL/GoTicTacToe*, 
Il y avait quelque problèmes, notamment une erreur de détection dans la victoire, des packages déprécié, des nombres magiques ou encore le faite que tout était dans un fichier. Dans un premier temps, il a fallu comprendre le code puis pouvoir l'adapter à nos besoin.

# Update

Vu que le repository git a eu sa dernière update il y a 4 ans, certains packages devaient être mis à jour. Notamment le `ebiten/v2/text` qui est maintenant `ebiten/v2/text/v2`. Nous avons également mis à jour d'autres dépendances pour garantir la compatibilité avec les versions récentes de Go et des bibliothèques utilisées. Cette mise à jour a permis de bénéficier des dernières fonctionnalités et corrections de bugs des bibliothèques, assurant ainsi une meilleure stabilité et performance du projet.

# Features

## Génération d'images

Les images du jeu, auparavant stockées sous forme de fichiers statiques, sont désormais générées dynamiquement lors de l'initialisation de la partie. Cela présente plusieurs avantages :

- Réduction du poids du projet.

- Meilleure compatibilité avec le mode WebAssembly.

- Flexibilité pour personnaliser les visuels sans modifier les ressources préexistantes.

Le code générant les images se trouve dans le package `internal/generation`.

## WASM

Le jeu a été compilé pour être exécuté directement dans un navigateur web grâce à WebAssembly (WASM). Cela permet de convertir du code Go en un format exécutable par les navigateurs, offrant la possibilité de jouer sans installation.

Une problèmatique était que certaines ressources (comme les images et fichiers audio) devaient être accessibles directement depuis le navigateur, même après la compilation en WASM. Pour résoudre ce problème, nous avons embarqué ces ressources dans le binaire du jeu sous forme d’un tableau binaire. Ces données sont ensuite décodées et chargées dynamiquement à l’exécution.

Cette opération est faite automatiquement dans le job "Build" du pipeline CI/CD (voir section Pipeline).

## Modes de jeu

Nous avons ajouté plusieurs modes de jeu :
1. PVP - Classic
2. EasyCPU
3. HardCPU
4. PVP - GoRythm

Il y a donc la possibilité de jouer soit contre une autre personne ou un ordinateur, il y a 2 difficultés d'ordinateur sur le mode classique de TicTacToe

Le mode EasyCPU est un mode de jeu contre l'ordinateur où l'ordinateur joue de manière aléatoire, le mode HardCPU est un mode de jeu contre l'ordinateur où l'ordinateur joue de manière optimale grâce à l'algorithme Minimax.

Le mode GoRythm est uniquement contre un autre joueur, le principe est de pouvoir généré un score selon le timing à laquel on va placer notre symbole sur la grille, le gagnant est défini par le score mais la victoire rapporte aussi des points

## Minimax

L’algorithme Minimax a été implémenté pour permettre à l’ordinateur de jouer de manière optimale en explorant toutes les possibilités de jeu afin de déterminer le meilleur coup à chaque tour.

L'algorithme implémenté se trouve dans `game/algorithms.go`.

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

- Timing parfait : Le placement le plus précis, rapportant le maximum de points (300).
- Timing correct : Une précision moyenne, offrant un score modéré (100).
- Timing imprécis : Un placement hors du bon moment, qui rapporte peu ou pas de points (50).
- Quand le timing est raté complètement, le joueur ne gagne pas de points mais son coup est quand même joué.

La victoire est définie par l'accumulation des points, mais un alignement de trois symboles (horizontalement, verticalement ou en diagonale) offre des points supplémentaire. L'alignement de trois symboles est donc un bonus pour le joueur.

La partie s'arrête lorsque l'un des joueurs a aligé 3 symboles ou que la musique est terminée.

### Mécanique de jeu
Pour éviter des parties trop courtes, une mécanique spéciale est intégrée après 3 symboles d'un joueur :

- Chaque joueur ne peut avoir que trois symboles actifs sur la grille.
- Lorsqu’un joueur tente de placer un quatrième symbole, le plus ancien est automatiquement grisé, puis supprimé une fois le nouveau symbole posé.

Cette règle change la manière de jouer au TicTacToe pour atteindre la victoire.

# Analyse statique

Nous avons utiliser L'outil `golangci-lint`, qui regroupe plusieurs linters pour effectuer une analyse approfondie et automatisée du code Go. Cet outil permet de détecter une multitude de problèmes potentiels dans le code, tels que :

- Problèmes de style : Non-respect des conventions de style Go.
- Erreurs de logique : Détections d'erreurs communes dans le code, comme des variables non utilisées ou des erreurs de syntaxe.
- Problèmes de performance : Code inefficace ou potentiellement coûteux en termes de ressources.
- Vulnérabilités de sécurité : Utilisation de pratiques de programmation potentiellement dangereuses ou obsolètes.
- Code mort : Détection de fonctions, variables ou packages inutilisés.

# Test unitaires

Des tests unitaires ont été ajoutés pour assurer le bon fonctionnement et la stabilité du code, en ayant une couverture du code au mieux. Cependant, certaines parties du projet, comme les éléments graphiques, sont plus difficiles à tester de manière unitaire.

Nous avons également intégré des tests de type fuzzing dans notre stratégie de tests. Le fuzzing est une méthode de test où des entrées aléatoires (générées à partir de seed spécifiques) sont envoyées à l'application pour découvrir des comportements inattendus ou des erreurs.

Cela permet de générer une grande variété de cas d'usage imprévus qui pourraient ne pas être capturés par les tests unitaires traditionnels. Le fuzzing est particulièrement utile pour identifier des erreurs dans des situations complexes ou lorsqu'il est difficile de couvrir tous les scénarios manuellement.

# Pipeline
Nous avons mis en place un pipeline CI/CD sur GitHub Actions pour automatiser les tests et le déploiement. Le pipeline est défini dans le fichier [.github/workflows/workflow.yml](.github/workflows/workflow.yml) et comprend les étapes suivantes :

   1. **Pre-commit** : Exécute les hooks de pre-commit pour vérifier le style de code et les erreurs courantes.
      1. **Analyse statique** : Utilise `golangci-lint` pour effectuer une analyse statique du code et détecter les problèmes potentiels. Nous avons gardé la configuration par défaut de `golangci-lint`.
   2. **Build** : Compile le projet et génère les artefacts nécessaires pour le déploiement sur GitHub Pages. Effectue également les tests unitaires.
   3. **Déploiement** : Déploie la version WebAssembly du jeu sur GitHub Pages.

Ce pipeline assure que chaque modification du code est correctement testée et déployée, garantissant ainsi une qualité de code élevée et une livraison continue des fonctionnalités. En automatisant ces processus, nous avons pu réduire les erreurs humaines et accélérer le cycle de développement, permettant ainsi une itération rapide et efficace sur le projet.

# Améliorations

Nous avons pensé à différentes features supplémentaires à notre jeu actuel :

- Chargement de musiques personnalisées
- Améliorations de l'interface
- Jouer contre l'ordinateur sur le mode GoRythm
- Mode de jeu avec des vies (GoRythm)
- Classements

# Conclusion

Ce projet nous a permis de mettre en pratique la théorie apprise lors de la première partie du cours.

En travaillant sur ce projet, nous avons rencontré et résolu divers défis techniques, ce qui nous a permis de renforcer nos connaissances dans ce langage et sur des projets de développement. Nous avons appris comment fonctionnait le moteur de jeu EbitEngine et comment améliorer le code de base. Nous avons également réussi à bien collaborer ensemble, pas seulement en se séparant les tâches, mais aussi en travaillant ensemble pour résoudre les problèmes rencontrés. 