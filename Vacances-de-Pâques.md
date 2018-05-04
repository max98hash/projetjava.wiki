# Adaptation des fonctions de recherche et d'ajout
Les fonctions de recherche et d'ajout de tags / personnes ont été adaptées pour s'effectuer sur le dico et non plus sur l'image en elle même.

# Test de la Sérialisation
Après un test il s'est avéré que la Sérialisation ne marchait pas parce qu'on ne pouvait pas Sérialiser une Image en elle même. On a donc du supprimer l'Image dans la classe Images et créer une fonction recupimg qui renvoie l'Image en fonction du nom. On a regroupé la sérialisation de la liste et du dico car sinon on chargeait 2 fois les données.

