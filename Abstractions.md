The following abstract classes are used in the implementation of smart objects.

#### `SmartObject`
This abstract class defines the canonical implementations of the standard methods defined in the `java.lang.Object` class. It defines the following methods:
 * `String toString()`
 * `boolean equals(Object object)`
 * `int hashCode()`
 * `<S extends SmartObject> S copy()`

