It's time for some examples of JSON and XML binding. When you create binder you can specify if binders have pretty print or simply write out text without formatting before.

To have a JSON writer with pretty format, just write code like this:

```java
BinderWriter writer=BinderFactory.getJSONWriter(Options.build().indent(true));
```

To have a XML writer with pretty format, just write code like this:

```java
BinderWriter writer=BinderFactory.getXMLWriter(Options.build().indent(true));
```