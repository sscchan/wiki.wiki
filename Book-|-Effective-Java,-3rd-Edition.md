## Chapter 6: Enums & Annotations
### 34: Use `enums` instead of `int` constants
* enum type is a type whose legal values consist of a fix set of constants
* Use enums any time you need a set of constants whose members are known at compile time
* Java enums are classes that export one instance for each enumeration constant via a public static final field. 
* You can add or reorder constants in an enum type without recompiling clients.
* You can add method and fields to an enum type.
* To associated data with enum constants, declare instance field and write a constructor that takes the data and stores it in the fields.
* Unless you have a compelling reason to expose an enum method to its clients, declare it private or package-private
* If an enum is generally useful, it should be a top-level class.
* If an enum is useful within the class or package in which the enum is defined, implement it as a private or package-private method. 
* To associate different behavior with each enum constant, declare an abstract apply method and override with a concrete method for each constant in a constant-specific class body.
* Use constant-specific method implementaion instead of switch-case statments
* Switches on enum are good for augmenting enum types with constant-specific behavior 

### 35: Use instance fields instead of ordinals
* `ordinal()` method in enum returns the numerical position of each enum constant
* never derive a value associated with an enum from its ordinal - store it in an instant field instead via the constructor. e.g. `Foo(55)` 

### 36: Use `EnumSet` instead of bit fields (100110) fields with flags
* Bit field are limited to its underlying type for size (32 bit `int` or 64 bit `long`).
* `EnumSet` is represented as a bit vector internally
* Just because an enumerated tpe will be used in sets, there is no reason to represent it with bit fields.

### 37: Use `EnumMap` instead of ordinal indexing
* via `new EnumMap<MyEnum.class>`, where the keys of the map are Enum values of `MyEnum.class`
* Do not use ordinal to index into arrays
* For multi-dimension relationship use nested enum maps `EnumMap<..., EnumMap<...,...>>`

### 38: Emulate extensible enums with interface
* Enum as a language construct cannot be extented.
* Enum can have constant specific method implementing the interface. eg.
```
public interface Operation {
  double apply (double x, double y);
}

public enum myOperation implements Operation {
  PLUS("+") {
    public double apply (double x, double y) {
      return x + y;
    }
  }
}
```
* You can emulate extensible enum type by writing an interface to accompany a basic enum type that implements the interface. This will allow clients to write their own enums that implements the interface. These instances can then be used wherever the base enum types is used as long as the API uses he interface,

### 39: Use annotations to naming patterns
* Naming patterns are special patterns in names that indicate something deserves special treatment. e.g. test* method names for JUnit to denote the method is designated for JUnit to test on. 
* Use annotation in preference to naming patterns, as it can 
  * Avoid typos
  * Provide parameter values
  * Improve clarity
* All programmer should use the predefined annotation provided by Java

### 40: Consistently use the override annottaion
* Used in method declaration indicate overrides of a supertype.
* Stop accidental method overloading instead of overriding. 
* IDE can pick up on unintentional overriding if you use it `@override` consistently
* Good idea to use override on interface with default methods.
* Use override on an interface to avoid accidentally adding a new method.

### 41: Use marker interface to define types
* A marker interface is an interface that contains no method declaration, e.g. `Serializable`
* Allows for detection of incorrectly passed arguments based on the interface type at compile-time
* Ask yourself; Might I wnt to write one or more methods that accept only objects that has dis marking? If so, use marker interface
* Otherwise use a marker annotation.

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

### 50: Make defensive copies when needed
* Make defensive copies of each mutable parameters to the constructor and to use those copies to avoid after-the-fact changes.
* Make the defensive copy, then check for validity. (This avoids a window of vulnerability where a checked-valid value can be swapped to a non-valid value. *Time-of-Check/Time-of-Use* attack)
* Do not use `clone` method to make copies of a parameters whose type is subclassable by untrusted parties (who could modify `clone` to leak info)
* Return defensive copies of internal mutable fields.

### 51: Design method signatures carefully
* Don't go overboard in providing convenience methods.
* Avoid long parameter lists, aim for 4 or fewer.
  * Can use static member classes to hold groups of parameters
  * Can use the builder pattern on a helper object that terminates with `.execute()` call
  * For parameter types Favors the use of interface (say `Map`) over classes (say `HashMap`)
  * Prefer two-element enum types over boolean parameters

### 52: Use overloading judiciously
* Selection amongst overload method is static, whilst selection amongst overridden method is dynamic. 
* Avoid confusing use of overloading, never export two overloadings with the same number of parameters (use different method name instead).

### 53: Use `varargs` judiciously
* Use primitives as first parameters (or @NonNull) to ensure that at least 1 argument is passed to the funcion. For Example

   * `int min(int firstArc, int... remainingArgs) {...}`

### 54: Return empty collections or arrays, not null
 * Use Immutable collection to save allocation / initiation time. e.g. `Collections.emptySet`, `Collections.emptyMap`, 

### 55: Return `Optional` judiciously
* Optional are similar in spirit to checked exception - make user confront the fat that they may be no values being returned.
* If fetching default for an optional with `orElse()` is expensive, you can use `orElseGet(Supplier<T>)` that will only be invoked if the default is needed.
* Container types (such as Collections, arrays, etc) should not be wrapped in optional. Return empty containers instead.
* Optional variants for primitive exists to reduce cost of unboxing boxed primitives, e.g. `OptionalInt`.
* DO NOT use optional as the value of a Map.

### 56: Write doc comments for all exposed API elements
 * Best guide: [How to Write Doc Comments for the Javadoc Tool](https://www.oracle.com/technetwork/java/javase/documentation/index-137868.html)
 * Precede every exported class, interface, constructor, method and field declaration with a doc comment.
 * Must document the method's *precondition* (usually implicitly via @throws) and *postcondition*, as well as side-effects.
* `@param`, `@return`, `@throws` descriptions are not terminated by a fullstop '`.`' by convention
* `@throws` description should start with `FooException if...`
* `@implSpec` should be used for classes designed for inheritance to specify a method's implementation requirements.
* First sentence of each doc comment becomes the summary description of the element.
* Use third person declarative tense e.g. `returns the number`
* No two members or constructors should have the same summary description.
* Be sure to document Enum and ALL its constant values
* Be sure to document whether a class or static method is threadsafe


## Chapter 9: General Programming
### 57: Minimize scope of local variables
* Declare variable where it is first used.
* Prefer `for` loops over `while` loops to minimize variable scope. If iterator access is needed, use the following:
```
for (Iterator<Element> i = c.interator(); i.hasNext();) {
  Element e = i.next();
}
``` 
* Keep method small and focused to minimize variable scope.

### 58: Prefer for-each over for loops.
* Prefer for-each loop over tradition `for` loops. However, they cannot be used in
  * Destructive Filtering (use `removeIf`)
  * Transforming (traverse and replace)
  * Parallel iteration - traversing multiple collection in parallel, needs control fo index to make sure they advance in lockstep

### 59: Know and use libraries
 * Random Number Genration via `ThreadLocalRandom.nextInt(int)` or `SplittableRandom.nextInt(int)`
 * Everytime there is a major release of a library, it is worth keeping abreast of the new features and developments.

### 60: Avoid `float` and `double` if exact answer is required
 * `float` and `double` is bad for monetary calculations because it is impossible to represent 0.1 or other powers of tens in float or double exactly. 
 * Use bigdecimal, int or long for monetary calculations

### 61: Prefer primitive types to boxed primitives
 * Every primitives e.g. `int`, `double`, `boolean` has a boxed primitive variant `Integer`, `Double` and `Boolean`.
 * Two boxed primitive instance can have the same value but different identities. 
 * Boxed primitives can take on a `null` value
 * Applying the `==` operator to boxed primitives is always wrong!!!

 ### 62: Avoid strings when other types are more appropriate
  * Strings are poor substitute for enum types
  * Strings are poor substitute for aggregate types (multiple components of an entity express as a single string).

### 63: Beware the performance of string concatenation
 * Using the string concat operator repeatedly to concat *n* string requires quadratic time in *n* due to string being immutable and copying of both content is required.

### 64: Refer objects by their interfaces
 * Favor the use of interfaces types over classes to refer to object, including the parameters, return values, fields. 
 * Allows for change in class implementation without extra work. 
 * If there are no interfaces, use the least specific class in the class hierarchy. 

### 65: Prefer interfaces to reflection
 * If you have to write program that has to work with lasses unknown at compile time, you should only use reflection only to instantiate object 

### 66: Use Native MEthod judiciously
 * Java Native Interface (JNI) allows Java program to call native methods written in native programming language such as C or C++
 * Native memory usage cannot be properly tracked and cleaned up by garbage collectors.

### 67: Optimize judiciously
 * Strive to write good programs rather than fast ones.
 * Strive to avoid design decisions that limits performance. 
 * Us JMH to provide insight into performance of java code. 
 * Due to the variety of platform, JVM and java version being used, the abstractions provided by Java makes the link between code and performance less direct.
 
 ### 68: Adhere to generally accepted naming convention
  * Outlined in Java Language Specification
  * Components should be short (8 or fewer characters), and abbreviations are encouraged `utility` shortened to `util`. 
  * Class or interface names should avoid abbreviation. 
  * Constants field (static final field) should be UPPERCASE with _ for space. 
  * For local variable, abbreviation are permitted.
  * Instantiable class Iinclude enums) are generally singular noun or noun phrases
  * Non-instantiable utility classes are often plural nouncs
  * Interfaces are named like classes, or sometimes ended with -ible or -able
  * Methods that return a view of a different type of the object is named `asType`, e.g. `asList`. 


## Chapter 10: Exceptions
### 69: Use Exception only in exceptional circumstances
  * Exception should never be used for normal flow control
  * Placing code inside `try-catch` block inhibits certain optimization that JVM may perform
  * A well designed API should not force its client to use exceptions for ordinary control flows.
    * A state-dependent method that can only be invoked only under certain unpredictable conditions should generally have a separate "state-testing" method indicating whether it is appropriate to invoke the state-dependent method.

### 70: Use checked exceptions for recoverable conditions and runtime exception for programming errors
 * Use checked exceptions for condition from which the caller can reasonably be expected to recover (makes caller use a `try-catch` to deal with expected failure conditions)
 * Use runtime exception (unchecked exception) to indicate programming errors e.g. *precondition violations* 
 * If it isn't clear whether recovery is possible, you should probaby use an unchecked exception.
 * By convention, Errors are reserved for the JVM.
 * Checked exceptions are expected to be recoverable, as such, it is important to augment the exception with methods that will provide information to help recover from the recoverable circumstances
 
### 71: Avoid unnecessary use of Checked Exception
 * Methods using checked exception cannot directly be used in `Streams`
 * Checked exception should only be used when a) Prevented by proper use of the API, and b) programmer using the API can properly take action to recover 
 * Easiest way to avoid checked exception is to return `optional` of something

### 72: Favor the use of standard Exceptions
* Convention is that if caller passes `null` to a non-nullable parameter, `NullPointerException` should be thrown instead of `IllegalArgumentException`.
* In ambiguous situation, thorw `IllegalStateException` if no argument passed would have worked, and throw `IllegalArgumentException` otherwise.

### 73: Throw exceptions appropriate to the abstraction
  * Higher layers should catch lower-level exception and translate it to an exception that can be explained in terms of the higher-level abstraction. 
  * Use exception chaining to provide information on the lower level failures, e.g. `throw new HigherLevelException(lowerLevelException);`

### 74: Document all exceptions thrown by each method
  * Always declare checked exception individually, not the superclass of multiple exceptions. Then document each of them individually.
  * Do not use `@throws` for unchecked exceptions
  * If the same exception is thrown by many different method of the class, document the exception in the Class as oppose to each method

### 75: Include failure-capture information ini detail messages
 * Detail message of an exception should contain the values of all parameters and field that contribute to the exception.
 * Force the provision of failure-capture information by baking them as constructor arguments

### 76: Strive for failure atomicity
 * A failed method invocation should leave the object in the state that it was in prior to the invocation. (failure atomic)
 * Check parameters for validity prior to performing the operation
 * Order computation operations to fail before any modification operation
 * Copy a temporary object and make modification to the copy. Only copying it to the "real" location once the operation is complete.
 * Write failure-recovery code to roll back the object to it's original state

 ### 77: Don't Ignore Exceptions
 * If you are ignoring an exception, the catch block should contain a comment explaining why it is appropriate to do so, and the exception variable should be named `ignored` e.g. `catch (SomeException ignored)`