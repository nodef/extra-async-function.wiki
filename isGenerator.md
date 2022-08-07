Check if value is a generator function.

> Similar: [is], [isAsync], [isGenerator].

<br>

```javascript
function isGenerator(v)
// v: a value
```

```javascript
const xasyncfn = require('extra-async-function');


function* naturalNumbers() {
  for (var i=0;; ++i)
    yield i;
}

xasyncfn.isGenerator(naturalNumbers);
// → true

xasyncfn.isGenerator(() => 0);
// → false
```

<br>
<br>


## References

- [Check if function is a generator](https://stackoverflow.com/questions/16754956/check-if-function-is-a-generator)
- [is-generator-fn package by Sindre Sorhus](https://www.npmjs.com/package/is-generator-fn)
- [is-generator-function package by Jordan Harband](https://www.npmjs.com/package/is-generator-function)


[isGenerator]: https://github.com/nodef/extra-async-function/wiki/isGenerator
[is]: https://github.com/nodef/extra-async-function/wiki/is
[isAsync]: https://github.com/nodef/extra-async-function/wiki/isAsync
