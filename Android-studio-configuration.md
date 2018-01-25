## Module's build gradle
In module app gradle config file you have to add support for apt-plugin at the begin of the file

Then add annotation processor (1) and dependencies (2) and optionally retrofit integration (3)

```
dependencies {
    ...
    // annotation processors
    annotationProcessor"com.abubusoft:kripton-processor:3.1.0"
    ...
    // dependencies
    implementation "com.abubusoft:kripton-android-library:3.1.0"
    implementation "com.abubusoft:kripton-retrofit-converter:3.1.0"
    ...
}
```

Dependency `kripton-retrofit-converter` is needed only if you need to use retrofit too.

## Check Gradle console when compile
To verify that java annotation processor works correctly, just check gradle console: for each class generated, a note info will be displayed indicating its name, its package and which annotation generated it.

![](https://github.com/xcesco/wikis/blob/master/kripton/android_studio_configuration_04.png)