The binding rules are defined through Java annotations. In this section there's a brief description of annotations defined in Kripton.

## Annotations for classes ##
You can decorate both class and field with generic and specific-format annotation. At class declaration's level it's possible to use the following annotation:

 - **[[@BindType|@BindType]]**: indicates class is binded. You have to use this annotation if you decorate same class with a specific-format binding annotation (i.e.: **@BindTypeXml**).
 - **[[@BindTable|@BindTable]]** (Android platform): allow to define database name binded to annotated Java class.
 - **[[@BindSharedPreferences|@BindSharedPreferences]]** (Android platform): allow to create a Shared Preference linked to annotated Java class.

## Annotations for interfaces ##

Kripton decorate interface to create SQLite database, DAO and its queries and SharedPreference.

 - **[[@BindDataSource|@BindDataSource]]** (Android platform): defines a data source based on SQLite database.
 - **[[@BindDao|@BindDao]]** (Android platform): defines a DAO to manage a specific database's table.

## Annotations for fields ##
You can decorate only fields. No setter or getter annotation is defined. You can decorate field regardless its accessor. The annotations are:

 - **[[@Bind|@Bind]]**: states field is binded. This contains generic information about field persistance.
 - **[[@BindAdapter|@BindAdapter]]**: allow to specify a custom type adapter for a specific field. For example, `@BindAdapter` can be used to persit a `Date `field as a `long`.
 - **[[@BindXml|@BindXml]]**: contains informations about xml-persistence of field. It make possible to define how transform field in xml: tag, attribute or value of parent tag.
 - **[[@BindColumn|@BindColumn]]**: for a Java bean persisted on a SQLite database, this annotation allows to specify table column's features of a specific fields.

## Annotations for (interface) methods ##
There are some interface method's annotations:

 - **[[@BindSqlSelect|@BindSqlSelect]]**: create a method to execute a SELECT SQL.
 - **[[@BindSqlInsert|@BindSqlInsert]]**: create a method to execute a INSERT SQL.
 - **[[@BindSqlUpdate|@BindSqlUpdate]]**: create a method to execute a UPDATE SQL.
 - **[[@BindSqlDelete|@BindSqlDelete]]**: create a method to execute a DELETE SQL.

## Annotations for (interface) method's parameters ##
There is only one annotations that you can use on method parameters:

 - **[[@BindSqlParam|@BindSqlParam]]**: allow to define SQL parameter name.
