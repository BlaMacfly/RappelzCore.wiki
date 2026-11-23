<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/BlaMacfly/RappelzCore/images/RappelzCore-400.png" alt="RappelzCore" width="320">
</p>

<p align="center">
  <a href="https://discord.gg/RPtfV6GjZz"><img src="https://img.shields.io/badge/Discord-Rejoindre%20le%20serveur-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord RappelzCore"></a>
</p>

# RappelzCore & RappelzRust

**RappelzCore** est un émulateur de serveur **Rappelz** écrit en Rust, et **RappelzRust** un client de
jeu Rappelz, lui aussi en Rust. Les deux ont été reconstruits par rétro-ingénierie (REA / Ghidra) du
client **Rappelz NoLimits** (`SFrame.exe`, version 1.3.60).

| | <img src="https://raw.githubusercontent.com/wiki/BlaMacfly/RappelzCore/images/RappelzCore-400.png" alt="RappelzCore" width="140"><br>RappelzCore (branche [`RappelzCore`](https://github.com/BlaMacfly/RappelzCore/tree/RappelzCore)) | <img src="https://raw.githubusercontent.com/wiki/BlaMacfly/RappelzCore/images/RappelzRust-400.png" alt="RappelzRust" width="140"><br>RappelzRust (branche [`RappelzRust`](https://github.com/BlaMacfly/RappelzCore/tree/RappelzRust)) |
|---|---|---|
| Rôle | serveur : `authserver`, `worldserver`, `rz-dbimport` | client : `RappelzRust.exe`, `rz-extractor` |
| Données | bases au schéma **AzerothCore** : `rcore_auth`, `rcore_characters`, `rcore_world` | archives **MPQ** et bases **DBC** comme un client World of Warcraft 3.3.5 |
| Protocole | protocole réseau du client Rappelz d'origine | le même : RappelzRust parle à RappelzCore |

## Points clés

- **Schéma SQL identique à AzerothCore** : les tables, colonnes et comptes sont ceux d'AzerothCore.
  Le hachage SRP6 des mots de passe est le même, donc un compte créé d'un côté fonctionne de l'autre.
- **Configuration façon AzerothCore** : `authserver.conf`, `worldserver.conf`, variables `AC_*`,
  console `worldserver>`, commandes GM.
- **Client façon WoW** : `Data/common.MPQ`, `Data/frFR/locale-frFR.MPQ`, `DBFilesClient\*.dbc`,
  `realmlist.wtf`, `WTF/Config.wtf`.
- **Assets d'origine dans le client** :
  - interface `.nui` / `.spr` ;
  - terrain et décors des cartes ;
  - personnages, PNJ et monstres en 3D animés ;
  - musiques et sons.

## Pour commencer

1. [[Installation]] : prérequis et compilation.
2. [[Conversion du client|Conversion-du-client]] : du client Rappelz aux MPQ/DBC.
3. [[Base de données|Base-de-données]] : schéma AzerothCore et données du monde.
4. [[Configuration]], puis [[Serveurs et console|Serveurs-et-console]].
5. [[Client RappelzRust|Client-RappelzRust]] : jouer.

## Référence

- [[Commandes GM|Commandes-GM]]
- [[Architecture]]
- [[Protocole réseau|Protocole-réseau]]
- [[Formats de fichiers|Formats-de-fichiers]]
- [[Tests et outils|Tests-et-outils]]
- [[Limites et feuille de route|Limites-et-feuille-de-route]]

> Les fichiers du jeu ne sont pas fournis. Il faut un client Rappelz NoLimits pour produire les
> archives du client et les DBC du serveur.
