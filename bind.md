Bind this-object, and optional prefix arguments to a function.

> Similar: [bind], [attach].

<br>

```javascript
function bind(x, ths, ...prefix)
// x:      a function
// ths:    this object to bind
// prefix: prefix arguments
```

```javascript
const xasyncfn = require('extra-async-function');


var array  = [1];
var fn = xasyncfn.bind(Array.prototype.push, array);
fn(2, 3, 4);  // push(2, 3, 4)
array;
// → [1, 2, 3, 4]

var array  = [1, 2, 3, 4];
var fn = xasyncfn.bind(Array.prototype.splice, array, 1);
fn(2);  // splice(1, 2)
array;
// → [1, 4]
```

<br>
<br>


## References

- [bind: Underscore.js documentation](https://underscorejs.org/#bind)
- [bind: Lodash documentation](https://lodash.com/docs/4.17.15#bind)


[bind]: https://github.com/nodef/extra-async-function/wiki/bind
[attach]: https://github.com/nodef/extra-async-function/wiki/attach
