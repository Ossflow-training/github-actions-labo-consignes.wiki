# Étape 9 – Créer un environnement de production

> **📝 Consigne**
>
> Jusqu'ici, pousser un tag de version publie immédiatement la release. Mettre en place un environnement `production` pour que :
>
> - la publication attende l'**approbation** d'un relecteur (le formateur, ou vous-même si vous travaillez seul) ;
> - seuls les tags de version `v*` puissent déployer en production.
>
> Commandes :
>
> - `gh run watch`

### 1. Créer l'environnement

> **📝 Consigne**
>
> Settings › Environments › New environment, nom `production` :
>
> - **Required reviewers** : ajouter le relecteur ;
> - **Deployment branches and tags** › Selected branches and tags › Add deployment branch or tag rule › Ref type **Tag**, motif `v*`.

### 2. Utiliser l'environnement dans release.yml

> **📝 Consigne**
>
> Ajouter l'environnement `production` au job `deploy`, avec l'URL de la release pour la retrouver depuis la page de l'environnement.
>

> **✔️ Vérifier**
>
> Pousser un tag `v1.1.0` : le job `build` s'exécute, puis `deploy` affiche « Waiting for review ». Cliquer sur **Review deployments** et approuver : la release est publiée. L'historique apparaît dans **Deployments** sur la page d'accueil du dépôt.

## Proposition de correction


---

← [Étape 8 – Déboguer un job en direct avec upterm](Étape-8-Déboguer-un-job-en-direct-avec-upterm) · [Accueil](Home) · [Étape 10 – Publier la documentation sur GitHub Pages](Étape-10-Publier-la-documentation-sur-GitHub-Pages) →
