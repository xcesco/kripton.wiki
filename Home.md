During development of an Android App, the developer has to persist some java class in different ways.

**Kripton** is a java library that was build with the aim to provide a simple and uniform way to manage persistence of Java classes in different flavours. 

![](https://github.com/xcesco/wikis/blob/master/kripton/immagine01.png)

This flavours are:

* xml format
* json format
* Shared preference
* SQLite database

To avoid boilerplate-code, i decide to use the power of annotatio processor. With this power, is possible create code to persist a java class, simply with an annotation.

# Supported platforms
There are two platform: the android environment and generic Java environment. For each platform there is a version of library. Android platform already include a json library and xml parser library. Java JDK does not include a json library and have different xml parser libraries.