# Table of Contents

* [[Introduction|Home]]
* [[Features|Features]]
* [[Credits|Credits]]
* [[Benchmarks|Benchmarks]]
  * [[JSON converter|PerformanceJSON]]
  * [[SQLite ORM|Benchmarks for SQLite ORM]]
    * [[Android 7.1.1|Nexus 6 (Android 7.1.1)]]
    * [[Android 6.0.1|Galaxy J5 (Android 6.0.1)]]
    * [[Android 5.0.1|Nexus 10 (Android 5.0.1)]]
    * [[Android 4.4.4|Mi pad (Android 4.4.4)]]
* [[Support Kripton|Support Kripton]]
* [[Setup|IDE configuration]]
  * [[Android Studio|Android Studio configuration]]
  * [[Proguard|Proguard configuration]]
  * [[Maven|Maven configuration]]
* [[Tutorial|Tutorial]]
* [[Usage|Usage]]
* [[Dependencies and inspirations|Dependencies and inspirations]]

## [[Supported data format|Data format]]
* [[JSON|Persist in JSON format]]
* [[XML|Persist in XML format]]
* [[YAML|Persist in YAML format]]
* [[(Java) Properties|Persist in (Java) Properties]]
* [[CBOR|Persist in CBOR format]]

## [[SQLite ORM|Persist on SQLite]] 
* [[Data model, DAOs and data source|Data model, DAOs and data source]]
* [[Data source options|Data source options]]

### Query definition

* [[SQL Select|SQL Select]]
  * [[Select collection|Select collection]]
  * [[Select scalar|Select scalar]]
  * [[Select paginated result|Select paginated result]]
  * [[Select cursor|Select cursor]]
  * [[Select listener|Select listener]]
* [[SQL Insert|SQL Insert]]
* [[SQL Update|SQL Update]]
* [[SQL Delete|SQL Delete]]

### Basic features
* [[SQL Type adapter|SQL Type adapter]]
* [[Global SQL Type adapter|Global SQL Type adapter]]  
* [[Generate schemas|Generate schemas]]
* [[Constraints|SQLite ORM Constraints]]
* [[SQL logging|SQL logging]]
* [[JQL|JQL]]
* [[Dynamic parts|Dynamic parts]]
* [[Query execution, transaction and batch|Query execution, transaction and batch]]
* [[Indexes|Indexes]]
* [[Generate Asynctask|Asynctask]]
* [[Generate Content provider|Content provider]]
* [[Generate schema|Schema]]
* [[Database migration|Database migration]]

### Relations
  * [[Use of @BindSubSelect|Use of @BindSubSelect]]
  * [[One to one|One to one]] 
  * [[One to many|One to many]]
  * [[Many to many|Many to many]]

### Advanced features
* [[RX Support|Reactive programming with RxJava Support]]
* [[Live data: welcome Architectural components|Live data]]
* [[SQL Advanced features|SQL Advanced features]]
* [[Samples|SQLite samples]]

## [[SharedPreferences|Persist with SharedPreferences]]

## [[REST web service (with Retrofit)|Persist on network (with Retrofit)]]

## [[Modularization|Modularization]]
* [[Which JAR?|Which JAR?]]

## [[Annotations|Annotations]]

### Annotations for data convertion

* [[Bind|@Bind]]
* [[BindAdapter|@BindAdapter]]
* [[BindDisabled|@BindDisabled]]
* [[BindType|@BindType]]
* [[BindXml|@BindXml]]
* [[BindTypeVariables|@BindTypeVariables]]

### Annotations for SQLite ORM

* [[BindColumn|@BindColumn]]
* [[BindContentProvider|@BindContentProvider]]
* [[BindContentProviderEntry|@BindContentProviderEntry]]
* [[BindContentProviderPath|@BindContentProviderPath]]
* [[BindDao|@BindDao]]
* [[BindDaoMany2Many|@BindDaoMany2Many]]
* [[BindDataSource|@BindDataSource]]
* [[BindDataSourceOptions|@BindDataSourceOptions]]
* [[BindDataSourceUpdateTask|@BindDataSourceUpdateTask]]
* [[BindIndex|@BindIndex]]
* [[BindRelation|@BindRelation]]
* [[BindSqlAdapter|@BindSqlAdapter]]
* [[BindSqlChildSelect|@BindSqlChildSelect]]
* [[BindSqlDelete|@BindSqlDelete]]
* [[BindSqlDynamicOrderBy|@BindSqlDynamicOrderBy]]
* [[BindSqlDynamicWhere|@BindSqlDynamicWhere]]
* [[BindSqlDynamicWhereParams|@BindSqlDynamicWhereParams]]
* [[BindSqlInsert|@BindSqlInsert]]
* [[BindSqlPageSize|@BindSqlPageSize]]
* [[BindSqlParam|@BindSqlParam]]
* [[BindSqlSelect|@BindSqlSelect]]
* [[BindSqlUpdate|@BindSqlUpdate]]
* [[BindTable|@BindTable]]

### Annotations for shared preferences

* [[BindPreference|@BindPreference]]
* [[BindPreferenceAdapter|@BindPreferenceAdapter]]
* [[BindSharedPreferences|@BindSharedPreferences]]




