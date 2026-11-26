# Étape 2 – Compiler uniquement si le lint est correct

> **📝 Consigne**
>
> Toujours sur `main`, exécuter la compilation uniquement si le lint (vérification de syntaxe) est correct.
>
> Commande : `make lint`
>

> **✔️ Vérifier**
>
> Introduire volontairement une erreur dans `src/sysinfo.c` : `lint` échoue et `build` apparaît comme **skipped** dans le graphe.

## Proposition de correction

```yaml
name: "CI for sysinfo C project"
on: push

jobs:
    sysinfo_lint:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v7
            - name: syntax check
              run: make lint

    sysinfo_build:
        runs-on: ubuntu-latest
        needs:
            - sysinfo_lint
        steps:
            - uses: actions/checkout@v7
            - name: Compilation
              run: |
                mkdir bin
                make build
                
```


---

← [Étape 1 – Tester la compilation](Étape-1-Tester-la-compilation) · [Accueil](Home) · [Étape 3 – Interpréter variables et contextes](Étape-3-Interpréter-variables-et-contextes) →
