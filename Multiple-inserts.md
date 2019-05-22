This feature allows inserting a List of bean with a single DAO method. An example:

```java
@BindDao(Person.class)
public interface DaoPerson {
  @BindSqlInsert
  void insert(List<Person> bean);
}
```

With method `insert` you can insert many Person with a single method invocation.

