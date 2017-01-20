## (Java) Properties format
The annotation `@BindType` allows to persist Java class instance. For `User` class
```java
@BindType
public class User {
  public String email;
  public String name;
  public String surname;
}
```
When it is converted by Kripton, it will be converted in a (Java) Property representation similar to:
```property
email=dummy@test.org
name=Tonj
surname=Manero
username=1234
```

As default behaviour, `@BindType` annotation persists all public fields and attribute with getter/setter.

It's supposed that you already include `kripton-android-library` or `kripton-library` in your dependencies.

Before serialize/deserialize java object in YAML format, you need to include `kripton-dataformat-yaml` in project's dependency via maven:
```xml
<dependency>
  <groupId>com.abubusoft</groupId>
  <artifactId>kripton-dataformat-properties</artifactId>
  <version>1.5.0</version>
</dependency>
```
Or via gradle
```gradle
compile 'com.abubusoft:kripton-dataformat-yaml:1.5.0'
```
Moreover, you need to registry the YAML context:
```java
KriptonBinder.registryBinder(new KriptonPropertiesContext());
```

### Serialize from Java bean instance
Code to generate an (Java) properties version of `User` instance class:
```java
BinderContext binderContext=KriptonBinder.bind(BinderType.PROPERTIES);
String result = binderContext.serialize(bean);
```

### Parse to Java bean instance
Code to parse (Java) Properties and create a `User` instance:

```java
BinderContext binderContext=KriptonBinder.bind(BinderType.PROPERTIES);
User user=binderContext.parse(result, User.class);
```