When a class is converted to a table, the name of table is obtained from Java class name with a upper camel to Lower under score convertion. For example `SayHello` class name will be transformed in `say_hello` table name.

This annotation allow to specify the name of the associated table associated to a Java class. Note that specified name will be transformed like a Java class name.

Take this class

```java
@BindType
@BindTable("ws_bean")
public class Bean05 {

  @BindColumn(columnType = ColumnType.PRIMARY_KEY)
  protected long pk;
	
  protected long number;
	
  protected String text;
	
  protected byte[] content;
	
  protected Date creationTime;
}
```

Its associated table name is `ws_bean`.

### Attributes
* **indexes**: allows defining generic indexes on the table.
* **name**: name of the table.
* **uniqueIndexes **: defines the unique indexes on the table.
