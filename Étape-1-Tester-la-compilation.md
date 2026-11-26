# Étape 1 – Tester la compilation

> **📝 Consigne**
>
> Directement sur `main`, tester que la compilation du fichier source `src/sysinfo.c` s'exécute correctement.
>
> Commandes :
>
> - récupérer le contenu du projet (utilisation d'une action)  
> `- name: Checkout code`\
> `   uses: actions/checkout@v7 `
>
> - `make build`\
>   Compile `src/sysinfo.c` en `bin/sysinfo` (cible du Makefile)
>
> Écrire un premier workflow `sysinfo.yml` dont le step de compilation exécute **uniquement** `make build`, puis le pousser sur `main`.
>

> **✔️ Vérifier**
>
> Le premier run échoue. Lire l'erreur : onglet Actions › run en rouge › step « Compilation ».

> **📝 Consigne**
>
> Corriger le workflow pour que la compilation réussisse, puis committer et pousser à nouveau.
>

> **✔️ Vérifier**
>
> Onglet Actions › workflow « sysinfo » › job `build` en vert. Déplier le step « Compilation » pour lire la sortie de `make`.

## Proposition de correction

```yaml
name: "CI for sysinfo C project"
on: push

jobs:
    sysinfo_build:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v7
            - name: Compilation
              run: make build```

---

[Accueil](Home) · [Étape 2 – Compiler uniquement si le lint est correct](Étape-2-Compiler-uniquement-si-le-lint-est-correct) →
