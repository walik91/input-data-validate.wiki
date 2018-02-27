String rules available
* `isRequired` - check if data are provided and not empty
```js
validate.check({
  username: validate.string.isRequired
}, {
  username: 'lorem'
})
```

* `isEmail` - check if data is a valid email
```js
validate.check({
  username: validate.string.isEmail
}, {
  username: 'some@gmail.com'
})
```

* `length` - check data length is in range
```js
validate.check({
  username: validate.string.length(5, 10)
}, {
  username: 'lorem'
})
```

* `equal` - check data is equal with another string
```js
validate.check({
  role: validate.string.equal('user')
}, {
  role: 'user'
})
```

* `oneOf` - check data is equal with one of string in list
```js
validate.check({
  some: validate.string.oneOf(['lorem', 'ipsum'])
}, {
  some: 'ipsum'
})
```

* `custom` - check data with custom function. Function must return `true` if data are valid or `false` if not
```js
validate.check({
  role: validate.string.custom(value => value === 'user')
}, {
  role: 'user'
})
```

* `is` - check if data is match with a regular expression
```js
validate.check({
  username: validate.string.is(/^some test regexp$/i)
}, {
  username: 'Some test regexp'
})
```

* `not` - check if data does not match with a regular expression
```js
validate.check({
  username: validate.string.not(/^some test regexp$/i)
}, {
  username: 'Lorem ipsum'
})
```