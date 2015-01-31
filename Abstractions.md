The following abstract classes are used in the implementation of smart objects.

#### `SmartObject<S extends SmartObject<S>>`
This abstract class defines the canonical implementations of the standard methods defined in the `java.lang.Object` class and `craterdog.core.Composite` interface. It defines the following methods:
 * `String toString()`
 * `String toString(String indentation)`
 * `S copy()`
 * `boolean equals(Object object)`
 * `int compareTo(S object)`
 * `int hashCode()`

