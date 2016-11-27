Titre : Wikizualeasy
Description écrite de l’idée :
Je voulais en savoir plus et comprendre le fonctionnement de wikidata. 
« Wikidata is a free and open knowledge base that can be read and edited by both humans and machines. »
Je trouve en effet qu’il n’est pas facile de comprendre rapidement comment les données sont structurées et donc de visualiser ces données, surtout de manière dynamiques et interactives.
Cela est donc le but but de mon projet. 
Pour l’instant j’ai choisi de travailler avec la catégorie des impressionnistes français mais cela peut encore changer.


![Category:French Impressionist](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/wikidata.PNG)

- Premières étapes (Documentation, Image, Croquis, Code, etc.)

Dossier du projet : https://github.com/elsacat/CreativeCodingProject
Fichier du projet  : visualisation-peintres.html
Librairies : ajax (jquery), p5.dom.js

Pour l’instant, quand on clique sur le bouton « Lister peintres » le code demande à wikidata les entrées de la catégorie «[ French_Impressionist_painters](https://en.wikipedia.org/wiki/Category:French_Impressionist_painters) »
vision assez rapide 

On m’a beaucoup aidé à effectuer le lien entre l’api de wikidata et javascript de sorte à ce que j’arrive à comprendre un peu mieux la structure de wikidata ainsi que la manière dont les données sont organisées.  

Et maintenant je suis en train de décomposer les  données reçues (les objets) afin d’isoler les informations qui m’intéressent. Ci dessous, ce sont les étapes progressives de la récupération des données. 

Ci-dessus, les informations qui m’intéressent provenant de wikidata.

Etape 0 : 
<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/peintresListe0.PNG" width="50">
![liste0](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/peintresListe0.PNG)
Etape 1 : (ID + nom de l’artiste)
![ID + Nom](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/listePeintre2.PNG)
Etape 2 : ID + informations précise + image s’il y en a une
![](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/listepeintre.PNG)
Etape 3 : visualisation rudimentaire des informations 
Pour l’instant chaque rectangle représente la vie d’un artiste français appartenant au mouvement impressionniste. Sa position x correspond à son année de naissance (entre 1825 jusqu’à 1909)
sa longueur représente sa durée de vie.
![rectange gris](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/creativeCoding.PNG)

Etape 4:visualisation un peu plu élaborée
Maintenant, la largeur du rectangle correspond à la durée de vie. 
![](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/creativeCoding01.PNG)

Je voudrais maintenant que ces rectangles (mais la forme va encore sûrement évoluer) soient dynamiques, et interagissent avec l’utilisateur. (librairie dom)
