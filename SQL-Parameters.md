Have a look to the following query definition:

```java
// select student#name by id
@BindSqlSelect(where="select name from CollegeStudent where id=:uid")
Student getStudent(int uid);
```

As you can notice, the method has a parameter named `uid`. This parameter is referred in the query by `:uid` placeholder. This can be done with all kind of query.

You can also use the format `${uid}` or `:{uid}`.