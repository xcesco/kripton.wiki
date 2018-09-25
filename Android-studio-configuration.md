## Module's build Gradle
In module `app` Gradle config file you have to add support for apt-plugin at the begin of the file

Then add annotation processor and dependency

```
dependencies {
    ...
    // annotation processors
    annotationProcessor"com.abubusoft:kripton-processor:5.0.0"
    // dependencies
    implementation "com.abubusoft:kripton-android-library:5.0.0"
    ...
}
```

Dependency `kripton-retrofit-converter` is needed only if you need to use retrofit too.

## Check Gradle console when compile
To verify that java annotation processor works correctly, just check gradle console: for each class generated, a note info will be displayed indicating its name, its package and which annotation generated it.

![](https://github.com/xcesco/wikis/blob/master/kripton/android_studio_configuration_04.png)

To enable debug info print on console, you need to set to true the kripton.debug argument, following [indications](https://github.com/xcesco/kripton/wiki/Annotation-Processor-Args).