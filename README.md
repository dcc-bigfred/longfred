# LongFred workspace

Workspace sprzętu LongFred. Płytki pomocnicze leżą tutaj, a płytki główne mają
własne repozytoria, dociągane według `workspace.yaml`.

```
boards/common/            biblioteka footprintów i modele 3D (wspólne)
boards/connector/         płytka pomocnicza connector
boards/rotary-connector/  płytka pomocnicza rotary-connector
boards/longfred-v1a/      -> github.com/dcc-bigfred/longfred-v1a (klonowane)
boards/longfred-v1b/      -> github.com/dcc-bigfred/longfred-v1b (klonowane)
firmware/                 -> github.com/dcc-bigfred/longfred-software (klonowane)
context/                  plany, karty katalogowe, przeglądy
context/additional-knowledge/ -> github.com/dcc-bigfred/knowledge-base (opcjonalne)
```

## Pobranie / aktualizacja repozytoriów

```sh
.scripts/sync          # wszystkie z workspace.yaml
.scripts/sync v1a      # tylko wybrane
```

Skrypt klonuje repozytorium, jeśli katalogu `path` nie ma, a w przeciwnym
razie robi `fetch` i `pull --ff-only`. Pole `rev`: `HEAD` oznacza domyślną
gałąź, a poza tym może to być nazwa gałęzi, tag (np. `v1a-rev1`) albo commit. `optional: true` sprawia, że błąd
(np. brak dostępu) jest tylko ostrzeżeniem.

Płytki `longfred-v1a` i `longfred-v1b` odwołują się przez dowiązania
symboliczne do `../common/` (`footprints.pretty`, `3dmodels`), więc muszą leżeć
w `boards/` obok `common`.

Po dodaniu repozytorium do `workspace.yaml` dopisz jego `path` do `.gitignore`.
