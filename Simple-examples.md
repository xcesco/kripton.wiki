Consider the follow java class definition:

```java
@BindType
public class User  {
    public String email;
    public String name;
    public String surname;
    public String username;
}
```
## Xml and Json format
The annotation @BindType allow to persist the class User in the follow xml format

```xml
<?xml version="1.0" encoding="utf-8"?>
<user>
    <email>dummy@test.org</email>
    <name>Tonj</name>
    <surname>Manero</surname>
    <username>1234</username>
</user>
```

And in the follow json format

```json
user>
    <email>dummy@test.org</email>
    <name>Tonj</name>
    <surname>Manero</surname>
    <username>1234</username>
</user>
```
