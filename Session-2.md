# Lien de la vue avec le modèle et le controlleur
Nous avons réussi à lier toutes les parties entre elles dans le Main ce qui nous a permis d'avancer beaucoup plus vite

# Affichage des images
Suite au lien entre les parties nous avons réussi à afficher la liste contenant toutes nos images qui est celle qui s'affiche à l'ouverture de l'application

# Adaptation des fonctions de recherche
Les fonctions de recherche devaient être adaptés, avec l'ajout d'une recherche "ET", et la fonction de recherche générale qui prend comme paramètre le tableau composé de la recherche et des filtres

# Test des fonctions de recherche
Les fonctions de recherche en mode "ET" ou "OU" semblent parfaitement fonctionner dans tous les cas possibles 

# Petites modifications 
* Suppression des filtres "4K" et "Autres"
* Suppression du bouton de modification des macros (il faut faire entrer dans la macro modifiée)
* Ajout de cases pour choisir "ET" ou "OU"

# Modification des macros
## Pour les tags et les personnes, plusieurs cas :
* Macro vide avant modification
* Macro non vide : il faut supprimer dans le dico l'image dans les listes correspondant aux anciens tags/personnes
* Ajout dans le dico de l'image avec ses nouveaux tags / personnes
* Mise à jour de l'image dans la liste de toutes les images

# Problème vis à vis des macros : 
L'image dont on modifie les macros, celle affichée en grand, est définie dans notre controleur comme "image_act" seulement à aucun moment on y assigne une image, il faudrait le faire lors de l'affichage en grand de l'image mais c'est impossible puisqu'on ne peut pas faire this.image_act dans le handler qui affiche notre image.
Il est donc impossible de modifier les macros sans avoir une image sur laquelle appeler la fonction.