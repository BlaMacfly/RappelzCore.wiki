# Formats de fichiers

Résumés. Les documents complets (adresses des fonctions du client, marques [O]/[D]/[I]) sont dans
`docs/re/` :
- branche `RappelzCore` : [archive](https://github.com/BlaMacfly/RappelzCore/blob/RappelzCore/docs/re/data_archive.md),
  [RDB](https://github.com/BlaMacfly/RappelzCore/blob/RappelzCore/docs/re/rdb_format.md),
  [protocole](https://github.com/BlaMacfly/RappelzCore/blob/RappelzCore/docs/re/network_protocol.md) ;
- branche `RappelzRust` : [terrain](https://github.com/BlaMacfly/RappelzCore/blob/RappelzRust/docs/re/terrain_format.md),
  [modèles](https://github.com/BlaMacfly/RappelzCore/blob/RappelzRust/docs/re/model_format.md),
  [interface](https://github.com/BlaMacfly/RappelzCore/blob/RappelzRust/docs/re/ui_format.md).

## Archive `data.000` – `data.008` (Rappelz)

- **Index `data.000`** : XOR avec une clé de 256 octets, dont l'index roule sur tout le fichier.
  Entrées `u8 longueur | nom encodé | u32 offset | u32 taille`.
- **Noms encodés** : substitution répétée selon une graine, deux permutations, et des caractères de
  contrôle tirés d'un alphabet de 84 signes.
- **Fichier de contenu** : `data.00{|h| % 8 + 1}`, avec `h = h·31 + c` calculé sur le nom encodé.
- **Contenu** : XOR avec la même clé, index remis à 0 par fichier, sauf les extensions stockées en
  clair (`.dds .tga .naf .nx3 .cob .itc .itm .itb .nfm`).

## Bases `.rdb`

En-tête de 132 octets (date `YYYYMMDD`, texte libre, `i32 count`), puis des enregistrements packés.
23 tables sont décodées jusqu'au dernier octet, par exemple :

| Table | Octets par ligne | Lignes |
|---|---:|---:|
| item | 376 | 34 682 |
| monster | 552 | 7 940 |
| skill | 827 | 2 742 |
| npcresource | 997 | 1 497 |
| quest | 268 | 997 |
| worldlocation | 1 143 | 6 689 |

Cas particuliers :
- `db_string` est de longueur variable ;
- `db_skilltree` est regroupé ;
- `db_item.ref` est une table de noms de fichiers ;
- `db_monster.id` est bit-permuté.

## MPQ et DBC (RappelzRust)

- **MPQ v1** : en-tête de 32 octets, tables de hachage et de blocs chiffrées (clés
  `(hash table)` / `(block table)`), secteurs de 4 Ko compressés en zlib, `(listfile)`.
- **WDBC** : `WDBC`, puis nombre de lignes, de champs, taille d'une ligne et du bloc de chaînes ;
  lignes de taille fixe ; bloc de chaînes.

## Textures

DDS (DXT1, DXT3, DXT5, ARGB/RGB/luminance non compressés), TGA, JPEG, PNG, BMP. Une image citée en
`.tga` peut exister en `.png`, `.jpg` ou `.dds`.

## Cartes nFlavor

- **`.nfm`** (versions 16 et 22) :
  - relief de 64×64 segments de 6×6 sommets (hauteur, poids de 2 couches, blocage 8×8, couleur) ;
  - 3 textures par segment (`TerrainTextureInfo.cfg`, répétition `DETAIL`) ;
  - décors de 49 octets : modèle `.cob` via `TerrainPropInfo.cfg` (16 bits bas du numéro),
    position, rotation, échelle ;
  - herbe SpeedGrass, sections annexes.
- **Fichiers associés** :
  - `.nfw` : eau ;
  - `.nfa` / `.nfc` / `.nfe` : polygones d'attributs, de collision, d'événements ;
  - `.qpf` : objets de quête ;
  - `.nfs` : scripts ;
  - `mXXX_YYY_L_C.jpg` : minicarte, 16 × 16 morceaux de 128 px.

## Modèles et animations

- **`.nx3`** :
  - conteneur BTRF (ou KNIB) à gabarits, définis dans les fichiers texte `nx3.tml` / `nobj.tml` ;
  - maillages (positions, normales, UV de style D3D, index, poids de skinning), matériaux, os ;
  - le `material_id` d'un maillage désigne le `mtl_id` d'un groupe de matériaux.
- **`.naf`** : pistes de position et de rotation par os, en repère racine, à 4 800 ticks/s.
- **`.cob`** : objet composé, une partie par animation (biped, hair, mantle, weaponl/r…), avec
  maillages par emplacement et animations. Pour un décor, le `.nx3` est dans la liste des
  animations.

## Interface

- **`.spr`** : animations de sprites (nom, N images, fichier image). Formats texte ou binaire
  `DIFKNIBK`.
- **`.nui`** :
  - blocs `begin <type> … end` (`genwnd`, `static`, `button`, `captionbutton`, `edit`, `gauge`…) ;
  - `rect` x1,y1,x2,y2 (x2/y2 exclus) ;
  - légendes avec balises `<$id>` qui renvoient à `db_string`.
- **Règles de dessin** :
  - 1 image : étirée ;
  - 3 images : gauche, milieu, droite ;
  - 9 images : découpe en 9 ;
  - bouton à 12 images : 3 morceaux × 4 états.
