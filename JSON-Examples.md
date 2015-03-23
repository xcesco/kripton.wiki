### Use @BindAllFields
For java class 
```java
@BindAllFields
public class Employee {
  public Date birthday;	
  public String name;
  public String surname;	
  public int[] tickets;
}
```
An example of JSON output is
```json
{
    "birthday": "1965-07-11T23:32:02.811Z",
    "name": "Tonj",
    "surname": "Manero",
    "tickets": [
        1,
        2,
        4
    ]
}
```
