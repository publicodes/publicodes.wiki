*`publicode` : algorithme de calcul destiné à être publié.*

Le framework du même nom permet alors de :
 
- poser les bonnes questions à l'utilisateur sur une page Web dans le but de faire le calcul, qui peut être numérique ou logique (arbre de décision) : simuler un salaire, une taxe, le bon tarif d'un abonnement d'électricité, etc.
- publier le calcul sur un site Web, pour le rendre accessible à tous.
- faire du thé : blanc, vert, parfumé au jasmin etc.

Aujourd'hui, beaucoup de modèles de calcul importants se cachent : 
- dans des feuilles excel de type `calculateur_2.6.xlsx` non documentées que l'on s'envoie par mail entre collaborateurs. 
- ou dans du code python, javascript, php sur un serveur, lisible et modifiable seulement par un développeur qui s'investit plusieurs jours. 
- dans des outils en lignes payants comme Typeform avec ses modules "logic jump" et "calc"

En général, ce code caché s'accompagne alors d'une documentation texte complètement séparée, incomplète et imprécise. Ici nous partons du principes que le code doit lui-même générer la documentation du calcul, lisible donc par tous dans le contexte personnalisé de sa situation (les données du modèle qu'il a lui-même saisi).

De la même façon, la logique derrière les questions à poser à l'utilisateur (si moins de 18 ans, alors demander le nom des parents) n'est pas une duplication du code métier traditionnellement caché côté serveur.
  
Le framework est particulièrement adapté aux administrations, qui produisent beaucoup de lois, et donc beaucoup de calculs, tout en ayant l'obligation légale de les ouvrir et de les expliquer.

Ce framework a déjà propulsé 2 sites en production, [mon-entreprise.fr](https://github.com/betagouv/syso) and [futureco](https://github.com/laem/futur.eco). 


Chapitre suivant : [En pratique](https://github.com/betagouv/publicodes/wiki/En-pratique)