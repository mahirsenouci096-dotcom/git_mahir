# Exercice 4 — Cycle de vie d’une réservation (version générée)

## Objet retenu

L’objet central est la **réservation** d’une ressource. « Libre » décrit la disponibilité du créneau avant la réservation ; ce n’est pas un état de la réservation elle-même. Une fois la réservation terminée, on peut parler d’une ressource « rendue », mais le retour n’est pas documenté dans le projet ResourceHub.

Cette version est une proposition initiale reconstruite à partir des besoins du projet ; elle ne prétend pas être une sortie antérieure conservée de l’agent. Les transitions ci-dessous sont des hypothèses à vérifier, et non des comportements attestés par le code.

## Diagramme proposé

```mermaid
stateDiagram-v2
    [*] --> Demandee : soumettre une demande
    Demandee --> Confirmee : valider [créneau libre] / enregistrer
    Demandee --> Refusee : valider [créneau indisponible ou conflit] / refuser
    Confirmee --> Annulee : annuler / libérer le créneau
    Confirmee --> EnCours : début du créneau
    EnCours --> Terminee : fin du créneau
    Refusee --> [*]
    Annulee --> [*]
    Terminee --> [*]
```

## Hypothèses à contrôler

- La demande, la réservation, le refus en cas de conflit et l’annulation sont des besoins du projet ; aucun flux de réservation n’est cependant implémenté dans le dépôt.
- Le sprint mentionne les états « réservé, annulé, terminé ». Les états « demandée » et « en cours » rendent le parcours plus explicite, mais restent des étapes proposées, pas des statuts codés.
- « Retournée » conviendrait à un prêt ou à une remise physique de matériel. Aucun processus de prêt/retour n’étant défini ici, cet état n’est pas ajouté au diagramme.

## Sources

- [Besoins de réservation, de conflit et d’annulation](../user-stories-resourcehub.md)
- [Objectif et états envisagés au sprint 1](../sprint-1-resourcehub.md)
- [Version corrigée](./cycle-vie-reservation-corrige.md)
