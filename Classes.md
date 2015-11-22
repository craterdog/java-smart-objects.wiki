The following concrete classes are used in the implementation of smart objects.

#### `Censor`
This concrete class performs the masking function on a specified string value using a specified mask. It defines the following methods:
 * `String process(String value, String mask)`

#### `CensorshipModule` extends `SimpleModule`
This class is a Jackson module that can be added to an object mapper to handle the masking of
sensitive attributes during string serialization. Any string attributes that are annotated with
the `@Sensitive(mask="some pattern")` annotation will be masked accordingly.
