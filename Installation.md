# Installation

## Prérequis

| Outil | Usage |
|---|---|
| [Rust](https://rustup.rs/) (édition 2021, toolchain stable récente) | compilation |
| MySQL 8 ou MariaDB 10.6+ (testé avec MariaDB 13.0) | bases `rcore_*` (serveur) |
| Client **Rappelz NoLimits** (`data.000`–`data.008`, `Resource\`) | données du jeu |
| Git | récupération des sources |

Le projet compile sous Windows (testé) et doit compiler sous Linux. Il n'utilise pas de dépendance
native : MySQL passe par `sqlx`, le chiffrement par des crates Rust pures et le rendu par
`macroquad`.

## Récupérer les sources

```bash
# Serveur
git clone -b RappelzCore https://github.com/BlaMacfly/RappelzCore.git RappelzCore
# Client
git clone -b RappelzRust https://github.com/BlaMacfly/RappelzCore.git RappelzRust
```

## Compiler

Dans chaque dossier :

```bash
cargo build --release
```

Binaires produits dans `target/release/` :

| Branche | Binaires |
|---|---|
| `RappelzCore` | `authserver`, `worldserver`, `rz-dbimport`, `rz-extractor`, `rz-bot` |
| `RappelzRust` | `RappelzRust`, `rz-extractor`, `rz-bot` |

Tests : `cargo test --release`. Certains tests lisent le vrai client s'il est placé dans
`Rappelz NoLimits/` à la racine ; ils passent sans rien faire s'il est absent.

## Étapes suivantes

1. [[Conversion du client|Conversion-du-client]]
2. [[Base de données|Base-de-données]]
3. [[Configuration]]
4. [[Serveurs et console|Serveurs-et-console]]
5. [[Client RappelzRust|Client-RappelzRust]]
