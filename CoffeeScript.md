Master rule: Prefer code readability over cleverness

For the rest, we are largely following those guidelines & conventions:
* [Write Good Coffeescript](http://blog.cozycloud.cc/technic/2014/10/17/writing-good-coffeescript/)
* [CoffeeScript Style Guide](https://github.com/polarmobile/coffeescript-style-guide)

## Project specificities

### Promises
Uses promises flow as a clean summary of the functions called, using partials functions.

```javascript
user_.getUserId(req)
.then items_.verifyOwnership.bind(null, id)
.then items_.delete.bind(null, id, rev)
.then res.json.bind(res)
.catch error_.Handler(res)
```

### Partials
Prefer `items_.delete.bind(null, id, rev)` over `_.partial(items_.delete, id, rev)` 

It makes promises flows a more explicit summary, by highlighting the function used instead of the fact it is a partial

### Higher-order functions
Functions returning functions should have their name capitalized. 

Exemple: `error_.Handler`, a functions typically used in controllers promises flow: `.catch error_.Handler(res)`
