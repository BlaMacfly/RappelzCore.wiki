# Architecture

Le projet est un workspace Cargo réparti sur deux branches. Les crates `shared/` communes sont
présentes sur les deux branches.

```
shared/
  rz-common     configuration .conf (AzerothCore), journalisation
  rz-mpq        MPQ v1 : lecture, écriture, chaîne common*/locale/patch* (format WoW)
  rz-dbc        WDBC : lecture, écriture, chaînes de format façon DBCfmt.h
  rz-rappelz    formats Rappelz d'origine : archive data.000-008, .rdb → .dbc, DBC par nom de champ
  rz-proto      protocole : XRC4, RSA/AES, messages TS_* (msg.rs, msg_game.rs), connexions tokio
  rz-database   MySQL (sqlx) sur le schéma AzerothCore, SRP6         [branche RappelzCore]
  rz-texture    DDS (DXT1/3/5, non compressé), TGA, JPEG, PNG, BMP    [branche RappelzRust]
  rz-terrain    cartes nFlavor .nfm et fichiers associés              [branche RappelzRust]
  rz-model      modèles .nx3, animations .naf, objets .cob            [branche RappelzRust]
  rz-ui         interface d'origine .spr / .nui, règles de dessin     [branche RappelzRust]
RappelzCore/                                                          [branche RappelzCore]
  authserver    comptes, royaumes, clé one-time
  worldserver   lobby, monde, visibilité, chat, inventaire, PNJ, combat, GM, console
  tools/rz-dbimport   DBC → acore_world
RappelzRust/
  client        RappelzRust.exe (macroquad)                          [branche RappelzRust]
  tools/rz-extractor  client Rappelz → MPQ/DBC ; DBC serveur
  tools/rz-bot        client de test sans interface
sql/   conf/   tools/                                                 [branche RappelzCore]
docs/re/                                                              rétro-ingénierie
```

## Serveur

- **authserver** : une tâche tokio par connexion. Lit `account`, `account_access`,
  `account_banned`, `ip_banned` et `realmlist`. Écrit `account.session_key` et `last_login`.
- **worldserver** :
  - état partagé `World` (joueurs, PNJ, monstres) derrière un `Mutex` ;
  - un tick de 200 ms gère combat, poursuite, réapparition, régénération et visibilité ;
  - chaque session a une tâche de lecture et une tâche d'écriture (canal), et reçoit du monde des
    `WorldEvent` (récompenses, mort) qu'elle applique à son personnage en base ;
  - données statiques (`GameData`) : DBC du `DataDir`, plus `creature`, `creature_template`,
    `npc_vendor`, `game_tele` et `item_template`.

## Client

- **Réseau** : un thread tokio pour la connexion auth puis jeu. Il échange des `NetCmd` / `NetEvent`
  avec la boucle de rendu.
- **Ressources** :
  - `Assets` gère la chaîne de MPQ et l'index des noms Rappelz d'origine (via les `(listfile)`) ;
  - il charge les DBC (`String`, `Item`, `ItemResource`, `Monster`, `NpcResource`, `Job`) et met
    les textures en cache.
- **Rendu** (macroquad) :
  - `Terrain` : morceaux de 1008 unités, textures de sol précalculées, décors ;
  - `ModelCache` : décors statiques et `Rig` animés (skinning CPU) ;
  - `RzUi` : fenêtres `.nui` d'origine ;
  - `WorldState` : simulation et HUD.

## Repères

| | Valeur |
|---|---|
| Carte `mXXX_YYY` | origine (XXX·16128, YYY·16128), 64×64 segments de 6×6 cases de 42 unités |
| Axes monde | X est, Y nord, Z haut |
| Modèles | repère 3ds Max (Z haut, face vers −Y), 1 unité ≈ 10 cm |
| Rendu | X est, Y haut, Z nord (Y et Z échangés) |
| Horloge réseau | centièmes de seconde (`TS_TIMESYNC`) |
| Animations | 4 800 ticks par seconde |
