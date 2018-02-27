# Check data-object
```js
validate.check({
   username: validate.string.isRequired,
   role: validate.string.oneOf(['author', 'user'])
}, {
   username: 'Walik',
   role: 'author'
});
```

## Return
`validate.check` return a object with check information

```js
{
   invalid: [], // array of invalid fields name
   success: true // true - if all fields are valid, false - if at least one field are invalid
};
```

For example:
```js
validate.check({
   username: validate.string.isRequired,
   role: validate.string.oneOf(['author', 'user'])
}, {
   username: '',
   role: 'author'
});

// will return
{
   invalid: ['username'],
   success: false
};
```


## The order of the rules does not matter
```js
validate.string.oneOf(['author', 'user']).isRequired
// or
validate.string.isRequired.oneOf(['author', 'user'])
// these are identical
```