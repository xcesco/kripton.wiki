Have a look to the following query definition:

```java
// select student#name by id
@BindSqlSelect(jql="select name from CollegeStudent where id=:uid")
Student getStudent(int uid);

// select student#name by id
@BindSqlSelect(where="id=:uid")
Student getStudentById(int uid);

```



As you can notice, methods have a parameter named `uid`. This parameter is referred into the query by `:uid` placeholder. This can be done with all kind of query.

You can also use the format `${uid}` or `:{uid}`.