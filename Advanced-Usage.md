### ECMAScript 6+ supported
The wrapper also works with arrows, classes, generators, and `async`/`await`.

Basically, if it is a function then it will be correctly wrapped.

### Custom Hooks
A custom hook is a higher-order function which takes the function `f` to be executed as an argument, and does something with it.

It may be desirable for the hook to return the result of the wrapped function in order not to lose it. Also, exceptions should be taken into account.

```js
const wrap = require('wrapper-roo')

function sayHi () { console.log('hi') }

const doubled = wrap(sayHi).withCustomHook(f => {
  f()
  f()
})

wrapped()
```
```
hi
hi
```