Want to help translating Inventaire in your language? Awesome!!
Two options:
* **nice to non-developers**: join one or several languages team on [the Inventaire project on Transifex](https://www.transifex.com/projects/p/inventaire_live)
* **for git and json experts**: edit raw json files

If you chose the first option, you are all good and ready!
For the second options, a few things you need to now before starting:

###In the [server i18n branch](https://github.com/inventaire/inventaire/tree/i18n)
Here are the strings for emails templates: you just need to edit the values for your language of predilection.

###In the [client i18n branch](https://github.com/inventaire/inventaire-client/tree/i18n)
you will find three subfolders:

####fullkey
ex: `src/fullkey/xx.json`
Keys are the full text in English
For instance, in fullkeys you will find keys like `delete` or `welcome`.

####shortkey
ex: `src/shortkey/xx.json`
Keys are made of some English words indicating the context and `snake_cased` with always at least one `_`.
It is used for text that would take a lot of space as a fullkeys or that require a special treatment:
  - shortkeys may contain string interpolation. ex: `"has_it": "%{username} has it"`
  - shortkeys may contain a few supported markdown syntax elements (links `[text](href)` and `**bold text**`)

####wikidata
ex: `src/wikidata/xx.json`
Keys are a wikidata property identifier like `P50`.
You don't need to edit those as those files are generated from wikidata api, but if you find a missing translation, you can directly edit the properties on wikidata ([P50](https://www.wikidata.org/wiki/Property:P50) for instance) and ask for a regeneration of those files.

####i18n file generation and archives
*i18n file generation is a bit hacky, but you don't need to understand the full process if you just want to edit a language file*
Lang files are updated using the [https://github.com/inventaire/inventaire-client/blob/master/scripts/generate_lang_json.coffee](generate_lang_json) script: it takes the language files (fullkey, shortkeys and wikidata) as first source, then fills the holes with the English values.
It outputs 7 files per languages:
- a `dist/xx.json` file with all the key / value pairs needed by the website at the moment
- updated versions of `src/fullkey/xx.json`, `src/shortkey/xx.json`, and `src/wikidata/xx.json` where keys not found in the reference file (the English version) were removed and keys not found in this file were added with value `null`.
- updated versions of `src/fullkey/archived/xx.json`, `src/shortkey/archived/xx.json`, and `src/wikidata/archived/xx.json`, gathering non-null keys that were removed. Those key may come back in the game if the key reappears in the reference file.

####currently active languages:
- English (en - reference files, [[language guidelines|English]]): [fullkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/fullkeys/en.json), [shortkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/shortkey/en.json)
- French (fr, [[language guidelines|French]]): [fullkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/fullkeys/fr.json), [shortkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/shortkey/fr.json)
- German (de, [[language guidelines|German]]): [fullkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/fullkeys/de.json), [shortkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/shortkey/de.json)

*start a new language by adding missing values in its [fullkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/fullkeys) or [shortkeys](https://github.com/inventaire/inventaire-client/blob/i18n/src/shortkey) file*

####News
A small paragraph of news is sent with activity summary emails.
You can find those paragraphs in the [email translation files](https://github.com/inventaire/inventaire/blob/i18n/en.json#L60) with a key following the `news_x` pattern.

A new version of those paragraphs are expected to be added every two weeks or so, and removed progressively as they age and become irrelevant, to avoid unnecessary translation efforts. As a contributor on translations, this means that there will be at least a new paragraph to translate every two weeks: if you find the time to translate it, that's awesome, it means that people using this language will have their email in their desired language instead of the default English version.
