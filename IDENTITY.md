Return the same (first) value.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function IDENTITY(v)
// v: a value
```

<br>

```javascript
const xasyncfn = require('extra-async-function');


await xasyncfn.IDENTITY(1);
// → 1

await xasyncfn.IDENTITY(Promise.resolve('a'));
// → 'a'
```


[ARGUMENTS]: https://github.com/nodef/extra-async-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-async-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-async-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-async-function/wiki/COMPARE
