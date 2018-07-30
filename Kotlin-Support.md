Since version 4.1.0, Kripton has an improved support for Kotlin language. If you want to use Kripton Persistence Library with Kotlin, just configure your project gradle config file to work with `kapt`.

    apply plugin: 'com.android.application'
    
    apply plugin: 'kotlin-kapt'
    apply plugin: 'kotlin-android'
    apply plugin: 'kotlin-android-extensions'

    ...

    ext {
      kriptonVersion = "4.1.0"
      ...
    }

    dependencies {
      kapt "com.abubusoft:kripton-processor:${kriptonVersion}"
      implementation "com.abubusoft:kripton-android-library:${kriptonVersion}"
   
      implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk7:$kotlin_version"
      ...
    }

