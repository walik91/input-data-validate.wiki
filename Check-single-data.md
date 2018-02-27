Sometimes you need to check single variable for rules.

For it, you can use `check` method of the rule. This method will return `true` or `false`

For example:
```js
let username = 'Walik';
validate.string.isRequired.check(username); // return true

let role = 'reader';
validate.string.oneOf(['author', 'user']).check(role); // return false
```