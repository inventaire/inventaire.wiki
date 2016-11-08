## In Wikidata
### Book series ([Q277759](https://www.wikidata.org/wiki/Q277759)) marked as simple books ([Q571](https://www.wikidata.org/wiki/Q571))
* [Query to list probable cases](https://query.wikidata.org/#SELECT%20%3Fpart%20%3FpartLabel%20%3Fserie%20%3FserieLabel%20WHERE%20%7B%0A%20%20%7B%20%3Fpart%20wdt%3AP179%20%3Fserie%20.%20%7D%0A%20%20UNION%0A%20%20%7B%20%3Fpart%20wdt%3AP361%20%3Fserie%20.%20%7D%0A%20%20%3Fpart%20wdt%3AP31%20wd%3AQ571%20.%0A%20%20%3Fserie%20wdt%3AP31%20wd%3AQ571%20.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%0A%20%20%20%20bd%3AserviceParam%20wikibase%3Alanguage%20%22fr%2Cen%22%20.%0A%20%20%7D%0A%7D%0A%0ALIMIT%20100)
* open pages of entities that are obviously book series
* delete the statement [instance of](https://www.wikidata.org/wiki/Property:P31) - [books](https://www.wikidata.org/wiki/Q571))
* add a statement [instance of](https://www.wikidata.org/wiki/Property:P31) - [book serie](https://www.wikidata.org/wiki/Q277759))