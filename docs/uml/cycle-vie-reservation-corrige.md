# Exercice 4 — Cycle de vie d’une réservation (version corrigée)

## Objet retenu

L’objet central est la **réservation**, car c’est elle qui évolue dans le parcours métier. « Libre » est un état de disponibilité du créneau avant création, et non un état de réservation. « Retournée » décrit plutôt un prêt de matériel ; le projet ne documente pas ce processus.

Le diagramme ci-dessous représente le cycle de vie **prévu par les besoins**, corrigé pour ne pas confondre ces objets. Il ne décrit pas une fonctionnalité déjà livrée : le dépôt ne contient pas de classe `Reservation`, de persistance ni de flux de réservation.

## Diagramme corrigé — cycle métier prévu

```mermaid
stateDiagram-v2
    [*] --> Demandee : soumettre une demande
    Demandee --> Confirmee : valider [créneau disponible] / enregistrer
    Demandee --> Refusee : valider [conflit ou créneau indisponible] / refuser
    Confirmee --> Annulee : annuler / libérer le créneau
    Confirmee --> Terminee : fin du créneau réservé
    Refusee --> [*]
    Annulee --> [*]
    Terminee --> [*]
```

Le parcours montre l’évolution de la réservation : **demandée → confirmée/réservée → terminée**, avec des sorties possibles vers **refusée** ou **annulée**. La disponibilité (« libre ») est une garde à vérifier avant confirmation, pas un état de la réservation. « Terminée » est mentionné dans les états à gérer du sprint ; le dépôt n’implémente pas encore cette transition.

## État réellement observable dans le dépôt

Le seul code lié à la disponibilité est [`Creneau`](../../backend/availability_service.py). Son statut est fourni lors de sa création (`DISPONIBLE`, `RESERVE` ou `INDISPONIBLE`), puis lu par le service. Aucune transition de cycle de vie n’est implémentée. Ce sont des **statuts de créneau**, pas des états de réservation.

## Corrections apportées

| Élément | Verdict | Justification ou correction |
|---|---|---|
| « Libre » comme état initial de la réservation | Erreur de modélisation | « Libre » caractérise le créneau/la ressource avant réservation ; la réservation commence à « Demandée ». |
| `Demandée → Confirmée` si le créneau est libre | Prévu, non implémenté | US-02 demande de réserver une ressource libre ; aucun flux correspondant n’est présent dans le dépôt. |
| `Demandée → Refusée` en cas de conflit | Prévu, non implémenté | US-03 exige de bloquer les doubles réservations ; le sprint mentionne le refus ou une alternative. |
| `Confirmée → Annulée` | Prévu, non implémenté | L’annulation est le besoin US-05 ; aucun flux d’annulation n’a été identifié. |
| État `En cours` | Écarté faute de preuve | Le dépôt et les besoins consultés ne définissent pas cette étape du cycle de réservation. |
| `Confirmée → Terminée` | État métier prévu, transition non implémentée | Le sprint cite « terminé » parmi les états à gérer ; aucun état ou traitement de réservation correspondant n’existe dans le code. |
| `Retournée` | Écartée faute de preuve | Le projet ne décrit ni prêt ni retour de matériel. Ne l’ajouter que si le périmètre métier le confirme. |

## Preuves

- [US-02, US-03 et US-05](../user-stories-resourcehub.md) : réservation, prévention des conflits et annulation prévues.
- [Sprint 1](../sprint-1-resourcehub.md) : états « réservé, annulé, terminé » à gérer.
- [Revue du sprint 1](../revue-sprint-1-resourcehub.md) : US-02, US-03 et US-05 non évaluées faute de flux démontré.
- [`Creneau` et `CreneauStatus`](../../backend/availability_service.py) et [tests associés](../../tests/test_availability_service.py) : statuts de créneau créés et consultés, sans transition.
- [Version générée](./cycle-vie-reservation-genere.md)
