The binding rules are defined through java annotations. Those annotations are used either for JSON than for XML rapresentation. Some attributes of the annotations are useless for XML rapresentation and others are useless for JSON. We see them next.

At class declaration's level it's possible to use the following annotation:

 - **BindDefault**: indicates that every field of the class (and its parent classes) are mapped in JSON/XML element. If you use this annotation, it is not necessary to use other annotations on fields.
 - **BindRoot**: indicates a root XML/JSON element.

At field level you can use the following annotations:

 - **BindElement**: map a POJO field to an XML/JSON element
 - **BindAnnotation**: map a POJO field to an XML attribute or a JSON element with **'@'** prefix in the name.
 - **BindValue**: map a POJO field to an XML value. For JSON, this annotation create an element with name **__ value __** .
 - **BindOrder**: specifies the order of pojo field during mapping.