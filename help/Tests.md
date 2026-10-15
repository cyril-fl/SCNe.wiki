# Gestion des tests

## Généreration

1) Ajoutez le commentaire `// TEST` dans les fichiers qui doivent être testés.
2) Donnez le prompt ci-dessous dans votre agent préféré.

**Prompt**: 
``` 
J’ai marqué plusieurs fichiers avec le commentaire // TEST. Ces fichiers sont en attente de commit, ce qui devrait te permettre de les localiser facilement.

Écris des tests pour les fichiers concernés en respectant les consignes suivantes :

* Reste simple : ne sur-ingénierie pas les tests. Il s’agit de composants de base, pas de faire décoller une fusée.
* Respecte les conventions Go : utilise les pratiques habituelles de Go pour nommer, structurer et exécuter les tests.
* Emplacement : place chaque fichier de test à côté du fichier testé.
* Nommage : utilise la convention Go *_test.go.
* Périmètre : teste uniquement les comportements essentiels des composants concernés, sans ajouter de complexité inutile.

N’effectue aucune modification superflue du code de production. L’objectif est d’obtenir des tests simples, lisibles, utiles et faciles à maintenir.
```

## Exécuter les tests

Il est recommandé d’utiliser le Makefile :

```bash
make test
```
Cette commande configure automatiquement le fichier de configuration, le répertoire courant et le cache Go, en exécutant la commande suivante de manière simplifiée :

```zsh
CONFIG_FILE="$PWD/config/.config.yaml" \
GOCACHE="${GOCACHE:-/tmp/solopg-go-cache}" \
go test -exec "sh -c 'cd \"$PWD\" && exec \"\$@\"' sh" ./...
```

> ⚠️ Les tests doivent être lancés depuis la racine du projet.

### Exemple
Lorsque les tests passent :

```
ok  	monprojet/calc	0.002s
```

En cas d'échec (Go affiche le test concerné et la raison) :

```
--- FAIL: TestAdd (0.00s)
    calc_test.go:9: Add(2, 3) = 6 ; attendu 5
FAIL
FAIL	monprojet/calc	0.002s
```

### Exécuter un test spécifique

Pour tester une section précise de la code base  :

```bash
# Un test précis
make test ARGS="./app/shared/types/primitive -run TestNotifierStartsInactive"

# Plusieurs tests
make test ARGS="./app/shared/types/primitive -run 'TestNotifierStarts|TestNotifierHandles'"

# Tous les tests d'un package
make test ARGS="./app/shared/types/primitive"
```

> ⚠️ `-run` utilise une regex ; utilisez `^...$$` pour une correspondance exacte dans `ARGS`.
