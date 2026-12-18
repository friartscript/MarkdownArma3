# Configuration Eden — variables et zones d'opération

Ce document décrit les noms à donner aux objets dans Eden. Aucun marqueur de zone d'opération, GameLogic ou héliport n'est placé dans Eden : seuls `player_0`, `player_1` et `player_2` sont requis.

## 1. Variables des objets à renseigner dans Eden

Sélectionner l'objet dans Eden et renseigner son champ **Variable Name** exactement comme indiqué (mode SP/COOP 1 à 3 joueurs).

| Élément | Variable Name | Rôle |
|---|---|---|
| Chef d'équipe jouable | `player_0` | Chef d'équipe |
| Équipier jouable 1 | `player_1` | Équipier jouable |
| Équipier jouable 2 | `player_2` | Équipier jouable |

## 2. Zones d'opération et positions dynamiques

- Aucun marqueur de zone d'opération n'est placé dans Eden : seuls `player_0`, `player_1` et `player_2` sont requis.
- **Aucun GameLogic ni héliport :** ne pas placer de `Logic` ni de `Land_HelipadEmpty_F` dans Eden. Tous les lieux de spawn, positions de rendez-vous et sites de mission sont calculés aléatoirement et dynamiquement en jeu par le code (`worldSize`, `nearestLocations`, `selectBestPlaces`), avec validation terrain.
