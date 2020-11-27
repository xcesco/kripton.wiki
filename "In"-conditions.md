In some case, you need to create a `where condition` where a field has to be in a set. In SQL code:

```sql
SELECT id, name FROM city WHERE id in (:{dummy})
```

Kripton supports this situation: you can use a list of `String` or `long` values as query's parameter. Kripton will do the magic for us. An example

```java
@BindDao(City.class)
public interface DaoCity {
	
  @BindSqlSelect(where="id in (:{dummy})")
  List<City> selectAll2(@BindSqlParam("dummy") List<Long> args);
}
```
Kripton will translate this annotation in the following SQL:

```sql
select * from city where id in (?, ?, ?, ? ... )
```

The question mark will be generated at runtime considering the number of elements of `args` list parameter.

See the associated JUnit on [here](https://github.com/xcesco/kripton/tree/master/kripton-android-library/src/test/java/sqlite/feature/in).