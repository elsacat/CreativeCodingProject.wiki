## Récolte des données

A la base, je voulais créer une application qui me montre les innovations technologiques les plus édités, les plus "hype" de wikipedia pour que je puisse avoir une idée des concepts à approfondir en priorité pour mon apprentissage de Media Designer.
<br> <br>
C'est ainsi que j'ai pensé à la courbe de Gartner, créée par l'entreprise américaine Gartner qui apparaît tous le 6 mois dans la revue Wire et qui situe les innovations technologies dans une trajectoire déterminée : Innivation Trigger, Peak of Inflated Expectations, Trough of Disillusionment, Slope of Enlightenment et Plateau of Productivity.
<br><br>
![Gartner Hype Cycle](https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/0-Gartner-hype-cycle.jpg)

J'ai donc repris chaque innovation du graphique et j'ai cherché leur page correspondante dans wikipedia. Souvent, j'ai trouvé la page telle quelle, parfois j'ai dû chercher un équivalent et, rarement je n'ai trouvé aucune page dédiée pour l'innovation en question dans wikipedia. Pour plus de détails concernant mon choix des pages, voir à la fin de cette page, rubrique "Choix des pages".

Pour chacune de ces innovations (27 au total) j'ai récupéré grâce à l'API de wikipedia chacune des révisions de sa page ainsi que la date à laquelle elle a été faite. J'ai ensuite agréger les révisions par année pour obtenir un tableau à trois dimensions.

## Explication de l'interface

Après avoir collecter et structuré les données, j'ai construit à l'aide de la librairie canvasJS un graphique des nombres de révisions de page par année depuis 2001 jusqu'à aujourd'hui, où chaque ligne de couleur correspond à une innovation. 

<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/final_interface.PNG" width="700">

En survolant avec la souris sur un point d'une année, une bulle apparaît et affiche le nombre exacte de révisions des innovations affichée sur le graphique pour l'année en question. <br> <br>
Comme la superposition des nombreuses lignes rend la lecture difficile, il est possible de désactiver des innovations en cliquant sur le petit carré de couleur présent à côté de chaque nom de l'innovation. La légende de l'innovation se tente en gris, la ligne correspondante disparaît du graphique et celui-ci devient alors moins chargé.
<br>
<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/interface_finale.PNG" width="700">

<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/final_3.PNG" width="700">

<img src="https://github.com/elsacat/CreativeCodingProject/blob/master/Pictures/virtual_reality_augmented_reality.PNG" width="700">

## Analyse et commentaires

Chacune des lignes de ce graphique peut être analysée et interprétée. Voici quelque commentaires et questions que je me suis posées. <br><br>
On remarque que pour certaines innovations telle que Blockchain (database) (en rouge sur le graphique), la courbe de Gartner, qui situe cette innovation au tout début du "Peak of Inflated Expectations", semble cohérente avec la courbe de révisions wikipedia. En effet, un grand pic de révisions peut être observé ces deux dernières années (1063 révisions pour l'année 2016). Il semble donc que cette innovation intéresse beaucoup de contributeurs et est un sujet dans l'ère du temps. Si la courbe descend brutalement ensuite, c'est simplement que nous sommes au tout début de l'année 2017 et qu'il n'y a donc pas pu encore avoir beaucoup de modifications. <br><br>
Cependant, on remarque aussi beaucoup de différences et de contradictions entre la courbe de Gartner et celle de Wikipedia. Par exemple, gartner situe "Human augmentation" dans de stade "innovation trigger". Or d'après wikipedia, le pic de modification se trouvait en 2007 avec 357 révisions contre seulement 52 pour l'année 2016. On observe cependant une légère augmentation des révisions relatives de ces dernières années (2015 : 35, 2016: 52). On peut finalement se poser la question si "human augmentation" ne serait pas dans the "Slope of Enlightenment puisque cette innovation, après avoir été très populaire, est tombée aux oubliettes pour finalement redevenir lentement un sujet qui intéresse les contributeurs de wikipedia. <br><br>
De même, Gartner situe la réalité augmentée comme traversant "Trough of Disillusionment", probablement dû à l’échec des Google Glasses. Or on remarque qu'il y a une augmentation de révisions entre 2015-2016 par rapport à 2014. On peut se demander si cette innovation n'aurait pas commencé l'ascension de la "Slope of Enlightenment". <br><br>
Enfin, selon gartner, "Carbon Nanotube" est toujours dans le "Peak of Inflated Expectations", or le nombre de révisions pour sa page correspondante ne cesse de décroitre depuis 2006. Cette innovation serait donc peut-être au beau milieu de la vallée de la désillusion. <br>

En conclusion, à travers ces exemples (mais on pourrait en citer des dizaines), je voulais remettre en question la pertinence de la courbe de gartner. Celle-ci est en effet prise très au sérieux par les entreprises et les investisseurs lorsque qu'ils doivent choisir une technologie dans laquelle investir et développer. Or, j'ai montré que la popularité d'une innovation peut dépendre des données que l'on regarde. En ce sens, ma courbe de wikipedia est autant contestable que la courbe de gartner car elle n'intègre pas la complexité et les multi-dimensions qu'il faudrait pour donner une vision plus réaliste et juste de la tendance des innovations technologiques. Enfin, je questionne aussi le fait de situer des innovations dans des stades, chaque innovation a une trajectoire qui lui est propre et son niveau de popularité dépend du publique qui s'y intéresse. On ne peut réduire une innovation à sa simple position dans une courbe.

## Pistes d'améliorations
* Je pourrais trouver un autre moyen de convertir ces données en une courbe se rapprochant de la courbe de Gartner. Pour cela, il faudrait faire des calculs supplémentaires en comparant le nombre de révisions d'une innovation à travers le temps pour savoir dans quelle stade du "hype cycle" se situe cette innovation. Bien que je conteste cette idée de réduire une innovation à son stade, la comparaison entre les deux courbes serait plus pertinente.
* Je pourrais faire un graphique des révisions cumulées pour avoir une vision d'ensemble des nombres de révisions d'une page.
* Je pourrais ajuster l'échelle de sorte à ce que les pages qui n'ont pas été beaucoup modifiées puissent être visibles sans être "écrasées" par les pages très populaires.
* Je pourrais faire en sorte que lorsqu'on clique sur une ligne, des informations telles que justement son niveau de "hype" s'affiche pour cette innovation et non pour toutes.
* Je pourrais  intégrer d'autres données de Wikipedia comme le nombre de caractère d'une page, le nombre de vues etc.
* Je pourrais trouver un moyen de structurer les légendes de sorte à ce qu'on puisse trouver plus facilement une innovations.
* Il y a un bug que je n'arrive pas à résoudre: quand on désactive l'innovation "Smartdust", les années disparaissent de l'axe des abscisses et sont remplacées par "YYYY"

## Choix des pages

Innovations technologique trucs où je n'ai su trouvé la page correspondante au terme employé par Gartner mais où j'ai pu trouver une équivalence. <br>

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

Innovations technologiques présente dans la courbe de Gartner où je n'ai pas su trouver d'équivalence dans wikipedia:<br>

* 4D printing
* contextBrokering
* Date Broker Paas
* smart workspace
* conversational user interface
* smart data discovery
* Cognitive Expert Advisors




