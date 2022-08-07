Decontextify a function by accepting this-object as the first argument.

> Similar: [contextify], [decontextify].

<br>

```javascript
function decontextify(x)
// x: a function
```

<br>

```javascript
const xasyncfn = require('extra-async-function');


function count(value) {
  var a = 0;
  for (var v of this)
    if (v===value) ++a;
  return a;
}

var fn = xasyncfn.decontextify(count);

fn([6, 3, 4, 3], 3);
// → 2

fn([6, 1, 4, 3], 3);
// → 1
```


[decontextify]: https://github.com/nodef/extra-async-function/wiki/decontextify
[contextify]: https://github.com/nodef/extra-async-function/wiki/contextify
