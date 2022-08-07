Generate deferred version of a function, that executes after the current stack has cleared.

> Similar: [defer], [delay].

<br>

```javascript
function defer(x)
// x: a function
```

<br>

```javascript
const xasyncfn = require('extra-async-function');


var count = 0;
var fn = xasyncfn.defer(() => ++count);
fn();
fn();
// `count` incremented after 0s
// `count` incremented after 0s
```

<br>
<br>


## References

- [defer: Underscore.js documentation](https://underscorejs.org/#defer)
- [defer: Lodash documentation](https://lodash.com/docs/4.17.15#defer)


[defer]: https://github.com/nodef/extra-async-function/wiki/defer
[delay]: https://github.com/nodef/extra-async-function/wiki/delay
