Compose functions together, in applicative order.

> Alternatives: [compose], [composeRight].

<br>

```javascript
function compose(...xs)
// xs: functions (f, g)
```

```javascript
const xasyncfn = require('extra-async-function');


var fn = xasyncfn.compose(Math.sqrt, async x => Math.abs(x));
await fn(-64);  // Math.sqrt(Math.abs(-64))
// → 8

var fn = xasyncfn.compose(Math.sqrt, Math.min);
await fn(22, 9);  // Math.sqrt(Math.min(22, 9))
// → 3
```

<br>
<br>


## References

- [compose: Underscore.js documentation](https://underscorejs.org/#compose)
- [Function composition](https://en.wikipedia.org/wiki/Function_composition)
- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)
- [Haskell composition (.) vs F#'s pipe forward operator (|>)](https://stackoverflow.com/questions/1457140/haskell-composition-vs-fs-pipe-forward-operator)
- [compose-function package by Christoph Hermann](https://www.npmjs.com/package/compose-function)


[compose]: https://github.com/nodef/extra-async-function/wiki/compose
[composeRight]: https://github.com/nodef/extra-async-function/wiki/composeRight
