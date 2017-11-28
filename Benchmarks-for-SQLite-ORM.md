There are many competitor as SQLite ORM for Android platform. To compare them, i reused an existing open source benchmark, kindly offered by [greenrobot](http://greenrobot.org/), the authors of [greendao](http://greenrobot.org/greendao/), one the Kripton's competitor.

You can found my fork [here](https://github.com/xcesco/android-database-performance). The original benchmark is [android-database-performance](https://github.com/greenrobot/android-database-performance).

## Kind of test
For benchmarking i used some of my devices. Before run tests, airplane mode is selected for devices. The operations benchmarked are almost the same of original benchmarking tool:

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

| mipad   (android 4.4.4) | BATCH_CREATE | BATCH_UPDATE | BATCH_READ | BATCH_ACCESS |  BATCH_DELETE | QUERY_INDEXED | ONE_BY_ONE_CREATE | ONE_BY_ONE_UPDATE |
|-------------------------|--------------|--------------|------------|--------------|---------------|---------------|-------------------|-------------------|
| greenDAO                | 603          | 817          | 318        | 4.5          | 72            |               | 4458              | 4809              |
| dbflow                  | 588          | 6581         | 533        | 3            | 52            | 5050          | 4506              | 5212              |
| kripton                 | 716          | 784          | 447        | 6.5          | 7.5           | 226           | 1415              | 1094              |
| room                    | 639          | 846          | 352        | 6            | 124.5         | 346           | 4661.5            | 4887              |
| requery                 | 1470         | 6209         | 819        | 142          | 73            | 592           | 5796              | 5383              |
| sqlite                  | 1860         | 2635         | 348        | 6            | 62            | 289           | 4612              | 4563              |
| ormlite                 | 1233         | 1699         | 718        | 13           | 69            | 528           | 5635              | 4503              |
