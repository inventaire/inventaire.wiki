data on books currently comes from 3 sources:

![wd](http://cdn.filter.to/200x200g/https://www.wikidata.org/static/images/project-logos/wikidatawiki.png)<br> [Wikidata](http://wikidata.org) (licensed [CC0](https://www.wikidata.org/wiki/Wikidata:Database_download/en#License)): provides tones of data on _works_ matching Wikidata notoriety standards, and some data on a few _editions_ (see the [distinction between a work and an edition](https://www.wikidata.org/wiki/Wikidata:WikiProject_Books#Bibliographic_properties)).<br>
Ex: [/entity/wd:Q53592](https://inventaire.io/entity/wd:Q53592)

![gb](http://cdn.filter.to/200x200g/http://www.hannaharendtcenter.org/wp-content/uploads/2014/07/1.png)<br>[Google Books](https://www.googleapis.com/books/v1/volumes/) (unclear proprietary license): provides data on _editions_ without notoriety restriction.<br>
Ex: [/entity/isbn:9782021119855](https://inventaire.io/entity/isbn:9782021119855)

Both are [queried by text or ISBN](https://github.com/inventaire/inventaire/blob/master/server/controllers/entities/search_entity.coffee), but while Wikidata returns whatever data it founds with the text provided, Google Books requires a geographic setting, restricting/weighting results accordingly.
Currently, [the country parameter is set to 'US'](https://github.com/inventaire/inventaire/blob/master/server/lib/books.coffee), thus the current US-friendly/Rest-of-the-world-meeh results. It could be solved by passing the user IP to Google, but this would open privacy issues.

![ol](http://cdn.filter.to/200x200g/https://openlibrary.org/images/logo_OL-lg.png)<br>[Open Library](http://openlibrary.org/) ([unclear non proprietary license](https://openlibrary.org/developers/licensing)): provides data on both _works_ and _editions_ without notoriety restriction. As of Sept. 2015, integration of Open Library data just started: so far it is mostly used to find books editions by ISBN.<br>
Ex: [/entity/isbn:9782070274376](https://inventaire.io/entity/isbn:9782070274376)

Possible other data source to-be-integrated (help welcome):
- [BNF](http://data.bnf.fr/)
- [WorldCat](http://www.worldcat.org)
- A future Wikidata of Things? :D