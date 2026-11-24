# Étape 7 – Mettre en place un cache pip

> **📝 Consigne**
>
> Mettre en place un cache pour accélérer les jobs liés au script Python.
>
> Créer `script/mysystem/requirements.txt` avec les dépendances du script, versions figées :
>

**`script/mysystem/requirements.txt`**

```
ifaddr==0.2.0
psutil==7.2.2
```

> **✔️ Vérifier**
>
> Au 2ᵉ run, le step setup-python affiche « Cache restored from key… ». Les caches sont listés dans **Actions › Caches** ou avec `gh cache list`.

> **✔️ Vérifier**
>
> Changer une version dans `requirements.txt` (par exemple `psutil==7.2.1`) et pousser : la clé change, setup-python affiche « Cache not found » puis enregistre un nouveau cache.

## Proposition de correction


---

← [Étape 6 – Ajouter un job de déploiement](Étape-6-Ajouter-un-job-de-déploiement) · [Accueil](Home) · [Étape 8 – Déboguer un job en direct avec upterm](Étape-8-Déboguer-un-job-en-direct-avec-upterm) →
