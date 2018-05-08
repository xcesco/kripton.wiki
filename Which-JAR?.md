Kripton is composed by different modules or artifacts (JARS). Every modules is a model (JAR file).

![deployment](https://github.com/xcesco/wikis/blob/master/kripton/modules.svg)

Legend:

 - **kripton**: allows to persist POJO in JSON and XML persistence. If you want to use different data format, you need also to include:
   * kripton-dataformat-smile: for SMILE format
   * kripton-dataformat-yaml: for YAML format
   * kripton-dataformat-properties: for (Java) Properties format
   * kripton-dataformat-cbor: for CBOR format
 - **kripton-android-library**: This library includes all other library needed to persist Java objects in different ways.
 - **kripton-retrofit-converter**: allow to integrate Kripton and Retrofit.
 - **kripton-orm**: it allows to store data on SQLite database
 - **kripton-shared-preferences**: insert data into share preference
 - **kripton-integration-test**: allows to test database migration and schema verification