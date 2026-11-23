# Configuration

Les fichiers `conf/authserver.conf.dist` et `conf/worldserver.conf.dist` sont à copier en
`authserver.conf` / `worldserver.conf` à côté des binaires (ou à passer avec `-c`). Si le `.conf`
manque, le serveur lit le `.dist`.

Le format est celui d'AzerothCore : `Clé = valeur`, commentaires `#`, sections `[...]` ignorées.
Toute clé peut être surchargée par une variable d'environnement `AC_<CLE_EN_MAJUSCULES>`, par
exemple `AC_LOGIN_DATABASE_INFO` ou `AC_WORLD_SERVER_PORT`.

Bases de données : `"hôte;port;utilisateur;mot_de_passe;base"`.

## authserver.conf

| Clé | Défaut | Rôle |
|---|---|---|
| `LoginDatabaseInfo` | `127.0.0.1;3306;rcore;rcore;rcore_auth` | base des comptes |
| `LoginDatabase.WorkerThreads` | `4` | connexions MySQL |
| `RealmServerPort` | `4615` | port des clients (`auth_port` du launcher NoLimits) |
| `BindIP` | `0.0.0.0` | adresse d'écoute |
| `LogLevel` | `2` | 0 erreurs, 1 avertissements, 2 infos, 3 débogage |
| `WrongPass.MaxCount` | `0` | échecs avant bannissement automatique (0 = jamais) |
| `WrongPass.BanTime` | `600` | durée du bannissement (s) |
| `WrongPass.BanType` | `0` | 0 = IP (`ip_banned`), 1 = compte (`account_banned`) |
| `Rappelz.NetworkKey` | `}h79q~B%al;k'y $E` | clé RC4 du flux (identique au client) |
| `Rappelz.Codepage` | `windows-1252` | code page des textes du protocole |
| `Rappelz.AutoCreateAccounts` | `0` | crée le compte à la première connexion (développement) |
| `Rappelz.ServerScreenshotUrl` | vide | image de la liste des serveurs |

## worldserver.conf

| Clé | Défaut | Rôle |
|---|---|---|
| `LoginDatabaseInfo` / `WorldDatabaseInfo` / `CharacterDatabaseInfo` | `…rcore_auth` / `…rcore_world` / `…rcore_characters` | bases |
| `RealmID` | `1` | id dans `realmlist` (son `port` doit valoir `WorldServerPort`) |
| `DataDir` | `.` | dossier contenant `dbc/` |
| `WorldServerPort` | `4514` | port des joueurs |
| `PlayerLimit` | `1000` | joueurs simultanés |
| `PlayerSaveInterval` | `900000` | sauvegarde périodique (ms) |
| `CharactersPerRealm` | `5` | personnages par compte |
| `Motd` | `Bienvenue sur RappelzCore.` | message d'accueil |
| `StartPlayerLevel` / `StartPlayerMoney` | `1` / `0` | nouveaux personnages |
| `Rappelz.StartPosition.Gaia` / `.Deva` / `.Asura` | `8330 7167` | position de départ « x y » (place de Laksy) |
| `Visibility.Distance` | `540` | distance de visibilité |
| `Rappelz.RegionSize` / `Rappelz.CellSize` | `180` / `6` | valeurs envoyées dans `TS_SC_LOGIN_RESULT` |
| `Rappelz.PlayerMoveSpeed` | `120` | vitesse envoyée dans `TS_SC_MOVE` |
| `Rappelz.MoveSpeedScale` | `1.0` | unités/s = vitesse × échelle |
| `Rappelz.MoveTolerance` | `60` | écart toléré client/serveur (anti-téléportation) |
| `Rappelz.NetworkKey` / `Rappelz.Codepage` | comme l'authserver | |

## Royaume

`sql/custom/db_auth/0001_rappelzcore_realmlist.sql` règle la ligne 1 de `realmlist` sur
`RappelzCore`, `127.0.0.1:4514`. Pour un serveur public, renseignez `address` (IP publique) et
`localAddress`. L'authserver envoie `localAddress` aux clients locaux, `address` aux autres.
