Do nothing.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function NOOP(...args)
// args: arguments (ignored)
```

<br>

```javascript
const xasyncfn = require('extra-async-function');


await xasyncfn.NOOP(1, 2);
// → undefined

await xasyncfn.NOOP('a', Promise.resolve('b'));
// → undefined
```


[ARGUMENTS]: https://github.com/nodef/extra-async-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-async-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-async-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-async-function/wiki/COMPARE
