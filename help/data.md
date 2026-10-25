# Données et règles

SCNe est conçu comme un moteur de JDR solo piloté par les données. Les fichiers du dossier `data/` sont écrits en YAML et peuvent être adaptés pour changer les attributs, les cartes, les dés ou les oracles.

Le nom du projet est **SCNe**. Les chemins effectivement utilisés sont ceux de [`config/.config.yaml`](https://github.com/cyril-fl/solopg/blob/develop/config/.config.yaml) dans le dépôt de développement ; ils sont relatifs au répertoire courant de l’application.

> Les collections sont chargées à la première utilisation puis mises en cache. Après une modification d’un YAML, redémarrer SCNe pour éviter de travailler avec des valeurs déjà chargées.

## Configuration des documents

La section `documents` de `config/.config.yaml` distingue les fichiers uniques des dossiers parcourus récursivement.

### Fichiers de règles et d’attributs

| Clé | Chemin actuel | Contenu |
| --- | --- | --- |
| `dice` | `data/systems/rules/dices/dice.yaml` | dés disponibles |
| `combat` | `data/systems/rules/combat.yaml` | raccourcis du plateau de combat |
| `objects_category` | `data/systems/attributes/category.yaml` | catégories d’objets |
| `classes` | `data/systems/attributes/class.yaml` | classes, bonus et ensemble d’équipement |
| `priorities` | `data/systems/attributes/priorities.yaml` | priorités de quête et poids |
| `ranks` | `data/systems/attributes/ranks.yaml` | rangs `main` et `side` |
| `races` | `data/systems/attributes/races.yaml` | races, descriptions et bonus |
| `rarity` | `data/systems/attributes/rarirty.yaml` | raretés et valeur par défaut |
| `slots` | `data/systems/attributes/slots.yaml` | emplacements d’équipement |
| `stats` | `data/systems/attributes/stats.yaml` | noms et valeurs de base des statistiques |
| `variety` | `data/systems/attributes/variety.yaml` | types de cartes |

Le nom `rarirty.yaml` est actuellement utilisé par la configuration et le code, malgré sa faute historique. Il ne faut pas le renommer sans modifier les deux côtés.

### Dossiers parcourus

| Clé | Chemin actuel | Contenu |
| --- | --- | --- |
| `characters` | `data/template/characters` | personnages, PNJ et monstres |
| `encounters` | `data/systems/rules/oracles/encounter` | oracles d’encounter utilisés dans les formulaires |
| `hint` | `data/template/hint` | listes de mots-indices |
| `locations` | `data/template/locations` | lieux disponibles |
| `oracle` | `data/systems/rules/oracles` | tous les oracles |

Les équipements des ensembles sont actuellement chargés depuis `data/template/armor_sets` par le chargeur d’équipement. Ce chemin n’est pas encore exposé dans `documents`.

## Attributs

### Statistiques

`data/systems/attributes/stats.yaml` définit les statistiques disponibles et leurs valeurs de base :

```yaml
names:
  - health
  - physical
  - mental
  - stamina
  - social
baseStats:
  health: 10
  physical: 10
  mental: 10
  stamina: 10
  social: 10
```

Un `modifier` ajoute une valeur à une statistique. Un `effect` associe ce modifier à un nom et une description :

```yaml
effects:
  - description:
      name: Fresh air
      description: Increases stamina by 1
    modifier:
      stat: stamina
      value: 1
```

Les clés de nom et de description peuvent être des identifiants i18n plutôt que du texte affiché directement.

### Classes et races

Une classe contient `name`, `playable`, une liste de `bonus` et éventuellement `armor_set`. Une race contient `name`, `description`, `playable` et des bonus. Chaque bonus suit la forme `{stat, value}`.

Les classes et races non jouables peuvent tout de même servir aux PNJ et aux monstres.

### Valeurs d’attributs

Les listes suivantes sont extensibles dans leur YAML respectif :

- catégories d’objet : `object`, `weapon`, `armor`, `potion` ;
- raretés : `F` à `SSS`, avec `F` par défaut ;
- emplacements : `helmet`, `chestplate`, `gauntlets`, `greaves`, `boots`, `right_hand`, `left_hand` ;
- types de carte : `character_card`, `quest_card`, `equipment_card`, `event_card`, `location_card`, `article_card` ;
- rangs : `main`, `side` ;
- priorités : nom + `weight` numérique.

## Dés, oracles et indices

### Dés

`dice.yaml` est une liste d’entrées contenant au minimum `sides` :

```yaml
- sides: 6
- sides: 20
```

Un dé peut aussi recevoir un `name`. Les dés sont utilisables depuis le panneau latéral du plateau de jeu.

### Oracles

Chaque fichier d’oracle contient :

```yaml
name: likely
dice: 20
type: oracle
visible: true
intervals:
  - min: 1
    max: 1
    critical: true
    result: "Non et en plus"
```

`dice` indique le nombre de faces, `intervals` associe chaque résultat à une valeur, `critical` conserve l’information de résultat critique et `visible` détermine si l’oracle apparaît dans le panneau de jeu. Le résultat peut être un nombre ou un texte ; le type demandé par le code doit correspondre au type du YAML.

Les intervalles doivent couvrir les résultats attendus du dé. Les oracles visibles sont proposés au joueur ; les oracles d’encounter servent notamment à générer ou compléter les statistiques des personnages.

### Indices

Un fichier d’indices contient un nom et une liste de valeurs :

```yaml
name: hint.fantasy
values:
  - hint.fantasy.dragon
  - hint.fantasy.forge
```

Un tirage produit trois valeurs, avec répétition possible. Les valeurs sont ensuite localisées.

## Templates de cartes

### Champs communs

Les cartes utilisent généralement `name`, `description`, `rarity` et `variety`. Les cartes chargées depuis un fichier enregistrent leurs valeurs de rareté et de variété comme valeurs valides dans les caches correspondants.

### Personnages

Les fichiers de `data/template/characters` peuvent contenir :

```yaml
name: Hero
description: This is a test character
rarity: A
variety: character_card
class: class.warrior
race: race.human
stats:
  health: 20
  physical: 10
  mental: 10
  stamina: 10
  social: 10
equipment: {}
inventory: []
wallet:
  gold: 20
  silver: 3
  copper: 1
```

Les champs `class` et `race` référencent les attributs chargés précédemment. Les personnages alimentent les listes de PNJ et de bestiaire du codex selon le contexte.

### Lieux

Un lieu contient les champs communs et une liste d’effets. Les lieux chargés depuis les templates sont verrouillés dans la liste initiale ; ils peuvent ensuite être découverts et copiés dans le codex de la campagne.

```yaml
name: location.forest
description: location.forest.description
rarity: E
variety: location_card
effects:
  - description:
      name: Fresh air
      description: Increases stamina by 1
    modifier:
      stat: stamina
      value: 1
```

### Objets, équipements et articles

Les objets ajoutent `category`, `effects` et `pod`. Les équipements des ensembles ajoutent `set`, `potency` et `destinedslot`. Les articles peuvent ajouter `consumable`.

Exemple d’équipement :

```yaml
set: adventurer
name: Adventurer's sword
description: A sharp blade for combat.
rarity: E
variety: equipment_card
category: weapon
potency:
  attack: 1
  defense: 0
effects: []
pod: 1
destinedslot: left_hand
```

Un seul équipement est conservé par emplacement dans l’ensemble porté par un personnage.

Les quêtes sont actuellement créées ou éditées depuis le codex. Elles portent notamment `done`, `priority`, `rank` et `reward` ; aucun dossier de templates de quêtes n’est configuré à ce jour.
