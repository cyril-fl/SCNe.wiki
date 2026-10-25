# Tests Go

Le projet utilise le package standard `testing` et la commande `go test`. Les tests sont placés à côté du code testé et portent le suffixe `_test.go`.

## Exécuter les tests

Depuis la racine du dépôt de développement (`develop/`) :

```bash
make test
```

La cible configure automatiquement `CONFIG_FILE`, un cache Go dans `/tmp/scne-go-cache` et le répertoire d’exécution. Elle lance les tests sur `./...`.

Pour cibler un package ou un test :

```bash
make test ARGS="./app/shared/types/primitive"
make test ARGS="./app/shared/types/primitive -run TestNotifierStartsInactive"
make test ARGS="./app/shared/types/primitive -run 'TestNotifierStarts|TestNotifierHandles'"
```

`-run` utilise une expression régulière. Pour une correspondance exacte, utiliser par exemple `-run '^TestNotifierStartsInactive$'` dans la valeur de `ARGS`.

Les tests nécessitent le fichier `config/.config.yaml`. Les tests qui touchent MongoDB ou des composants dépendant de l’environnement peuvent nécessiter les services Docker correspondants.

## Écrire un test

```go
func TestAdd(t *testing.T) {
	got := Add(2, 3)
	want := 5

	if got != want {
		t.Errorf("Add(2, 3) = %d ; attendu %d", got, want)
	}
}
```

Règles usuelles :

- `func TestXxx(t *testing.T)` pour un test ;
- `t.Fatal` lorsqu’il est impossible de poursuivre ;
- `t.Error` ou `t.Errorf` pour constater l’échec et continuer ;
- `t.Run` pour les sous-tests ;
- `t.TempDir` et `t.Cleanup` pour les ressources temporaires ;
- tests indépendants, déterministes et centrés sur le comportement observable.

Pour plusieurs cas d’une même fonction, préférer un test table-driven :

```go
func TestAddTable(t *testing.T) {
	tests := []struct {
		name string
		a, b int
		want int
	}{
		{name: "positifs", a: 2, b: 3, want: 5},
		{name: "zéro", a: 0, b: 7, want: 7},
	}

	for _, tc := range tests {
		t.Run(tc.name, func(t *testing.T) {
			if got := Add(tc.a, tc.b); got != tc.want {
				t.Errorf("Add(%d, %d) = %d ; attendu %d", tc.a, tc.b, got, tc.want)
			}
		})
	}
}
```

## Options utiles

```bash
go test ./... -v -count=1
go test ./... -race
go test ./... -cover
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out
```

- `-v` affiche les tests et les logs ;
- `-count=1` désactive le cache des résultats ;
- `-race` active le détecteur de courses ;
- `-cover` affiche la couverture ;
- `-run` filtre les tests par nom ;
- `-short` permet aux tests de respecter `testing.Short()`.

## Générer des tests

Pour demander à un agent d’ajouter des tests, marquer les fichiers concernés avec `// TEST`, puis lui demander de :

- rester sur les comportements essentiels ;
- respecter les conventions Go ;
- placer chaque test près du code testé ;
- éviter toute modification de production non nécessaire.
