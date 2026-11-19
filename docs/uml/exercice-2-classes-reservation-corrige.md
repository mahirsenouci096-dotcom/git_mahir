# Exercice 2 — Diagramme de classes du code actuel (version corrigée)

## Résultat de la vérification

Le dépôt ne définit ni classe `Reservation`, ni utilisateur, ni interface, ni dépôt de réservations. Le seul modèle objet directement lié au parcours de réservation est celui de la **ressource et de ses créneaux** ; `DisponibiliteService` les enregistre en mémoire et permet de consulter leur disponibilité.

Le diagramme ci-dessous ne transforme donc pas les besoins en classes prétendument livrées. Il représente les classes, attributs, opérations et liens observables dans `backend/availability_service.py`.

## Diagramme de classes vérifié

```mermaid
classDiagram
    class DisponibiliteService {
        +ressources : Dict[str, Ressource]
        +ajouter_ressource(ressource)
        +lister_ressources(type_filtre) List[Ressource]
        +consulter_disponibilite(id_ressource, date, heure_debut, heure_fin) Dict
        +filtrer_par_type(type_ressource) List[Ressource]
    }
    class Ressource {
        +id : str
        +nom : str
        +type : ResourceType
        +capacite : int
        +horaires : Dict[date, List[Creneau]]
        +ajouter_creneaux(date, creneaux)
    }
    class Creneau {
        +heure_debut : int
        +heure_fin : int
        +statut : CreneauStatus
    }
    class ResourceType {
        <<enumeration>>
        SALLE
        VEHICULE
        ORDINATEUR
        EQUIPEMENT
    }
    class CreneauStatus {
        <<enumeration>>
        DISPONIBLE
        INDISPONIBLE
        RESERVE
    }

    DisponibiliteService "1" --> "0..*" Ressource : ressources[id]
    Ressource "1" --> "0..*" Creneau : horaires[date]
    Ressource ..> ResourceType : type
    Creneau ..> CreneauStatus : statut
```

Les associations décrivent les conteneurs utilisés par le code (`ressources` et `horaires`) ; elles ne supposent pas de persistance ni un cycle de vie métier supplémentaire.

## Exemple d’objet réellement créé

La démonstration `demo_us01()` crée l’instance suivante et l’enregistre dans le service :

```text
salle_conference : Ressource
----------------------------
id = "SALLE-001"
nom = "Salle de conférence 1"
type = ResourceType.SALLE
capacite = 20
```

Elle lui associe notamment un créneau disponible :

```text
creneau : Creneau
-----------------
heure_debut = 9
heure_fin = 11
statut = CreneauStatus.DISPONIBLE
```

Ces exemples sont les objets `Ressource` et `Creneau` effectivement instanciés par le code, contrairement à `reservation42` dans la version générée.

## Corrections apportées

| Proposition générée | Verdict | Correction |
|---|---|---|
| Classe `Reservation` et ses attributs | Classe inventée pour l’état actuel | Aucune classe de réservation n’existe dans le code ; elle reste un concept du besoin, pas une classe livrée. |
| `Utilisateur` et lien vers plusieurs réservations | Impossible à vérifier | Le dépôt ne contient pas de modèle utilisateur ni de relation utilisateur-réservation. |
| `ServiceReservation` et `DepotReservation` | Opérations/classes inventées | Le service présent est `DisponibiliteService`, qui garde des ressources en mémoire ; aucun dépôt de réservation n’existe. |
| `Ressource` possède des `Creneau` | Confirmé, avec précision | La ressource conserve les créneaux dans `horaires`, une liste par date. Le diagramme montre une association, pas une composition métier. |
| Statuts et types | Confirmés | Les valeurs sont définies par `CreneauStatus` et `ResourceType`. |

## Preuves

- [`Ressource`, `Creneau`, `DisponibiliteService`, `ResourceType` et `CreneauStatus`](../../backend/availability_service.py)
- [`demo_us01()`](../../backend/availability_service.py) : création de `SALLE-001`, ajout des créneaux et enregistrement dans le service.
- [Tests du modèle et du service](../../tests/test_availability_service.py)
- [Version générée](./exercice-2-classes-reservation-genere.md)
