Restrict a function to be used only after a certain number of calls.

> Alternatives: [restrict], [restrictOnce], [restrictBefore], [restrictAfter].

<br>

```javascript
function restrictAfter(x, n)
// x: a function
// n: number of calls after which it is usable
```

<br>

```javascript
const xasyncfn = require('extra-async-function');


var count = 0;
var fn = xasyncfn.restrictAfter(x => ++count, 3);
for (var i=0; i<10; ++i)
  fn(i);
count;
// → 7
```

<br>
<br>


## References

- [after: Underscore.js documentation](https://underscorejs.org/#after)
- [after: Lodash documentation](https://lodash.com/docs/4.17.15#after)


[restrictAfter]: https://github.com/nodef/extra-async-function/wiki/restrictAfter
[restrict]: https://github.com/nodef/extra-async-function/wiki/restrict
[restrictOnce]: https://github.com/nodef/extra-async-function/wiki/restrictOnce
[restrictBefore]: https://github.com/nodef/extra-async-function/wiki/restrictBefore
