This annotation allows customizing XML persistence of java beans. 

Attributes
Defined attributes are:
* **namespaces**: set of namespace defined and used for the element. Note that it is used only if annotated bean is used as root of persistence.

### How it is used
An example: 

```java
@BindTypeXml(namespaces={@BindXmlNamespace(name="tool", value="http://www.android.com")}
public class Image {
  public String id;
  public String format;
 
  @BindXml(namespace="tool")
  public String url;
  public String description;
 }
``` 
