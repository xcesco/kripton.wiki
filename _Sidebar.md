# Table of Contents

* [[Introduction|Home]]
* [[Goals & Features|Features]]
* [[Kotlin|Kotlin Support]]
* [[Immutable or Mutable Pojo|Immutable and mutable Pojo]]
* [[Annotation Processor Args|Annotation Processor Arguments]]
* [[Credits|Credits]]
* [[Articles|Articles]]
* [[Benchmarks|Benchmarks]]
  * [[JSON converter|PerformanceJSON]]
  * [[SQLite ORM|Benchmarks for SQLite ORM]]
    * [[Android 7.1.1|Nexus 6 (Android 7.1.1)]]
    * [[Android 6.0.1|Galaxy J5 (Android 6.0.1)]]
    * [[Android 5.0.1|Nexus 10 (Android 5.0.1)]]
    * [[Android 4.4.4|Mi pad (Android 4.4.4)]]
* [[Setup|IDE configuration]]
  * [[Android Studio|Android Studio configuration]]
  * [[Annotation Processor Options|Annotation Processor Arguments]]
  * [[Proguard|Proguard configuration]]
  * [[Maven|Maven configuration]]
* [[Tutorial|Tutorial]]
* [[Usage|Usage]]
* [[Dependencies and inspirations|Dependencies and inspirations]]
* [[Stackoverflow|Stackoverflow]]

## [[Supported data format|Data format]]
* [[JSON|Persist in JSON format]]
* [[XML|Persist in XML format]]
* [[YAML|Persist in YAML format]]
* [[(Java) Properties|Persist in (Java) Properties]]
* [[CBOR|Persist in CBOR format]]

## [[SQLite ORM|Persist on SQLite]] 
* [[Data model, DAOs and data source|Data model, DAOs and data source]]
* [[Data source options|Data source options]]
* [[SQLCipher and SQLite support|SQLCipher and SQLite support]]

### Query definition

* [[JQL|JQL]]
* [[Compact and explicit mode|Compact and explicit mode]]
* [[Parameters|SQL Parameters]]
* [[SQL Select|SQL Select]] 
  * [["In" conditions|"In" conditions]]
  * [[Select projection on arbirtraty POJO|Select projection on arbirtraty POJO]]
* [[SQL Insert|SQL Insert]]
  * [[Multiple inserts|Multiple inserts]]
* [[SQL Update|SQL Update]]
* [[SQL Delete|SQL Delete]]

### Features
* [[Documentation|Documentation and generated source]]
* [[SQL logging|SQL logging]]
* [[Data source options|Data source options]]
* [[Indices|Indices]]
* [[SQL Type adapter|SQL Type adapter]]
* [[Global SQL Type adapter|Global SQL Type adapter]]  
* [[Constraints|SQLite ORM Constraints]]
* [[Live data: welcome Architectural components!!|Live data]]
* [[Paged Live data|Paged Live Data]]
* [[Dynamic parts|Dynamic parts]]
* [[Transactional and batch operations|Transactional and batch operations]]
* [[Async Transactional and batch operations|Async Transactional and batch operations]]
* [[Global transaction|Global transaction]]
* [[Support for immutable POJO|Support for immutable POJO]]
* [[Generate Content provider|Content provider]]
* [[Generate Database schema generation|Generate schemas]]
* [[Database migration|Database migration]]

### Relations
  * [[Use of @BindSqlChildSelect child selects|Use of @BindSqlChildSelect child selects]]
  * [[One to one|One to one]] 
  * [[One to many|One to many]]
  * [[Many to many|Many to many]]

### Multithread supports
* [[Generate AsyncTask|Generate AsyncTask]]
* [[RX Support|Reactive programming with RxJava Support]]
* [[Samples|SQLite samples]]

## [[SharedPreferences|Persist with SharedPreferences]]

## [[REST web service (with Retrofit)|Persist on the network (with Retrofit)]]
* [[Manage charset problems|Manage charset problems]]

## Modularization
* [[Which JAR?|Which JAR?]]

## [[Annotations|Annotations]]

### Annotations for data convertion

* [[Bind|@Bind]]
* [[BindAdapter|@BindAdapter]]
* [[BindDisabled|@BindDisabled]]
* [[BindType|@BindType]]
* [[BindXml|@BindXml]]
* [[BindXmlNamespace|@BindXmlNamespace]]
* [[BindXmlType|@BindXmlType]]
* [[BindTypeVariables|@BindTypeVariables]]

### Annotations for SQLite ORM

* [[BindSqlColumn|@BindSqlColumn]]
* [[BindContentProvider|@BindContentProvider]]
* [[BindContentProviderEntry|@BindContentProviderEntry]]
* [[BindContentProviderPath|@BindContentProviderPath]]
* [[BindDao|@BindDao]]
* [[BindDaoMany2Many|@BindDaoMany2Many]]
* [[BindDataSource|@BindDataSource]]
* [[BindDataSourceOptions|@BindDataSourceOptions]]
* [[BindDataSourceUpdateTask|@BindDataSourceUpdateTask]]
* [[BindIndex|@BindIndex]]
* [[BindSqlRelation|@BindSqlRelation]]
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
* [[BindSqlType|@BindSqlType]]
* [[BindSqlTransaction|@BindSqlTransaction]]

### Annotations for shared preferences

* [[BindPreference|@BindPreference]]
* [[BindPreferenceAdapter|@BindPreferenceAdapter]]
* [[BindSharedPreferences|@BindSharedPreferences]]




