data on books currently comes from 2 sources:
* [Wikidata](http://wikidata.org) (licensed [CC0](https://www.wikidata.org/wiki/Wikidata:Database_download/en#License)): provides tones of data on _works_ matching Wikidata notoriety standards, and some data on a few _editions_ (see the [distinction between a work and an edition](https://www.wikidata.org/wiki/Wikidata:WikiProject_Books#Bibliographic_properties))
* [Google Books](https://www.googleapis.com/books/v1/volumes/) (unclear proprietary license): provides data on _editions_ without notoriety restriction

Both are [queried by text or ISBN](https://github.com/inventaire/inventaire/blob/master/server/controllers/entities/search_entity.coffee), but while Wikidata returns whatever data it founds with the text provided, Google Books requires a geographic setting, restricting/weighting results accordingly.
Currently, [the country parameter is set to 'US'](https://github.com/inventaire/inventaire/blob/master/server/lib/books.coffee), thus the current US-friendly/Rest-of-the-world-meeh results. It could be solved by passing the user IP to Google, but this would open privacy issues.

Possible other data source to-be-integrated (help welcome):
- [openlibrary.org](http://openlibrary.org/)
- [BNF](http://data.bnf.fr/)
- [WorldCat](http://www.worldcat.org)
- A future Wikidata of Things? :D