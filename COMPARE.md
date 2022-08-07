Compare two values.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function COMPARE(a, b)
// a: a value
// b: another value
```

```javascript
const xasyncfn = require('extra-async-function');


await xasyncfn.COMPARE(1, 2);
// → -1

await xasyncfn.COMPARE(2, 2);
// → 0

await xasyncfn.COMPARE(3, 2);
// → 1

await xasyncfn.COMPARE('a', Promise.resolve('b'));
// → -1
```


[ARGUMENTS]: https://github.com/nodef/extra-async-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-async-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-async-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-async-function/wiki/COMPARE
