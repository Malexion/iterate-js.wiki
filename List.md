## new __.lib.List([items])

* `[items]` [Optional] default set of items.

A significantly less efficient array object.

## Examples
```javascript
var list = new __.lib.List([ 1, 5, 750, 10, -20 ]);

console.log(list.where(x => x > 5));

console.log(list);
```