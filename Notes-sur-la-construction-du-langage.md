Cette suite de notes permet de comprendre certains choix de conception du langage du projet.  

> **Rappel de l'objectif** : écrire dans un format lisible (pour plus de transparence) et interpétable par un ordinateur (pour construire plein d'applications concrêtes, dont des simulateurs de calcul).  

## Un système de variables 

Notre point de départ, c'est un système de deux variables. Des variables ? Voyons-les comme deux *données* du vaste monde des cotisations et taxes.

La première :

```yaml
# Sur une ligne, ce qui suit un dièse est un commentaire pour aider à comprendre le code.
Variable: motif du CDD
description: Un CDD en France doit spécifier un motif bien précis pour être valide légalement
contrainte:
  une possibilité:
    - motif B
    - motif Z
    - motif H
```

La deuxième :

```yaml
Variable: Cotisation CIF CDD
description: C'est une cotisation spécifique au CDD pour la formation de l'employé.
formule de calcul:
  multiplication:
    assiette: salaire brut
    taux: 0.29%
```

Ces fragments de code sont en YAML, un format facile à interprêter (par un ordinateur) mais qui reste lisible.


### Contrainte ou formule de calcul ?

Pour que le système que l'on a décrit plus haut puisse tourner, il faudra qu'on renseigne des valeurs, notamment celle de la première variable, le `motif du CDD`.  La propriété `contrainte` permet justement de contraindre ma saisie à l'une de 3 possibilités.

On peut voir que la variable `cotisation CIF CDD` n'a pas de `contrainte` mais plutôt  une propriété `formule de calcul` qui nous donne un algorithme de calcul utile quand tu ne connais justement pas la valeur de la variable. 

Pourtant, en y regardant de plus près, la `formule` de cette variable n'est vraiment pas compliquée et facilement lisible : elle nous permettrait potentiellement aussi de _contraindre_ la saisie de la valeur de la variable.

On pourrait contraindre la donnée d'entrée à une valeur compatible avec le mécanisme `multiplication`. On pourrait même pousser jusqu'à vérifier que la valeur est compatible avec le domaine qu'autorise la multiplication (par exemple si on sait que l'assiette est toujours positive).


Et puis de même, le mécanisme `une possibilité` (et une seule) nous donne l'information suivante : si l'utilisateur a déjà saisi l'information `motif Z = oui`, alors motif CDD = motif Z. On retrouve donc une notion d'algorithme de calcul.

La frontière est donc floue entre `contrainte` (qui est finalement l'expression d'un *type*) et `formule de calcul`. On va donc confondre ces deux propriétés en une seule, `formule`, qui englobe ces deux usages. 


----------
## Passer de la base des règles au formulaire

Rappel des variables de notre système, toujours les mêmes :

```yaml
Variable: motif du CDD
formule:
  une possibilité:
    - motif B
    - motif Z
    - motif H
```

```yaml
Variable: cotisation CIF CDD
formule:
  multiplication:
    assiette: salaire brut
    taux: 0.29%
```

Si tu n'as pas à disposition la valeur de cette variable (`cotisation CIF CDD = ??`), le moteur peut donc utiliser la formule pour la calculer. S'il lui manque la valeur des dépendances (ex. pour la 1, motif B = `non`,  mais Z et H = `null` : elle ests inconnue; pour la 2, salaire brut est `null`), il proposera un formulaire pour la récupérer.


### Demander les valeurs manquantes

Ajoutons un mécanisme à la formule 2, et une variable 3. Ce sont nos objectifs de calcul. 

```yaml

- Variable: cotisation CIF CDD
  formule:
    non applicable si: motif H
    multiplication:
      assiette: salaire brut
      taux: 29%

- Variable: majoration chômage CDD
  formule:
    non applicable si: motif Z
    multiplication:
      assiette: salaire brut
      taux: 0.22%
```

Pour les calculer, il nous faut maintenant la valeur de `motif H` et `motif Z`, car elle ne sont pour l'instant pas renseignées, rendant les formules des variables non calculables. On a donc deux variables qui dépendent d'une valeur inconnue nécessaire au calcul. Comme dit précédemment, cela nous permet de proposer un formulaire de saisie à l'utilisateur :

```
Motif H est-il vrai pour vous ?
[Oui] [Non]

Motif Z est-il vrai pour vous ?
[Oui] [Non]
```

C'est une première étape, mais elle n'est pas parfaite : étant donné que `motif H`  (et ainsi pour Z) appartient à une liste de possibilités exclusives dans la variable `Motif CDD`, peut-être qu'il serait préférable de les regrouper et poser cette question :


```
Quel est votre motif ?
[Motif B] [Motif Z] [Motif H]
```

Le moteur doit pour cela vérifier si motif H intervient dans un mécanisme de type `une possibilité` pour construire son formulaire de saisie. On commence à apercevoir l'utilité de ce moteur : il peut demander une seule fois la valeur du `motif H` pour calculer plusieurs variables d'objectif. 


> Tout ça peut paraître élémentaire, mais tous ces comportements doivent un par un être définis et implémentés dans le moteur qui gagnera rapidement en complexité


## Éclatement des variables et espaces de nom

Rapprochons de la réalité. La formule de `motif CDD` devrait en fait être une imbrication de possibilités :

```yaml
motif CDD:
  - motif classique
    - motif remplacement
    - motif accroissement d'activité
    - motif saisonnier
  - motif contrat aidé
  - motif complément formation
  - motif issue d'apprentissage
```

Les formules d'autres variables, par exemple `indemnité fin de contrat` ou `CID CDD` peuvent alors dépendre des éléments de cette liste de possibilités imbriquées :

```yaml
formule:
  non applicable si:
    une de ces conditions:
      - motif saisonnier
      - motif contrat aidé
```
Comment alors écrire la définition de `motif CDD` ?
 
Par exemple en *imbriquant* la définition des variables  # on cite une catégorie de motifs, mais qui est une variable utilisable en soi:

```yaml
Variable: motif CDD
formule:
  une possibilité parmi:
  - Variable: classique
    formule:
      une possibilité parmi:
        - Variable: remplacement
          titre: Contrat de remplacement

        - Variable: usage
          titre: Contrat d'usage
          # formule...
        - Variable: accroissement d'activité
          titre: Motif accroissement temporaire d'activité
  - Variable: contrat aidé
    formule:
      une possibilité parmi:
        - A
        - B
  - Variable: complément formation
    description: le motif complément formation c'est...
  - Variable: issue d'apprentissage
    description: le motif d'issue d'apprentissage c'est ...
```

- L'avantage de cette modélisation, c'est que tout est au même endroit; on évite, pour chaque descente de niveau de l'imbrication, de répéter le _chemin_ de la variable : on factorise de l'information.
- Le problème, c'est que cela nuit vraiment à la lisibilité de la formule `motif` : on perd complètement la vue très synthétique de notre pseudo modèle de départ :

```yaml
Variable: motif
une possibilité parmi:
  - classique
  - contrat aidé
  - complément formation
  - issue apprentissage
```

Et finalement, l'information factorisée n'est pas très conséquente : ce n'est que le chemin.

Une autre modélisation, que l'on a retenu, consiste donc à éclater les variables en utilisant un système d'**espace de nom**:

```yaml
espace: Salariat . CDD . motif
nom: classique
formule:
  une possibilité:
    - remplacement
    - accroissement activité
    - saisonnier
```

```yaml
espace: Salariat . CDD . motif
nom:  issue apprentissage
description: "A l'issue d'un contrat d'apprentissage, un contrat de travail à durée déterminée peut être conclu lorsque l'apprenti etc."
```


On pourrait même définir l'espace de nom commun `Salariat . CDD . motif` en en-tête du fichier où est stocké la variable... mais cela nous rendrait trop dépendant du système de fichiers, et nous posera problème quand l'édition se fera dans directement sur le Web.

Pour beaucoup de variables au nom spécifique, il n'est pas souhaitable d'utiliser des espaces de nom, pour ne pas alourdir le code.

> Détail: 
> 
> Par exemple, on pourrait définir la variable CDD comme `activité . contrat salarié . CDD`. Mais CDD est un terme non ambigu dans le contexte français.

> À l'inverse, `motif` ou `effectif` sont trop spécifiques pour être laissés dans l'espace de nom global. Quand une variable contiendra `motif` dans son sous-espace de nom, c'est celle-ci qui sera utilisée plutôt que celle d'un autre espace, si elle existe.

> Pas de panique, une variable globale pourra quand même être rattachée à quelque chose ! Même si elle n'est pas définie dans un espace de noms, `CDD` sera quand même utilisée dans `contrat salarié` commune une des valeurs de `type de contrat` (ou mieux à l'avenir !). Le moteur se chargera de retrouver son attache.


Quand on créée par exemple la variable `CDD: motif`, donc la variable motif dans l'espace de nom CDD, et qu'on continue avec une variable `CDD . motif . classique` on créée aussi un espace de nom associé à cette variable, qui va héberger des variables qui y sont liées.

## Typer les variables

> On atteint dans cette note un des bouts actuels de la réfléxion...

Pour l'instant, on avait considéré seulement des versions simplifiées des variables :

```yaml
Variable: CIF CDD
formule:
  multiplication:
    assiette: salaire brut
    taux: 29%
```

Or il y a pas mal de variables du système qui se ressembleront, et donc partageront des propriétés en commun.  

Par exemples les cotisations, qui sont des obligations de verser une fraction du salaire à des organismes de protection sociale.

```yaml
  espace: activité . contrat salarié
  nom: AGIRC
  description: AGIRC
  références: article B-vingt-douze
  dû par: salarié
  branche: retraite
  applicable si: Contrat . statut cadre
  formule:
    multiplication:
      assiette: ...
      taux: ...
  # c'est un peu le bordel..
```

On peut remarquer que certaines des propriétés de cet objet sont relativement génériques, alors que d'autres dépendent directement du fait que notre objet est une cotisation. On pourrait la réécrire ainsi :

```yaml
  activité . contrat salarié : AGIRC
  meta:
    description: AGIRC
    références: article B-vingt-douze
  cotisation:
    dû par: salarié
    branche: retraite
  valeur:
    applicable si: Contrat . statut cadre
    multiplication:
      assiette: ...
      taux: ...
```

Finalement ici, on _renseigne_ les données d'une entité de type `Cotisation`. Il faut noter que c'est similaire au moment où l'on a fourni une situation au système, en renseignant les données d'un `Salarié` (âge, expérience...) et de son `Contrat` (appelé pour l'instant `Salariat`, qui a un salaire, ...) qui le lie à son `Entreprise` (effectif, ...).

Il faudra donc peut-être définir le _schéma_ de notre entité `Cotisation`. Pourquoi ne pas réutiliser ce que l'on a fait jusqu'à présent par exemple en définissant le schéma de `CDD . mofif` ?

```yaml
entité: cotisation

# Ici on ajoute des propriétés à l'espace de nom `cotisation`.
# Comme si on créait et peuplait un _record_ en Haskell/Ocaml, ou encore d'un type produit en maths.
- cotisation: dû par
  formule:
    une possibilité:
      - salarié
      - entreprise
    # Ici, ce serait l'équivalent des _variant types_ des ADTs d'Haskell/Ocaml, ou d'une type somme en maths.

- cotisation . dû par: salarié
  meta:
    description: Les salariés ont l'obligation de verser des cotisations, mais c'est normalement l'employeur qui s'en charge.

# ...

- cotisation : branche
  valeur:
    une possibilité:
      - maladie
      - retraite
      - ...

```

Il est très intéressant de noter qu'ici on définit le `schéma cotisation` pour pouvoir en faire des instance avec des données respectant ce schéma (cotisation.branche=maladie, etc.)... tout comme nous avons précédemment défini le `schéma contrat salarié` pour pouvoir par la suite en faire une instance avec des données (contrat salarié . type de contrat = CDD).

<!-- TODO est-ce clair ? -->

De la même façon que le schéma cotisation, on définirait le schéma de `meta`, qui ferait lui souvent appel à des types plus élémentaires, des _strings_ (chaines de caractères).

Pour être parfait, le modèle définirait aussi le schéma de `valeur`.


```yaml

- valeur : applicable si
  type: # mécanisme ou variable de type booléen


- valeur : formule
  type:
    une possibilité: # mécanismes de type numérique
      - multiplication
      - barème
      - ...

```

A ce stade, on atteinte des sacrés limites (exemple définir les propriétés requises d'une multiplication et les optionnelles). On aurait finalement besoin d'un langage de programmation complet (par exemple introduisant un certain polymorphisme : une cotisation et une indemnité partagent des propriété !), ce qui est un but non souhaitable pour le moment. `meta` et `valeur` peuvent dans un premier temps rester dynamiques (sans type bien défini) et typées par leur implémentation en Javascript dans le moteur, mais bien documentées.




