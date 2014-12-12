The following interfaces are used in the implementation of smart objects.

#### `UseToStringAsValueMixin`
This interface tells Jackson to use the `toString()` method to generate the JSON value for instances of objects that implement this interface. It defines the following methods:
 * `String toString()`

