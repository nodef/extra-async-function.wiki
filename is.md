Check if value is an async function.

> Similar: [is], [isGenerator].

<br>

```javascript
function is(v)
// v: a value
```

```javascript
const xasyncfn = require('extra-async-function');


xasyncfn.is(async () => 0);
// → true

xasyncfn.is(() => 0);
// → false
```

<br>
<br>


## References

- [Learn You a Haskell for Great Good!: Higher order functions by Miran Lipovaca](http://learnyouahaskell.com/higher-order-functions)
- [How to know if a function is async?](https://stackoverflow.com/questions/38508420/how-to-know-if-a-function-is-async)
- [JavaScript Detect Async Function by David Walsh](https://davidwalsh.name/javascript-detect-async-function)
- [is-async-function package by Jordan Harband](https://www.npmjs.com/package/is-async-function)
- [is-callback-function package by Charlike Mike Reagent](https://www.npmjs.com/package/is-callback-function)


[is]: https://github.com/nodef/extra-async-function/wiki/is
[isGenerator]: https://github.com/nodef/extra-async-function/wiki/isGenerator
