qu'est ce que je demande à l'API ? 
liste un peu systématique des attributs :
Prop : 
* extlinks = renvois les URLs externe
* links =  Returns all links from the given pages. Pourquoi ne pas compter le nombre de liens dans une pages (hypothèse, plus il y a de liens plus la page est fiable?)
* regarder les catégories ? "Articles qui manquent de références" "article qui est de qualités" "article à améliorer"
* catégorie prop=categories Liste toutes les catégories d'une page auxquelles cette page appartiennent
* prop=mapdata : Request all map data from the page Metallica (does not work)

WHY NOT : 
* prop = revisions 
May be used in several ways:

    * * Get data about a set of pages (last revision), by setting titles or pageids.
    * * Get revisions for one given page, by using titles or pageids with start, end, or limit.
    * * Get data about a set of revisions by setting their IDs with revids.

rvprop : timestamp -> The timestamp of the revision
500 derniers "timestamp" de la page "main"
https://en.wikipedia.org/w/api.php?action=query&prop=revisions&titles=Main%20Page&rvlimit=500&rvprop=timestamp
List : 

Meta : 
