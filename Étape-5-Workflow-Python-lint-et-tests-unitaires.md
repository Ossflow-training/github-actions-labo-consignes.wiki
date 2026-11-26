# Étape 5 – Workflow Python : lint et tests unitaires

> **📝 Consigne**
>
> Toujours sur `main` : ajouter la vérification, l'exécution et les tests unitaires du script Python `script/mysystem/mysystem.py`, à chaque push (les conditions d'exécution sont vues à l'étape 6).
>
> Les vérifications Python ne doivent **pas attendre** la chaîne C. Le lint et les tests unitaires s'exécutent **en parallèle** ; l'exécution du script attend qu'ils soient tous les deux terminés.
>

### 1. Lint

> **📝 Consigne**
>
> Vérifier le code du script Python.
>
> Commandes :
>
> - `pip install ifaddr psutil pylint`\
>   Installe les dépendances du script et l'outil de vérification
> - `pylint --disable=missing-docstring script/mysystem/mysystem.py`\
>   Analyse le code du script, sans exiger de docstrings

### 2. Exécution du script

> **📝 Consigne**
>
> Exécuter le script, une fois le lint et les tests unitaires terminés.
>
> Commandes :
>
> - `pip install ifaddr psutil`\
>   Installe les dépendances du script
> - `python script/mysystem/mysystem.py`\
>   Exécute le script

### 3. Tests unitaires

> **📝 Consigne**
>
> Lancer les tests unitaires et publier un rapport de tests lisible dans GitHub, **même si les tests échouent**.
>
> Commandes :
>
> - `pip install ifaddr psutil pytest`\
>   Installe les dépendances du script et l'outil de test
> - `pytest --junitxml=report.xml`\
>   Lance les tests unitaires et écrit le rapport JUnit (XML)
>
> Pour vérifier le rapport, ajouter le fichier de test suivant, qui échoue volontairement :
>

**`script/mysystem/tests/test_lab_failure.py`**

```python
import unittest

from .. import mysystem


class TestLabFailure(unittest.TestCase):
    def test_memory_lab_failure(self):
        # Intentionally fails to demonstrate a CI test failure.
        self.assertFalse(mysystem.is_enough_memory(63))
```

### Échec non bloquant

> **📝 Consigne**
>
> Rendre l'échec des tests **non bloquant**, tout en le signalant dans le résumé du run.
>

> **✔️ Vérifier**
>
> Le run est vert, le résumé affiche l'avertissement « Tests unitaires : des tests échouent (non bloquant) » et le rapport liste le test en échec.

## Proposition de correction

```yaml
name: Python script CI
on: push

jobs:

    mysystem_lint:
        runs-on: ubuntu-latest
        steps:
            - uses: actions/checkout@v7
            - uses: actions/setup-python@v7
              with:
                python-version: '3.13'
            - name: dependencies installation
              run: pip install ifaddr psutil pylint
            - name: check lint
              run:  pylint --disable=missing-docstring script/mysystem/mysystem.py

    mysystem_run:
        runs-on: ubuntu-latest
        needs: mysystem_lint
        steps:
            - uses: actions/checkout@v7
            - uses: actions/setup-python@v7
              with:
                python-version: '3.13'
            - name: dependencies installation
              run: pip install ifaddr psutil 
            - name: mysystem run
              run: python script/mysystem/mysystem.py

    mysystem_unit:
        runs-on: ubuntu-latest
        needs: mysystem_run
        permissions:
            contents: read
            checks: write
        steps:
            - uses: actions/checkout@v7
            - uses: actions/setup-python@v7
              with:
                python-version: '3.13'
            - name: dependencies installation
              run: pip install ifaddr psutil pytest
            - name: Unit tests for mysystem.py
              continue-on-error: true
              run: pytest --junitxml=report.xml  
            - name: Rapport de tests
              if: ${{ !cancelled() }}
              uses: mikepenz/action-junit-report@v6  
              with:
                report_paths: report.xml
                detailed_summary: true
                include_passed: true    
```

---

← [Étape 4 – Tester l'exécution du binaire](Étape-4-Tester-l-exécution-du-binaire) · [Accueil](Home) · [Étape 6 – Ajouter un job de déploiement](Étape-6-Ajouter-un-job-de-déploiement) →
