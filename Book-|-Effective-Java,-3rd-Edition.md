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

### 46: Prefer side-effect-free function in stream
 * `forEach` operation should only be used for reporting the result of a stream computation, not to perform the computation.
* It is customary and wise to Statically import all members of Collectors because it make stream pipelines more readable. e.g. `.collect(Collectors.toList();` vs `.collect(toList());`

### 47: Prefer Collection to Stream as a return type
 * Collection interface provides both `stream` method and is a subtype of `Iterable`

### 48: Use caution when making streams parallel
 * Rule of thumb to apply parallel stream: # elements in stream * # lines of code executed > 100,000.
 * Parallelizing stream is unlikely to increase performance if the stream has `limit` intermediate operation or `Stream.iterate`. 
 * Parallelizing stream is best suited for `ArrayList`, `HashMap`, `HashSet` and `ConurrentHashMap`; `arrays` `int ranges` and `long ranges` as they are cheap to split into subranges for distributing for parallel work.
 * Parallelizing a stream can lead to poor performance, it can lead to incorrect results when programmer uses mappers, filters and custom supplied functions that fails to adhere to their specification. 

## Chapter 8: Methods
### 49: Check Parameters for Validity
* Check parameters for validity (non-negative, non-null) to fail-quickly without side-effects to achieve *failure atomicity*.
* Use Javadoc `@throws` to document exceptions (other then `NullPointerExceptions`) thrown on invalid parameters e.g.
  * `@throws ArithmeticException if m is <=0`
*  Use `Objects.requireNonNull`, e.g.
   * `this.strategy = Objects.requireNonNull(strategy, "strategy")`
* Non public methods should check parameters using assertions (since you are the only person who's calling these private methods.)
* For Constructors, it is critical to check validity of constructor parameters to prevent construction of an object that violates its class invariants (properties that are assumed or enforced to be true, such as bounds on object's field values).