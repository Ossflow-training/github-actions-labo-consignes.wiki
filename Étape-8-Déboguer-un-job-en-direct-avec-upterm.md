# Étape 8 – Déboguer un job en direct avec upterm

> **📝 Consigne**
>
> Dans `mysystem.yml`, ouvrir un accès SSH au runner du job `unit`, **seulement si les tests échouent**, réservé à soi-même et limité à 15 minutes, avec l'action `owenthereal/action-upterm`.
>
> Prérequis : une clé SSH publique déclarée dans son compte GitHub (Settings › SSH and GPG keys) : `limit-access-to-actor` n'autorise que ces clés. Sans clé, l'action n'ouvre pas de session.
>
> Commandes :
>
> - `ssh <commande affichée dans le log>`\
>   Se connecte au runner par la session upterm
> - `pytest -v script/mysystem`\
>   Relance les tests en mode détaillé, sur le runner
> - `exit`\
>   Ferme la session, le workflow reprend

> **✔️ Vérifier**
>
> Remettre `test_lab_failure.py` (étape 5) et pousser : le log du step « Session de debug » et le résumé du job affichent une commande `ssh <session>:<jeton>@uptermd.upterm.dev`. Se connecter, lancer `pytest -v script/mysystem`, lire l'échec, puis `exit` : le job se termine en échec. Supprimer ensuite le fichier de test.

## Proposition de correction


---

← [Étape 7 – Mettre en place un cache pip](Étape-7-Mettre-en-place-un-cache-pip) · [Accueil](Home) · [Étape 9 – Créer un environnement de production](Étape-9-Créer-un-environnement-de-production) →
