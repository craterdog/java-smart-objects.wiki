This page provides simple coding examples showing how to use each of the smart object classes:
 * [Censor](#censor)
 * [Sensitive](#sensitive)
 * [SmartObject](#smartobject)

### Censor
Here is an example showing how to use the `Censor` class directly to mask a value:
```java
    Censor censor = new Censor('*');  // use a star to mask the characters
    String ssNumber = "123-45-6789";
    String mask = "^\\d{1}(\\d{2})-(\\d{2})-(\\d{2})\\d{2}$";
    String maskedNumber = censor.process(ssNumber, mask);
    logger.info("The masked SS number is {}", maskedNumber);
```

The output would look like this:
```
The masked SS number is 1**-**-**89
```

### Sensitive
Here is an example showing how to use the `@Sensitive` annotation to mark attributes as sensitive:
```java
public class Customer extends SmartObject {
    public String name;
    @Sensitive(type = "credit card", mask = Sensitive.MASK_CREDIT_CARD_NUMBER)
    public String cardNumber;
    @Sensitive(type = "email address", mask = Sensitive.MASK_EMAIL_ADDRESS)
    public String emailAddress;
    public DateTime lastPurchase;
}
```

### SmartObject
Here is some code that shows how to use the `Customer` smart object class defined above:
```java
    Customer customer = new Customer();
    customer.name = "Derk Norton";
    customer.cardNumber = "1234-5678-9012-3456";
    customer.emailAddress = "craterdog@gmail.com";
    customer.lastPurchase = new DateTime();
    logger.info("The customer information is {}", customer);
```

The resulting output string would look like this:
```
The customer information is {
  "name" : "Derk Norton",
  "cardNumber" : "1234-XXXX-XXXX-3456",
  "emailAddress" : "XXXXXXXXX@gmail.com",
  "lastPurchase" : "2014-12-12T22:32:00.602Z"
}
```
