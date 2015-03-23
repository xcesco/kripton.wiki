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
An example of XML output is
```xml
<?xml version="1.0" encoding="utf-8"?><employee>
    <birthday>1965-07-11T23:56:28.946Z</birthday>
    <name>Tonj</name>
    <surname>Manero</surname>
    <tickets>1</tickets>
    <tickets>2</tickets>
    <tickets>4</tickets>
</employee>
```

### Attributes and value bind
For java class
```java
public class Employee {
  @Bind
  @BindXml(XmlType.ATTRIBUTE)
  public Date birthday;
	
  @Bind
  @BindXml(XmlType.ATTRIBUTE)
  public String name;

  @Bind
  @BindXml(XmlType.VALUE_CDATA)
  public String surname;

}
```
An example of JSON output is
```xml
<?xml version="1.0" encoding="utf-8"?>
<employee birthday="1965-07-11T23:57:58.160Z" name="Tonaaaaaaaaaaj"><![CDATA[Manero]]></employee>
```