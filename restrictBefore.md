Restrict a function to be used only upto a certain number of calls.

> Alternatives: [restrict], [restrictOnce], [restrictBefore], [restrictAfter].

<br>

```javascript
function restrictBefore(x, n)
// x: a function
// n: number of calls upto which it is usable
```

<br>

```javascript
const xasyncfn = require('extra-async-function');


var count = 0;
var fn = xasyncfn.restrictBefore(x => ++count, 3);
for (var i=0; i<10; ++i)
  fn(i);
count;
// → 3
```

<br>
<br>


## References

- [before: Underscore.js documentation](https://underscorejs.org/#before)
- [before: Lodash documentation](https://lodash.com/docs/4.17.15#before)


[restrictBefore]: https://github.com/nodef/extra-async-function/wiki/restrictBefore
[restrict]: https://github.com/nodef/extra-async-function/wiki/restrict
[restrictOnce]: https://github.com/nodef/extra-async-function/wiki/restrictOnce
[restrictAfter]: https://github.com/nodef/extra-async-function/wiki/restrictAfter
