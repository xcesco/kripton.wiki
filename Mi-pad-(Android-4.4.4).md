### Mipad (android 4.4.4)
On this device, **Kripton wins 5/7**. I excluded batch access because this test simply iterate over list. 

Values are time (ms). Lower value in all diagrams is better result.

| mipad   (android 4.4.4) | BATCH CREATE | BATCH UPDATE | BATCH READ | BATCH ACCESS |  BATCH DELETE | QUERY INDEXED | ONE BY ONE CREATE | ONE BY ONE UPDATE |
|-------------------------|--------------|--------------|------------|--------------|---------------|---------------|-------------------|-------------------|
| greenDAO                | 603          | 817          | 318        | 4.5          | 72            |               | 4458              | 4809              |
| dbflow                  | 588          | 6581         | 533        | 3            | 52            | 5050          | 4506              | 5212              |
| kripton                 | 716          | 784          | 447        | 6.5          | 7.5           | 226           | 1415              | 1094              |
| room                    | 639          | 846          | 352        | 6            | 124.5         | 346           | 4661.5            | 4887              |
| requery                 | 1470         | 6209         | 819        | 142          | 73            | 592           | 5796              | 5383              |
| sqlite                  | 1860         | 2635         | 348        | 6            | 62            | 289           | 4612              | 4563              |
| ormlite                 | 1233         | 1699         | 718        | 13           | 69            | 528           | 5635              | 4503              |

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android4.4-batch-create.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android4.4-batch-update.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android4.4-batch-read.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android4.4-batch-access.png)
![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android4.4-indexed-query.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android4.4-one-create.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android4.4-one-update.png)

