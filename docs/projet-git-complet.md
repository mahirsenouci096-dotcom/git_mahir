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

## Étape 7 — Synchroniser la branche avant la PR

Récupérer les références distantes, examiner l’historique, puis intégrer `main` avec `merge` pour rendre l’intégration visible :

```bash
git fetch origin
git log --oneline --graph --decorate --all
git merge origin/main
```

Cette méthode suit la convention de l’exercice et permet de rencontrer les commits déjà partagés.

### Résultat de la synchronisation

- `git fetch origin` a actualisé les références distantes.
- Le graphe montrait `origin/main` sur `dd2b5f6` (`docs: ajout des diagrammes UML`).
- Ce commit était déjà un ancêtre de la branche `agent/issue-XX-version-demo`.
- `git merge origin/main` a répondu `Already up to date` ; aucun commit de fusion n’a été créé, car `main` ne contenait pas de nouveaux commits à intégrer.

## Étape 8 — Résoudre un conflit comme une décision

Commencer par repérer les fichiers en conflit, puis lire leur contenu et le contexte des deux versions. Modifier chaque fichier pour exprimer une décision cohérente avec les règles du projet ; ne pas conserver automatiquement les deux propositions.

```bash
git status
# Lire le fichier en conflit et modifier son contenu final.
git diff
git diff --check
git add <fichier>
git diff --staged
git commit -m "docs: resout le conflit selon la regle du projet"
```

Le marqueur « garder les deux » n’est pas une règle de résolution. Choisir, reformuler ou combiner les propositions uniquement si le résultat final est compréhensible et correct pour le projet. Retirer tous les marqueurs de conflit avant d’ajouter le fichier.

### Résultat de la vérification

- `git status` ne signalait aucun conflit actif ; seul ce document était modifié depuis l’étape 7.
- Aucun fichier de conflit n’était donc à résoudre dans le dépôt. La procédure est documentée sans fabriquer de conflit ni modifier un autre fichier.

## Étape 9 — Pousser la branche et ouvrir la pull request

Vérifier une dernière fois les changements et l’état du dépôt, puis pousser la branche courante :

```bash
git status
git diff --check
git push -u origin HEAD
```

Sur GitHub, ouvrir une pull request de la branche `agent/issue-XX-version-demo` vers `main`. Décrire le besoin, les changements retenus et les vérifications effectuées. Indiquer aussi explicitement les changements examinés mais refusés, avec la raison du refus ; ne pas laisser croire qu’ils font partie de la livraison.

L’auteur de la pull request ne s’auto-approuve pas. Un autre membre de l’équipe la relit et vérifie notamment que la description précise les changements refusés avant de l’approuver.

### Résultat de la vérification

- À compléter après le push et l’ouverture de la pull request : noter son numéro ou son URL et le reviewer désigné.
