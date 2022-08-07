Return the arguments passed as a array.

> Similar: [ARGUMENTS], [NOOP], [IDENTITY], [COMPARE].

<br>

```javascript
function ARGUMENTS(...args)
// args: arguments
```

<br>

```javascript
const xasyncfn = require('extra-async-function');


await xasyncfn.ARGUMENTS(1, 2);
// → [1, 2]

await xasyncfn.ARGUMENTS('a', Promise.resolve('b'));
// → ['a', 'b']
```


[ARGUMENTS]: https://github.com/nodef/extra-async-function/wiki/ARGUMENTS
[NOOP]: https://github.com/nodef/extra-async-function/wiki/NOOP
[IDENTITY]: https://github.com/nodef/extra-async-function/wiki/IDENTITY
[COMPARE]: https://github.com/nodef/extra-async-function/wiki/COMPARE
