
Generate a result-negated version of a function.

<br>

```javascript
function negate(x)
// x: a function
```

```javascript
const xasyncfn = require('extra-async-function');


var fn = xasyncfn.negate(isFinite);
await fn(Infinity)
// → true
await fn(1)
// → false

var fn = xasyncfn.negate(isNaN);
await fn(1);
// → true
await fn(Promise.resolve(NaN));
// → false
```

<br>
<br>


## References

- [negate: Underscore.js documentation](https://underscorejs.org/#negate)
- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)
