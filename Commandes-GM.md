# Commandes GM

Les commandes se tapent dans le chat du jeu et commencent par `.`. Les GM peuvent aussi utiliser
`/`. Le niveau requis vient de `account_access.gmlevel` : 0 joueur, 1 modérateur, 2 GM,
3 administrateur. Les réponses arrivent sur le canal `@NOTICE`.

| Commande | Niveau | Effet |
|---|:---:|---|
| `.help` | 0 | commandes disponibles pour votre niveau |
| `.gps` | 0 | position actuelle |
| `.online` | 0 | joueurs connectés |
| `.save` | 0 | sauvegarde du personnage |
| `.server info` | 0 | état du serveur |
| `.tele <lieu>` | 1 | téléportation vers un lieu de `game_tele` (préfixe accepté) |
| `.go <x> <y> [z]` | 1 | téléportation aux coordonnées |
| `.appear <joueur>` | 1 | rejoindre un joueur |
| `.summon <joueur>` | 2 | faire venir un joueur |
| `.announce <texte>` | 2 | annonce à tous |
| `.level <n>` | 2 | niveau du personnage (statistiques recalculées) |
| `.money <n>` | 2 | ajoute (ou retire si négatif) des rupees |
| `.additem <id> [nombre]` | 2 | ajoute un objet (id d'`Item.dbc` / `item_template`) |
| `.spawn <id_monstre> [respawn_s]` | 2 | place un monstre à côté de vous, enregistré dans `creature` |
| `.vendor add <id_objet>` | 3 | ajoute l'objet à la boutique du PNJ le plus proche (`npc_vendor`) |

Exemple pour remplir une boutique et un terrain de chasse à Laksy :

```
.tele Laksy
.vendor add 101101
.spawn 711 30
```

Le monstre 711 est la Tortue de Ullr (niveau 1), l'objet 101101 l'Épée Longue. Les ids se
trouvent dans `acore_world.creature_template` et `acore_world.item_template`.
