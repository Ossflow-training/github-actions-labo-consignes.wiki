# Étape 6 – Ajouter un job de déploiement

> **📝 Consigne**
>
> Publier le binaire `bin/sysinfo`. GitHub n'a pas de registre de paquets « générique » : l'équivalent est une **Release GitHub** avec le binaire en pièce jointe.
>
> Appliquer les conditions suivantes :
>
> - les déploiements sont réalisés automatiquement sur les tags de version ;
> - les jobs de vérification de syntaxe, de compilation et de test d'exécution sont réalisés uniquement suite à des push de commits dans les branches de travail **et** si le fichier source (`src/sysinfo.c`) ou le workflow `sysinfo.yml` a été modifié ;
> - même règle pour `mysystem.yml` : branches de travail **et** modification du script Python (`script/mysystem/**`) ou du workflow `mysystem.yml` ;
> - les jobs de lint et de test ne s'exécutent **jamais** sur un tag ;
> - un push sur `main` ne déclenche **aucun** workflow.
>
> **À noter : workflow adopté**
>
> - les branches de travail respectent la convention de nommage `feature/<nom de la fonctionnalité>` ;
> - les tags de version suivent la convention `v<major>.<minor>.<patch>`.
>
> Créer la première branche de travail `feature/ci` depuis `main`, puis y pousser les modifications de l'étape.
>
> La démonstration de l'étape 5 est terminée : supprimer `script/mysystem/tests/test_lab_failure.py` et le `continue-on-error` du step des tests, pour que les tests redeviennent bloquants.
>
> **Piste :** plutôt qu'un seul fichier rempli de conditions, séparer en **deux workflows** : `sysinfo.yml` pour les branches de travail, `release.yml` pour les tags.
>

> **✔️ Vérifier**
>
> Modifier uniquement `mysystem.py` : seul le workflow **mysystem** se déclenche. Modifier les deux fichiers dans un même commit : **sysinfo** et **mysystem** tournent en parallèle.

> **✔️ Vérifier**
>
> Pousser un tag `v1.0.0`. Seul le workflow **release** s'exécute (`build` puis `deploy`). Le binaire apparaît dans **Code › Releases › v1.0.0**.

## Proposition de correction


---

← [Étape 5 – Workflow Python : lint et tests unitaires](Étape-5-Workflow-Python-lint-et-tests-unitaires) · [Accueil](Home) · [Étape 7 – Mettre en place un cache pip](Étape-7-Mettre-en-place-un-cache-pip) →
