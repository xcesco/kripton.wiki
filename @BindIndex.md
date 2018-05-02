Annotation used to define table's indexes. It can be used in [@BindTable](@BindTable) annotation.

### Attributes
* **value**: an array of fields used for index definition. ***You must use field name: Kripton will translate field names in column names at compile time***. Every field can be followed by `asc` or `desc` keyword. Follow this [link](https://www.sqlite.org/lang_createindex.html) for more information.
* **unique**: if true, it defines the index as a unique index: the index cannot have the same value for different rows.

### Usage

```java
@BindType
@BindTable(
  indexes= {
    @BindIndex({"birthCity", "birthDay desc"}),
    @BindIndex({"surname"}),
    @BindIndex(value={"name","surname", "date desc"}, unique=true )
  }
)
public class Person {
  ...
}
```