# Campagnes et interface de jeu

La commande `scne play` (alias `scne run`) ouvre le parcours de jeu dans le terminal.

## Démarrage d’une partie

Lorsqu’aucune sauvegarde n’est sélectionnée, l’onboarding demande successivement :

1. le nom du personnage ;
2. la race ;
3. la classe ;
4. les ajustements de construction du personnage ;
5. le lieu de départ.

Le personnage est construit à partir des statistiques de base, des bonus de race et de classe, puis des modificateurs choisis pendant la construction. L’ensemble d’équipement associé à la classe peut également être appliqué.

Lorsqu’une campagne existante est sélectionnée, ces étapes sont remplacées par le chargement de la campagne et de ses archives.

## Sauvegardes et archives

Une campagne contient :

- l’identifiant de la campagne ;
- le personnage joueur ;
- le lieu courant ;
- l’historique du temps de jeu.

Ses archives contiennent :

- le codex ;
- le journal d’aventure ;
- le journal technique de la campagne.

Les campagnes et les archives sont enregistrées dans MongoDB. Une nouvelle campagne est enregistrée dès sa création ; l’action de sauvegarde du plateau exporte ensuite les deux documents. Le chronomètre de session conserve les périodes de jeu démarrées, mises en pause et reprises.

## Plateau de jeu

Le plateau est organisé autour d’une zone de discussion et d’un panneau latéral en accordéon.

En dehors d’un combat, le panneau peut afficher :

- les actions disponibles, notamment voyager ou combattre ;
- le codex ;
- les métadonnées du personnage et du lieu ;
- les oracles visibles ;
- les dés ;
- les listes d’indices.

Les jets et tirages ajoutent leur résultat dans le fil narratif. Le codex est initialisé automatiquement s’il manque une table dans une archive restaurée.

## Codex

Le codex de chaque campagne possède cinq tables :

- PNJ ;
- bestiaire ;
- lieux ;
- objets ;
- quêtes.

Les entrées découvertes sont propres à la campagne et sont persistées dans ses archives. Les templates de personnages et de lieux fournissent les éléments initiaux ; les formulaires du codex permettent ensuite d’ajouter ou de modifier des entrées.

Les quêtes utilisent notamment un état terminé ou à faire, une priorité, un rang et une récompense. Les valeurs proposées par les formulaires viennent des fichiers `priorities.yaml` et `ranks.yaml`.

## Déplacements et découverte

Le lieu courant appartient à la campagne. Lorsqu’un nouveau lieu est découvert, il est ajouté au codex s’il n’y figure pas déjà. Les messages de découverte et de déplacement sont localisés avec les clés `campaign.location:discover` et `campaign.location:move`.

Pour les raccourcis et les détails du combat, voir [Combat](./Combat.md).
