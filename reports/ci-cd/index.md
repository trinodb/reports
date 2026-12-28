---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |          329 | ▲ +66% | 53%            | 76%             | 68%     | 29%       | 2%     | █████▆▄ ▇▇▆█▇█▅▆██▇▅▆▅█▇▆▄█▆▄▃ 
 pull request |          595 | ▲ +2%  | 81%            | 77%             | 79%     | 8%        | 25%    | ▇▇▇▇█▆▇▇▇▇▆▇▇▆▇▆▆▇▇▇▆▆▇▇▇▇▇█▇▇ 
 scheduled    |            7 | = 0%   | 60%            | 57%             | 75%     | 29%       | 0%     | ████████..█████████.█..█.██ .  
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-28 |   79 |     16 |     29 |        34 | 36%          | ████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░░░░░░░░░░ 
 2026-12-21 |  266 |    124 |     82 |        60 | 60%          | ███████████████████▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░░ 
 2026-12-14 |  195 |    115 |     42 |        38 | 73%          | ████████████████████████▒▒▒▒▒▒▒▒░░░░░░░░ 
 2026-12-07 |   96 |     70 |     18 |         8 | 80%          | █████████████████████████████▒▒▒▒▒▒▒▒░░░ 
 2026-11-30 |   85 |     60 |     12 |        13 | 83%          | ████████████████████████████▒▒▒▒▒▒░░░░░░ 
 2026-11-23 |  142 |     68 |     47 |        27 | 59%          | ███████████████████▒▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░ 
 2026-11-16 |  141 |     87 |     39 |        15 | 69%          | █████████████████████████▒▒▒▒▒▒▒▒▒▒▒░░░░ 
 2026-11-09 |  141 |     77 |     35 |        29 | 69%          | ██████████████████████▒▒▒▒▒▒▒▒▒▒░░░░░░░░ 
 2026-11-02 |   84 |     59 |     20 |         5 | 75%          | ████████████████████████████▒▒▒▒▒▒▒▒▒▒░░ 
 2026-10-26 |  127 |     79 |     38 |        10 | 68%          | █████████████████████████▒▒▒▒▒▒▒▒▒▒▒▒░░░ 
 2026-10-19 |  130 |     72 |     40 |        18 | 64%          | ██████████████████████▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░ 
 2026-10-12 |  132 |     74 |     27 |        31 | 73%          | ██████████████████████▒▒▒▒▒▒▒▒▒░░░░░░░░░ 
 2026-10-05 |  161 |     94 |     43 |        24 | 69%          | ███████████████████████▒▒▒▒▒▒▒▒▒▒▒░░░░░░ 
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 pt (SuiteDeltaLakeDatabricks18)               |       45 |             44 |          1 | 14%          | ...▁▁▄...▃..▆█         
 test-other-modules                            |       16 |             15 |          1 | 4%           | ...▁..▁..▁.▁█.         
 maven-checks 28-ea                            |       13 |             13 |          0 | 5%           | .........█....         
 test (testing/trino-faul...ant-hive-adaptive) |        6 |              5 |          1 | 2%           | ..▄█.▄.▄▄.....         
 test (testing/trino-tests, test-core)         |        6 |              6 |          0 | 2%           | ...▄....▄▄▄.█.         
 test (plugin/trino-mysql)                     |        6 |              6 |          0 | 2%           | .........█.▄▄█         
 test (plugin/trino-cassandra)                 |        6 |              6 |          0 | 2%           | ...▄▄....▄..▄█         
 test (lib/trino-filesyst...blob-cache-memory) |        6 |              6 |          0 | 2%           | ..▃█▆.........         
 test (plugin/trino-mongodb)                   |        6 |              6 |          0 | 1%           | ...▄▄....█..█.         
 test (client/trino-jdbc,...core/trino-web-ui) |        6 |              5 |          1 | 1%           | ..▄▄..▄▄....█.         
 test (plugin/trino-hive, test-core)           |        5 |              5 |          0 | 2%           | ...▃....█▃....         
 test (plugin/trino-bigquery)                  |        5 |              4 |          1 | 1%           | ...▄........██         
 test (plugin/trino-oracle)                    |        5 |              4 |          1 | 1%           | .....▄...█..▄▄         
 test (plugin/trino-delta-lake, test-core)     |        3 |              3 |          0 | 1%           | ...▄.█........         
 test (plugin/trino-iceberg, test-core)        |        3 |              3 |          0 | 1%           | ....█.......██         
 test (plugin/trino-iceberg, cloud-tests)      |        3 |              3 |          0 | 1%           | .....▄.......█         
 test (plugin/trino-opensearch)                |        2 |              2 |          0 | 1%           | ............██         
 test (plugin/trino-sqlserver)                 |        2 |              2 |          0 | 1%           | ....█....█....         
 test (plugin/trino-elasticsearch)             |        2 |              2 |          0 | &lt;1%          | ............██         
 artifact-checks                               |        2 |              2 |          0 | &lt;1%          | █...█.........         
 pt (SuiteDeltaLakeAlluxioCaching)             |        1 |              1 |          0 | 3%           | █.............         
 test (plugin/trino-delta-lake)                |        1 |              1 |          0 | 2%           | █.............         
 test (plugin/trino-iceberg, test-orc)         |        1 |              1 |          0 | &lt;1%          | ............█.         
 test (testing/trino-test...rotocol-retrieval) |        1 |              1 |          0 | &lt;1%          | .............█         
 test (plugin/trino-faker...in/trino-redshift) |        1 |              1 |          0 | &lt;1%          | .........█....         
(25 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-28 |      13 | 15m 25s   | 20m 20s | ████░              |         16 | 24m 19s      | 49m 30s   | ██████░░░░░░░            
 2026-12-21 |     348 | 16m 56s   | 36m 20s | ████░░░░░░         |        123 | 19m 34s      | 33m 44s   | █████░░░░                
 2026-12-14 |     363 | 25m 25s   | 32m 45s | ███████░░          |        115 | 26m 21s      | 33m 44s   | ███████░░                
 2026-12-07 |     197 | 34m 35s   | 38m 32s | █████████░         |         70 | 45m 14s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 49s   | 39m 31s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 18s   | 37m 42s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 07s   | 41m 08s | █████████░░        |         85 | 50m 43s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 17s   | 40m 21s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 42s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 52s   | 41m 30s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 00s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 26s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 40s   | 41m 30s | ██████████░        |         93 | 52m 29s      | 1h 28m    | ██████████████░░░░░░░░░  
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-28 |         1150 | 25%           | 74%         | 1%      |         10 |                 115 | █▓▓▓                           
 2026-12-21 |         9370 | 69%           | 29%         | 1%      |        107 |                  88 | █████████████████████▓▓▓▓▓▓▓▓▓ 
 2026-12-14 |         8845 | 74%           | 24%         | 1%      |        111 |                  80 | █████████████████████▓▓▓▓▓▓▓   
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | ████████████▓▓▓▓▒              
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | ████████████▓▓▓▓               
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ████████████▓▓▓▓               
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | ███████████████▓▓▓▓▓▓▒         
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | ████████████▓▓▓▓▓▓▒            
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (testing/trino-f...t-tolerant-hive) | 2553 | 99%    | 13m 55s | 23m 01s |   594 | 2.0%  | ▼ -55% | ██████▇▇████████▇▇▆▄▄▄▅▄▄▄▃▃▃▃ 
 pt (SuiteDeltaLakeDatabricks18)          | 1276 | 84%    | 17m 53s | 46m 26s |   534 | 1.8%  | ▼ -14% | █▃▄▄▄▅▄▄▃▄▄▄▄▄▃▃▁▁▁▁▁▂▂▁▂▂▂▂▂▂ 
 maven-checks 25.0.5.1.2                  | 2764 | 97%    | 12m 24s | 14m 36s |   533 | 1.8%  | ▼ -1%  | ▇█████▇██▇█▇██▇▇▇█▇▇████▇█▇██▇ 
 pt (SuiteIceberg)                        | 2321 | 100%   | 7m 17s  | 27m 46s |   531 | 1.8%  | ▼ -73% | █████████████████▃▃▃▂▂▂▂▂▂▂▂▂▂ 
 maven-checks 27                          | 2764 | 97%    | 12m 04s | 14m 40s |   529 | 1.8%  | ▲ +2%  | █▇█▇██████▇█▇██▅▇██▇█▇██▇██▇█▇ 
 pt (SuiteDeltaLakeOss)                   | 2231 | 99%    | 8m 25s  | 26m 53s |   494 | 1.6%  | ▼ -60% | ██▇▇███▆█████▇▇▇█▃▃▃▃▃▃▃▃▃▃▃▃▃ 
 test (testing/trino-f...olerant-iceberg) | 2553 | 99%    | 11m 26s | 15m 05s |   469 | 1.6%  | ▼ -27% | █████████████▇██▇▇▇▆▆▆▆▆▆▆▆▅▅▅ 
 pt (SuiteIcebergVariants)                | 2326 | 100%   | 10m 03s | 17m 40s |   462 | 1.5%  | ▼ -45% | █████████████████▅▅▅▅▅▅▅▅▅▅▅▅▅ 
 maven-checks 28-ea                       | 2303 | 95%    | 12m 07s | 14m 56s |   439 | 1.5%  | ▼ -2%  | ▇████████▇▇▇▇▇▇▅▇▇▇▇███▇▇▇     
 test (plugin/trino-hive, fte-tests)      | 2267 | 99%    | 10m 16s | 16m 50s |   434 | 1.4%  | ▼ -42% | ███████████████▇▇▇▇▅▅▅▅▅▄▄▄▄▄▄ 
 test-other-modules                       | 2770 | 96%    | 10m 22s | 15m 22s |   433 | 1.4%  | ▼ -18% | ▇█████▇█▇▇████▇▇▇▇█▇██▇▇▆▆▆▆▆▆ 
 test (plugin/trino-iceberg)              | 1160 | 97%    | 24m 37s | 28m 49s |   433 | 1.4%  | ▼ -7%  | ██████▇▇████▇▇▇█▇▇▇      ▇     
 artifact-checks                          | 2759 | 98%    | 10m 07s | 11m 16s |   429 | 1.4%  | ▼ -1%  | ██████████████████████████████ 
 pt (SuiteHiveTransactional)              | 2185 | 100%   | 6m 08s  | 22m 50s |   424 | 1.4%  | ▼ -74% | █████████████████▃▃▂▂▂▂▃▃▃▂▂▂▃ 
 test (plugin/trino-oracle)               | 2099 | 99%    | 13m 25s | 16m 12s |   411 | 1.4%  | ▼ -43% | ███████████████████▇███▇▅▅▅▄▅▅ 
 test (plugin/trino-postgresql)           | 2095 | 99%    | 11m 48s | 16m 26s |   407 | 1.4%  | ▼ -25% | ███████████████▇▆▆▆▆▆▆▆▆▅▅▅▅▅▅ 
 pt (SuiteCompatibility)                  | 2325 | 100%   | 10m 55s | 12m 11s |   407 | 1.4%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-de...lake, fte-tests) | 2338 | 99%    | 9m 46s  | 14m 27s |   405 | 1.3%  | ▼ -35% | ██████████████████▇▅▆▆▅▅▅▅▅▅▅▅ 
 test (plugin/trino-druid)                | 2083 | 99%    | 9m 22s  | 21m 09s |   400 | 1.3%  | ▼ -20% | ███████████████▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄ 
 test-jdbc-compatibility                  | 2749 | 99%    | 10m 13s | 12m 13s |   393 | 1.3%  | ▼ -3%  | ▇▇█▇▇█▇█▇▆██▇▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 
 test (testing/trino-tests)               | 1039 | 96%    | 24m 11s | 29m 20s |   389 | 1.3%  |        | █▇▇▇█▇▇█▇▇██▇█▇▇▇▇             
 test (plugin/trino-mysql)                | 2084 | 99%    | 11m 34s | 14m 16s |   381 | 1.3%  | ▼ -18% | ████████████████▇▇▇▇▇▇▇▇▆▆▆▇▆▆ 
 test (lib/trino-files...ob-cache-memory) | 2088 | 98%    | 10m 34s | 14m 43s |   375 | 1.2%  | ▼ -26% | ██████████████████▇▆▆▆▆▆▆▆▆▆▆▆ 
 test (plugin/trino-lakehouse)            | 2478 | 99%    | 9m 30s  | 10m 59s |   375 | 1.2%  | ▼ -4%  | ████████████████▇█▇▇▇▇█▇▇▇▇█▇▇ 
 test (plugin/trino-iceberg, fte-tests)   | 2413 | 99%    | 8m 46s  | 13m 26s |   372 | 1.2%  | ▼ -45% | █████████████████▇▇▅▅▅▅▅▄▅▄▅▅▅ 
 test (plugin/trino-sqlserver)            | 2094 | 99%    | 10m 41s | 13m 08s |   360 | 1.2%  | ▼ -17% | ████████████████▇▇▇▇▇▇▇▇▆▆▆▆▆▆ 
 error-prone-checks                       | 2753 | 98%    | 8m 42s  | 11m 42s |   358 | 1.2%  | ▼ -2%  | ▇████████▆██████▇▇████▇▇▇█████ 
 pt (SuiteDeltaLakeDatabricks154)         | 1174 | 100%   | 14m 32s | 42m 32s |   358 | 1.2%  | ▼ -17% | █▄▄▄▄▄▄▄▄▄▃▄▄▄▄▃▁▁▁▁▂▂▂▁▁▂▂▂▂▂ 
 test (plugin/trino-hive, test-parquet)   | 2269 | 100%   | 10m 19s | 13m 59s |   356 | 1.2%  | ▼ -51% | ████████▇██▇▇▇▇▇▇▇▇▇▇▇▇▇▄▄▄▄▄▄ 
 test (plugin/trino-ic... floci-and-avro) |  786 | 98%    | 30m 31s | 34m 25s |   352 | 1.2%  |        | ███████████████▇               
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>39%</td><td>5m 16s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>19%</td><td>2m 21s</td></tr>
<tr><td>Maven Install</td><td>12%</td><td>1m 29s</td></tr>
<tr><td>Maven Checks</td><td>4%</td><td>10m 24s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>4%</td><td>22s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>22s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>24s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>5m 39s</td></tr>
<tr><td>Build Trino Docker image for product tests</td><td>1%</td><td>26s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>4s</td></tr>
<tr><td>Build trinodb/github-actions/action-surefire-report</td><td>1%</td><td>6s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░▒▒▒▒▒▒▓▓▓▒░▒▒▒░▒▒▒░     |                   34 |  486 
 Tuesday   | ▒░░░▒▓▓▓▒▒▒▒▓▓▓▓█▓▓▓▓▓▓▓     |                   51 |  481 
 Wednesday | ▒░░░▒▓▓▓▓▒▓▒▒░▓▒░▒▒▓▓▒▓▒     |                   44 |  494 
 Thursday  | ▒▓▓▒▒▒▒▒░▒▓▓█▒█▓█▓▒██▓█▓     |                   59 |  500 
 Friday    | ▓▒░▒▒▒█▓█▓░░▒▓▒▒▒█▒▓▒▒▒▒     |                   46 |  500 
 Saturday  | ▒░▒░▒▒▒░░░▒░░░░░▒▒▒░▒▓▒▒     |                   26 |  500 
 Sunday    | ▓░▒░░▒░░░░░░░░▓▒▒▓█▓▒▓██     |                   39 |  516 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">260513</td><td>5s</td><td>7s</td><td>16m 36s</td><td style="text-align: right">6839</td></tr>
<tr><td>ubuntu-24.04-arm</td><td style="text-align: right">1124</td><td>4s</td><td>5s</td><td>46s</td><td style="text-align: right">0</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">590</td><td>2s</td><td>3s</td><td>9s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/300fec88bd02421eff554c6a933049f4287905d4/sql/ci-cd/09-queue-time.sql)

Generated on Mon Dec 28 08:59:27 UTC 2026
