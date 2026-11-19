# Exercice 3 — Séquence vérifiée : consulter la disponibilité avant de réserver

## Résultat de la vérification

Le scénario « demander une réservation » du diagramme d’activité exprime le besoin produit, mais le dépôt ne contient pas de flux de réservation. Il n’y a ni interface utilisateur, ni `ServiceReservation`, ni dépôt de réservations. Pour ne pas attribuer au système des messages inexistants, la séquence corrigée s’arrête à la consultation de disponibilité, qui est le comportement implémenté.

L’acteur `Appelant` représente le code qui invoque le service ; sa nature (interface, API ou autre) n’est pas spécifiée par le dépôt.

## Diagramme de séquence vérifié

```mermaid
sequenceDiagram
    actor Appelant
    participant Service as DisponibiliteService
    participant Ressource
    participant Creneau

    Appelant->>Service: consulter_disponibilite(id, date, debut, fin)
    activate Service
    alt identifiant inconnu
        Service-->>Appelant: ValueError("Ressource ... non trouvée")
    else ressource connue
        Service->>Service: lire ressources[id]
        alt aucune donnée pour cette date
            Service-->>Appelant: statut "Aucune donnée disponible", créneaux []
        else créneaux présents
            Service->>Ressource: lire horaires[date]
            loop créneaux de la date
                Service->>Creneau: lire heure_debut, heure_fin et statut
                Note over Service,Creneau: Garde le créneau s'il chevauche la plage demandée ; classe DISPONIBLE séparément des autres statuts.
            end
            Service-->>Appelant: résultat avec créneaux et statut_global
        end
    end
    deactivate Service
```

Les flèches vers `Ressource` et `Creneau` représentent l’accès aux attributs (`horaires` et `statut`) dans le code ; elles ne sont pas des méthodes appelées sur ces objets.

## Corrections par rapport à la proposition générée

| Message proposé | Verdict | Ce que montre le code |
|---|---|---|
| `Interface → ServiceReservation: creerDemande()` | Classe et message absents | Aucun écran ni service de réservation n’est défini. |
| `ServiceReservation → DepotReservation: enregistrer()` | Inventé | Aucune réservation ni persistance de réservation n’est présente. |
| Vérifier les conflits puis confirmer/refuser une réservation | Besoin non implémenté | US-03 décrit le contrôle des conflits, mais la revue du sprint ne trouve pas ce flux dans le dépôt. |
| `DisponibiliteService.consulter_disponibilite(...)` | Confirmé | Cette méthode vérifie l’identifiant, traite la date sans données et classe les créneaux qui chevauchent la plage. |
| Retourner les créneaux et un statut global | Confirmé | La méthode renvoie un dictionnaire avec les créneaux disponibles/indisponibles et le `statut_global` (ou le cas « Aucune donnée disponible »). |

## Lien avec le diagramme d’activité

Le diagramme d’activité généré et corrigé décrit une intention métier allant jusqu’à la réservation et à la confirmation. La séquence vérifiée ne peut justifier que la consultation. La sélection, la création de réservation, le contrôle effectif des conflits, la confirmation et la notification restent des étapes prévues mais non démontrées dans le dépôt.

## Preuves

- [`DisponibiliteService.consulter_disponibilite`](../../backend/availability_service.py)
- [`Ressource.horaires` et `Creneau.statut`](../../backend/availability_service.py)
- [Tests de consultation de disponibilité](../../tests/test_availability_service.py)
- [Revue du sprint 1](../revue-sprint-1-resourcehub.md) : US-02 et US-03 non évaluées faute de flux de réservation démontré.
- [Version générée](./exercice-3-sequence-reservation-generee.md)
