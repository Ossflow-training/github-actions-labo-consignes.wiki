# Étape 11 – Construire une image Docker du script Python

> **📝 Consigne**
>
> À chaque tag de version `vX.Y.Z`, construire une image Docker contenant le script Python `mysystem` et ses dépendances, puis la publier dans le registre de conteneurs de GitHub (`ghcr.io`), après approbation de l'environnement `production` :
>
> - image `ghcr.io/<organisation>/<dépôt>/mysystem` (un nom propre à chaque dépôt) ;
> - tags de l'image : la version (`1.2.0`), la version mineure (`1.2`) et `latest`.

### 1. Le Dockerfile

> **📝 Consigne**
>
> Créer `Dockerfile` à la racine du dépôt avec le contenu suivant.
>

**`Dockerfile`**

```dockerfile
FROM python:3.13-slim

WORKDIR /app

# dépendances d'abord : cette couche reste en cache tant que requirements.txt ne change pas
COPY script/mysystem/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY script/mysystem/mysystem.py .

ENTRYPOINT ["python", "mysystem.py"]
```

> **✔️ Vérifier**
>
> Pousser un tag `v1.2.0` : les runs **release** et **docker** attendent tous deux l'approbation de `production`. Une fois approuvés, l'image apparaît dans l'onglet **Packages** de l'organisation (et du dépôt) avec les tags `1.2.0`, `1.2` et `latest`.

> **✔️ Vérifier**
>
> Consulter l'image : onglet **Packages** de l'organisation, ou encadré **Packages** de la page du dépôt. En ligne de commande, après `gh auth refresh -s read:packages` : `gh api "orgs/{org}/packages?package_type=container" --jq '.[].name'`.

### Bonus : tester la sécurité de l'image Docker

> **📝 Consigne**
>
> Créer un workflow `preprod.yml` qui, à chaque push sur une branche de travail modifiant l'image (`Dockerfile`, `script/mysystem/**`) :
>
> - construit et publie une image de **préproduction** `ghcr.io/<organisation>/<dépôt>/mysystem`, avec les tags `preprod` et `preprod-<sha>` ;
> - scanne cette image avec **Trivy** (action `aquasecurity/trivy-action`) : le job échoue en présence de vulnérabilités `CRITICAL` ou `HIGH` disposant d'un correctif ;
> - publie le rapport au format **SARIF** dans l'onglet **Security** du dépôt, même si le scan échoue.
>
> L'action Trivy doit être référencée par **SHA de commit** et non par tag (voir la page des releases de `aquasecurity/trivy-action`).
>

> **✔️ Vérifier**
>
> Le run **preprod** enchaîne `image` puis `securite`, et le rapport apparaît dans **Security › Code scanning** (filtrer sur la branche). Passer le `Dockerfile` sur `FROM python:3.8-slim` : le job `securite` échoue, les vulnérabilités sont listées dans l'onglet Security.

## Proposition de correction


---

← [Étape 10 – Publier la documentation sur GitHub Pages](Étape-10-Publier-la-documentation-sur-GitHub-Pages) · [Accueil](Home) · [Étape 12 – Factoriser les workflows](Étape-12-Factoriser-les-workflows) →
