# Étape 10 – Publier la documentation sur GitHub Pages

> **📝 Consigne**
>
> Le projet contient déjà sa documentation : la configuration MkDocs `mkdocs.yml` à la racine et les pages Markdown dans `docs/`. La construire en site web avec **MkDocs** et la publier sur GitHub Pages à chaque **tag de version**, comme les autres déploiements : rien ne se déclenche sur un push sur `main`.
>
> Commandes :
>
> - `pip install mkdocs`\
>   Installe le générateur de site
> - `mkdocs build`\
>   Construit le site statique dans `site/`

### 1. Activer Pages

> **📝 Consigne**
>
> Settings › Pages › Build and deployment › Source : **GitHub Actions**. Ou en ligne de commande :
>

```bash
gh api -X POST repos/{owner}/{repo}/pages -f build_type=workflow
```

### 2. Autoriser les tags de version dans `github-pages`

> **📝 Consigne**
>
> L'environnement `github-pages` est créé par l'activation de Pages (partie 1) et n'accepte que `main`. Lui ajouter une règle pour les tags `v*` : Settings › Environments › github-pages › Deployment branches and tags › Add deployment branch or tag rule › Ref type **Tag**, motif `v*`.
>

### 3. Commandes pour construire la documentation

```bash
pip install mkdocs          # ajouter le thème et les plugins déclarés dans mkdocs.yml (theme:, plugins:)
mkdocs build                # site statique généré dans site/
```

### 4. Le workflow

> **📝 Consigne**
>
> La permission `id-token: write` permet au job de prouver à GitHub Pages qu'il vient bien de ce dépôt. `concurrency` empêche deux déploiements simultanés.
>
> Committer `docs.yml` sur `feature/ci`, merger `feature/ci` dans `main` et pousser `main` (aucun workflow ne se déclenche), puis pousser un tag `v1.1.1` (release et documentation).
>

> **✔️ Vérifier**
>
> Le push sur `main` ne déclenche aucun run. Le tag lance **release** (en attente d'approbation de `production`) et **docs**, qui affiche l'URL du site sous le job `deploy` : `https://<organisation>.github.io/<dépôt>/`.

## Proposition de correction


---

← [Étape 9 – Créer un environnement de production](Étape-9-Créer-un-environnement-de-production) · [Accueil](Home) · [Étape 11 – Construire une image Docker du script Python](Étape-11-Construire-une-image-Docker-du-script-Python) →
