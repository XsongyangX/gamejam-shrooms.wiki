# Gameplay

## Overview

Le joueur joue un champignon qui doit se répendre sur une carte pour prendre le contrôle du monde (pour le bien de tous).

## But du jeu

Coloniser toute la carte pour reconnecter la nature et les humains.

## Mécaniques

* Colonisation de tuiles adjacentes
* Changer la vitesse d'écoulement du temps (si realtime)
* Déplacer la caméra / zoomer

Idée pour la suite:
* Lancer des colonies remote

## Turn-Based

Le jeu se déroule en deux phases:
* Le tour du Champignon
* Le tour des Villes

Chaque phase est limitée par des points d'action.
Chaque action demande un nombre de points d'action spécifique.
Le nombre de points d'action pour chaque phases évolue en fonction de la progression de la partie (à spécifier comment plus tard).

### Tour du Champignon

Le joueur choisie une tuile à coloniser. Cela lui prend un nombre de points d'action.
Et ainsi de suite jusqu'à ce qu'il n'y ait plus de points d'action ou si le joueur décide terminer son tour.

### Tour des Villes

Chaque ville choisie une tuile à coloniser en fonction de ses points d'action restants (Algorithme à définir). Une fois qu'elle n'en a plus, c'est à la ville suivante et ainsi de suite jusqu'à ce que chaque ville ait dépenser le maximum possible de ses points d'action.
