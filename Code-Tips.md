## Use the debugger
### server-side

1. place a `debugger` somewhere in your code
2. in the terminal, run `node debug $(which coffee) server.coffee`
3. enter `c` to `c`ontinue to your breaking point, and once there, enter `repl` to get access to the variables in the current scope

See [Node.js debugger documentation](https://nodejs.org/api/debugger.html) for more details

### client-side
* in [Firefox](https://hacks.mozilla.org/2017/11/go-beyond-console-log-with-the-firefox-debugger/)
* in [Chrome](https://developers.google.com/web/tools/chrome-devtools/javascript/)