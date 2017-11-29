### Nexus 10 (android 5.0.1)
On this device, **Kripton wins 5/7**. I excluded batch access because this test simply iterate over list.

| Galaxy   J5 (android 6.0.1) | BATCH CREATE | BATCH UPDATE | BATCH READ | BATCH ACCESS |  BATCH DELETE | QUERY INDEXED | ONE BY ONE CREATE | ONE BY ONE UPDATE |
|-----------------------------|--------------|--------------|------------|--------------|---------------|---------------|-------------------|-------------------|
| greenDAO                    | 549          | 784          | 413        | 36           | 16            |               | 1698              | 1756              |
| dbflow                      | 569          | 6603         | 658        | 43           | 20            | 7272          | 1585              | 2498              |
| kripton                     | 731          | 731          | 567        | 30           | 8             | 324           | 1445              | 1156              |
| room                        | 539          | 776          | 432        | 31           | 18            | 563           | 2476              | 2364              |
| requery                     | 1263         | 4458         | 969        | 133          | 16            | 974           | 2648              | 2409              |
| sqlite                      | 1103         | 2308         | 425        | 7            | 14            | 531           | 1668              | 1722              |
| ormlite                     | 1170         | 1563         | 857        | 6            | 17            | 909           | 5178              | 1537              |

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-batch-create.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-batch-update.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-batch-read.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-batch-access.png)
![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-indexed-query.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-one-create.png)

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-one-update.png)

### Result comparison
At last, for each result i take best result and i compare Kripton result with it. In the following table it is summarize the results. Note that the difference is in percentage (50% state for: the library in this row is 50% slower than best performance in this benchmark). The best result is 0%, it states that this is the best performance in those kind of test.

|          | BATCH CREATE | BATCH UPDATE | BATCH READ | BATCH ACCESS |  BATCH DELETE | QUERY INDEXED | ONE BY ONE CREATE | ONE BY ONE UPDATE |
|----------|--------------|--------------|------------|--------------|---------------|---------------|-------------------|-------------------|
| greenDAO | 2%           | 7%           | 0%         | 20%          | 100%          |               | 18%               | 52%               |
| dbflow   | 6%           | 803%         | 59%        | 514%         | 150%          | 2144%         | 10%               | 116%              |
| kripton  | 36%          | 0%           | 37%        | 400%         | 0%            | 0%            | 0%                | 0%                |
| room     | 0%           | 6%           | 2%         | 417%         | 125%          | 74%           | 71%               | 104%              |
| requery  | 134%         | 510%         | 128%       | 2117%        | 100%          | 201%          | 83%               | 108%              |
| sqlite   | 105%         | 197%         | 0%         | 17%          | 0%            | 0%            | 0%                | 12%               |
| ormlite  | 6%           | 0%           | 102%       | 0%           | 21%           | 71%           | 210%              | 0%                |

![](https://github.com/xcesco/wikis/blob/master/kripton/sqlite/android6.0-difference.png)