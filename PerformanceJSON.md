Kritpon was build with perfomance in mind. This is the reason that prompted me to use Annotation Processor. As already state, Kripton use [Jackon](https://github.com/FasterXML/jackson) parser/serializer at low level to transform Java bean in persistence format like JSON, CBOR, YAML, PROPERTIES.

The Xml parser/serializer was taken from [xmlpull.org](http://xmlpull.org/).

At the moment, only JSON performances are tested. To accomplish this, benchmark application of [LoganSquare] was extended (https://github.com/bluelinelabs/LoganSquare) with the aim to evaluate Kripton Performance on different devices.

You will find compiled version of Kripton Benchmark on Play store.

QR code

<img src="http://api.qrserver.com/v1/create-qr-code/?color=000000&amp;bgcolor=FFFFFF&amp;data=http%3A%2F%2Fplay.google.com%2Fstore%2Fapps%2Fdetails%3Fid%3Dcom.abubusoft.kripton.benchmark&amp;qzone=1&amp;margin=0&amp;size=200x200&amp;ecc=L" alt="Kripton Library Benchmark" />

Direct link 

<a href='https://play.google.com/store/apps/details?id=com.abubusoft.kripton.benchmark&pcampaignid=MKT-Other-global-all-co-prtnr-py-PartBadge-Mar2515-1'><img alt='Get it on Google Play' width='200px' src='https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png'/></a>

You will find original benchmark demo [LoganSquare/BenchmarkDemo](https://github.com/bluelinelabs/LoganSquare/tree/development/BenchmarkDemo).

**The results are fantastic!!!!**

**Krypton wins in almost many tests (although in some cases it is very close to the second)!**

**The reason to use Kripton instead of other persistence libraries is that no other library allow you to manage persistence through JSON, XML, etc, SQLite and SharedPreferences with an unique and coherent set of annotation and interfaces.**

## How to read numbers
There are some test both for serialization and deserialization. Each test is repeated 20 times. For each library there's a bar. Kripton's bar color is yellow. For each test you will find mediumn, max time and min execution time. The bar rapresents medium values. Lower, obiousily is better.

# Nexus 10 - Android 5.1 (OS API Level 22)
### Parse result (lower is better)
![Nexus10_parse](https://github.com/xcesco/wikis/blob/master/kripton/Nexus10_parse_1.png)

### Serialize result (lower is better)
![Nexus10_serialize](https://github.com/xcesco/wikis/blob/master/kripton/Nexus10_serialize_1.png)

# MiPad (it has same tegra soc like Nexus 9) - Android 4.4 (OS API Level 19)
### Parse result (lower is better)
![MiPad_Parse](https://github.com/xcesco/wikis/blob/master/kripton/mipad_parse_1.png)

### Serialize result (lower is better)
![MiPad_Serialize](https://github.com/xcesco/wikis/blob/master/kripton/mipad_serialize_1.png)

# Nexus 7 - Android 5.1 (OS API Level 22)
### Parse result (lower is better)
![Nexus7_parse](https://github.com/xcesco/wikis/blob/master/kripton/nexus7_parse_1.png)

### Serialize result (lower is better)
![Nexus7_serialize](https://github.com/xcesco/wikis/blob/master/kripton/nexus7_serialize_1.png)

# Samsung S3 Mini - Android 4.1 (OS API Level 16)
### Parse result (lower is better)
![s3mini_parse_1](https://github.com/xcesco/wikis/blob/master/kripton/s3mini_parse_1.png)
![s3mini_parse_2](https://github.com/xcesco/wikis/blob/master/kripton/s3mini_parse_2.png)

### Serialize result (lower is better)
![s3mini_serialize_1](https://github.com/xcesco/wikis/blob/master/kripton/s3mini_serialize_1.png)
![s3mini_serialize_2](https://github.com/xcesco/wikis/blob/master/kripton/s3mini_serialize_2.png)


