This is the place where the [API](https://en.wikipedia.org/wiki/Application_programming_interface) will be documented.

Discussion on data you wish to be able to access or other recommendations on how to implement the API (authentification, conventions...) should happen [in this thread](https://github.com/inventaire/inventaire/issues/29).

The current API, used between the server and the client, can be over-viewed from the [router](https://github.com/inventaire/inventaire/blob/master/server/controllers/routes.coffee).
What is missing:
* documenting the different endpoints
* refactoring what might be inconsistent
* API specific authentification for private routes:
  You can already query those routes passing your session cookies data, bot that's not really nice. Implementing new authentifaction mechanisms should be pretty straightforward thank to passportjs.
  Candidates:
    * Basic Auth
    * Oauth

## General principles
### public / private endpoints
the endpoints in the [route](https://github.com/inventaire/inventaire/blob/master/server/controllers/routes.coffee) file split in two categories:
* **public**: those of the form `/api/somedomain/public`: accessible without being authentificated
* **private**: those of the form `/api/somedomain`: requiring to be authentificated (currently, only possible through session cookies)
