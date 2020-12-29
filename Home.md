![logo](https://github.com/xcesco/wikis/blob/master/kripton/logo320_120.png)

[![Android Weekly](http://img.shields.io/badge/Android%20Weekly-%23301-2CB3E5.svg?style=flat)](http://androidweekly.net/issues/issue-301)
[![Android Arsenal](https://img.shields.io/badge/Android%20Arsenal-Kripton%20Persistence%20Library-orange.svg?style=flat)](https://android-arsenal.com/details/1/5149)
[![download](https://api.bintray.com/packages/xcesco/kripton/kripton-android-library/images/download.svg)](https://bintray.com/xcesco/kripton/kripton-android-library/_latestVersion)
[![maven central](https://maven-badges.herokuapp.com/maven-central/com.abubusoft/kripton/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.abubusoft/kripton)
[![test coverage](https://img.shields.io/codecov/c/github/xcesco/kripton/master.svg?style=flat-square)](https://codecov.io/gh/xcesco/kripton?branch=master)
[![Codacy Badge](https://api.codacy.com/project/badge/Grade/e2b62de5f47d4be3b87a4a4e69810ca6)](https://www.codacy.com/app/abubusoft/kripton?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=xcesco/kripton&amp;utm_campaign=Badge_Grade)
[![Project Stats](https://www.openhub.net/p/kripton-persistence-library/widgets/project_thin_badge.gif)](https://www.openhub.net/p/kripton-persistence-library)

**Kripton** provides for Android platform a simple and uniform way to manage the persistence of Java classes through the use of annotations and interfaces in different flavours:

* as SQLite [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping), implementing [DAO pattern](https://en.wikipedia.org/wiki/Data_access_object)
* as data format converter like JSON, XML, (Java) properties, CBOR, YAML, SMILE
* as typed Shared Preference
* as an add-on for [Retrofit library](http://square.github.io/retrofit/) to create REST service client.

For the Android platform, all kind of persistence mechanism is supported. For generic Java platform, only data format converter and the Retrofit add-on is available.

Kripton uses the power of annotation processors that allows creating java classes persistence code simply with annotations. There are many other libraries that do this, but Kripton allows to persists java object in different ways with a uniform and coherent set of annotation and mechanism.

Kripton was built to be **SIMPLE** and **FAST**. How it is SIMPLE will be shown in this documentation. How it is FAST is showed in [[Benchmarks|Benchmarks]], which show that KRIPTON is one (maybe the first) JSON persistence binder for ANDROID!

Performance is gained thanks to annotation processing and [Jackson library](https://github.com/FasterXML/jackson).

# Supported platforms
The official supported platform is Android. You can also use Kripton on generic Java environment but only for data format and retrofit features.

# Supported languages
**Kripton is written in Java. It can also be used with Kotlin.**

# Configuration for gradle
For the Android platform, you can work both with Java and Kotlin languages:

Setup in Gradle for Java:
```gradle
apply plugin: 'com.android.application'

android {
   ...
}

dependencies {
    annotationProcessor "com.abubusoft:kripton-processor:7.0.0"
    implementation "com.abubusoft:kripton:7.0.0"
    ...
}
```

Setup in Gradle for Kotlin:

```gradle
apply plugin: 'com.android.application'

apply plugin: 'kotlin-kapt'
apply plugin: 'kotlin-android'
apply plugin: 'kotlin-android-extensions'

android {
   ...
}

dependencies {
    kapt "com.abubusoft:kripton-processor:7.0.0"
    implementation "com.abubusoft:kripton-android-library:7.0.0"
    ...
}
```
