# Synthese Git - Exercice 2

## Conflit initial

```text
<<<<<<< HEAD
Une double reservation est interdite sur la meme ressource au meme moment.
=======
Une ressource est reservee sur un creneau identique deja pris.
>>>>>>> agent/issue-conflit-reservation
```

## Justification humaine

La version finale conserve la regle d'acceptation US-03 : le systeme bloque toute double reservation sur la meme ressource au meme moment.

La formulation finale est retenue car elle exclut explicitement une seule ressource, un seul intervalle temporel et toute seconde reservation. Elle reste compatible avec la reformulation de l'agent sans reprendre sa tournure descriptive, moins explicite sur le blocage.
