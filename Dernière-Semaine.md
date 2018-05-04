# Structuration des données renvoyées par l'interface graphique
L'interface graphique doit renvoyer un tableau de 2 cases, la première contient la recherche et la deuxième contient une ArrayList de String qui sont nos paramètres, si il n'y en a pas elle est vide.
On a donc du adapter les fonctions liées aux listes et aux cases pour qu'elles modifient le tableau

# Problèmes liés a l'échange de données
Beaucoup de problèmes sont rencontrés vis a vis du modèle Observer / Observable, beaucoup de tests ont été réalisés sans succès ce qui rend impossible l'échange des données. Le modèle ne peut pas récupérer le tableau de recherche, il ne peut donc pas récupérer les images correspondantes et les renvoyer sous forme de liste pour pouvoir les afficher.