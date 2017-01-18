### Configure proguard
To obfuscate your code with Kripton, you have to add the following code in proguard configuration:
```
-keepnames @com.abubusoft.kripton.annotation.BindType class *
-keepnames @com.abubusoft.kripton.annotation.BindTypeXml class *
-keepclassmembernames class * { @com.abubusoft.kripton.annotation.Bind *; }
-keepclassmembernames class * { @com.abubusoft.kripton.annotation.BindXml *; }
```
