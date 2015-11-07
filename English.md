English is the source language of the project and thus has a different treatment than other languages: it isn't possible to work from Transifex as for other languages, every changes to English have to be done right from the code in the [server](https://github.com/inventaire/inventaire/tree/i18n) and [client](http://github.com/inventaire/inventaire-client/tree/i18n) repo **i18n branches**.

So here is **how you, native English speakers with or without technical skills but with a Github account, can contribute**:

* First, have in mind that everything here was first written by a non-English native speaker, doing his best, but very much looking for your expertise :)

* Go through the following files to hunt for typo, inelegant wordings or anything that linguistically doesn't feel right:
  * [fullkey](https://github.com/inventaire/inventaire-client/blob/i18n/src/fullkey/en.json)
  * [shortkey](https://github.com/inventaire/inventaire-client/blob/i18n/src/shortkey/en.json)
  * [emails](https://github.com/inventaire/inventaire/blob/i18n/en.json)

* Once you found one, click the pen button on the top right to edit the file
![edit-file](https://cloud.githubusercontent.com/assets/1596934/11014275/953d3ca0-852f-11e5-89bd-b628f39c4abc.png)

* Do all the changes you need to do: no worries, you can't break anything! Once you're done, your change proposition will be validated and merged into the file once the side-effects on other languages have been taking care of.

Thank you for your help!!
