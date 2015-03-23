##Features##

# Supported field types ##
 - All primitive types (bool, int, long, float, etc..)
 - All simple types (Boolean, String, Byte, Float, Integer, etc..)
 - List collections: if you use List interface, an ArrayList will be used.
 - Set collections: if you use Set inteface, an HashSet will be used.
 - Map collections: if you use Map interface, an HashLinkedMap will be used.
 - Array collections
 - POJO bean type.

## Supported file formats ##
Supported file formats are:
 - xml binding (since 1.0.0)
 - json binding (since 1.0.0)

## Platforms ## 
Supported platforms:
 - Android 4.x (since 1.0.0)
 - Generic java platform (since 1.0.0)


###Limits###
Kripton is a small and simple library. It has some limitations:

 - No cyclic support: in 1.0.0 it's not possible bind object with cyclic references.
 - No complex generic type was tested: for simple and quite complex generic type there should be no problems.