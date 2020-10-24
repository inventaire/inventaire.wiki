### Use the debugger



1. place a `debugger` somewhere in your code

2. in the terminal, run `node debug $(which coffee) server.coffee`

3. enter `c` to `c`ontinue to your breaking point, and once there, enter `repl` to get access to the variables in the current scope



See [Node.js debugger documentation](https://nodejs.org/api/debugger.html) for more details





### Display couchdb logs



One easy way : open a terminal and type `tail -f /var/log/couchdb/couch.log`



Another simple way is to add a configuration key in developement mode, it will pass a flag to [bluecot](https://github.com/maxlath/blue-cot/blob/e9a73ea/lib/cot.js#L52-L56) and allow couch logs to be displayed in server logs like this `[bluecot debug] GET http://localhost:5984/blablabla`



  * find or create the configuration file `inventaire/config/local.coffee`

  * in `db:` object add `debug: true` like this:



```

module.exports =

  db:

    debug: true

```

