## Chapter 7: Lambdas & Streams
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

### 44: Favor the use of standard function interfaces
Use these Standard Functional Interface (examples out of 43 in `java.util.Function`):

| Interface | Function Signature | Example |
|---|---|---|
| UnaryOperator<T> | `T apply (T t)` | `String::toLowerCase` |
| BinaryOperator<T> | `T apply (T t1, T t2)` | `BigInteger::add` |
| Predicate<T> | `boolean test(T t)` | `Collection::isEmpty` |
| Function<T,R> | `R Apply(T t)` | `Arrays::asList` |
| Consumer<T> | `void accept (T t)` | `System.out::println` |

* There are "basic" variants of functional interfaces, do not used it with boxed primitives e.g. `LongToIntFunction`.
* Always annotate your functional interfaces with @FunctionInterface annotation.
* Do not write methods for APIs that are overloaded and can take multiple functional interface in the same argument (e.g. the `ExecutorService`'s `submit` that can take a `Callable<T>` or `Runnable`

### 45: Streams
* In the absence of explicit types, careful naming of lambda parameters is essential to the readability of stream pipelines.
* Using helper function is even more important for readability in stream pipelines than in iterative code.
* Refrain from using stream to process `char` values, as they are vended as `int`s.