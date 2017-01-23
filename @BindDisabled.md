Default behaviour, for a @BindType annotated class is to persist every fields. To exclude a specific field from binding, just use @BindDisabled annotation on field.

This annotation affects bind to XML/JSON/etc, sharepreference and sqlite conversion.

Don't use with `allField = true`, otherwise an exception will be thrown during compilation.

```java
@BindType
public class Bean {
  public long id;

  @BindDisabled
  public String ignore;

  public String name;
}
```

In `Bean` definition, for example, `field` ignore will be excluded from every persist convertion.
