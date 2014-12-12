This page provides simple coding examples showing how to use each of the smart object classes:
 * [Censor](#censor)
 * [Sensitive](#sensitive)
 * [SmartObject](#smartobject)
 * [SmartObjectMapper](#smartobjectmapper)
 * [CensorshipModule](#censorshipmodule)

#### Censor
Here is an example showing how to use the `Censor` class directly to mask a value:
```java
    Censor censor = new Censor("*");  // use a star to mask the characters
    String ssNumber = "123-45-6789";
    String mask = "^\\d{1}(\\d{2})-(\\d{2})-(\\d{2})\\d{2}$";
    String maskedNumber = censor.process(ssNumber, mask);
    logger.info("The masked SS number is {}", maskedNumber);
```

The output would look like this:
```
The masked SS number is 1**-**-**89
```

#### Sensitive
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

#### SmartObject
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
    "lastPurchase" : "2014-04-11T04:01:14.139Z"
}
```

#### SmartObjectMapper
The `SmartObjectMapper` class can be used to output any object as JSON as follows:
```java
    SmartObjectMapper mapper = new SmartObjectMapper();
    HashMap<String, Date> map = new HashMap<>();
    map.put("name", "Sheldon Cooper");
    map.put("values", { "rock", "paper", "scissors", "lizard", "spock" });
    String json = mapper.writeValueAsString(map);
    logger.info("The JSON string is {}", json);
```

The resulting output string would look like this:
```
The JSON string is {
    "name" : "Sheldon Cooper",
    "values" : [
        "rock",
        "paper",
        "scissors",
        "lizard",
        "spock"
    ]
}
```

#### CensorshipModule
The following code example shows how to use the `CensorshipModule` to create a `SmartObjectMapper` that performs masking on all sensitive attributes:
```java
    SmartObjectMapper mapper = new SmartObjectMapper(new CensorshipModule());
    String json = mapper.writeValueAsString(customer);
    logger.info("The JSON string is {}", json);
```

Again, the resulting output would be as follows:
```
The JSON string is {
    "name" : "Derk Norton",
    "cardNumber" : "1234-XXXX-XXXX-3456",
    "emailAddress" : "XXXXXXXXX@gmail.com",
    "lastPurchase" : "2014-04-11T04:01:14.139Z"
}
```