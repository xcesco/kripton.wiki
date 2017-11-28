There are many competitor as SQLite ORM for Android platform. To compare them, i reused an existing open source benchmark, kindly offered by [greenrobot](http://greenrobot.org/), the authors of [greendao](http://greenrobot.org/greendao/), one the Kripton's competitor.

You can found my fork [here](https://github.com/xcesco/android-database-performance). The original benchmark is [android-database-performance](https://github.com/greenrobot/android-database-performance).


## Kind of test
For benchmarking i used some of my devices. The operations benchmarked are almost the same of original benchmarking tool:

* **Batch create**: insert rows into database within transaction
* **Batch update**: update rows in database within transation
* **Batch read**: read rows from database within transation
* **Batch access**: simply access from a collection of bean, all single elements. This kind of test is more or less useless, because in most case (except requery library) it's quite an immediate operation.
* **Batch delete**: delete rows from database with transaction
* **Query indexed**: execute a query on a table using a column with index
* **One by one**: insert rows into database without transaction
* **One by one update**: update rows in database within transation


## Compared ORM Library
I try to compare Kripton with all big competitor. All library is open source and freely available:
* **greenDao** available [here](http://greenrobot.org/greendao/).
* **dbflow** available [here](https://github.com/Raizlabs/DBFlow)
* **room**: available [here](https://developer.android.com/topic/libraries/architecture/room.html). [source code](https://android.googlesource.com/platform/frameworks/support/+/master/room/common/src/main/java/android/arch/persistence/room?autodive=0/)
* **requery**: available [here](https://github.com/requery/requery).
* **sqlite**: try to use directly SQLite without any ORM library.
* **ormlite**: available [here](http://ormlite.com/)


## Used device
I used the following device, each one with different Android version:

* Xiaomi Mipad with Android 4.4.4
* Nexus 10 with Android 5.0.1
* Galaxy J5 with Android 6.0.1
* Nexus 6 with Android 7.1.1

Before run tests, airplane mode is selected for devices. 
