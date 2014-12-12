The following annotation definitions are used in the implementation of smart objects.

#### `Sensitive`
This annotation tells the `CensorshipSerializer` class when an attribute should be masked during serialization. It defines the following annotation attributes:
 * `String type` - an optional attribute that can be used to determine how a sensitive attribute should be encrypted
 * `String mask` - the regular expression describing how to mask this type of sensitive attribute
 * `char character` - the character to be used in to mask out sensitive characters (default is `'X'`)

It also defines constants for the following common masks:
 * `MASK_PASSWORD`
 * `MASK_EMAIL_ADDRESS`
 * `MASK_PHONE_NUMBER`
 * `MASK_CREDIT_CARD_NUMBER`
 * `MASK_SSN`

