# Localisation

SCNe utilise `go-i18n` et des fichiers YAML de messages. La configuration se trouve dans `config/.config.yaml`, section `i18n`.

## Configuration actuelle

```yaml
i18n:
  default: fr
  dir: locales
  format: yaml
  locales:
    - code: en
      iso: en-US
      name: English
      file: en-US.yaml
    - code: fr
      iso: fr-FR
      name: Français
      file: fr-FR.yaml
```

Les champs ont les rôles suivants :

- `default` est le code de la langue utilisée par défaut ;
- `dir` est le dossier racine parcouru récursivement ;
- `format` vaut actuellement `yaml` ou `json` ;
- `locales` déclare les codes disponibles, leur tag ISO, leur nom et le nom de fichier attendu.

La configuration est validée au démarrage : le dossier doit exister, le format doit être supporté, les codes doivent être uniques et la langue par défaut doit être déclarée.

## Découverte des fichiers

Le chargeur parcourt récursivement `locales/`. Un fichier est pris en compte uniquement si :

1. son extension correspond au format configuré (`.yaml`/`.yml` ou `.json`) ;
2. son nom, sans extension, correspond à un `iso` déclaré, par exemple `fr-FR` ou `en-US`.

Le dossier peut donc être organisé par domaine :

```text
locales/
├── fr-FR.yaml
├── en-US.yaml
├── combat/fr-FR.yaml
├── combat/en-US.yaml
├── attributes/attributes-races/fr-FR.yaml
└── hint/hint-fantasy/fr-FR.yaml
```

Les sous-dossiers servent à organiser les messages ; ils ne changent pas les clés i18n.

## Ajouter une traduction

Une clé peut être ajoutée dans les deux fichiers de langue :

```yaml
# locales/fr-FR.yaml
welcome.player:
  other: "Bienvenue, {{.Name}} !"
```

```yaml
# locales/en-US.yaml
welcome.player:
  other: "Welcome, {{.Name}}!"
```

Les données du jeu doivent idéalement contenir une clé stable :

```yaml
name: location.forest
description: location.forest.description
```

Puis les traductions sont déclarées dans les catalogues concernés :

```yaml
location.forest:
  other: "Forêt"
location.forest.description:
  other: "Une forêt calme et humide."
```

Éviter de mettre directement un texte traduit dans un template si cette valeur doit être affichée dans plusieurs langues.

## Variables dans les messages

Les messages peuvent utiliser les données passées par le code avec la syntaxe `{{.Nom}}` :

```yaml
campaign.description:
  other: "Lieu : {{.Location}} | Mis à jour : {{.Updated}}"
```

Les chaînes passées comme données sont elles-mêmes localisées par SCNe. Les nombres sont convertis automatiquement en texte.

## Langue active et langue des erreurs

Le démarrage standard initialise le localizer avec la langue par défaut configurée. Le code possède également un localizer anglais pour les messages d’erreur et les logs techniques.

Le changement de langue directement depuis la ligne de commande n’est pas encore exposé par l’application. Pour ajouter une langue, il faut la déclarer dans `config/.config.yaml` et fournir les fichiers dont le nom correspond à son ISO.

## Points d’attention

- Une clé absente est renvoyée sous sa forme brute (`ma.cle`) après initialisation ; avant initialisation, elle peut apparaître comme `{{ma.cle}}`.
- Un nom de fichier comme `fr.yaml` ne sera pas chargé si la configuration attend l’ISO `fr-FR`.
- Après ajout ou modification de fichiers, redémarrer l’application afin de reconstruire le bundle et les caches.
