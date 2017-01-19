## JSON format
The annotation `@BindType` allow to persist the class `User`
```java
@BindType
public class User {
  public String email;
  public String name;
  public String surname;
}
```

For default, `@BindType` annotation will bind all public fields and attribute with getter/setter.
JSON persistence context is the only available context for default, so you does not need to registry it.

Code to generate an JSON version of `User` instance class:

```java
BinderContext binderContext=KriptonBinder.jsonBind();
String result = binderContext.serialize(bean);
```

Generated JSON will be similar to:

```json
{
    "email": "dummy@test.org",
    "name": "Tonj",
    "surname": "Manero",
    "username": "1234
}
```
Kripton does not support (in current release) pretty printing, so output will be a inline JSON. I format JSON for readability reason.

Code to parse JSON and create a `User` instance:

```java
User user=binderContext.parse(result, User.class);
```
