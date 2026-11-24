# Étape 3 – Interpréter variables et contextes

> **📝 Consigne**
>
> Workflow **dédié**, indépendant du projet : `contextes.yml` ne fait qu'afficher des valeurs. Le but est de **prédire** chaque ligne du log avant d'exécuter, puis de comparer.
>
> Commandes :
>
> - `gh variable set`
> - `gh variable list`
> - `gh secret set`
> - `gh secret list`
> - `gh workflow run`
> - `gh run watch`
> - `gh run view --log`

### 1. Préparer variable et secret

```bash
gh variable set NIVEAU --body debutant
gh secret set DEMO_SECRET --body s3cr3t
```

> **✔️ Vérifier**
>
> `gh variable list` (ou `gh variable get NIVEAU`) affiche la valeur `debutant`. `gh secret list` n'affiche que le nom `DEMO_SECRET` et sa date de mise à jour : la valeur d'un secret ne peut jamais être relue, ni dans l'interface, ni avec `gh`, ni par l'API.

### 2. Le workflow

**`.github/workflows/contextes.yml`**

```yaml
name: contextes

on:
  workflow_dispatch:       # lancement manuel uniquement

env:                       # variables de niveau workflow : visibles dans tous les jobs
  PORTEE: workflow
  FORMATION: github-actions

jobs:
  interpretation:
    runs-on: ubuntu-latest
    env:                   # niveau job : même nom qu'au niveau workflow
      PORTEE: job
    outputs:               # valeurs exposées aux autres jobs
      version: ${{ steps.calcul.outputs.version }}
    steps:
      # Pour chaque step : qui remplace la valeur, GitHub (${{ }}) ou le shell ($VAR) ?
      - name: 1. Variables par défaut et contextes
        run: |
          echo "contexte       : ${{ github.ref_name }} / ${{ github.sha }}"
          echo "variable       : $GITHUB_REF_NAME / $GITHUB_SHA"
          echo "env.GITHUB_SHA : '${{ env.GITHUB_SHA }}'"   # l'éditeur signale cette ligne : pourquoi ?
          echo "runner         : ${{ runner.os }} / $RUNNER_OS"
          echo "événement      : ${{ github.event_name }} par ${{ github.actor }}"

      - name: 2. Portée des variables env
        env:               # niveau step : laquelle des trois définitions l'emporte ?
          PORTEE: step
        run: |
          echo "shell    : $PORTEE"
          echo "contexte : ${{ env.PORTEE }}"
          echo "workflow : $FORMATION"

      - name: 3. Qui interprète quoi ?
        # les simples quotes protègent-elles de tout ?
        run: |
          echo 'simples quotes, shell    : $HOME'
          echo "doubles quotes, shell    : $HOME"
          echo 'simples quotes, contexte : ${{ env.FORMATION }}'
          echo "PORTEE dans ce step      : $PORTEE"

      - name: 4. Variables de configuration et secrets
        env:               # vars et secrets créés avec gh en partie 1
          NIVEAU: ${{ vars.NIVEAU }}
          SECRET: ${{ secrets.DEMO_SECRET }}
        run: |
          echo "vars.NIVEAU (contexte) : ${{ vars.NIVEAU }}"
          echo "NIVEAU (shell)         : $NIVEAU"
          echo "secret                 : $SECRET"
          echo "longueur du secret     : ${#SECRET}"

      - name: 5a. Variables pour les steps suivants
        # deux façons de définir une variable : survivent-elles au step suivant ?
        run: |
          export PERDUE=oui
          echo "TRANSMISE=oui" >> "$GITHUB_ENV"

      - name: 5b. Lecture dans le step suivant
        run: |
          echo "PERDUE    : '${PERDUE:-}'"
          echo "TRANSMISE : '$TRANSMISE'"

      - name: 6. Output d'un step
        id: calcul         # identifiant utilisé pour lire l'output
        run: echo "version=1.0.${{ github.run_number }}" >> "$GITHUB_OUTPUT"

      - name: 7. Expressions
        run: |
          echo "output    : ${{ steps.calcul.outputs.version }}"
          echo "condition : ${{ github.event_name == 'push' && 'automatique' || 'manuel' }}"
          echo "fonction  : ${{ startsWith(github.ref_name, 'feature/') }}"
          echo "SHA court : ${GITHUB_SHA::7}"

  lecture:
    needs: interpretation  # attend le premier job et accède à ses outputs
    runs-on: ubuntu-latest
    steps:
      - name: Output d'un autre job
        run: |
          echo "version reçue : ${{ needs.interpretation.outputs.version }}"
```

> **📝 Consigne**
>
> `contextes.yml` se lance **uniquement à la main** (`workflow_dispatch`). Avant de le lancer, écrire pour chaque step ce que chaque ligne va afficher. Puis le pousser sur `main`, le lancer depuis **Actions › contextes › Run workflow** ou avec `gh workflow run`, et lire le log :
>

```bash
gh workflow run contextes.yml         # lancement manuel (ou bouton Run workflow)
gh run watch                          # suivre le run, puis : gh run view --log
```

## Proposition de correction


---

← [Étape 2 – Compiler uniquement si le lint est correct](Étape-2-Compiler-uniquement-si-le-lint-est-correct) · [Accueil](Home) · [Étape 4 – Tester l'exécution du binaire](Étape-4-Tester-l-exécution-du-binaire) →
