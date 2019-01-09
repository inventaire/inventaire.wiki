#### Attempt to describe Inventaire data model

This document aim to ease collaboration with friends willing to enrich Inventaire CC0 data.

[Inventaire](http://inventaire.io) display information about [work, edition and author](https://inventaire.github.io/entities-map/) called entities ([example of an entity](https://inventaire.io/api/entities?action=by-uris&uris=inv:7551c133d718b110e7ceb94b2cde0086)). Entities are interoperable data that are primarly stored on [Wikidata](http://wikidata.org/) and Inventaire ([check Inventaire data dumps](http://dumps.inventaire.io/)) and stored as triples according to the [Semantic Web specification](https://www.w3.org/2001/sw/).

The [Inventaire client interface](https://github.com/inventaire/inventaire-client/) can read and interprete triples from Wikidata and Inventaire stores. In order to not be able to read every triples of Wikidata, Inventaire client reads only a limited set of **[whitelist properties](https://github.com/inventaire/inventaire/blob/master/server/lib/wikidata/whitelisted_properties.coffee)** that mimic [Wikidata](https://www.wikidata.org/wiki/Wikidata:List_of_properties) properties.

The [Inventaire server](https://github.com/inventaire/inventaire) can read and write data only after typing every entity according to Inventaire own **[type model](https://github.com/inventaire/inventaire/blob/master/server/controllers/entities/lib/properties/properties_per_type.coffee)** which map types to properties.

Enriching those database are challenging since whitelisting properties can become an ever ending update of what to store. Example with a [new item wikidata](https://www.wikidata.org/wiki/Q59587410) that could be integrated to inventaire Datamodel to be displayed as such. 

Globally one can find the distribution of claims per properties thanks to [this sparql query](https://query.inventaire.io/#%23Count%20the%20number%20of%20claims%20per%20property%0ASELECT%20%3Fproperty%20%28COUNT%28%3Fitem%29%20AS%20%3Fcount%29%20WHERE%20%7B%0A%20%20%3Fitem%20%3Fproperty%20%3Fvalue%20.%0A%7D%0AGROUP%20BY%20%3Fproperty%0AORDER%20BY%20DESC%28%3Fcount%29)

Those two lists of properties  ([client whitelist](https://github.com/inventaire/inventaire/blob/master/server/lib/wikidata/whitelisted_properties.coffee) and [server type model](https://github.com/inventaire/inventaire/blob/master/server/controllers/entities/lib/properties/properties_per_type.coffee)) represent what inventaire can read and write. Anyone willing to enrich Inventaire CC0 data can [contact Inventaire team](hello@inventaire.io) with dumps that match those properties !