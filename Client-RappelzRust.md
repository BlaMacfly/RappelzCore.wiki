<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/BlaMacfly/RappelzCore/images/RappelzRust-400.png" alt="RappelzRust" width="300">
</p>

# Client RappelzRust

## Installation

Après la [[Conversion du client|Conversion-du-client]], placez `RappelzRust.exe` dans le dossier
produit :

```
RappelzRust/
  RappelzRust.exe
  Data/common.MPQ, common-2.MPQ
  Data/frFR/locale-frFR.MPQ
  Data/frFR/realmlist.wtf      set realmlist 127.0.0.1[:port]   (4615 par défaut)
  WTF/Config.wtf
```

`WTF/Config.wtf` (format WoW `SET clé "valeur"`) :

| Clé | Défaut | Rôle |
|---|---|---|
| `locale` | `frFR` | dossier de locale de `Data/` |
| `accountName` | — | dernier compte utilisé |
| `codepage` | `windows-1252` | code page des textes réseau |
| `Sound_MusicVolume` | `0.5` | volume de la musique (0 = coupée) |
| `Sound_SFXVolume` | `0.7` | volume des effets |

## Options de lancement

| Option | Effet |
|---|---|
| `-data <dossier>` | autre dossier d'installation |
| `-demo [-pos x,y]` | monde hors ligne avec les PNJ de `NpcResource.dbc` (aperçu sans serveur) |
| `-login compte:mdp` | connexion automatique |
| `-enter <personnage>` | entrée en jeu automatique (avec `-login`) |
| `-screenshot <f.png> [-frames N]` | capture d'écran après N images puis sortie (tests) |

## Écrans

| Écran | Fenêtres d'origine |
|---|---|
| Connexion | `window_lobby_login`, logo `window_lobby_login_logo`, image `lobby_login_image.jpg`, musique `rappelz_newmain.ogg` |
| Serveurs | `window_lobby_server_list` (choix automatique s'il n'y a qu'un royaume) |
| Personnages | `window_lobby_character_list` + `window_lobby_character_admin` |
| Création | panneau RappelzRust : nom, race (Gaia/Deva/Asura), sexe, métier de départ (`Job.dbc`) |
| Chargement | `loading_image01-20.jpg` |
| Jeu | `window_main_player` (PV/PM/EXP), `window_main_chat`, `window_main_quickslot`, `window_main_taskbar`, `window_main_menu`, minicarte |
| Inventaire (`I`) | `window_main_inventory_bag`, icônes d'`Item.dbc` / `ItemResource.dbc` |
| PNJ | `window_npc_talk` (nom, texte, choix), boutique |

## Monde 3D

- **Terrain** :
  - relief des cartes `.nfm` (grille de 384 × 384 par carte de 16 128 unités) ;
  - textures de sol mélangées sur 3 couches par segment, selon `TerrainTextureInfo.cfg` ;
  - éclairage par sommet calculé comme dans le client d'origine.
- **Décors** : `TerrainPropInfo.cfg` donne le `.cob`, qui donne le `.nx3`, avec la position,
  la rotation et l'échelle de la carte.
- **Créatures** :
  - joueurs assemblés d'après `db_DefaultModelRes` : visage, cheveux, corps, mains, pieds, plus les
    pièces d'armure portées ;
  - PNJ et monstres d'après leur `.cob` ;
  - animations `.naf` (attente / course) appliquées par skinning.
- **Interface** : minicarte faite des tuiles `mXXX_YYY_L_C.jpg`, noms et barres de vie, nombres de
  dégâts, bulles de chat.

## Commandes

| Action | Touche |
|---|---|
| Se déplacer | ZQSD / WASD / flèches, ou clic droit au sol |
| Caméra | clic gauche glissé, molette pour le zoom |
| Cibler | clic gauche sur une créature |
| Attaquer / parler | clic droit sur un monstre / un PNJ |
| Inventaire | `I` ; clic droit sur un objet : équiper / retirer ; Maj+clic (boutique ouverte) : vendre |
| Chat | Entrée ; `/w nom message`, `/y message`, `.commande` |
| Fermer / lobby | Échap (ferme les fenêtres, puis retour au lobby) |

RappelzRust utilise le protocole du client d'origine. Il se connecte donc à RappelzCore, et en
principe à tout serveur compatible NoLimits.
