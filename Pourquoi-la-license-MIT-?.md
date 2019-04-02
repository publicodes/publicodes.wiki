Notre ambition ici est dans un 1er temps de de distribuer une librairie JS à intégrer simplement, par exemple avec NPM. 
Donc cet usage : 

```
import syso from 'syso'
MonOrganisation.monCoeurDeMétier['salaire net'] = syso.calc(target = 'salaire net', inputData = {brut: 2300, cadre: true})
```

Notre objectif est de créer ici un commun numérique qui permet de calculer les cotisations sociales, libre d'utilisation, pour éviter sa réimplémentation par une centaines d'acteurs différents ne mettant rien en commun, notamment la modélisation, le schéma de données, et la mise à jour des taux. Idéalement, nous aimerions utiliser une licence qui permette l'utilisation de notre commun notamment dans des solutions commerciales, _mais aussi_ qui encourage la constitution participative de ce commun, donc un reversement des améliorations de code. 

Or, à notre connaissance, il n'y a pas de licence adaptée à cet usage. Ou en tout cas, nous la cherchons toujours. L'AGPL n'est clairement pas adaptée ici.  

D'après nos recherches, la LGPL n'est pas claire (est-ce que `MonOrganisation.monCoeurDeMétier` doit être libéré), et les conseils d'un avocat sont nécessaires. A priori, je dirais que l'usage n'est pas permis.

>There is also a restriction that the LGPL code in your application must be replaceable by the user of your code.


Si MonEntreprise utilise par exemple Webpack, la réponse est même non d'après ces articles : https://medium.com/@vovabilonenko/licenses-of-npm-dependencies-bacaa00c8c65

https://www.nczonline.net/blog/2015/12/why-im-not-using-your-open-source-project

Il semble que MPL (Mozilla Public License) soit mieux adaptée : tu ne dois republier les changements que des fichiers MPL que tu as copié dans ton _bundle_, pas des imports. Mais MPL vient avec sa contrainte : mettre la licence en en tête de tous les fichiers...

La conclusion : ces licences ne sont pas adaptées leur usage n'est pas sans ambiguïtés pour notre cas d'usage, et son donc un frein sérieux à la réutilisation. 

Autres observations : 

- Si licence restrictive il y a, il faut absolument documenter les contraintes sur des cas d'usages adaptés au logiciel en question.
Qu'en est-il de l'usage en API HTTP, de l'import en Python, en JS, des extensions, des réformes, etc. Nos règles peuvent être considérées comme de la donnée fournie en entrée du moteur. Les licences logicielles ont-elles toujours du sens ?

- Les librairies les plus populaires dans le langage le plus populaire, sont pour une majorité écrasante en MIT ou BSD (très permissives) : React, angular, Vue, d3, moment, ... Pourquoi veut-on, quand c'est un commun de l'État, se démarquer par notre licence des communs qui ont réussi à fédérer le développement Web ?

- Étant donné que les entreprises françaises contribuent au budget de l'État, en quoi devrait-on leur imposer de re-contribuer à notre commun ? Question plus politique. 

- Les licences contraignantes (ex. AGPL) imposent le repartage du code source... mais n'imposent pas un repartage constructif du code source sur par exemple github.com/openfisca. Comment résoudre ce problème ?