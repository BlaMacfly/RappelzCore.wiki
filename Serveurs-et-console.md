# Serveurs et console

## Lancement

```bash
authserver -c authserver.conf      # port 4615
worldserver -c worldserver.conf    # port 4514
```

Au démarrage, le worldserver :
1. se connecte aux trois bases ;
2. charge les DBC du `DataDir` (`Job`, `Monster`, `Item`, `NpcResource`, `String`…) ;
3. charge depuis `rcore_world` les PNJ placés, les monstres placés, les boutiques et les lieux ;
4. remet les personnages hors ligne, marque le royaume en ligne, puis écoute les joueurs.

```
INFO RappelzCore 0.1.0 — worldserver
INFO >> 42 métiers chargés (Job.dbc)
INFO >> 1497 PNJ placés (rcore_world.creature)
INFO >> 407 destinations de téléportation (game_tele)
INFO >> 7940 monstres (Monster.dbc)
INFO >> 34682 objets (Item.dbc + item_template)
INFO Worldserver prêt sur 0.0.0.0:4514 (royaume 1). Tapez « help » pour la console.
```

`Ctrl+C` ou `exit` arrêtent le serveur proprement : sauvegarde des joueurs et royaume marqué hors
ligne.

## Console `worldserver>`

| Commande | Effet |
|---|---|
| `account create <compte> <mdp> [email]` | crée un compte (SRP6 AzerothCore) |
| `account set password <compte> <mdp>` | change le mot de passe |
| `account set gmlevel <compte> <0-3> [royaume\|-1]` | niveau GM (`account_access`) |
| `announce <texte>` | annonce à tous les joueurs |
| `server info` | joueurs, PNJ, temps de fonctionnement |
| `saveall` | sauvegarde de tous les joueurs |
| `server shutdown` / `exit` | arrêt |

## Flux de connexion

```
Client ──► authserver (4615)
           TS_CA_VERSION, TS_CA_RSA_PUBLIC_KEY ◄─► TS_AC_AES_KEY_IV
           TS_CA_ACCOUNT (mot de passe AES) ──► vérification SRP6 ──► TS_AC_RESULT
           TS_CA_SERVER_LIST ──► TS_AC_SERVER_LIST (realmlist)
           TS_CA_SELECT_SERVER ──► clé one-time (account.session_key) ──► TS_AC_SELECT_SERVER
Client ──► worldserver (4514)
           TS_CS_ACCOUNT_WITH_AUTH (clé one-time) ──► TS_SC_RESULT
           TS_CS_CHARACTER_LIST / CREATE / DELETE / CHECK_NAME
           TS_CS_LOGIN ──► LOGIN_RESULT, STAT_INFO, INVENTORY, WEAR_INFO, GOLD, SKILL_LIST, HPMP…
           puis ENTER / LEAVE / MOVE / CHAT / ATTACK_EVENT…
```

Le détail est sur la page [[Protocole réseau|Protocole-réseau]].

## Gameplay géré

- **Monde** :
  - visibilité par distance (ENTER/LEAVE), déplacements interpolés, anti-téléportation ;
  - chat local, cri, global, chuchotement.
- **Inventaire** : création, équipement et retrait (apparence diffusée aux autres joueurs),
  destruction.
- **PNJ** : dialogue et boutique (`npc_vendor`), achat et vente.
- **Combat** :
  - au corps à corps contre les monstres placés, qui poursuivent et ripostent ;
  - récompenses EXP/JP/rupees de `Monster.dbc`, montée de niveau ;
  - mort et retour au point de départ, réapparition des monstres.
- **Sauvegarde** : périodique, à la déconnexion et au retour au lobby.
