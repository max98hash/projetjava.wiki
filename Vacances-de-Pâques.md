# Adaptation des fonctions de recherche et d'ajout
Les fonctions de recherche et d'ajout de tags / personnes ont été adaptées pour s'effectuer sur le dico et non plus sur l'image en elle même.

# Test de la Sérialisation
Après un test il s'est avéré que la Sérialisation ne marchait pas parce qu'on ne pouvait pas Sérialiser une Image en elle même. On a donc du supprimer l'Image dans la classe Images et créer une fonction recupimg qui renvoie l'Image en fonction du nom. On a regroupé la sérialisation de la liste et du dico car sinon on chargeait 2 fois les données.

# Jeu de Test
Ajout de 4 images de Paris mais aucune ne s'appelle paris donc si on tape Paris dans la barre de recherche on aura rien. Par contre si on ajoute un tag "paris" à l'image Ratatouille, une clé paris va se créer dans le dico et si on recherche à nouveau "paris" on aura cette fois l'image "ratatouille". Grâce à la sérialisation les modifications apportées sont sauvegardées.

# Finalisation de l'interface graphique
L'interface graphique est maintenant composée de cases cochables pour la résolution, d'une liste pour la ville et une ville pour la couleur, en plus de la barre de recherche. On peut de plus récupérer la valeur tapée dans la barre de recherche et la valeur des filtres.