# Exercice 1 — Politiques du tableau Kanban

## Objectif

Définir, pour chaque colonne du tableau du projet ResourceHub, les conditions d’entrée et de sortie, le responsable humain et le rôle de l’agent. Une carte ne change de colonne que lorsque la condition de sortie est satisfaite et que les éléments qui le prouvent sont disponibles.

## Les quatre questions d’une colonne

1. **Condition d’entrée** — Que doit-on déjà savoir ou posséder pour placer une carte ici ?
2. **Responsable humain** — Qui surveille cet état et prend la décision suivante ?
3. **Rôle de l’agent** — L’agent produit-il, analyse-t-il, propose-t-il ou n’intervient-il pas ?
4. **Condition de sortie** — Quelle preuve autorise le déplacement vers l’état suivant ?

## Politiques proposées

| Colonne | Entrée | Responsable humain | Agent | Sortie |
|---|---|---|---|---|
| **À préciser** | Une règle métier, un besoin ou un critère d’acceptation manque ou reste ambigu. Exemple : une règle de chevauchement de réservation n’est pas définie. | Product Owner (PO), qui clarifie le besoin avec les personnes concernées et tranche les règles métier. | Analyse les informations disponibles, signale les inconnues et propose les questions à poser. Il ne choisit pas seul une règle métier. | La règle est décidée et documentée ; la carte comporte un résultat attendu et des critères d’acceptation vérifiables. Elle peut rejoindre **Prêt agent**. |
| **Prêt agent** | Le besoin est compris, les critères d’acceptation sont testables et les dépendances nécessaires sont identifiées ou résolues. | PO valide le périmètre ; responsable technique confirme que la carte peut être prise en charge. | Peut résumer l’approche et signaler un risque ou une dépendance avant le démarrage. Il attend qu’une place se libère dans la limite de travail en cours. | La carte est affectée et une place est disponible dans **En cours** (WIP 1). Le responsable technique autorise le démarrage. |
| **En cours — WIP 1** | La carte satisfait les conditions de **Prêt agent**, est affectée et l’équipe dispose d’une place. Une seule carte à la fois peut être dans cette colonne. | Responsable technique suit l’avancement, traite les blocages et décide si le travail est prêt pour vérification. | Réalise le changement demandé, ajoute ou met à jour les tests et indique clairement les fichiers touchés, les résultats des tests et les éventuels blocages. | L’implémentation correspond aux critères d’acceptation, les tests pertinents passent et les preuves sont fournies pour revue. La carte va en **À vérifier**, dans la limite WIP 2. |
| **À vérifier — WIP 2** | Le travail est terminé, les tests pertinents passent et les éléments à examiner sont disponibles. Au maximum deux cartes sont vérifiées simultanément. | Relecteur technique examine le changement ; PO vérifie les critères métier et prononce l’acceptation. | Fournit un résumé, les résultats des tests et les limites connues ; répond aux questions sans déclarer lui-même la carte acceptée. | Si les critères sont satisfaits, le PO ou le relecteur valide la carte et elle rejoint **Validé**. Si un défaut ou un critère non satisfait est constaté, la carte rejoint **Correction**, avec un motif vérifiable. |
| **Correction — WIP 1** | La vérification a relevé un défaut précis ou un critère non satisfait, consigné sur la carte. Une seule correction peut être en cours à la fois. | Relecteur ou responsable technique décrit le problème et confirme la correction ; PO intervient si la règle métier doit être clarifiée. | Corrige le problème signalé, ajoute un test de régression adapté et rapporte les résultats. Il ne modifie pas le périmètre sans accord humain. | Le défaut est corrigé, le test concerné et les tests de non-régression passent ; les preuves sont jointes. La carte retourne en **À vérifier**. |
| **Validé** | La revue confirme que les critères d’acceptation sont satisfaits et que les preuves requises sont disponibles. | PO prononce l’acceptation métier ; responsable technique confirme la conformité technique et l’intégration prévue. | N’effectue pas de changement supplémentaire sur la carte validée, sauf demande explicite. | État final du flux. Si une nouvelle exigence ou un défaut est découvert, une nouvelle carte est créée ou la carte est rouverte par un responsable humain, avec le motif documenté. |

## Limites de travail en cours

Les limites ci-dessous sont une proposition de départ pour le projet. Le WIP compte les cartes dont le travail a commencé et qui ne sont pas encore terminées.

| Zone | Limite choisie | Justification | Action si la colonne est pleine |
|---|---:|---|---|
| **En cours** | **1 carte** | Le travail reste concentré ; les blocages et les erreurs apparaissent plus tôt. Cela évite de démarrer plusieurs tâches sans en terminer. | Ne pas démarrer une autre carte. Terminer ou débloquer la carte en cours ; si elle est bloquée, rendre le blocage visible et demander l’aide nécessaire. |
| **À vérifier** | **2 cartes** | Cette limite laisse une petite file de revue sans accumuler trop de travail partiellement terminé ni surcharger les relecteurs. | Ne pas alimenter davantage la vérification. Aider à relire les cartes en attente, clarifier leurs critères ou résoudre un blocage de revue. |
| **Correction** | **1 carte** | Une seule correction à la fois facilite le diagnostic et la vérification de la résolution. | Ne pas commencer une deuxième correction. Finir et retester celle en cours ; si plusieurs défauts sont signalés, les prioriser et garder les autres visibles en attente. |

**À préciser** et **Prêt agent** sont des états d’attente, avant le démarrage du travail : ils ne sont pas comptés dans ces limites WIP. L’équipe peut surveiller leur taille séparément pour repérer une accumulation, mais aucune limite de file n’est fixée ici. **Validé** est un état terminé : une carte validée sort du WIP. Il n’y a donc pas de limite WIP sur cette colonne ; les cartes terminées servent à suivre le débit et peuvent être archivées selon l’organisation du tableau.

Une limite pleine est un signal pour agir, pas une raison de démarrer une autre tâche ou de déplacer une carte sans preuve. Les valeurs sont à réexaminer après observation du flux, avec une raison explicite et un effet à mesurer avant tout ajustement.

## Règle commune

Le déplacement d’une carte repose sur les conditions de sortie et leurs preuves, jamais sur la seule volonté d’avancer la carte. Les décisions de priorité, de règle métier et d’acceptation restent sous la responsabilité humaine.

Références : [Sprint 1 — ResourceHub](./sprint-1-resourcehub.md) et [Backlog des User Stories](./user-stories-resourcehub.md).
