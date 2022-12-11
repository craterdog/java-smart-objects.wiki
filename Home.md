![Java Smart Objects](https://github.com/craterdog/java-smart-objects/blob/master/docs/images/einstein.jpg)

# THIS REPOSITORY HAS BEEN ARCHIVED AND IS NO LONGER SUPPORTED

### Java Smart Objects
The `java.lang.Object` class defines a core set of methods that all classes should implement.
Requiring each developer to implement these methods in each of their classes is tedious and
error prone.  Often the implementation of one or more of those methods gets copied from class
to class and if there is a bug in it, the bug is replicated as well. The goal of this project
is to define a "smarter" `SmartObject<S extends SmartObject<S>>` class that implements the
`java.lang.Comparable<T>` interface and provides canonical versions of each of the following
methods:

 * `String toString()` (formatted as a 'censored' JSON string)
 * `S copy()` (a type-safe version of clone())
 * `boolean equals(Object object)`
 * `int compareTo(S object)`
 * `int hashCode()`

Annotations that are part of this project make it possible for developers to annotate
sensitive attributes like passwords or SS numbers so that when the `toString()` method
is called it will _mask_ out the values stored in those sensitive attributes. This ensures
that log files containing the smart objects don't expose the sensitive attributes. The
following example class shows how to annotate sensitive attributes:
```java
    public class Customer extends SmartObject<Customer> {
        public String name;
        @Sensitive(type = "credit card", mask = Sensitive.MASK_CREDIT_CARD_NUMBER)
        public String cardNumber;
        @Sensitive(type = "email address", mask = Sensitive.MASK_EMAIL_ADDRESS)
        public String emailAddress;
        public DateTime lastPurchase;
    }
```

And the following output shows how an instance of the above class might be displayed:
```
{
  "name" : "Derk Norton",
  "cardNumber" : "1234-XXXX-XXXX-3456",
  "emailAddress" : "XXXXXXXXX@gmail.com",
  "lastPurchase" : "2014-12-12T22:32:00.602Z"
}
```

To begin using the _Crater Dog Technologies™_ Java Smart Objects, follow the links displayed in the sidebar to the right.

### Recognition
_Crater Dog Technologies™_ would like to recognize and thank the following
companies for their contributions to the development and testing of various
components within this project:

 * _Blackhawk Network_ (https://blackhawknetwork.com)
