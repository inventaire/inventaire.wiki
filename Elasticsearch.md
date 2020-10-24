# Elastic Delices



## Logs

Log directory is located at `/var/log/elasticsearch`

It contains logfiles, ie. : `elasticsearch.log`

archived per day, by the logging config file `/etc/elasticsearch/logging.yml`



To record an index logs, use the slow log feature (slow to record only long lasting query) define settings



to record search queries : 



```

curl -XPUT 'localhost:9200/$INDEX/_settings' -H 'Content-Type: application/json' -d '{

 "index.search.slowlog.threshold.query.warn": "0ms",

 "index.search.slowlog.threshold.query.info": "0ms",

 "index.search.slowlog.threshold.query.debug": "0ms",

 "index.search.slowlog.threshold.query.trace": "0ms",



 "index.search.slowlog.threshold.fetch.warn": "0ms",

 "index.search.slowlog.threshold.fetch.info": "0ms",

 "index.search.slowlog.threshold.fetch.debug": "0ms",

 "index.search.slowlog.threshold.fetch.trace": "0ms"

 }'

```

replace `$INDEX` by elastic indices (`/_cat/indices`) 



to record indexing : 



```

curl -XPUT 'localhost:9200/entities-tests/_settings' -H 'Content-Type: application/json' -d '{

"index.indexing.slowlog.threshold.index.warn": "0ms",

"index.indexing.slowlog.threshold.index.info": "0ms",

"index.indexing.slowlog.threshold.index.debug": "0ms",

"index.indexing.slowlog.threshold.index.trace": "0ms",

"index.indexing.slowlog.level": "trace",

"index.indexing.slowlog.source": "1000"

}'

```



restart elastic `sudo service elasticsearch restart`



you now have 2 beautiful files called `elasticsearch_index_indexing_slowlog.log` and `elasticsearch_index_search_slowlog.log`



source: [Index Slow Log](https://www.elastic.co/guide/en/elasticsearch/reference/1.4/index-modules-slowlog.html) 



## Analyzers beauty



Every Analyzers have 3 ordered steps :



1. Character filters (optional)

e.g. exclude HTML tags like

  see [`html_strip` character filter](analysis-htmlstrip-charfilter.html)



2. Tokenizers (mandatory)



breaks up the string into individual terms or tokens



`standard` => on word boundaries

`letter` => removes most punctuation

`lowercase` => lowercases all terms

`whitespace` => divides on any whitespace character.

`uax_url_email` => recognises URLs and email addresses as single tokens

`ngram` => break up text into words e.g. quick → [qu, ui, ic, ck].

`edge_ngram` => n-grams of word anchored to the word start, e.g. quick → [q, qu, qui, quic, quick]



`keyword` => input == output, to combine with token filters like `lowercase`

`pattern` => match a regex as word separator

`simple_pattern` => match a restricted subset of regular expression

`simple_pattern_split` => same as the simple_pattern + splits at matches rather than returning the matches as terms

`path_hierarchy` => take a hierarchical value like a filesystem path e.g. /foo/bar/baz → [/foo, /foo/bar, /foo/bar/baz ]





"pattern tokenizer" match on a regular expression



3. Token filters ()



To change, add, or remove tokens.



e.g. diacritics  `"très"` into `"tres"`

 => [`ascii_folding` filter](analysis-asciifolding-tokenfilter.html)



e.g. partial matching or autocomplete

  => [`ngram` filter](analysis-ngram-tokenfilter.html)



[Exhaustive list](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-tokenfilters.html)



Interresting token filters



  `length` => take a min & max value for word length

  `lowercase`

  `uppercase`

  `ngram` && Edge NGram => min_gram (default: 1), max_gram (default: 2)

  `shingle` => creates combinations of tokens as a single token

  `stop` => removes stop words

  `word` Delimiter

  `stemmer` => to call different languages

  `kstem` => high performance filter for english

  `synonym` => using a configuration file

  `reverse`

  `elision` => removes elisions "l’avion" => "avion"

  `truncate` => truncate tokens into a specific length

  `pattern` Capture => Warning : Beware of Pathological Regular Expressions

  `trim`

  `limit` Token Count

  `common` Grams => alternative to the Stop Token Filter to not completely ignore common terms.

    "the quick brown is a fox" = "the", "the_quick", "quick", "brown", "brown_is", "is_a", "a_`fox`", "fox"

  `keep` Words

  `keep` Types => extract_numbers: { type: "keep_types", types: [ "<NUM>" ] }

  `classic` =>  optional post-processing

  `decimal` Digit => filter folds unicode digits to 0-9





## Assign the Analyzer



to an elastic index with `settings` `analysis` keys :



```

PUT /my_index



settings:

  analysis:

    char_filter:

      emoticons:

        type: "mapping"

        mappings: [ ":) => _happy_", ":( => _sad_" ]

      my_char_filter:

        type: "pattern_replace",

        pattern: "(?<=\\p{Lower})(?=\\p{Upper})",

        replacement: " "    filter:

      my_stopwords:

        type: "stop",

        stopwords: [ "the", "a" ]

    analyzer:

      my_analyzer:

        type: "custom",

        char_filter: [ "html_strip", "emoticons" "my_char_filter" ]

        tokenizer: "standard"

        filter: [ "lowercase", "my_stopwords" ]

```



Analyzer test endpoint



test with `my_index/_analyze` API



```

GET /my_index/_analyze



text: "The quick & brown fox",

analyzer: "my_analyzer"

```





## Mapping



Objective: explain/describe to ES which field contain which datatype, use the _type_ key

Every type has its own _mapping_



mappings:

  tweet:

    properties:

      date:

        type: "date",

        format: "strict_date_optional_time||epoch_millis"

      name:

        type: "string"

        index: "not_analyzed"

        analyzer: "my_analyzer"







## Rooted QueryTypes



### Leaf query clauses



Leaf query clauses look for a particular value in a particular field. They can be used by themselves.



ex : `match`, `term` or `range`



### Compound query clauses



Wrap other leaf or compound queries



ex : `bool`, `dis_max` or `constant_score`



## Operators



OR is spelled "should"

AND is spelled "must"

NOR is spelled "should_not"



## Phrases



For a document to be considered a("match_phrase query", "documents matching a phrase")("phrase matching", "criteria for matching documents") match for the phrase `quick brown fox`, the following must be true:



* `quick`, `brown`, and `fox` must all appear in the field.



* The position of `brown` must be `1` greater than the position of `quick`.



* The position of `fox` must be `2` greater than the position of `quick`.



## What is a Slop



Used with `match_phrase`, `slop` takes a Number



    match_phrase_prefix:

        book:

            query: "Ethique"

            slop:  10



To make the query `fox quick` match `quick brown fox`, we need a `slop` of `3`:



```

            Pos 1         Pos 2         Pos 3

-----------------------------------------------

Doc:        quick         brown         fox

-----------------------------------------------

Query:      fox           quick

Slop 1:     fox|quick  ↵  <1>

Slop 2:     quick      ↳  fox

Slop 3:     quick                 ↳     fox

```



Note that `fox` and `quick` occupy the same position in this step. Switching word order from `fox quick` to `quick fox` thus requires two steps, or a `slop` of `2`.







# Annex



## Example of inventaire entities for elasticsearch index



Within inventaire, elastic search performs searches on [entities documents](https://inventaire.io/entity/wd:Q862816). An entity can be a work, an author or a serie of works. The Json object of an entity looks like :



(in pseudo json code)



For a work



    _id: "d59e3e64f92c6340fbb10c5dcf67358e"

    type: "work"

    labels:

      en: "On Television"

      fr: "Sur la télévision"

    claims:

      wdt:P31: [ "wd:Q571" ]

      wdt:P50: [ "wd:Q156268" ]

    uri: "inv:d59e3e64f92c6340fbb10c5dcf67358e"

    originalLang: "fr"



For a human



    type: "human"

    labels:

      de: "Stanisław Lem"

      ar: "ستانيسواف لم"

    descriptions:

      de: "polnischer Philosoph, Essayist und Science-Fiction-Autor"

      en: "Polish science fiction author, futurologist"

      it: "scrittore polacco"

    claims:

      "wdtP31: [ "wd:Q5" ]

    sitelinks:

      afwiki: "Stanisław Lem"

      alswiki: "Stanisław Lem"



