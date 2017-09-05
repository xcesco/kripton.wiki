The binding rules are defined through Java annotations. In this section there's a brief description of annotations defined in Kripton.

## Annotations for classes ##
You can decorate both class and field with generic and specific-format annotation. At class declaration's level it's possible to use the following annotation:

 - **[[@BindType|@BindType]]**: allows to Kripton to manage a POJO. Given a class <name> generate a <name>PersonBindMap class..
 - **[[@BindTable|@BindTable]]** (Android platform): allows to customize table generation associated to class.
 - **[[@BindSharedPreferences|@BindSharedPreferences]]** (Android platform): allow to create a Shared Preference linked to annotated Java class.

## Annotations for interfaces ##

Kripton decorate interface to create SQLite database, DAO, content provider and SharedPreference.

 - **[[@BindDataSource|@BindDataSource]]** (Android platform): defines a data source based on SQLite database.
 - **[[@BindDao|@BindDao]]** (Android platform): defines a DAO to manage a specific database's table.
 - **[[@BindContentProvider|@BindContentProvider]]**: used to generated a content provider starting from data source declaration. Given an interface <dummy>DataSource, it will generate <dummy>ContentProvider class.
 - **[[@BindContentProviderEntry|@BindContentProviderEntry]]**: allow to use a specific DAO method in the generated content provider implementation.


## Annotations for fields ##
You can decorate only fields. No setter or getter annotation is defined. You can decorate field regardless its accessor. The annotations are:

 - **[[@Bind|@Bind]]**: allow to customize field’s persistence on file system.
 - **[[@BindDisabled|@BindDisabled]]**: disable field’s persistence.
 - **[[@BindAdapter|@BindAdapter]]**: allow to define which TypeAdapter use for a specific field. For example, `@BindAdapter` can be used to persit a `Date `field as a `long`.
 - **[[@BindXml|@BindXml]]**: contains informations about xml-persistence of field. It make possible to define how transform field in xml: tag, attribute or value of parent tag.
 - **[[@BindColumn|@BindColumn]]**: allows to customize field persistence as table’s column.
 - **[[@BindPreference|@BindPreference]]**: to customize field persistence as preference.

## Annotations for (interface) methods ##
There are some interface method's annotations:

 - **[[@BindSqlSelect|@BindSqlSelect]]**: bind a DAO interface’s method to a SELECT SQL statement.
 - **[[@BindSqlInsert|@BindSqlInsert]]**: bind a DAO interface’s method to an INSERT SQL statement.
 - **[[@BindSqlUpdate|@BindSqlUpdate]]**: bind a DAO interface’s method to an UPDATE SQL statement.
 - **[[@BindSqlDelete|@BindSqlDelete]]**: bind a DAO interface’s method to a DELETE SQL statement.
 - **[[@BindContentProviderPath|@BindContentProviderPath]]**: allow to specify path in a content provider path for a DAO.


## Annotations for (interface) method's parameters ##
There is only one annotations that you can use on method parameters:

 - **[[@BindSqlParam|@BindSqlParam]]**: allow to define SQL parameter name.
 - **[[@BindSqlDynamicWhere|@BindSqlDynamicWhere]]**: allow to use a DAO’s method parameter as dynamic part of where clauses in SQL associated to method.
 - **[[@BindSqlDynamicWhereParams|@BindSqlDynamicWhereParams]]**: allow to use a DAO’s method parameter as dynamic parameters of where clauses in SQL associated to method.
 - **[[@BindSqlDynamicOrderBy|@BindSqlDynamicOrderBy]]**: allows to use a DAO’s method parameter as dynamic part of order by clauses in SQL associated to method.
 - **[[@BindSqlPageSize|@BindSqlPageSize]]**: marks a parameter as pageSize for SQL results.


