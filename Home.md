![logo](https://github.com/xcesco/wikis/blob/master/kripton/logo320_120.png)

[![API](https://img.shields.io/badge/API-16%2B-blue.svg?style=flat)](https://android-arsenal.com/api?level=16)
[![download](https://api.bintray.com/packages/xcesco/kripton/kripton-android-library/images/download.svg)](https://bintray.com/xcesco/kripton/kripton-android-library/_latestVersion)
[![maven central](https://maven-badges.herokuapp.com/maven-central/com.abubusoft/kripton/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.abubusoft/kripton)
[![Android Arsenal](https://img.shields.io/badge/Android%20Arsenal-Kripton%20Persistence%20Library-orange.svg?style=flat)](https://android-arsenal.com/details/1/5149)

**Kripton** provides for Android platform a simple and uniform way to manage the persistence of Java classes through the use of annotations and interfaces in different flavours:

* as SQLite [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping), implementing [DAO pattern](https://en.wikipedia.org/wiki/Data_access_object)
* as data format converter like JSON, XML, (Java) properties, CBOR, YAML, SMILE
* as typed Shared Preference
* as an add-on for [Retrofit library](http://square.github.io/retrofit/) to create REST service client.

For Android platform, all kind of persistence mechanism is supported. For generic Java platform, only data format converter and the Retrofit add-on is available.

Kripton uses the power of annotation processors that allows creating java classes persistence code simply with annotations. There are many other libraries that do this, but Kripton allows to persists java object in different ways with a uniform and coherent set of annotation and mechanism.

Kripton was built to be **SIMPLE** and **FAST**. How it is SIMPLE will be shown in this documentation. How it is FAST is showed in [[Benchmarks|Benchmarks]], which show that KRIPTON is one (maybe the first) JSON persistence binder for ANDROID!

Performance is gained thanks to annotation processing and [Jackson library](https://github.com/FasterXML/jackson).

# Supported platforms
There are two platforms: the Android environment and generic Java environment. For each platform, there is a version of the library.

For generic Java platform use:

```xml
<!-- https://mvnrepository.com/artifact/com.abubusoft/kripton -->
<dependency>
    <groupId>com.abubusoft</groupId>
    <artifactId>kripton</artifactId>
    <version>4.0.0</version>
</dependency>
```

For Android platform (in gradle style):

```gradle
annotationProcessor 'com.abubusoft:kripton-processor:4.0.0'
implementation 'com.abubusoft:kripton-android-library:4.0.0'
```
