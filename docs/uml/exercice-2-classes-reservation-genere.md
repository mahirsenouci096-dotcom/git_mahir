# Exercice 2 — Diagramme de classes autour d’une réservation (version générée)

## Objet retenu

Comme dans l’exemple du diaporama « demander un prêt », on suit ici l’objet métier central : une **réservation** de ressource. Cette proposition initiale transpose le scénario de prêt au projet ResourceHub. Elle est plausible, mais plusieurs classes et opérations sont à vérifier dans le dépôt.

## Diagramme proposé

```mermaid
classDiagram
    class Utilisateur {
        +id : str
        +nom : str
        +demanderReservation()
    }
    class Reservation {
        +id : str
        +date : date
        +heureDebut : int
        +heureFin : int
        +statut : str
        +confirmer()
        +annuler()
    }
    class Ressource {
        +id : str
        +nom : str
        +type : ResourceType
        +capacite : int
    }
    class Creneau {
        +heureDebut : int
        +heureFin : int
        +statut : CreneauStatus
    }
    class ServiceReservation {
        +creerDemande()
        +verifierDisponibilite()
        +enregistrerReservation()
    }
    class DepotReservation {
        +enregistrer(reservation)
        +chercherConflit()
    }

    Utilisateur "1" --> "0..*" Reservation : demande
    Ressource "1" --> "0..*" Reservation : concerne
    Ressource "1" --> "0..*" Creneau : possède
    ServiceReservation ..> DepotReservation : utilise
    ServiceReservation ..> Ressource : vérifie
    ServiceReservation ..> Reservation : crée
```

## Exemple d’objet associé

Notation UML d’une instance hypothétique :

```text
reservation42 : Reservation
---------------------------
date = 2026-10-15
heureDebut = 9
heureFin = 11
statut = "confirmée"
```

Cette instance illustre l’objet étudié ; ses attributs et sa confirmation ne sont pas attestés par une classe de réservation dans le dépôt.

## À vérifier dans la version corrigée

- Le dépôt contient-il `Utilisateur`, `Reservation`, `ServiceReservation` ou `DepotReservation` ?
- La réservation est-elle persistée, et quelles multiplicités sont réellement garanties ?
- Les méthodes de création, confirmation et annulation existent-elles ?

## Sources

- Exemple de classes « Membre — DemandePret — Materiel » et avertissements des diapositives 11–12 du cours.
- [Version corrigée fondée sur le dépôt](./exercice-2-classes-reservation-corrige.md)
