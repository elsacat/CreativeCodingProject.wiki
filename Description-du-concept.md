## Récolte des données

A la base, je voulais créer une application qui me montre les innovations technologiques les plus édités, les plus "hype" de wikipedia pour que je puisse avoir une idée des concepts à approfondir pour mon apprentissage de Media Designer. C'est ainsi que j'ai pensé à la courbe de Gartner, crée par une entreprise américaine Gartner qui apparaît tous le 6 mois dans la revue Wire et qui situe les innovations technologies dans une trajectoire déterminée (Innivation Trigger/Peak of Inflated Expectations/ Trough of Disillusionment/ Slope of Enlightenment/ Plateau of Productivity).

![Gartner Hype Cycle](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/0-Gartner-hype-cycle.jpg)

J'ai donc repris chacune des innovations du graphique et j'ai cherché leur page correspondante dans le wikipedia. Souvent, j'ai trouvé une page telle quelle, parfois j'ai dû choisir un équivalent et rarement, je n'ai même pas trouvé de page dédiée pour l'innovation dans wikipedia. Pour plus de détails concernant mon choix des pages, voir à la fin de cette page, rubrique "Choix des pages".

Pour chacune de ces innovations (27 au total) j'ai récupéré grâce à l'API de wikipedia chacune des révisions de sa page ainsi que la date à laquelle elle a été faite. J'ai ensuite agréger les révisions par année pour obtenir un tableau à trois dimensions.

## Explication de l'interface

Après avoir collecter et structuré les données, j'ai construit à l'aide de la librairie canvasJS un graphique des nombres de révisions de page par année depuis 2001 jusqu'à aujourd'hui, où chaque ligne de couleur correspond à une innovation. 

<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/final_interface.PNG" width="700">

En survolant avec la souris sur un point d'une année, une bulle apparaît et affiche le nombre exacte de révisions des innovations affichée sur le graphique pour l'année en question.
Comme la superposition des nombreuses lignes rend la lecture difficile, il est possible de désactiver des innovations en cliquant sur le petit carré de couleur présent à côté de chaque nom de l'innovation. Le graphique devient alors moins chargé.

<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/interface_finale.PNG" width="700">

<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/final_3.PNG" width="700">

<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/virtual_reality_augmented_reality.PNG" width="700">


## Choix des pages

Innovations technologique trucs où je n'ai su trouvé la page correspondante au terme employé par Gartner mais où j'ai pu trouver une équivalence. 

* Corporate_taxonomy for Enterprise Taxonom and Ontology Management 
* Natural_language_user_interface and Question_answering for Natural_language_question answering
* Carbon_nanotube for nanotube electronics
* Vehicular_automation and Autonomous_car for Autonomous vehicles
* Software-defined_protection for Software defined Security
* Home_automation for connected Home
* Gesture_recognition for Gesture control devices
* Internet_of_things for IoT Platform
* Unmanned_aerial_vehicle for drone
* Intelligent_personal_assistant for virtual Prsonal Assistants
* Quantified_Self for Personal Analytics
* Human_enhancement for human augmentation
* Neuromorphic_engineering for Neuromorphic hardware
* Artificial_general_intelligence pour general purpose machine intelligence

Innovations technologiques présente dans la courbe de Gartner où je n'ai pas su trouver d'équivalence dans wikipedia:
* 4D printing
* contextBrokering
* Date Broker Paas
* smart workspace
* conversational user interface
* smart data discovery
* Cognitive Expert Advisors




