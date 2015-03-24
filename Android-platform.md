In this section we will see how to use **kripton-android-library** in android projects. The gradle configuration is tested over **Android Studio 1.0**. The "android library mode" is tested in **Eclipse IDE**.

### Configure proguard
To obfuscate your code with Kripton, you have to add the following code in proguard configuration:
```
-keepnames @com.abubusoft.kripton.annotation.BindType class *
-keepnames @com.abubusoft.kripton.annotation.BindTypeXml class *
-keepnames @com.abubusoft.kripton.annotation.BindAllFields class *
-keepclassmembernames class * { @com.abubusoft.kripton.annotation.Bind *; }
-keepclassmembernames class * { @com.abubusoft.kripton.annotation.BindXml *; }
```


### Gradle ###
In this configuration included necessary configuration to include source code too. First step is to include in file
**build.gradle** of project the plugin and its repository to read source:

```gradle
buildscript {
    repositories {
        maven {
            url 'https://raw.github.com/xujiaao/mvn-repository/master/releases'
        }
    }
    dependencies {
        classpath 'com.github.xujiaao:aarLinkSources:1.0.0'
    }
}
```
The second step is include in gradle configuration file of the module with kripton dependency:

```gradle

apply plugin: 'aar-link-sources'

dependencies {
    compile 'com.abubusoft:kripton-android-library:1.0.0@aar'
    aarLinkSources 'com.abubusoft:kripton-android-library:1.0.0:sources@jar'
}
```

### Android Library ###
To use kripton library like an android library project in Eclipse (or AndroidStudio), just download source code from [KriptonAndroidLibrary on github](https://github.com/xcesco/kripton/tree/master/KriptonAndroidLibrary).

Source code already contains configuration for eclipse. After download it, just link project to android project as usually.


### Maven ###
To use android version of kripton with maven, include in project dependency:

``` xml
<dependency>
    <groupId>com.abubusoft</groupId>
    <artifactId>kripton-android-library</artifactId>
    <version>1.0.0</version>
    <type>aar</type>
</dependency>
```
You need to config [Android Maven Plugin](http://simpligility.github.io/android-maven-plugin/index.html) to support aar format too.
