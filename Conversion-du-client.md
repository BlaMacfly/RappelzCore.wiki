# Conversion du client

`rz-extractor` convertit un client Rappelz NoLimits en installation **RappelzRust**, rangée comme un
client World of Warcraft 3.3.5. Il en extrait aussi les DBC du serveur, comme le `map_extractor`
d'AzerothCore.

## 1. Client Rappelz → installation RappelzRust

```bash
rz-extractor client --client "Rappelz NoLimits" --out RappelzRust --locale frFR --codepage windows-1252
```

| Option | Défaut | Rôle |
|---|---|---|
| `--client` | — | dossier du client Rappelz (`data.000`, `Resource\`) |
| `--out` | — | dossier d'installation à produire |
| `--locale` | `frFR` | locale façon WoW (`enUS`, `frFR`, `deDE`…) |
| `--codepage` | `windows-1252` | code page des textes (`db_string(<codepage>).rdb`) |
| `--max-archive-mb` | `1900` | taille maximale d'un MPQ avant `common-2.MPQ`… |
| `--compression` | `6` | niveau zlib (0 = stocké, 9 = maximum) |
| `--realmlist` | `127.0.0.1` | adresse écrite dans `realmlist.wtf` |
| `--dbc-only` | — | ne produire que le MPQ de locale (DBC) |

Résultat :

```
RappelzRust/
  Data/common.MPQ, common-2.MPQ…        ressources (World, Character, Creature, Textures…)
  Data/frFR/locale-frFR.MPQ             DBFilesClient\*.dbc (bases du jeu)
  Data/frFR/realmlist.wtf               set realmlist 127.0.0.1
  WTF/Config.wtf                        options du client
```

Sur le client NoLimits : 6,4 Go → 3,5 Go de MPQ en ~40 s, 125 252 ressources et 25 tables
converties en DBC. Copiez ensuite `RappelzRust.exe` dans le dossier produit.

Les MPQ sont au format v1 standard, donc lisibles par Ladik's MPQ Editor ou StormLib. Les ressources
gardent leur nom Rappelz d'origine, rangées par dossier :

| Dossier MPQ | Contenu |
|---|---|
| `World\Maps\` | cartes `.nfm`, `.nfa`, `.nfw`, `.qpf`… ; `World\Maps\Tiles\` : minicarte |
| `Character\` | modèles et animations des personnages joueurs |
| `Creature\` | monstres, invocations, PNJ |
| `World\` | décors |
| `Spells\` | effets visuels |
| `Interface\` | fenêtres `.nui`, sprites `.spr`, icônes (`Interface\Icons\`), scripts et `.cfg` |
| `Sound\` | sons `.wav`, musiques (`Sound\Music\*.ogg`) |
| `Fonts\` | polices |
| `Textures\` | autres textures |
| `DBFilesClient\` | bases `.dbc` (dans le MPQ de locale) |

## 2. Vérification

```bash
rz-extractor verify --client "Rappelz NoLimits" --data RappelzRust/Data
```

Relit chaque ressource dans les MPQ et la compare octet par octet à l'original (125 212 fichiers
identiques, 0 erreur).

## 3. DBC du serveur

```bash
rz-extractor dbc --data RappelzRust/Data --locale frFR --out <DataDir du worldserver>
```

Les fichiers vont dans `<DataDir>/dbc/` : `Item.dbc`, `Monster.dbc`, `NpcResource.dbc`, `Job.dbc`,
`Quest.dbc`, `WorldLocation.dbc`, `String.dbc`…

## Tables converties

`.rdb` → `.dbc` (WDBC, une colonne de 4 octets par champ, textes en UTF-8) :

| RDB | DBC |
|---|---|
| `db_item.rdb` + `db_item.ref` | `Item.dbc` + `ItemResource.dbc` |
| `db_monster.rdb` | `Monster.dbc` (ids décodés) |
| `db_npcresource.rdb` | `NpcResource.dbc` |
| `db_string(<codepage>).rdb` | `String.dbc` (`niss` : code, groupe, nom, texte) |
| `db_skill`, `db_skilltree`, `db_skillstage`, `db_job`, `db_quest`, `db_questlink`, `db_worldlocation`, `db_dropgroup`… | `Skill.dbc`, `SkillTree.dbc`, `Job.dbc`, `Quest.dbc`… |

Les `.rdb` de `Resource\` remplacent ceux de l'archive. Avec l'option `notenc`, le client d'origine
lit en effet `./Resource/` en clair.
