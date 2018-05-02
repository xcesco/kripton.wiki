Usually, queries are defined at compile time with DAO's method annotated with `@BindSqlSelect`. The only thing that you can pass to queries are the parameters.

In some cases, it can be very useful to modify SQL at runtime, just to reduce number of methods to define SQL SELECT. Kripton allows to define SQL queries specifing that a part of SELECT will be defined at runtime.

Just remember, at compile time Kripton work with [JQL](JQL), at runtime with SQL.

```java
@BindSqlSelect(jql="select * from person where id=${id} #{ DYNAMIC_WHERE } #{ DYNAMIC_WHERE } #{DYNAMIC_ORDER_BY}")
List<Person> select(long id, @BindSqlDynamicWhere String where, @BindSqlDynamicOrderBy String orderBy);
```

The dynamic parts can be defined with `#{DYNAMIC_WHERE}` and  `#{DYNAMIC_ORDER_BY}`. The first one define where conditions. The second one, the ORDER BY statement. It is possible to use them both in a compact an explicit queries.

```java
{
  ...  
  List<Person> list = dataSource.getPersonDAO().selectOne("nam", "name like 'name%'", "name asc");
}
```

You can use [@BindSqlDynamicWhereParams](@BindSqlDynamicWhereParams) to define arguments. In this case, if you need to pass to dynamic parts some arguments, in SQL just use `?`. ***Remember that only String[] parameter can be marked as BindSqlDynamicWhereParams***.

### Security info
If you are planning to use `dynamic parts`, just remember that is not a good idea to take info from UI and pass them directly into SQL. This is to prevent [SQL injection](https://it.wikipedia.org/wiki/SQL_injection).