# Wiki de SCNe

**SCNe** est un moteur de JDR solo extensible, piloté depuis le terminal. Les règles, les cartes et les textes sont principalement décrits dans des fichiers YAML ; l’état des campagnes est sauvegardé dans MongoDB.

Cette documentation correspond au code actuellement présent dans `develop`.

## Documentation

- [Données et règles](./help/data.md) — organisation des fichiers YAML et schémas pris en charge
- [Localisation](./help/localization.md) — configuration i18n et fichiers de traduction
- [Campagnes et interface de jeu](./help/Campaigns.md) — onboarding, sauvegardes, archives et codex
- [Combat](./help/Combat.md) — fonctionnement actuel du plateau de combat et des raccourcis
- [Tests](./help/Tests.md) — création et exécution des tests Go

Pour l’installation, Docker, les commandes CLI et le versioning, consulter également le [README du projet](https://github.com/cyril-fl/solopg/blob/develop/README.md).

## État du projet

Les systèmes suivants sont déjà fonctionnels :

- création ou chargement d’une campagne ;
- personnages, lieux, objets, équipements et quêtes ;
- codex et journaux de campagne ;
- dés, oracles et indices configurés en YAML ;
- interface terminal avec français et anglais ;
- résolution narrative des combats par jet d’oracle.

Le moteur ne charge toujours qu’un seul ensemble de règles à la fois. Les fichiers YAML sont lus depuis les chemins configurés au démarrage et les caches doivent être rechargés en redémarrant l’application.
