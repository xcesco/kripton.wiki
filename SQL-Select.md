Given a Dao interface definition, it is possible to define a SQL SELECT operation by method's definition annotated by [@BindSqlSelect](@BindSqlSelect) annotation. An example:

```
// data model definition
public class CollegeStudent {
  public long id;
  public String name;
  public String surname;
}
```

```
// dao interface associated to CollegeStudent
@BindDao(CollegeStudent.class)
public interface CollegeStudentDao {
  // retrieve all student
  @BindSqlSelect(orderBy="name")
  List<CollegeStudent> getAllStudents();

  // retrieve all student from table student
  @BindSqlSelect(orderBy="name")
  List<CollegeStudent> getAllStudents();

  // retrieve all student from table student
  @BindSqlSelect
  ArrayList<CollegeStudent> getAllStudents();

  // select student#name by id
  @BindSqlSelect(where="select name from CollegeStudent where id=${uid}")
  Student getStudent(int uid);
}
```
