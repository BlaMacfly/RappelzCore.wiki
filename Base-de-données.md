# Base de données

> Les bases s'appellent `rcore_*` depuis le 23/11/2026 (avant : `acore_*`, noms par défaut d'AzerothCore). Les tables et leur structure n'ont pas changé : une installation existante peut garder ses bases `acore_*` en conservant ses lignes `…DatabaseInfo`.

RappelzCore utilise **exactement le schéma SQL d'AzerothCore**, importé du dépôt officiel
(`data/sql/base`, commit `3179ea3` du 25/10/2026) :

| Base | Tables | Contenu fourni |
|---|---:|---|
| `rcore_auth` | 22 | structure + données de base d'AzerothCore (`realmlist`, permissions…) |
| `rcore_characters` | 108 | structure + données de base |
| `rcore_world` | 309 | **structure seule** ; les données viennent du client Rappelz via `rz-dbimport` |

Les ajouts propres à RappelzCore sont dans `sql/custom/` et ne modifient aucune table.

## Mise en place

```bash
# 1. Utilisateur rcore/rcore et bases (comme data/sql/create/create_mysql.sql d'AzerothCore)
mariadb -uroot -p < sql/create/create_mysql.sql

# 2. Schéma AzerothCore + ajouts RappelzCore
tools/sql/import_all.sh 127.0.0.1 3306 rcore rcore

# 3. Données du monde depuis les DBC (voir Conversion du client)
rz-dbimport --data-dir <DataDir> --apply "127.0.0.1;3306;rcore;rcore;rcore_world"
```

`rz-dbimport` écrit aussi le SQL dans `sql/import/db_world/rappelz_world.sql` (option `--out`).

| DBC | Tables AzerothCore | Lignes (NoLimits) |
|---|---|---:|
| `Item.dbc` | `item_template` | 34 682 |
| `Monster.dbc` | `creature_template`, `creature_template_model` | 7 940 |
| `NpcResource.dbc` | `creature_template` (entry + 1 000 000), `creature` | 1 497 PNJ placés |
| `Quest.dbc` | `quest_template` | 986 |
| `WorldLocation.dbc` | `game_tele` | 407 |

## Correspondance Rappelz ↔ AzerothCore

| Rappelz | AzerothCore |
|---|---|
| compte, mot de passe | `account` : username en majuscules, `salt`/`verifier` SRP6 (N, g = 7 d'AzerothCore) |
| clé one-time auth → jeu | `account.session_key` (8 premiers octets, effacée après usage) |
| serveurs | `realmlist`, `realmcharacters` |
| niveau GM | `account_access.gmlevel` (0 joueur, 1 modérateur, 2 GM, 3 administrateur) |
| bannissements | `account_banned`, `ip_banned` |
| personnage | `characters` : `race` (3 Gaia, 4 Deva, 5 Asura), `gender` = sexe − 1, `class` = classe de base du métier, `level`, `xp`, `money` (rupees), `position_*`, `health`, `power1` |
| métier exact, niveau de métier, JP, apparence, couche | `character_settings` (`source = 'rappelz'`, `clé=valeur;…`) |
| inventaire | `item_instance` + `character_inventory` : `bag = 0`, `slot` 0–27 = emplacement porté, ≥ 28 = sac (index + 28) |
| objets | `item_template` (prix, niveau, races/classes autorisées, durabilité, description) |
| monstres | `creature_template` (entry = id Monster.dbc) ; points d'apparition dans `creature` |
| PNJ | `creature_template` (entry = 1 000 000 + id NpcResource) ; `creature` pour leurs positions |
| boutiques | `npc_vendor` (entry du PNJ, objet) |
| quêtes | `quest_template` |
| lieux de téléportation | `game_tele` |
| démarrage du serveur | `uptime`, population et drapeau de `realmlist` |

Contraintes héritées du schéma :
- noms de personnage limités à 12 caractères (`characters.name`) ;
- mots de passe limités à 16 caractères (règle AzerothCore).

## Comptes

Dans la console du worldserver (voir [[Serveurs et console|Serveurs-et-console]]) :

```
account create <compte> <mot_de_passe> [email]
account set gmlevel <compte> 3 -1
```

Comme le hachage SRP6 est celui d'AzerothCore, les comptes d'un serveur AzerothCore existant
fonctionnent aussi.
