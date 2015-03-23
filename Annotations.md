The binding rules are defined through java annotations. There are two kind of annotations:

 - **Generic binding annotation**: these annotations define binding features valid for all kind of persist format. For example **@BindType** belong to this category.
 - **Specific-format binding annotation**: these annotations define features valid for specific persist format. For example, **@BindTypeXml** is a specific-format annotation.

##Annotations for classes##
You can decorate both class and field with generic and specific-format annotation. At class declaration's level it's possible to use the following annotation:

 - **@BindType**: indicates class is binded. You have to use this annotation if you decorate same class with a specific-format binding annotation (i.e.: **@BindTypeXml**).
 - **@BindTypeXml**: indicates a root XML element. It allow to define specific features valid only for xml format. If you define this annotation without **@BindType**, an exception will be throw.
 - **@BindAllFields**: with this annotation, every field of this class will be binded. For xml format, every field is converted in a tag. This tag doesn't require **@BindType** thus it's a generic binding annotation. You don't need to specify **@Bind** for every field you want to persist. Only static and final fields are ignored.

##Annotations for fields##
You can decorate only fields. No setter or getter annotation is defined. You can decorate field regardless its accessor. The annotations are:

 - **@Bind**: states field is binded. This contains generic information about field persistance.
 - **@BindXml**: contains informations about xml-persistence of field. It make possible to define how transform field in xml: tag, attribute or value of parent tag. If you use this annotation, you need to specify **@Bind** for the same field.
