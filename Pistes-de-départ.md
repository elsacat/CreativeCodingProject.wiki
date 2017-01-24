Voici mes pistes de départ pour le projet. 
Titre : Wikizualeasy
Mon idée de base était de travailler avec wikidata pour aller à la racine de l’information. 

> Wikidata is a free and open knowledge base that can be read and edited by both humans and machines.
> Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wikisource, and others. 

Je voulais explorer et comprendre le fonctionnement de wikidata car je trouvais en effet qu’il n’était pas facile de comprendre rapidement comment les données sont structurées et donc de visualiser ces données, surtout de manière dynamiques et interactives.
Cela était donc le but but de mon projet. 

Comme point de départ, j’avais choisi de travailler avec la catégorie des impressionnistes français car c'était une catégorie d'objets similaires et comparables. 
![Category:French Impressionist](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/wikidata.PNG)
Ci dessous, j'ai documenté les différentes étapes d'exploration de l'API wikidat
- Premières étapes (Documentation, Image, Croquis, Code, etc.)

Dossier du projet : https://github.com/elsacat/CreativeCodingProject
Fichier du projet  : visualisation-peintres.html
Librairies : ajax (jquery), p5.dom.js

Pour l’instant, quand on clique sur le bouton « Lister peintres » le code demande à wikidata les entrées de la catégorie «[ French_Impressionist_painters](https://en.wikipedia.org/wiki/Category:French_Impressionist_painters) »
vision assez rapide 

On m’a beaucoup aidé à effectuer le lien entre l’api de wikidata et javascript de sorte à ce que j’arrive à comprendre un peu mieux la structure de wikidata ainsi que la manière dont les données sont organisées.  

Ensuite, j'ai décomposé les  données reçues (les objets) afin d’isoler les informations qui m’intéressent. Ci dessous, ce sont les étapes progressives de la récupération des données. 

### Etape 0 : 
<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/peintresListe0.PNG" width="70">

### Etape 1 : ID + nom de l’artiste
<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/listePeintre2.PNG" width="100">

### Etape 2 : ID + informations précise + image s’il y en a une
<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/listepeintre.PNG" width="300">

### Etape 3 : visualisation rudimentaire des informations 
Pour l’instant chaque rectangle représente la vie d’un artiste français appartenant au mouvement impressionniste. Sa position x correspond à son année de naissance (entre 1825 jusqu’à 1909)
sa longueur représente sa durée de vie.
![rectange gris](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/creativeCoding.PNG)

### Etape 4 : visualisation un peu plu élaborée
Maintenant, la largeur du rectangle correspond à la durée de vie. 
![](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/creativeCoding01.PNG)

### Évolution du concept

En travaillant sur les peintres, j'ai commencé à comprendre la manière dont wikidata et wikipedia fonctionnait.
Cependant mon idée a évolué, et j'ai pensé à développer un outil pour m’aider à découvrir/apprendre/explorer les concepts de Human-Computer interaction.
Étant en media design, je m'intéresse aux nouvelles technologies ainsi qu'à leurs impacts sur la société et l'environnement, cependant il me manque des concepts fondamentaux. 
Comme il y en a des centaines de concepts: 

Partie Wikipedia:
<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/media_design.PNG" width="700">


(Partie Wikidata)
<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/wikiMediaInteraction.PNG" width="700">

j'ai pensé à créer une application qui me montre les concepts les plus édités, les plus "hype" pour que je puisse commencer mon apprentissage par les choses les plus pertinentes. Un peu comme une courbe de gartner version IHM ou technologies pour l'éducation. C'est ainsi qu'est née mon idée de "Wikipedia Hype Cycle for Emerging Technologies"

![Gartner Hype Cycle](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/0-Gartner-hype-cycle.jpg)


[Hype Cycle pour education](http://hypecycle.umn.edu/)
![](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/hypeCycleForEducation.PNG)

