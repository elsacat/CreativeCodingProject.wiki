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

## Commentaires

Il y aurait beaucoup plus d'analyses et d'interprétations possibles pour ce graphique que je ne saurais imaginer. Voici quelque commentaires et questions que je me pose.
On remarque que pour certaines innovations telle que Blockchain (database) (en rouge sur le graphique), la courbe de Gartner, qui situe cette innovation au tout début du "Peak of Inflated Expectations", semble cohérent avec la courbe de wikipedia. On remarque en effet un grand pic de révisions ces deux dernières années (1063 révisions pour l'année 2016). C'est donc que cette innovation semble intéresser beaucoup de contributeurs et est un sujet dans l'ère du temps. Si la courbe descend brutalement ensuite, c'est juste que nous sommes au tout début de l'année 2017 et qu'il n'a pas pu encore y avoir beaucoup de modifications.
Cependant, on remarque aussi des différences entre la courbe de Gartner et celle de Wikipedia. Par exemple, gartner situe "Human augmentation" dans l'innovation trigger, or d'après wikipedia, le pic de modification se trouvait en 2007 (avec révisions) contre 52 pour l'année 2016. La legère augmentation des révisions relatives de ces dernières années (2015 : 35, 2016: 52
Selon gartner, carbon nanotube est toujours dans le "Peak of Inflated Expectations", or le nombre de révisions pour sa page correspondante ne cesse de décroitre depuis 2006. Cette innovation serait donc peut-être au beau milieu de la vallée de la désillusion. 
De même, Gartner situe la réalité augmentée comme traversant "Trough of Disillusionment", probablement dû à l’échec des google glass. Or on remarque qu'il y a une augmentation de révisions entre 2015-2016 par rapport à 2014. On peut se demander si cette innovation n'aurait pas commencé l'ascension de the "Slope of Enlightenment".
## Pistes d'améliorations
* Je pourrais trouver un autre moyen de convertir ces données en une courbe se rapprochant de la courbe de Gartner. Pour cela, il faudrait faire des calculs supplémentaires en comparant le nombre de révisions d'une innovation à travers le temps pour savoir dans quelle stade du "hype cycle" se situe cette innovation.
* Je pourrais faire un graphique des révisions cumulées pour avoir une vision d'ensemble des nombres de révisions d'une page.
* Je pourrais ajuster l'échelle de sorte à ce que les pages qui n'ont pas été beaucoup modifiées puissent être visibles sans être "écrasées" par les pages très populaires.
* Je pourrais faire en sorte que lorsqu'on clique sur une ligne, des informations telles que justement son niveau de "hype" s'affiche pour cette innovation et non pour toutes.
* Je pourrais  intégrer d'autres données de Wikipedia comme le nombre de caractère d'une page, le nombre de vues etc.
* Je pourrais trouver un moyen de structurer les légendes de sorte à ce qu'on puisse trouver plus facilement une innovations.
* Il y a un bug que je n'arrive pas à résoudre: quand on désactive l'innovation "Smartdust", les années disparaissent de l'axe des abscisses et sont remplacées par "YYYY"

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




