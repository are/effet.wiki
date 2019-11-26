## Special selector function (_SSF_)
**Special selector function** is a function that given a _path_ and a _value_ will either produce an output value or an exception.

The way it produces the output value can be arbitrary, but can be simplified to be a deep property accessor.
For a reference, please see lodash's [`_.get`](https://lodash.com/docs/4.17.15#get) or ramda's [`lensPath`](https://ramdajs.com/docs/#lensPath).

## path
A **path** is an array of strings that points to a value in a context of another value. _SSF_ given a path and an input value, will produce an output value that is contained somewhere in the input value, or the input value itself.

**Empty path** is signified by an empty array `[]`. Given this path, the _SSF_ will return its input value as the output value.

```js
const path = []
const inputValue = 42
const outputValue = selector(path, inputValue) // outputValue === 42
```
**Invalid path** is any path, that along with given input value will produce an exception when passed to the _SSF_.
```js
const path = ['invalid']
const inputValue = 'hello world'
const outputValue = selector(path, inputValue) // this will throw an error
```

## validator
A **validator** is a function that accepts an _input_ of any type and a _path_ and will return an array of _actions_.

## action
An **action** is an object describing one of few things that can happen during the validation process:
* `fail` - when the validation fails because the value does not match it's internal type,
* `value` - when the validation (or it's part) succeeds and produces a value,
* `schedule` - when the validation requires further validation,
* `warning` - when the validation doesn't fail, but wants to signify to the user that something may be a problem in the future. 