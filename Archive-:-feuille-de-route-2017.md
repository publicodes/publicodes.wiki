Fonctionnalités à venir... 
----------------------

> Lisez au préalable la description de la dernière [note de version](https://github.com/laem/syso/releases/tag/v0.1-cdd-alpha) pour savoir où on en est.

> Sur [cette page](https://github.com/laem/syso/wiki/Pourquoi-ce-projet), nous expliquons les différences d'objectif avec notamment OpenFisca.

### 🗓 **Étoffer la base de règles**.

Aujourd'hui, seules les 4 cotisations/indemnités spécifiques au CDD (et la vingtaine de variables intermédiaires associées) peuplent la base de règles. 

L'objectif est évidemment de l'étendre, et ça tombe bien : la syntaxe des règles a été mise en pratique sur le cas restreint du CDD, mais conçue pour satisfaire le cas beaucoup plus large des cotisations, taxes, réductions et aides du simulateur de coût d'embauche. Elles sont donc présentes à 80% dans le dépôt, mais brouillonnes, inexactes ou en cours de spécification. Reste donc à les reprendre, à les intégrer et à les tester 😁...

> Si ça vous intéresse, l'essentiel des cotisations est [sur ce dépôt](https://github.com/laem/syso/tree/master/r%C3%A8gles/r%C3%A9mun%C3%A9ration-travail/cotisations). 

### 🗓 **Une base documentaire explorable**.

Nos règles sont de la donnée (stockées dans le format YAML, sympa pour les humains et toujours lisible par un programme). Dit autrement, nos règles sont un code déclaratif plutôt qu'impératif, ou encore, une description de ce que l'on veut plutôt que des étapes pour y arriver. 

> Un exemple s'impose (il est simplifié). Au lieu d'écrire : `cotisation maladie: assiette salarié * (13 / 100)`, nous disons : 
```yaml
cotisation maladie:
  multiplication: 
    assiette: assiette salarié
    taux: 13%
    # on ajoutera ici facilement un plafond par exemple
```

Cette syntaxe n'est certes pas vraiment plus lisible pour des exemples si simples, mais l'est au contraire pour des éléments législatifs plus complexes (c'est à dire presque tous) et constitue surtout un garde-fou au code exécutable mais illisible, un exemple courant étant la prolifération des variables intermédiaires incompréhensibles par le développeur suivant.

Le moteur transforme cette description en opérations pour les calculs, et peut ensuite utiliser cette notion d'assiette, de taux, de plafond pour d'autres usages. Cela permettra notamment à l'utilisateur d'explorer d'une façon nouvelle le domaine législatif :  

> je veux toutes les règles spécifiques au régime d'Alsace-Moselle, j'y ajoute la contrainte régime agricole; je demande toutes les indemnités, ou toutes les cotisations dues par le salarié dans la branche santé de la sécurité sociale; je cherche toutes les cotisations qui sont des barèmes (ex. la retraite complémentaire ARCCO).

Sur le Web, la navigation sera possible d'une règle à l'autre, et les mécanismes utilisés pour construire les règles seront documentés. 

### 🗓 **Compléter le jeu de mécanismes**.

On entend souvent dire que l'imagination du législateur est infinie, et produit donc des règles d'une complexité incroyable. A première vue, c'est en effet inquiétant mais en réalité, le nombre de mécanismes utilisés est relativement limité. 

> D'ailleurs, dès qu'un mécanisme nouveau est inventé, il est très courant que ce modèle soit recyclé rapidement après (ex. la prime pour un 1er salarié, très similaire à la prime pour l'embauche en TPE-PME).

On se rend vite compte (c'est finalement la thèse qui assure le réalisme de ce projet) qu'à un domaine législatif est associé un certain nombre de mécanismes relativement simples, qui sont de façon répétitive assemblés avec des mécanismes logiques de base (ex. fonction maximum, `et` et `ou` logiques, [`switch`](https://fr.wikipedia.org/wiki/Switch_(instruction))...) pour calculer des obligations ou des droits. 


La tâche s'apparente non pas à ça (langage de programmation complet): 
![](https://www.tuxboard.com/photos/2014/08/chateau-de-sable-petites-briques.jpg)

Mais plutôt à ceci (jeu de mécanismes limités): 

![](https://s-media-cache-ak0.pinimg.com/736x/97/9f/51/979f51717385d32fdc686506d7474529.jpg)


Pour le besoin du surcoût CDD, nous avons implémenté les mécanismes suivants :


- opérations de base         [*, /, +, -]
- comparaisons numériques    [<, <=, >, >=]
- test d'égalité

- l'une de ces conditions   [liste de conditions]
- toutes ces conditions     [liste de conditions]
- logique numérique         [liste ordonnée de [condition -> élément numérique]]
- multiplication            [assiette * taux]
- le maximum de             [plusieurs éléments numériques]

Pour prendre en compte toutes les cotisations du droit commun sur les salariés , il faudra introduire quelques mécanismes en plus :

- barèmes en taux marginaux
- plafonnement de l'assiette d'une multiplication
- mécanisme de composantes : beaucoup de cotisations sont dues par le salarié et par l'employeur. Plutôt que d'en déclarer deux identiques au taux prêt, nous permettront la spécialisation par composantes.
- mécanisme de complétion d'une règle : si cette règle-là vaut < 60€ dans telles conditions, alors celle-ci va l'amener à 60€.
- test d'inclusion [variable ⊂ liste de valeurs]

Évidemment, les règles des aides aux entreprise requerront d'autres mécanismes encore :

- annulation d'autres obligations [liste de variables cibles]

Et ainsi de suite... Le rôle des développeurs sera alors d'ajouter et d'optimiser les mécanismes... plutôt que de passer des heures sur légifrance.

### 🗓 **Un meilleur système d'entité**.

Le simulateur de coût d'embauche est aujourd'hui limité par la simplification "un salarié - une entreprise - un établissement".

Or, le taux AT/MP est attaché à un établissement; la taxe sur les salaires se calcule en réalité sur une entreprise, car il y a des abattements.

Un bon système d'entités permet aussi de rendre le formulaire plus intuitif (permettant , et réutilisable par exemple pour simuler plusieurs contrats de travail.


### 🗓 **Une flexibilité sur les périodes**.

Le simulateur et les règles sont aujourd'hui limitées à un calcul théorique sur le mois. En particulier, l'_indemnité de fin de contrat_, à verser en fin de contrat, est étalée sur le nombre de mois du contrat.

C'est donc une simplification de la réalité. Mais pourtant, étant donné que la cotisation _majoration CDD_ est assise notamment sur cette indemnité, il peut-être intéressant de provisionner cette régularisation future.

De la même façon, même si la période la plus courante pour parler du salaire est probablement le mois, ce n'est pas le cas pour un certain nombre de professions (dont beaucoup de CDD courts, les services à la personne...) qui préféreraient parler de salaire horaire. Idem pour le temps partiel qui peut être défini par rapport aux 151.66 heures légales de travail par mois.

Des mécanismes de transformations temporelles devront être ajoutés pour pour couvrir ces cas divers tout en gardant les règles lisibles.

### 🗓 **Une barre d'avancement dans le formulaire**.

Dans le domaine des prélèvements sur le salaire, certains éléments entraînent une incertitude importante sur le résultat final (ex. le prix final d'une embauche en CDI) : c'est le cas du salaire évidemment, du taux AT/MP (pouvant atteindre 100% du salaire pour certaines professions!).

Mais une fois ces inconnues satisfaites, chaque autre élément introduit une variation de quelques pourcents : cadre/non-cadre, effectif entreprise, embauche dans une entreprise / association etc.

Nous envisageons de calculer cet intervalle et afficher une barre de précision à l'utilisateur, en € ou en % du salaire. L'usager qui veut une estimation rapide du coût saura quand s'arrêter. Celui qui veut tout le détail ira peut-être jusqu'au bout.


### 🗓 **L'édition collaborative des règles**.

Voir [la page concernée (brouillon)](https://github.com/laem/syso/wiki/%C3%89dition-du-code-source).

