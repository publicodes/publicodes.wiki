*`publicode` : algorithme de calcul destiné à être publié.*

Le framework du même nom permet alors de :
 
- poser les bonnes questions à l'utilisateur sur une page Web dans le but de faire le calcul, qui peut être numérique ou logique (arbre de décision) : simuler un salaire, une taxe, le bon tarif d'un abonnement d'électricité, etc.
- publier les détails du calcul sur un site Web, pour le rendre accessible à tous.
- faire du thé : blanc, vert, parfumé au jasmin etc.

Aujourd'hui, beaucoup de modèles de calcul importants se cachent : 
- dans des feuilles excel de type `calculateur_2.6.xlsx` non documentées que l'on s'envoie par mail entre collaborateurs. 
- ou dans du code python, javascript, php sur un serveur, lisible et modifiable seulement par un développeur qui s'investit plusieurs jours. 

En général, ce code caché s'accompagne alors d'une documentation texte complètement séparée, incomplète et imprécise. Ici nous partons du principes que le code doit lui-même représenter la documentation du calcul, lisible donc par tous dans le contexte personnalisé de sa situation (les données du modèle qu'il a lui-même saisi).

Le framework est particulièrement adapté aux administrations, qui produisent beaucoup de lois, et donc beaucoup de calculs, tout en ayant l'obligation légale de les ouvrir et de les expliquer.

Ce framework propulse déjà 2 sites en production, [mon-entreprise.fr](https://github.com/betagouv/syso) and [futureco](https://github.com/laem/futureco). 


Prochain chapitre : [En pratique](
# En pratique

Cet idéal passe aujourd'hui par une étap de compris : un code lisible écrit en français dans le format YAML, qui fait appel à des fonctions que l'on nomme mécanismes écrites en Javascript. 

Par exemple, pour un modèle de calcul fiscal, le code YAML ressemble à ça : 

```
- nom: revenu brut
  format: €

- nom: taux
  formule: 
    variations: 
      - si: région = 'mordor'
        alors: 6%
      - si: région = 'rohan'
        alors: 3%

- nom: Taxe sur la fortune
  formule:
    barème:
      assiette: revenu brut
      tranches:
        - en-dessous de: 1000
          taux: taux
        - de: 1000
          à: 3000
          taux: taux * 1.5
        - au-dessus de: 3000
          taux: taux * 2
          
```
 
 On peut déjà noter plusieurs choses : 
 
 ## Variables
 
 On déclare une variable en ajoutant une entrée dans la liste. 
 
 
 ```
 - nom: un nom explicite
 ```
 
Contrairement à un langage de programmation classique, les variables peuvent contenir des espaces : entre nous, on ne dit pas "Quel est ton *revenuNet*" mais plutôt "Quel est ton *revenu net*". Rappelez-vous : le but est de publier ce code.

## Espaces de noms

Quand le modèle se complexifie, on se retrouve vite avec deux variables ayant le même nom, par exemple deux assiettes différentes. On les rattache alors à d'autres variables, qui peuvent avoir un contenu ou être vides, servant alors simplement d'espace de nom. Dans l'espace de nom, les variables sont séparées d'un point entouré d'espaces : ` . `.

```
- espace: auto entrepreneur . impôt sur le revenu
  nom: taux

- espace: auto entrepreneur . cotisations sociales
  nom: taux
```

 ## Attributs, mécanismes ou expressions ?
 
 Dans la syntaxe, l'essentiel est écrit en **écriture préfixe**, comme quand on écrit un objet JSON : 
 
 ```
 nom: un nom explicite 
 ```
 
 Si `nom` n'est qu'un attribut de type texte, `formule` indique que ce qui suit sera une fonction destinée à être interprétée.
 
 Par exemple,
 
 ```
 formule: 
   barème:
     assiette: mon assiette + 100
     tranches: 
       - en-dessous de: 1
         taux: 5%
       - au-dessus de: 1
         taux: 10%
 ```
 
 sera l'équivalent de ce code Javascript suivant : 
 
 ```
 scale(
   myTaxBase + 100,
   [{under: 1, rate: 0.05}, {above: 1, rate: 0.1}]
 )
 ```
 
 L'opérateur `barème` (le nom de la fonction) précède les opérandes `assiette` et `tranches`.
 
 > le strict équivalent serait de passer à la fonction barème non pas 2 arguments, mais un seul argument de type objet, ce qui est possible dans d'autres langages où les arguments d'une fonction peuvent être nommés.


A l'inverse, on peut remarquer que les portions `mon assiette + 100` et `5%` sont en **écriture infixe ou suffixe** : l'opérateur, `+` ou `%`, n'est pas déclaré avant les opérandes. 

Ces expressions sont forcément des valeurs de l'objet YAML, donc en fin d'arbre, alors que les mécanismes sont des attributs.


## Grammaire des expressions

Nous avons construit une grammaire pour définir les expressions comprises par le moteur. Elle utilise la librairie Nearley.js et elle se trouve [ici](https://github.com/betagouv/syso/blob/master/source/engine/grammar.ne). Nous sommes en train de lister des exemples d'usages : [travail en cours](https://github.com/betagouv/syso/blob/master/source/engine/expressions-tests.yaml).

Elle est destinée à s'étendre, par exemple en permettant des opérations arithmétiques plus complexes avec des parenthèses, ou encore en laissant l'utilisateur écrire des nombres lisibles : 450 000 au lieu de 450000.

## Mécanismes

Les mécanismes sont des fonctions de calcul implémentées en Javascript. Nous proposons une bibliothèque de mécanisme pour l'instant assez limitée, mais comprenant les grands mécanismes de base de la fiscalité. Ils sont listés [ici](https://github.com/betagouv/syso/blob/master/source/engine/known-mecanisms.yaml).

Supposons que j'implémente un nouveau modèle fiscal, et je me rend compte que les législateurs ont innové avec un nouveau dispositif indisponible ici. Impossible de le code à la volée pour ce cas d'usage ! Je dois implémenter un nouveau mécanisme en codant un bout de Javascript, le décrire, puis ajouter une battterie de tests. 

Ces tests, listés [ici](https://github.com/betagouv/syso/tree/master/test/mécanismes), permettent d'assurer : 
- que le calcul est bon pour l'ensemble des cas prévus par son auteur
- que les autres développeurs comprennent son principe et son périmètre
- [prochainement] que la fonction de calcul soit expliquée en ligne à tout le monde à travers des exemples (car c'est compliqué de faire comprendre du JS)

L'implémentation du mécanisme requiert plusieurs étapes : 

- interpréter ses arguments YAML, par exemple `tranches` et `assiette` dans notre exemple.
- fournir une fonction d'évaluation qui va faire les calculs
- collecter les variables manquantes
- fournir une explication visuelle


En ce qui concerne l'implémentation de ces mécanismes, c'est là où le bat blesse pour l'instant : fichiers JS trop gros contenant beaucoup de mécanismes, 3 méthodes d'implémentation non documentées...


## Variables manquantes

[à venir]

## Explication des mécanismes 


[à venir])
