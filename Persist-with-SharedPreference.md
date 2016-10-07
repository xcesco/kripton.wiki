To persist beans with SharedPreference, we need to create an container class which rapresents the sharedpreference will persist beans.

Kritpon uses an annotation processor to generate boilerplate code necessary to interact with shared preferences.

The bean to persist with SQLite database is defined in this manner:

```java
@BindType
public class User  {
    public long id;
    public String email;
    public String name;
    public String surname;
    public String username;
}
```

The share preferences definition is done with a simple class:

```java
@BindSharedPreferences
public class SecurityPreferences {
	public User user;
}
```

The Kripton Annotation Processor will generate for us `BindSecurityPreferences` to work with shared preferences. In this way, after run kripton annotation processor, to work with shared preferences we will write:

```java
final User bean=new User();
...
BindSecurityPreferences security=BindSecurityPreferences.instance();
security.edit().putUser(bean).commit();	
```
