from [couchdb.org](http://couchdb.org)

>     Apache CouchDB™ is a database

>     that uses JSON for documents,

>     JavaScript for MapReduce indexes,

>     and regular HTTP for its API





* [Why using CouchDB?](https://github.com/inventaire/inventaire/issues/41)



### Cheatsheet

`QueryViewRequest` methods :



```js

request.Configure(q => q

    .Stale(bool value)

    .IncludeDocs(bool value)

    .Descending(bool value)

    .Key(string value)

    .Keys(params string[] value)

    .StartKey(string value)

    .StartKeyDocId(string value)

    .EndKey(string value)

    .EndKeyDocId(string value)

    .InclusiveEnd(bool value)

    .Skip(int value)

    .Limit(int value)

    .Reduce(bool value)

    .UpdateSeq(bool value)

    .Group(bool value)

    .GroupLevel(int value));

```

[source](https://github.com/danielwertheim/MyCouch/wiki/documentation)
