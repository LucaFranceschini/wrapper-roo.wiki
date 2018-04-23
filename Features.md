### Exceptions Support
Pre- and post-hooks are always invoked, even if the wrapped function throws.
If that is the case, the error is then re-thrown:
```js
const wrap = require('wrapper-roo')

const wrapped = wrap(() => {throw 42})
  .withPostHook(() => console.log('yep'))

wrapped()
```
```
yep
Thrown: 42
```
However, if a hook itself throws its error will be thrown, thus losing the one thrown by the wrapped function, if any.
If a hook throws before calling the wrapped function, the latter will not be called.

Long story short: do not throw inside hooks.

### `this` Works
```js
const wrap = require('wrapper-roo')

const box = { value: 'yo' }
box.getValue = function () { return this.value }

console.log(box.getValue())

// wrap it (default empty post-hook)
box.getValue = wrap(box.getValue)
  .withPreHook(() => console.log('hey'))

console.log(box.getValue())
```
```
yo
hey
yo
```
This (pun intended) means it also works with getters and setters, as well as `Function.bind()` and explicit-binding friends.

### `new` Works
```js
const wrap = require('wrapper-roo')

function Idiot(name) { this.name = name }

// default empty hook
const WrappedIdiot = wrap.the(Idiot)

console.log(new WrappedIdiot('luca'))
```
```
Idiot { name: 'luca' }
```
In case you're object-oriented, the wrapper correctly handles prototypes so inheritance will work as before.

### Function Properties Are Preserved
```js
const wrap = require('wrapper-roo')

function foo() { }

const wrapped = wrap.the(foo)

console.log(foo.name === wrapped.name)  // 'foo'
```
```
true
```
The same holds for other *standard* function properties, like arity (`length`) or methods inherited from `Function`.
If some properties were added to the function object, they are copied as well.
Also, property descriptors are preserved.

### ECMAScript 6+ supported
The wrapper also works with arrows, classes, generators, and `async`/`await`.
Basically, if it is a function then it will be correctly wrapped.

### Custom Hooks
A *hook* is a higher-order function which takes a function `f` to be executed as an argument and does something before and after running `f`.

It is desirable for the hook to return the result of the wrapped function in order not to lose it. Also, exceptions should be taken into account.

```js
const wrap = require('wrapper-roo')

function gimme42 () { return 42 }

const wrapped = wrap(gimme42).withCustomHook(f => {
  const result = f()
  console.log('Result was ' + result)
  return result
})

wrapped()
```
```
Result was 42
```