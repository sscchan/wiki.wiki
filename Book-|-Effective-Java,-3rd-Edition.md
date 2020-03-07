## Chapter 7: Lambdas
### 42: Prefer Lambda to Anonymous Classes
Use Lambda:
```
Collection.sort(words, (s1, s2) -> Integer.compare(S1.length(), s2.length()));
```
Instead of Anonymous Class: 
```
Collection.sort(words, new Comparator<String() {
  public int compare (String 1, String S2) {
     return (Integer.compare(s1.length(), s2.length());
  }
});
```

* Lambda lack names and documentation. If the computation is not self-explanatory or exceeds a few lines, don't put it in a lambda.

### 43: Prefer method references to Lambdas, as long as it is simpler and more readable.
Use Method Reference:
```
map.merge(key, 1, Integer::sum))
```
Instead of Lambdas:
```
map.merge(key, 1, (count, incr) -> count + incr);
```
But for say,
```
Function::identity
```
use the more readable lambda instead:
```
x -> x
```

* There are several Method Reference Types:

| Type | Example | Lambda Equivalent |
|---|---|---|
| Static | `Integer::parseInt` | `str -> Integer.parseInt(str)` |
| Bound | `Instant.now()::isAfter` | `Instant then = Instant.now(); t -> then.isAfter(t)` |
| Unbound | `String::toLowerCase` | `str -> str.toLowerCase()` |
| Class Constructor | `TreeMap<K,V>::new` | `() -> new TreeMap<K,V>()` |
| Array Constructor | `int[]::new` | `len > new int[len]` |