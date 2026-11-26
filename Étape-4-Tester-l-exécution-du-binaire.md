# Étape 4 – Tester l'exécution du binaire

> **📝 Consigne**
>
> Si la compilation est correcte, tester l'exécution du binaire obtenu.
>
> Commande : `./bin/sysinfo`
>

> **✔️ Vérifier**
>
> En bas de la page du run, la section **Artifacts** contient `sysinfo-<sha>`, téléchargeable.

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
            - uses: actions/upload-artifact@v7
              with:
                name: sysinfo-${{ github.sha }}
                path: bin/sysinfo
    
    sysinfo_run:
        runs-on: ubuntu-latest
        needs:
            - sysinfo_build
        steps:
            - uses: actions/checkout@v7
            - uses: actions/download-artifact@v7
              with:
                name: sysinfo-${{ github.sha }}
                path: bin
            - name: run test for sysinfo
              run: |
                chmod +x bin/sysinfo
                ./bin/sysinfo
```

---

← [Étape 3 – Interpréter variables et contextes](Étape-3-Interpréter-variables-et-contextes) · [Accueil](Home) · [Étape 5 – Workflow Python : lint et tests unitaires](Étape-5-Workflow-Python-lint-et-tests-unitaires) →
