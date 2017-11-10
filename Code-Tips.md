## Use the debugger
### server-side
1 - place a `debugger` somewhere in your code
2 - in the terminal, run 
```sh
$ node debug $(which coffee) server.coffee
```
3 - enter `c` to `c`ontinue to your breaking point, and once there, enter `repl` to get access to the variables in the current scope

See [Node.js debugger documentation](https://nodejs.org/api/debugger.html) for more details