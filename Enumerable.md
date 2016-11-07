## new __.lib.Enumerable()

Inheritable class for several iteration based helpers.

## Examples
```javascript
var enumerable = new __.lib.Enumerable();

console.log(enumerable.count);
console.log(enumerable.getKeys);
console.log(enumerable.getValues);
console.log(enumerable.each(x => x));
console.log(enumerable.toArray());
console.log(enumerable.toList());
console.log(enumerable.toDictionary());
```