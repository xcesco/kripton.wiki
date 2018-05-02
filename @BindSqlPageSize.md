This annotation is used, in SQL select method in a DAO definition, to define at runtime the page size for a query with a paginated result.

```java
@BindSqlSelect(orderBy="name")
PaginatedResult<Person> select(@BindSqlPageSize int pageSize);
```

The type parameter can be `int` or `long`.
