> :construction: Attention, pour l'instant seule une librairie de calcul a été extraite du [projet original](https://github.com/betagouv/syso), elle est documentée en partie [ici](https://github.com/betagouv/publicodes/wiki/Librairie-de-calcul). La génération de formulaires et de documentation ne l'est pas encore.

L'idéal décrit [ici](https://github.com/betagouv/publicodes/wiki/Qu'est-ce-que-c'est-%3F) passe aujourd'hui par une étape de compris : un code lisible écrit en français dans le format YAML, qui fait appel à des fonctions que l'on nomme mécanismes écrites en Javascript. 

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

## Une base de données plutôt qu'une arborescence de fichiers

Dans un langage de programmation classique, les variables et fonctions seraient écrites par groupe qu'on aurait réparti dans plusieurs fichiers et dossiers. Ici tout est mis dans un fichier central, c'est en fait davantage une base de données qu'un fichier. Pourquoi ? Car le but à moyen terme c'est de ne plus éditer directement le fichier YAML mais d'éditer chaque page de la documentation directement dans le navigateur, sur le site du projet généré automatiquement par la plateforme. Si l'URL pointe sur une variable "feuille", alors on a dans l'éditeur une variable. Si c'est un espace de nom (qui contient plusieurs variables), alors on voit le panorama de toutes ces variables dans l'éditeur. Une barre de recherche interactive (équivalent au `Ctrl-K` des IDE) permet de sauter d'une variable à l'autre en mode édition.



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

Plus de détail sur le match YAML vs Javascript [ici](https://github.com/betagouv/publicodes/wiki/Syntaxe-YAML-vs-langage-de-script-(Javascript)).

A l'inverse, on peut remarquer que les portions `mon assiette + 100` et `5%` sont en **écriture infixe ou suffixe** : l'opérateur, `+` ou `%`, n'est pas déclaré avant les opérandes. 

Ces expressions sont forcément des valeurs de l'objet YAML, donc en fin d'arbre, alors que les mécanismes sont des attributs.


## Grammaire des expressions

Nous avons construit une grammaire pour définir les expressions comprises par le moteur. Elle utilise la librairie Nearley.js et elle se trouve [ici](https://github.com/betagouv/syso/blob/master/source/engine/grammar.ne).

Pour comprendre cette grammaire un peu barbare ou découvrir simplement ce qu'elle est capable d'interpréter, voilà [une batterie de tests](https://github.com/betagouv/syso/blob/master/test/mécanismes/expressions.yaml) des plus lisibles.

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

[à venir]

## Périodes

## Formule et `applicable si`

## Gérer l'extensionde la base

Etant donné que nos règles de calcul sont écrites en YAML, c'est très facile d'écraser certaines variables pour répondre à des besoins particuliers. Par exemple, pour chacune des centaines de conventions collectives, il est possible de modifier la variable qui contient le taux de prévoyance obligatoire en modifiant simplement une portion du YAML (ou du JSON correspondant). 
