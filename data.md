Data on books currently comes from 4 sources:

* ![wd](https://www.wikidata.org/static/images/project-logos/wikidatawiki.png)<br> [Wikidata](http://wikidata.org) (licensed [CC0](https://www.wikidata.org/wiki/Wikidata:Database_download/en#License)): provides tonnes of data on _works_ matching Wikidata [notability standards](https://www.wikidata.org/wiki/Wikidata:Notability), and some data on a few _editions_ (see the [distinction between a work and an edition](https://www.wikidata.org/wiki/Wikidata:WikiProject_Books#Bibliographic_properties)).<br>
Ex: [/entity/wd:Q53592](https://inventaire.io/entity/wd:Q53592)

* ![gb](https://inventaire.io/img/200x200/466189404?href=http%3A%2F%2Fwww.hannaharendtcenter.org%2Fwp-content%2Fuploads%2F2014%2F07%2F1.png)<br>[Google Books](https://www.googleapis.com/books/v1/volumes/) (unclear proprietary license): provides data on _editions_ without notability restriction.<br>
Ex: [/entity/isbn:9782021119855](https://inventaire.io/entity/isbn:9782021119855)

Both are [queried by text or ISBN](https://github.com/inventaire/inventaire/blob/master/server/controllers/entities/search_entity.coffee), but while Wikidata returns whatever data it founds with the text provided, Google Books requires a geographic setting, restricting/weighting results accordingly.
Currently, [the country parameter is set to 'US'](https://github.com/inventaire/inventaire/blob/master/server/lib/books.coffee), thus the current US-friendly/Rest-of-the-world-meeh results. It could be solved by passing the user IP to Google, but this would open privacy issues.

* ![ol](https://openlibrary.org/images/logo_OL-lg.png)<br>[Open Library](http://openlibrary.org/) ([unclear non proprietary license](https://openlibrary.org/developers/licensing)): provides data on both _works_ and _editions_ without notoriety restriction. As of Sept. 2015, integration of Open Library data just started: so far it is mostly used to find books editions by ISBN.<br>
Ex: [/entity/isbn:9782070274376](https://inventaire.io/entity/isbn:9782070274376)

* users inputs on inventaire.io itself, that is very much a placeholder for the moment: it's just a couchdb database ("[entities](https://github.com/inventaire/inventaire/blob/master/db/couchdb/design_docs/entities.json)") aside from the other database of the project (users, items, etc.), but it could evolved in something more structured as [discussed with the TransforMap community](https://discourse.transformap.co/t/federated-wikibase/867) and the [Wikidata community](https://www.wikidata.org/wiki/Wikidata:Project_chat#Federated_Wikibase.2FWikidata)

Possible other data source to-be-integrated (help welcome):
- [BNF](http://data.bnf.fr/)
- [WorldCat](http://www.worldcat.org)
- A future Wikidata of Things? :D