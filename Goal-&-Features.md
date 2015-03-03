# Goals of Kripton
Kripton is build to:
* Have a simple method to convert Java POJO in XML and JSON format and viceversa.
* Build smallest footprint binder library for Android and generic Java environment.
* Have a library without outer dependency except platform default libraries (android and jdk libs).
* Have a simple methods to define binding rules
* Have good performances

# Supported platform
There are two platform: the android environment and generic Java environment.

### Why different version of library for android and generic java platform?
The main differences between them, from Kripton's point of view are the libraries included in the default platform libraries. Android already include a json library and xml parser library. Java JDK does not include a json library and have different xml parser libraries.