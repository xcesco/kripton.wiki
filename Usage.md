#Usage
There are two artifact you can use: one is for android platform and one for generic java platform. In the following sections, we'll see how to use artifacts in your projects.

### Prerequisite ###
Kripton is build over JDK 1.7.


## Android Library ##
In this section we will see how to use **kripton-android-library** in android projects. The gradle configuration is tested over **Android Studio 1.0**. The "android library mode" is tested in **Eclipse IDE**.

### Gradle ###
In this configuration included necessary configuration to include source code too. First step is to include in file
**build.gradle** of project the plugin and its repository to read source:

```gradle
buildscript {
    repositories {
		...
        maven {
            url 'https://raw.github.com/xujiaao/mvn-repository/master/releases'
        }
        ...

    }
    dependencies {
        ...
        classpath 'com.github.xujiaao:aarLinkSources:1.0.0'
        ...
    }
}
...
```
The second step is include in gradle configuration file of the module with kripton dependency:

```gradle
...
android {
    ...
        }
    ...
}
...

apply plugin: 'aar-link-sources'

dependencies {
	...
    compile 'com.abubusoft:kripton-android-library:1.0.0@aar'
    aarLinkSources 'com.abubusoft:kripton-android-library:1.0.0:sources@jar'
    ...
}
```

### Android Library ###
To use kripton library like an android library project in Eclipse (or AndroidStudio), just download source code from [KriptonAndroidLibrary on github](https://github.com/xcesco/kripton/tree/master/KriptonAndroidLibrary)


## Generic java platform ##
For jar version of kripton i used **Eclipse IDE**. In different IDE, configuration done with maven is the same.

### Maven ###
In a maven context, you can include the following dependency to use the jar artifact.

```xml
<dependency>
    <groupId>com.abubusoft</groupId>
    <artifactId>kripton-android-library</artifactId>
    <version>1.0.0</version>
</dependency>
```


