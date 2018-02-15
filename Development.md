* [[Use the debugger]]
* **Display couch logs**, in server logs : 
  There is a configuration option that enable logs in Inventaire server, it passes a flag to [bluecot](https://github.com/maxlath/blue-cot/blob/e9a73ea/lib/cot.js#L52-L56) : 
  
  * find or create the configuration file `inventaire/config/local.coffee`
  * in `db:` object add `debug: true` like this:

```
module.exports =
  db:
    debug: true
```