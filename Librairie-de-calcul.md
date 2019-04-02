Nous mettons à disposition une librairie de calcul. C'est un export de la base de règle et du moteur sans le code de nos applications Web.

Cela permet par exemple de calculer le coût d'embauche en fonction du salaire brut sur une page Web sans dépendre d'un API ou d'un service externe, avec la fiabilité du simulateur officiel.

:new: Mise à jour : la librairie est publiée sur NPM, et un exemple d'utilisation est disponible ici : https://runkit.com/com/3.

## Utilisation

Pour l'instant, le développement de la librairie se fait sur la branche `lib`. Pour l'utiliser, ajoutez cette balise sur votre page Web : 

```html
<script src="https://rawgit.com/betagouv/syso/lib/dist/engine.js"></script>
```

Vous pouvez aussi cloner le projet, taper `git checkout lib && yarn && yarn compile` puis récupérer `dist/engine.js`

L'objet `Syso` n'a qu'une fonction, `default`, qui prend en paramètres : 
- la liste des objectifs à calculer, ex. 'contrat salarié . salaire . net à payer'
- la situation de calcul, du type : 
```js
{
'contrat salarié': { 
  'salaire': {
    'brut': 2300 
  },
  'statut cadre': 'oui'
  }
}
```

La valeur calculée de l'objectif n sera alors disponible au chemin `targets[n].nodeValue` de l'objet en retour de la fonction `default`.
Pour comprendre quelles sont les variables disponibles, le plus simple est de consulter [la base de règles](https://embauche.beta.gouv.fr/règles) en ligne. 

Toutes les informations n'y sont pas encore aujourd'hui (par exemple, les valeurs par défaut des variables). Tout est cependant disponible et assez facilement lisible dans la source, le gros fichier [base.yaml](https://github.com/betagouv/syso/blob/master/source/règles/base.yaml).

A noter : toutes les variables ont des valeurs par défaut, sauf les salaires. L'exemple précédent fonctionnerait donc sans la donnée d'entrée `statut cadre`, mais pas sans le salaire brut. Si une donnée est manquante, la valeur sera `null`. Le moteur détermine automatiquement les variables manquantes à un calcul. Elles sont listées dans l'attribut `targets` de l'objet renvoyé.


## Exemple 
[Exemple d'utilisation de la librairie pour tracer un graphique du coût d'embauche en fonction du salaire brut](https://codesandbox.io/s/1y12z02287)

![](https://user-images.githubusercontent.com/1177762/44211248-d363bd80-a168-11e8-8af2-3266470a32b7.jpg)

> Essayez par exemple de changer l'entrée `brut de base` pour `net`. Les calculs seront alors plus lents, car une inversion numérique est nécessaires (on connait la formule de calcul du salaire net à partir du brut, mais pas l'inverse !).
