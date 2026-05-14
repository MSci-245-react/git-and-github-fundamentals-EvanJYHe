### Null vs Undefined

I didn't realize `null` and `undefined` were two different things. `undefined` means a value was never set by JS, while `null` is something you assign yourself to mean "intentionally empty," which is useful for cases like a `selectedItem` that starts empty and gets cleared later.

I also tried the `==` operator in the REPL:

​```javascript
234 == "234"
0 == ""
null == undefined
​```

​```
true
true
true
​```

A few takeaways:

- `==` coerces types before comparing, which is why a number and a string can be "equal"
- `null == undefined` is `true` with `==`, but `false` with `===`
- Safer to just use `===` to avoid the surprises