# Les Tuiles

Le jeux est organisé en tuiles hexagonales.
Elles sont de plusieurs types:
* Vide
* Construite
* Connectées

__Autres types à implémenter si on a le temps:__
__* Eau__
__* Ferme__
__* Fertile__

## Les Tuiles Vides

Les tuiles vide peuvent être colonisées rapidement par le Champignon ou par des Villes.

Le temps requis pour les coloniser est petit: 1 sec. (si realtime)

Ça prend 1 point d'action pour les coloniser. (si turn-based)

## Les Tuiles Construites

Les tuiles construites peuvent être colonisées lentement par le Champignon.

Elles colonisent les tuiles adjacentes avec une certaine vitesse similaire au Champignon.

Le temps pour les coloniser est long: 9 sec. (si realtime)

Ça prend 3 point d'action pour les coloniser. (si turn-based)

## Les Tuiles Connectées

Les tuiles connectées peuvent être colonisées lentement par des Villes.

Les tuiles qui ne sont pas des connectées peuvent être colonisées par le Champignon, si le joueur le décide.

Le temps pour les coloniser est long: 10 sec. (si realtime)

Ça prend 4 point d'action pour les coloniser. (si turn-based)