Sometimes you need to work with an immutable object. Kripton manages this kind of POJO. To be considered immutable a POJO must have a constructor with all fields and all properties only with getter. This works with Kotlin too.

```java
@BindType
public class Person {

  @BindSqlColumn("birth")
  @BindAdapter(adapter = DateAdapter.class)
  private Date birthDate;
 
  private long id;

  private String name;

  private String surname;

  /**
   * Constructor
   */
  public Person(long id, String name, String surname, Date birthDate) {
    super();
    this.id = id;
    this.name = name;
    this.surname = surname;
    this.birthDate = birthDate;
  }

  public Date getBirthDate() {
    return birthDate;
  }

  public long getId() {
    return id;
  }

  public String getName() {
    return name;
  }

  public String getSurname() {
    return surname;
  }

}
```