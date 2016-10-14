## Project's build.gradle

In this file you have to setup support for annotation processor, if you don't already done it

```
classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
```

And add maven repository support

```
allprojects {
    repositories {
        jcenter()
        mavenLocal()
        mavenCentral()
    }
}
```

![](https://github.com/xcesco/wikis/blob/master/kripton/android_studio_configuration_01.png)

## Module's build gradle
Your project have al least one module. In case you have more than one, just modify module with java classes with kripton annotations.

First of all, add support for apt-plugin at the begin of the file

```
apply plugin: 'com.neenbedankt.android-apt'
```

![](https://github.com/xcesco/wikis/blob/master/kripton/android_studio_configuration_02.png)

Then add annotation processor (1) and dependencies (2), and optionally retrofit integration (3)

```
dependencies {
    ...
    // annotation processors
    apt "com.abubusoft:kripton-processor:1.2.66-SNAPSHOT"
    ...
    // dependencies
    compile "com.abubusoft:kripton-android-library:1.2.66-SNAPSHOT"
    compile "com.abubusoft:retrofit-converter-kripton:1.0.0-SNAPSHOT"
    ...
}
```

![](https://github.com/xcesco/wikis/blob/master/kripton/android_studio_configuration_03.png)

## Check Gradle console when compile
To verify that java annotation processor works correctly, just check gradle console: for each class generated, a note info will be displayed indicating its name, its package and which annotation generated it.

![](https://github.com/xcesco/wikis/blob/master/kripton/android_studio_configuration_04.png)