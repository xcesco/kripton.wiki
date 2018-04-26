Given a Dao interface definition, it is possible to define a SQL SELECT operation by method's definition annotated by [@BindSqlSelect](@BindSqlSelect) annotation. An example:

```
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

  // select student by id
  @BindSqlSelect(where="id=${uid}")
  Student getStudent(int uid);
}
```