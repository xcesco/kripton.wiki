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

### Explicit bind
For java class
```java
public class Employee {

	@Bind
	public Date birthday;
	
	@Bind
	public String name;

	@Bind
	public String surname;
}
```
An example of JSON output is
```json
{
    "birthday": "1965-07-11T23:39:59.856Z",
    "name": "Tonj",
    "surname": "Manero"
}
```