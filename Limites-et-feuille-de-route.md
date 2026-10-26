# Limites et feuille de route

## Ce qui fonctionne

- **Serveur** :
  - authentification complète (RSA/AES, SRP6 AzerothCore, bannissements, royaumes) ;
  - lobby (liste, création, suppression), monde (visibilité, déplacements, chat) ;
  - inventaire et équipement, dialogues PNJ, boutiques `npc_vendor` ;
  - combat au corps à corps avec récompenses, réapparition des monstres ;
  - commandes GM, console, sauvegardes.
- **Client** :
  - lobby et HUD d'origine ;
  - terrain texturé, décors des cartes, personnages, PNJ et monstres animés ;
  - inventaire avec icônes, dialogues, boutique, combat, chat, minicarte, musiques et sons.
- **Outils** : conversion complète du client vérifiée octet par octet, import des données du monde
  dans `acore_world`.

## Limites connues

- **Rendu** :
  - pas encore d'eau (`.nfw`), d'herbe SpeedGrass, d'effets (`rcfx`, `.spt`), de ciel ni de
    brouillard ;
  - armes et accessoires pas encore accrochés aux os ;
  - éclairage des modèles simplifié.
- **Personnages** : les pièces d'armure remplacent les parties nues d'après leur nom de fichier.
  L'ordre exact de `model_id[5]` n'est pas établi.
- **Interface** :
  - les positions des fenêtres sont choisies par RappelzRust (le client d'origine les fixe dans son
    code) ;
  - la création de personnage, la boutique et le détail de l'équipement utilisent encore des
    panneaux simples ;
  - la couleur des légendes de bouton est inconnue.
- **Gameplay serveur** :
  - formules de combat et d'expérience provisoires (en attendant `db_BasicStat` et `db_Exp`) ;
  - pas encore de compétences, de quêtes, de groupe, de butin au sol, de monstres agressifs ni de
    points d'apparition d'origine (les monstres se placent avec `.spawn`).
- **Client d'origine** :
  - SFrame.exe n'a pas été testé contre RappelzCore ; il doit être lancé par son launcher
    (variable `<process>_RUNNER`) ;
  - le KSA RC4 a été lu en assembleur sans capture réseau réelle pour le confirmer ;
  - plusieurs champs de paquets de gameplay sont déduits.

## Pistes

1. Eau, herbe, ciel et brouillard, d'après `MapProperties` et `.nfw`.
2. Armes et accessoires attachés aux os, d'après les parties `weaponl` / `weaponr` des `.cob`.
3. Compétences (`Skill.dbc`, `SkillTree.dbc`, `TS_CS_SKILL` / `TS_SC_SKILL`) et quêtes
   (`quest_template`, `QUEST_LIST`).
4. Butin (`DropGroup.dbc` → `creature_loot_template`) et IA des monstres.
5. Formules de statistiques d'origine (`db_BasicStat`, `db_Exp`).
6. Test du client NoLimits d'origine contre RappelzCore.
