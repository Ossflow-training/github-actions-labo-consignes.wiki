# Étape 12 – Factoriser les workflows

> **📝 Consigne**
>
> Supprimer la duplication du job de compilation entre `sysinfo.yml` et `release.yml`.
>
> Factoriser la préparation de l'environnement Python, répétée dans les jobs `lint` et `run` de `mysystem.yml`. Le job `unit` garde `actions/setup-python`.
>
> Variabiliser les éléments redondants : source C, binaire, version de Python, dépendances, script, tests, nom de l'image Docker (partie « Variabiliser »).
>

### Variabiliser

> **📝 Consigne**
>
> Chaque valeur répétée devient une variable, définie à un seul endroit :
>

> **✔️ Vérifier**
>
> Changer `PYTHON_VERSION` en `'3.12'` dans `mysystem.yml` seulement : les jobs `lint`, `run` et `unit` passent tous en Python 3.12 (log de `setup-python`).

> **✔️ Vérifier**
>
> Dans le graphe du run **sysinfo**, le job `build` apparaît comme un bloc « build / build » : c'est le reusable workflow imbriqué.

## Proposition de correction


---

← [Étape 11 – Construire une image Docker du script Python](Étape-11-Construire-une-image-Docker-du-script-Python) · [Accueil](Home)
