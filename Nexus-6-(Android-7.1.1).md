### Nexus 6 (Android 7.1.1)
On this device, **Kripton wins 5/7**. I excluded batch access because this test simply iterate over list. This device has kripted file system. This is the reason, i think, because thid device has worst benchmark results respect Galaxy J5 that is a lower performant device.

| Nexus 6   (android 7.1.1) | BATCH CREATE | BATCH UPDATE | BATCH READ | BATCH ACCESS |  BATCH DELETE | QUERY INDEXED | ONE BY ONE CREATE | ONE BY ONE UPDATE | Mem min | Mem max |
|---------------------------|--------------|--------------|------------|--------------|---------------|---------------|-------------------|-------------------|---------|---------|
| greenDAO                  | 1284         | 1639         | 615        | 1            | 35            |               | 4950              | 4754              | 8       | 13      |
| dbflow                    | 1060         | 10860        | 1323       | 2            | 33            | 5840          | 4525              | 5679              | 9       | 24      |
| kripton                   | 1244         | 1272         | 1004       | 6            | 19            | 428           | 1160              | 898               | 10      | 19      |
| room                      | 1074         | 1290         | 707        | 6            | 21            | 660           | 5103              | 5004              | 11      | 22      |
| requery                   | 1770         | 5486         | 1592       | 80           | 35            | 1031          | 5438              | 5419              | 15      | 36      |
| sqlite                    | 1975         | 3170         | 721        | 2            | 19            | 629           | 4935              | 5082              | 11      | 12      |
| ormlite                   | 2169         | 3183         | 1867       | 2            | 27            | 954           | 5219              | 4712              | 10      | 39      |

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android7.1-batch-create.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android7.1-batch-update.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android7.1-batch-read.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android7.1-batch-access.png)
![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android7.1-indexed-query.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android7.1-one-create.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-one-update.png)

### Result comparison
At last, for each result i take best result and i compare Kripton result with it. In the following table it is summarize the results. Note that the difference is in percentage (50% state for: the library in this row is 50% slower than best performance in this benchmark). The best result is 0%, it states that this is the best performance in those kind of test.

|          | BATCH CREATE | BATCH UPDATE | BATCH READ | BATCH ACCESS |  BATCH DELETE | QUERY INDEXED | ONE BY ONE CREATE | ONE BY ONE UPDATE |
|----------|--------------|--------------|------------|--------------|---------------|---------------|-------------------|-------------------|
| greenDAO | 21%          | 29%          | 0%         | 0%           | 84%           |               | 327%              | 429%              |
| dbflow   | 0%           | 754%         | 115%       | 100%         | 74%           | 1264%         | 290%              | 532%              |
| kripton  | 17%          | 0%           | 63%        | 500%         | 0%            | 0%            | 0%                | 0%                |
| room     | 1%           | 1%           | 0%         | 200%         | 11%           | 54%           | 340%              | 457%              |
| requery  | 65%          | 331%         | 125%       | 3900%        | 84%           | 141%          | 369%              | 503%              |
| sqlite   | 84%          | 146%         | 2%         | 0%           | 0%            | 0%            | 0%                | 8%                |
| ormlite  | 23%          | 0%           | 159%       | 0%           | 42%           | 52%           | 6%                | 0%                |

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-difference.png)