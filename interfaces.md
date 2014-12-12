The following UML diagram shows a high-level overview of the java smart object interfaces.

![Java Smart Object Interfaces](https://github.com/craterdog/java-smart-objects/blob/master/docs/images/InterfacesOverview.png)

 For a more detailed view of the model, click [here](https://raw.githubusercontent.com/craterdog/java-smart-objects/master/docs/images/Interfaces.png).

#### `UseToStringAsValueMixin`
This interface tells Jackson to use the `toString()` method to generate the JSON value for instances of objects that implement this interface. It defines the following methods:
 * `String toString()`

