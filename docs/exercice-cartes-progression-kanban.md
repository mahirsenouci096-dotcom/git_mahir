# Exercice 2 — Découper une demande et faire progresser le tableau

## Sources et versions reprises

Les cartes s’appuient sur les éléments déjà présents dans le dépôt :

- le backlog et les critères des US-01, US-02 et US-03 dans [User Stories — ResourceHub](./user-stories-resourcehub.md) ;
- les tâches prévues dans [Sprint 1](./sprint-1-resourcehub.md) et le [Gantt du MVP](../GANTT_PROJET.md) ;
- le service et les tests existants pour US-01 : [availability_service.py](../backend/availability_service.py) et [test_availability_service.py](../tests/test_availability_service.py) ;
- les deux versions du diagramme d’activité dans [Diagramme d’activité — ResourceHub](../DIAGRAMME_ACTIVITE_RESOURCEHUB.md).

Dans le dépôt, **v0** désigne ici le diagramme d’activité initial généré par l’agent et **v1** sa version corrigée par le groupe. Ce ne sont pas des versions logicielles publiées : Git ne contient pas de tags `v0` ou `v1`. Les colonnes montrées ci-dessous constituent une **simulation pédagogique** ; elles ne prétendent pas décrire l’état réel ou l’acceptation effective des tâches.

## Les cinq cartes

Chaque carte correspond à un résultat limité, qui peut être vérifié et faire l’objet d’une décision indépendante. Les états proposés sont ceux de l’instantané initial de l’exercice.

### K-01 — Vérifier le service actuel de disponibilités (US-01)

- **État proposé :** À vérifier
- **Besoin :** Confirmer que le premier incrément du service de disponibilité fournit des statuts exploitables.
- **Périmètre :** Revue du service Python en mémoire et de ses tests ; l’interface utilisateur et la complétude de toute l’US-01 sont hors de cette carte.
- **Critères observables :**
  1. Le service filtre les ressources par type.
  2. Il distingue les créneaux disponibles, réservés et indisponibles pour une date et une plage horaire.
  3. La commande `.venv/bin/python -m unittest tests.test_availability_service -v` réussit.
  4. Le relecteur note explicitement que l’interface, les incréments de 15 minutes et la performance restent hors preuve de cette carte.
- **Trace :** `backend/availability_service.py`, `tests/test_availability_service.py` ; les 12 tests ont été exécutés et réussissent dans le cadre de la préparation de cet exercice.
- **Responsable humain :** Relecteur technique pour le service et les tests ; PO pour confirmer que la portée de la carte est bien limitée.

### K-02 — Vérifier le diagramme d’activité corrigé (v1)

- **État proposé :** En cours
- **Besoin :** S’assurer que la version retenue décrit correctement le parcours de réservation et les décisions métier.
- **Périmètre :** Comparer le diagramme v1 au diagramme v0 et aux critères des US-01, US-02 et US-03 ; ne pas modifier le code du service.
- **Critères observables :**
  1. Le diagramme montre la vérification de disponibilité et des règles avant la réservation.
  2. Il distingue une ressource indisponible d’un conflit de réservation.
  3. Il montre la confirmation et la notification après une réservation valide.
  4. Le PO ou le validateur confirme que v1 est la référence à conserver.
- **Trace :** Sections « Version générée par l’agent » et « Version corrigée par le groupe » de `DIAGRAMME_ACTIVITE_RESOURCEHUB.md`.
- **Responsable humain :** PO pour le parcours métier ; validateur du projet pour la conformité du diagramme.

### K-03 — Ajouter la granularité de 15 minutes à US-01

- **État proposé :** Prêt agent — **bloquée** jusqu’à l’acceptation de K-01
- **Besoin :** Permettre de consulter les créneaux avec le pas de 15 minutes annoncé dans les critères de US-01.
- **Périmètre :** Modèle des créneaux et tests du service ; pas d’interface ni de persistance.
- **Critères observables :**
  1. Un créneau commençant à 09:15 et finissant à 09:30 peut être représenté et consulté.
  2. Une plage demandée de 09:15 à 09:45 retourne les créneaux correspondants sans les décaler.
  3. Les cas de limites et les plages invalides sont couverts par des tests automatisés.
- **Trace :** Critère « pas de 15 min » dans [US-01](./user-stories-resourcehub.md) et tests du service.
- **Responsable humain :** Responsable technique autorise le démarrage après la vérification de la base existante ; l’agent réalise le changement et rapporte les tests.
- **Blocage visible :** `BLOCKED` — attendre la décision sur la base de service de K-01 afin de ne pas étendre un comportement qui n’aurait pas été vérifié. À lever par le relecteur technique après validation de K-01. Début du blocage : début de l’instantané simulé ; heure réelle non enregistrée.

### K-04 — Préciser l’écran de consultation des disponibilités

- **État proposé :** À préciser
- **Besoin :** Donner à l’utilisateur un moyen visible de choisir une ressource, une date et une plage horaire, puis de comprendre les disponibilités.
- **Périmètre :** Décider du type de vue à livrer en premier (tableau horaire ou calendrier) et de son emplacement dans l’application ; ne pas concevoir tout le produit.
- **Critères observables après clarification :** Une vue est choisie, les champs affichés et les états de disponibilité sont décrits, et un exemple d’écran permet de vérifier le résultat attendu.
- **Trace :** Critères d’acceptation de [US-01](./user-stories-resourcehub.md) ; le dépôt ne démontre pas d’interface de consultation des disponibilités.
- **Responsable humain :** PO choisit le résultat produit ; responsable technique précise le point d’intégration.
- **Question à résoudre :** Quelle vue minimale et quel emplacement dans l’application sont retenus pour le premier incrément ?

### K-05 — Décider du stockage des réservations (US-02 / US-03)

- **État proposé :** À préciser
- **Besoin :** Conserver les réservations et pouvoir contrôler les chevauchements sur une même ressource.
- **Périmètre :** Décider où et sous quelle forme les réservations seront persistées ; ne pas regrouper dans cette carte le formulaire, l’historique et les notifications.
- **Critères observables après clarification :** Le choix de stockage est documenté, les champs indispensables d’une réservation sont identifiés et la règle de conflit est formulée de façon testable.
- **Trace :** [US-02 et US-03](./user-stories-resourcehub.md) ; tâches de modélisation et de base de données du [Gantt](../GANTT_PROJET.md). Aucun parcours de réservation avec persistance n’est démontré dans le dépôt.
- **Responsable humain :** Responsable technique propose le modèle ; PO confirme les règles métier.
- **Question à résoudre :** Quelle solution de persistance et quelles données minimales le MVP doit-il utiliser ?

## Instantané initial du tableau

| À préciser | Prêt agent | En cours — WIP 1 | À vérifier — WIP 2 | Correction — WIP 1 | Validé |
|---|---|---|---|---|---|
| K-04 — Préciser l’écran de consultation<br>K-05 — Décider du stockage | K-03 — Ajouter les créneaux de 15 min<br>**BLOCKED :** attente de K-01 | K-02 — Vérifier le diagramme v1 | K-01 — Vérifier le service US-01 | — | — |

**Comptage WIP initial :** En cours 1/1 ; À vérifier 1/2 ; Correction 0/1. Les cartes en attente et les cartes validées ne sont pas comptées dans ces limites.

## Progression simulée

1. **K-01 passe la vérification.** Le relecteur confirme les quatre critères de la carte : K-01 va en **Validé**. Cette décision porte uniquement sur le service et ses tests, pas sur l’acceptation complète de US-01.
2. **K-02 termine sa revue documentaire.** Les points du diagramme v1 sont vérifiés et le responsable humain accepte le résultat. K-02 quitte **En cours** et rejoint **À vérifier**. La place en cours est maintenant libre.
3. **K-03 est débloquée et tirée dans En cours.** La condition de levée du blocage est remplie grâce à la validation de K-01. L’équipe commence K-03 ; elle ne dépasse pas le WIP 1.
4. **K-02 est acceptée.** Après vérification, K-02 rejoint **Validé** et libère une place en vérification.
5. **K-03 termine son implémentation et ses tests.** Elle passe en **À vérifier**. La file reste sous WIP 2.
6. **Si la vérification de K-03 révèle un défaut**, la carte passe en **Correction** avec le défaut observé écrit sur la carte. Exemple : « le créneau 09:15–09:30 n’est pas représenté ». Une seule correction peut être en cours. Après correction et tests réussis, K-03 retourne en **À vérifier**, puis rejoint **Validé** seulement après acceptation humaine.
7. **K-04 et K-05 restent en À préciser** tant que les décisions attendues ne sont pas prises. Une fois leurs critères clarifiés, elles pourront être rendues prêtes ; l’équipe ne les démarre que si une place en cours est libre.

## Règles à appliquer pendant l’exercice

- Une carte ne change pas d’état parce qu’une autre carte a avancé : elle doit satisfaire ses propres critères de sortie.
- Si **À vérifier** atteint 2 cartes, ne pas y déplacer une nouvelle tâche terminée. Aider à relire, clarifier ou débloquer les cartes déjà présentes.
- Si une carte est bloquée, elle reste dans son état avec le signal `BLOCKED`, la cause, la personne ou la décision qui peut lever le blocage et depuis quand.
- **Validé** signifie que les critères propres à la carte ont été acceptés ; cela ne signifie pas automatiquement que toute l’US ou le MVP est terminé.
- Les limites **En cours 1**, **À vérifier 2** et **Correction 1** reprennent la [politique du tableau Kanban](./politique-tableau-kanban.md).
