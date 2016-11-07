## new __.lib.Dictionary()

Object map with syntactic sugar.

## Examples
```javascript
var dictionary = new __.lib.Dictionary();

dictionary.add('foo', 'bar');
dictionary['fish'] = 'stix';
console.log(dictionary.containsKey('foo'));
console.log(dictionary.containsValue('stix'));
dictionary.remove('foo');
dictionary.containsKey('foo');

console.log(dictionary);
dictionary.clear();
```