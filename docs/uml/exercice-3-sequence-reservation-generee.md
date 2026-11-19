# Exercice 3 — Demander une réservation (version générée)

## Scénario

Scénario principal inspiré de l’exemple du diaporama « demander un prêt » : un utilisateur demande une ressource disponible. Le diagramme montre d’abord le chemin où le créneau est libre et ajoute un chemin alternatif en cas d’indisponibilité ou de conflit.

Cette séquence est une proposition à auditer. Elle ne signifie pas que le parcours existe dans le dépôt.

## Diagramme proposé

```mermaid
sequenceDiagram
    actor Utilisateur
    participant Interface
    participant Service as ServiceReservation
    participant Depot as DepotReservation

    Utilisateur->>Interface: demander une réservation
    Interface->>Service: creerDemande(ressource, date, plage)
    Service->>Service: verifierDisponibilite()
    alt créneau disponible et sans conflit
        Service->>Depot: enregistrer(reservation)
        Depot-->>Service: réservation enregistrée
        Service-->>Interface: confirmation
        Interface-->>Utilisateur: afficher la confirmation
    else créneau indisponible ou conflit
        Service-->>Interface: refus et motif
        Interface-->>Utilisateur: afficher le refus
    end
```

## Hypothèses à contrôler

- L’interface, le service de réservation et le dépôt de données sont proposés par analogie avec l’exemple « Membre → Interface → ServicePret → Dépôt » des diapositives 14–18.
- La création, la vérification de conflits, l’enregistrement d’une réservation et la confirmation ne sont pas démontrés dans le code actuel.
- Le code permet de consulter des créneaux ; cette consultation seule ne crée ni ne confirme une réservation.

## Sources

- Diapositives 13–18 du cours : participants, ordre des messages, retours et fragment `alt`.
- [Diagramme d’activité ResourceHub](../../DIAGRAMME_ACTIVITE_RESOURCEHUB.md) : le scénario métier souhaité inclut réservation et confirmation, sans preuve que toutes les étapes sont réalisées.
- [Version corrigée, limitée au comportement vérifiable](./exercice-3-sequence-disponibilite-corrige.md)
