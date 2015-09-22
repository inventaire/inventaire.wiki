data on books currently comes from 3 sources:
* [Wikidata](http://wikidata.org) (licensed [CC0](https://www.wikidata.org/wiki/Wikidata:Database_download/en#License)): provides tones of data on _works_ matching Wikidata notoriety standards, and some data on a few _editions_ (see the [distinction between a work and an edition](https://www.wikidata.org/wiki/Wikidata:WikiProject_Books#Bibliographic_properties))
Ex: [https://inventaire.io/entity/wd:Q53592/De_la_Terre_%C3%A0_la_Lune](https://inventaire.io/entity/wd:Q53592/De_la_Terre_%C3%A0_la_Lune)
* [Google Books](https://www.googleapis.com/books/v1/volumes/) (unclear proprietary license): provides data on _editions_ without notoriety restriction
Ex: [https://inventaire.io/entity/isbn:9782021119855/La_Soci%C3%A9t%C3%A9_des_affects](https://inventaire.io/entity/isbn:9782021119855/La_Soci%C3%A9t%C3%A9_des_affects)
* [Open Library](http://openlibrary.org/) ([unclear non proprietary license](https://openlibrary.org/developers/licensing)): provides data on both _works_ and _editions_. As of Sept. 2015, integration of Open Library data just started: so far it is mostly used to find books editions by ISBN.
Ex: [https://inventaire.io/entity/isbn:978-2-07-027437-6](https://inventaire.io/entity/isbn:978-2-07-027437-6)

Both are [queried by text or ISBN](https://github.com/inventaire/inventaire/blob/master/server/controllers/entities/search_entity.coffee), but while Wikidata returns whatever data it founds with the text provided, Google Books requires a geographic setting, restricting/weighting results accordingly.
Currently, [the country parameter is set to 'US'](https://github.com/inventaire/inventaire/blob/master/server/lib/books.coffee), thus the current US-friendly/Rest-of-the-world-meeh results. It could be solved by passing the user IP to Google, but this would open privacy issues.

Possible other data source to-be-integrated (help welcome):
- [BNF](http://data.bnf.fr/)
- [WorldCat](http://www.worldcat.org)
- A future Wikidata of Things? :D