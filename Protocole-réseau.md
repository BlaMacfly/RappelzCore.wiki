# Protocole réseau

Protocole du client Rappelz NoLimits, reconstruit statiquement depuis `SFrame.exe`. Les marques
[O] = observé dans le code et [D] = déduit figurent dans la documentation complète :
[`docs/re/network_protocol.md`](https://github.com/BlaMacfly/RappelzCore/blob/RappelzCore/docs/re/network_protocol.md).
Implémentation : `shared/rz-proto`.

## En-tête

| Offset | Type | Champ |
|---|---|---|
| 0 | `u32` | taille totale du paquet, en-tête compris |
| 4 | `u16` | identifiant |
| 6 | `u8` | somme de contrôle = somme sur 8 bits des 6 premiers octets |

Le client envoie des paquets leurres (id `9999`), parfois complétés au paquet suivant. Le serveur
les saute grâce au champ taille.

## Chiffrement

- **Flux TCP** : RC4 « XRC4Cipher » sur tout le flux, avec un état par sens. La clé est
  `}h79q~B%al;k'y $E`, la même pour l'auth et le jeu. Le KSA n'est pas standard :
  `j = (t + K[j] + j)`, `t` part de `S[0]`. 1013 octets de keystream sont jetés au départ. Le PRGA,
  lui, est standard.
- **Mot de passe et clé one-time** :
  1. le client génère une paire RSA-1024 et envoie sa clé publique PEM (`TS_CA_RSA_PUBLIC_KEY`) ;
  2. le serveur répond `TS_AC_AES_KEY_IV` : RSA PKCS#1 v1.5 de (clé AES-128 ‖ IV) ;
  3. ensuite, AES-128-CBC/PKCS#7 avec l'IV remis à zéro à chaque message.

## Connexion

| Message | Id | Sens | Taille |
|---|---:|---|---:|
| `TS_CA_VERSION` | 10001 | C→S | 27 |
| `TS_CA_RSA_PUBLIC_KEY` | 71 | C→S | 11 + n |
| `TS_AC_AES_KEY_IV` | 72 | S→C | 11 + n |
| `TS_CA_ACCOUNT` | 10010 | C→S | 149 |
| `TS_AC_RESULT` | 10000 | S→C | 15 |
| `TS_CA_SERVER_LIST` / `TS_AC_SERVER_LIST` | 10021 / 10022 | ↔ | 7 / 11 + 302·n |
| `TS_CA_SELECT_SERVER` / `TS_AC_SELECT_SERVER` | 10023 / 10024 | ↔ | 9 / 41 |
| `TS_CS_VERSION` | 51 | C→S | 27 |
| `TS_CS_ACCOUNT_WITH_AUTH` | 2005 | C→S | 76 |
| `TS_SC_RESULT` | 0 | S→C | 15 |
| `TS_CS_CHARACTER_LIST` / `TS_SC_CHARACTER_LIST` | 2001 / 2004 | ↔ | 68 / 15 + 632·n |
| `TS_CS_CREATE_CHARACTER` / `DELETE` / `CHECK_CHARACTER_NAME` | 2002 / 2003 / 2006 | C→S | 639 / 45 / 26 |
| `TS_CS_LOGIN` | **62** | C→S | 287 |
| `TS_SC_LOGIN_RESULT` | **64** | S→C | 97 |

Trois ids diffèrent des sources publiques ; seuls les constructeurs et le parseur du client font
foi.

## Monde

| Message | Id | Notes |
|---|---:|---|
| `TS_SC_ENTER` | 3 | type 0 joueur (122 o.), 1 créature (PNJ 72 o., monstre 73 o.), 2 objet |
| `TS_SC_LEAVE` | 9 | |
| `TS_CS_MOVE_REQUEST` / `TS_SC_MOVE` | **63** / 8 | points `{f32 x, f32 y}` |
| `TS_SC_WARP` | 12 | téléportation |
| `TS_TIMESYNC` | 2 | horloge serveur, renvoyée par le client |
| `TS_CS_CHAT_REQUEST` / `TS_SC_CHAT` / `TS_SC_CHAT_LOCAL` | 20 / 22 / 21 | |
| `TS_SC_STAT_INFO` / `TS_SC_PROPERTY` | 1000 / 507 | |
| `TS_CS_GAME_TIME` / `TS_SC_GAME_TIME` | 1100 / 1101 | |

**Identifiants brouillés dans `TS_SC_ENTER`** : le code d'un PNJ ou d'un monstre occupe 4 × `u16`
avec deux aléas. Décodage : `lo = w3 + 2(w0 + w2)`, `hi = w1 + 2(w0 − w2)`. Pour un monstre, la
valeur attendue est l'id brut, bit-permuté, de `db_monster.rdb`.

## Gameplay (§9)

| Domaine | Messages (id) |
|---|---|
| Inventaire | INVENTORY 207 (`ItemInfo` de 331 o.), WEAR_INFO 202, ITEM_WEAR_INFO 287, PUTON 200, PUTOFF 201, DROP 203, TAKE 204, ERASE 208/209, DESTROY_ITEM 254, UPDATE_ITEM_COUNT 255, USE_ITEM 253, GOLD_UPDATE 1001 |
| PNJ | CONTACT 3002, DIALOG 3000/3001, MARKET 250, BUY 251, SELL 252, GENERAL_MESSAGE_BOX 3004 |
| Personnage | LEVEL_UPDATE 1002, EXP_UPDATE 1003, HPMP 509, REGEN_HPMP 516, STATUS_CHANGE 500, STATE 505, SKILL_LIST 403, QUEST_LIST 600 |
| Combat | ATTACK_REQUEST 100, ATTACK_EVENT 101, CANT_ATTACK 102, CANCEL_ACTION 150, SKILL 400/401, TARGETING 511, TARGET 512, RESURRECTION 513 |

La mort d'un monstre s'annonce par HPMP à 0 puis LEAVE : le client ignore `TS_SC_DEAD`.
