This is the key annotation for Kripton. It is used to generate for annotated Java classes a `BinderMapper`.

### Parameters
Defined parameters are:

* **value**: name of the element. For XML it's the tag name. For JSON it has no use. For Property format it's the name of property.
* **allFields**: All fields are binded, for each kind of binding.

### Description
When a Java class is annotated by @Bind annotation, a class mapper will be created by Kripton Annotation Processor. For the class `Friend`:

```java
@BindType
public class Image {
  public String id;
  public String format;
  public String url;
  public String description;
}
```

The annotation processor will generate `FriendBindMap`:

```java
@BindMap(Image.class)
public class ImageBindMap extends AbstractMapper<Image> {
  @Override
  public int serializeOnJackson(Image object, JsonGenerator jacksonSerializer) throws Exception {
    ...
  }

  @Override
  public int serializeOnJacksonAsString(Image object, JsonGenerator jacksonSerializer) throws Exception {
    ...
  }

  @Override
  public void serializeOnXml(Image object, XMLSerializer xmlSerializer, int currentEventType) throws Exception {
    ...
  }

  @Override
  public Image parseOnJackson(JsonParser jacksonParser) throws Exception {
    ...
  }

  @Override
  public Image parseOnJacksonAsString(JsonParser jacksonParser) throws Exception {
    ...
  }

  @Override
  public Image parseOnXml(XMLParser xmlParser, int currentEventType) throws Exception {
    ...
  }
}
```