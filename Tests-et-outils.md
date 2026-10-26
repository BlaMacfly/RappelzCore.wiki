# Tests et outils

## Tests unitaires

```bash
cargo test --release
```

Ce que couvrent les tests :
- **Protocole** : vecteurs RC4 et checksum tirés du binaire, tailles des paquets observés,
  allers-retours, échange RSA/AES, encodage des ids brouillés.
- **MPQ** : clés de chiffrement identiques à StormLib, écriture puis relecture.
- **Autres formats** : DBC, SRP6, `.conf`.
- **Sur le vrai client**, s'il est présent dans `Rappelz NoLimits/` :
  - archive : 125 282 entrées ;
  - les 29 `.rdb` ;
  - textures DDS/TGA ;
  - nx3, naf, cob ;
  - 106 cartes ;
  - 485 `.nui`.

## rz-bot : client de test sans interface

Il fait le parcours complet d'un joueur : auth, royaume, lobby, création de personnage, monde,
déplacement, chat, puis déconnexion.

```bash
rz-bot --account test --password test --character Aria --race 4 --say "Bonjour" --stay 5
```

| Option | Effet |
|---|---|
| `--host` / `--port` | authserver (`127.0.0.1:4615`) |
| `--race` | 3 Gaia, 4 Deva, 5 Asura (création si le personnage n'existe pas) |
| `--say` | message de chat local |
| `--stay` | secondes passées en jeu à recevoir ENTER / MOVE / CHAT |
| `--cmd ".additem 101100"` | commande de chat (répétable) |
| `--equip <position>` | équipe le premier objet du sac |
| `--talk` | parle au PNJ le plus proche et ouvre sa boutique (achat du premier article) |
| `--attack` | s'approche du premier monstre visible et l'attaque |

Deux bots lancés en même temps vérifient la visibilité et le chat entre joueurs.

## Captures du client

```bash
RappelzRust.exe -demo -pos 7600,6300 -frames 400 -screenshot laksy.png
RappelzRust.exe -login test:test -enter Aria -frames 350 -screenshot en_ligne.png
```

## Diagnostics

| Outil | Usage |
|---|---|
| `cargo run --example terrain_probe -- <Data> <x> <y>` | carte au point (x, y) : hauteur, couches de textures, décors proches, `.cob` et matériaux |
| `cargo run --example minimap_compose -- <Data> <tx> <ty> <sortie>` | assemble les 16 × 16 morceaux de minicarte d'une tuile (vérification d'orientation) |
| `cargo run -p rz-ui --example render_nui -- "Rappelz NoLimits" out.png window_xxx.nui@x,y` | rendu PNG d'une fenêtre `.nui` |
| `node docs/re/tools/rappelz_data.js <client> list\|extract\|stats\|selftest` | lecture de l'archive en Node.js |
| `node docs/re/tools/rdb_dump.js <Resource> all` | validation de toutes les tables `.rdb` |
