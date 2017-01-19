**Krypton** provides a simple and uniform way to manage the persistence of Java classes through the use of annotations and interfaces.

![](https://github.com/xcesco/wikis/blob/master/kripton/immagine01.png)

For both Java and Android platform, supported persistence format are:

* JSON
* XML
* (java) properties
* CBOR
* YAML
* REST service, throws [Retrofit library](http://square.github.io/retrofit/) integration

For Android platform, there are other persistence mechanism supported:

* SQLite database
* Shared preference

Kripton use the power of annotation processors. With this tool, is possible to create java classes persistence code simply with annotations. There are many other libraries that do this, but Kripton allows to persists java object in different ways with an unique set of annotation and mechanism.

# Supported platforms
There are two platform: the Android environment and generic Java environment. For each platform there is a version of library.