Jeu Sokoban

Implémentation en Python du jeu de réflexion classique Sokoban — gestion de niveaux, déplacement de caisses et logique de grille en terminal.


📋 Table des matières

Aperçu
Fonctionnalités
Règles du jeu
Structure du projet
Installation
Utilisation
Format des niveaux
Concepts techniques
Améliorations prévues


Aperçu
Sokoban est un jeu de puzzle japonais dans lequel le joueur doit pousser des caisses sur des cases cibles dans une grille 2D. Ce projet en implémente une version jouable en terminal, avec gestion de plusieurs niveaux et logique de collision complète.

Fonctionnalités

Déplacement du joueur dans les 4 directions (haut, bas, gauche, droite)
Poussée de caisses avec détection de blocage
Chargement de niveaux depuis des fichiers texte
Détection automatique de la victoire
Interface terminal claire et lisible


Règles du jeu

Le joueur peut se déplacer dans 4 directions
Il peut pousser une caisse, jamais la tirer
Il est impossible de traverser les murs ou d'empiler les caisses
Le niveau est résolu lorsque toutes les caisses sont placées sur des cibles


Structure du projet
Jeu-Sokoban/
├── Jeu-Sokoban-main/
│   ├── main.py          # Point d'entrée du jeu
│   ├── game.py          # Logique principale (état, déplacements, victoire)
│   ├── level.py         # Chargement et parsing des niveaux
│   ├── levels/          # Fichiers de niveaux (.txt)
│   └── README.md

Installation
Prérequis : Python 3.x
bashgit clone https://github.com/Azizjaz/Jeu-Sokoban.git
cd Jeu-Sokoban/Jeu-Sokoban-main
python main.py

Utilisation
Lancez le jeu depuis le terminal :
bashpython main.py
Utilisez les touches directionnelles pour déplacer le personnage. Appuyez sur R pour recommencer le niveau en cours.

Format des niveaux
Les niveaux sont définis dans des fichiers texte avec la convention suivante :
CaractèreSignification#Mur Sol vide.Case cibleCCaisse@JoueurXCaisse sur cible
Exemple de niveau :
########
#      #
#  C . #
#  @   #
########

Concepts techniques

Gestion d'état : représentation de la grille comme matrice 2D, mise à jour à chaque déplacement
Détection de collisions : vérification des cases adjacentes avant tout mouvement
Logique de grille : les entités (joueur, caisses, cibles) sont superposables selon des règles précises
Chargement de niveaux : parsing ligne par ligne des fichiers texte vers une structure de données interne


Améliorations prévues

 Undo / Redo
 Compteur de mouvements et chronomètre
 Générateur de niveaux procédural
 Interface graphique (Pygame ou Tkinter)
 Solver automatique (BFS / A*)
 Version web
