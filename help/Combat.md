# Combat

Le combat actuel est intégré au plateau de jeu et conserve un style narratif : le joueur sélectionne une cible, choisit un oracle, puis lance cet oracle sur une statistique.

Il ne s’agit pas encore d’un moteur générique d’actions configurables. Le fichier `combat.yaml` configure aujourd’hui les raccourcis clavier ; les effets, les coûts d’action et les chaînes de réponses décrits dans les anciens documents de conception ne sont pas pris en charge par le code actuel.

## Déroulement

Quand une session entre en combat :

1. les adversaires sont affichés dans le panneau latéral ;
2. la cible sélectionnée affiche son nom et ses statistiques ;
3. les oracles visibles sont proposés dans une section dédiée ;
4. le jet est affiché dans le fil de combat sous une forme localisée ;
5. `Échap` quitte le combat et fusionne le fil de combat dans le fil principal.

Un résultat de combat contient le nom de la statistique, l’adversaire, l’oracle, la valeur du dé et le résultat de l’intervalle de l’oracle.

## Raccourcis de statistiques

Les statistiques sont parcourues dans l’ordre déclaré dans `data/systems/attributes/stats.yaml`.

Le raccourci générique `Alt+N` lance l’oracle sélectionné sur la N-ième statistique :

| Raccourci | Statistique actuelle |
| --- | --- |
| `Alt+1` | `health` |
| `Alt+2` | `physical` |
| `Alt+3` | `mental` |
| `Alt+4` | `stamina` |
| `Alt+5` | `social` |

Le fichier `data/systems/rules/combat.yaml` peut fournir un alias clavier par statistique :

```yaml
shortcuts: ["´", "„", "”", "’", "[", "å", "»", "Û", "Á", "Ø"]
```

La position dans cette liste correspond à la position de la statistique. Une liste plus courte reste valide : les statistiques sans alias conservent `Alt+N`.

## Modifier les règles de résolution

Les résultats du combat sont ceux de l’oracle choisi. Pour changer les plages, les valeurs ou les critiques, modifier le fichier d’oracle concerné dans `data/systems/rules/oracles/`, par exemple `probability/likely.yaml`.

Le champ `critical` est conservé dans le résultat de l’oracle, mais l’interface de combat actuelle affiche principalement la valeur résolue. Les dégâts, points d’action, défenses et effets persistants ne sont pas encore appliqués automatiquement aux personnages.

## Ajouter un adversaire

Un adversaire est un personnage avec des statistiques, une race et une classe valides. Les personnages de `data/template/characters` peuvent servir de base ; le combat reçoit ensuite une liste d’adversaires dans l’état de session.

Les noms et les statistiques affichés dans le panneau sont localisés ou formatés à partir des données du personnage. Les oracles utilisés dans le panneau doivent être marqués `visible: true`.
