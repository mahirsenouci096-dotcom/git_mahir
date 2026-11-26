# Projet Git complet

## Étape 2 — Vérifier le point de départ Git

Cette étape vérifie l’état du dépôt local, le relie au dépôt distant `git_mahir` et met la branche `main` à niveau.

## Dépôt distant

Le dépôt distant `origin` est configuré sur :

```text
https://github.com/mahirsenouci096-dotcom/git_mahir.git
```

## Commandes

```bash
git status
git switch main
git pull
git log --oneline -5
```

## Résultat de la vérification

- Le dépôt local était propre et déjà sur `main`.
- `main` suivait `origin/main`.
- Après `git pull`, la branche était déjà à jour.
- Les cinq derniers commits étaient :

```text
dd2b5f6 docs: ajout des diagrammes UML
670e1cd docs: ajouter les exercices Kanban
d93b324 docs: corriger le rendu de l’objectif de sprint
37fb0ff docs: préparer la revue et reconstituer US-01
1823f9d ci: enforce 80 percent coverage and gated releases
```

## Étape 3 — Isoler la demande et cadrer l’agent

Créer une branche dédiée pour traiter uniquement l’issue XX :

```bash
git switch -c agent/issue-XX-version-demo
```

Le préfixe `agent/` indique ici la convention du fil rouge ; ce n’est pas une norme Git.

### Cadrage de la demande

- Traiter uniquement l’issue XX.
- Avant toute modification, annoncer les fichiers qui seront touchés.
- Ne créer ni commit ni push.
- À la fin, résumer les changements et les vérifications effectuées.

## Étape 4 — Lire les changements avant de les sélectionner

Examiner les changements locaux avant tout staging :

```bash
git status
git diff --stat
git diff
git diff --check
```

Le résumé de l’agent peut orienter la lecture, mais ne remplace jamais l’examen du diff.

### Résultat de la vérification

- La branche active était `agent/issue-XX-version-demo`.
- Aucun changement suivi n’apparaissait dans `git diff` ; `git diff --stat` et `git diff --check` étaient vides.
- Le seul élément local était ce document non suivi. Son contenu a été lu directement, car les commandes `git diff` standards n’affichent pas les fichiers non suivis.
- Aucun fichier n’a été ajouté au staging.

## Étape 5 — Classer chaque changement

Examiner chaque changement et prendre une décision explicite :

- **Garder** : le changement répond à l’issue et le groupe comprend son effet.
- **Corriger** : l’idée répond au besoin, mais le contenu comporte une erreur, une hypothèse ou une incohérence.
- **Refuser** : le changement ne répond pas à la demande, ajoute du périmètre ou reste impossible à vérifier.

Un fichier généré par l’agent n’entre pas dans l’historique par défaut. Il n’y entre qu’après une décision explicite.

### Classement des changements présents

- **Garder** — `docs/projet-git-complet.md` : ce document de procédure a été créé et renommé à la demande explicite de l’utilisateur. Le classement seul ne l’ajoutait pas à l’historique ; l’inclusion a été autorisée explicitement à l’étape 6.
- Aucun autre changement n’était présent à classer.

## Étape 6 — Construire des commits cohérents avec `add -p`

Sélectionner de façon interactive les changements qui correspondent à une même intention :

```bash
git add -p
git diff --staged
git commit -m "docs: prépare la version de démonstration"
```

Un commit regroupe une intention. Si les changements portent deux intentions distinctes, les sélectionner séparément et créer deux commits.
