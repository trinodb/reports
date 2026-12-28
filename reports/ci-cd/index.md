---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |          277 | ▲ +40% | 56%            | 76%             | 70%     | 24%       | 2%     | █████▆▄ ▇▇▆█▇█▅▆██▇▅▆▅█▇▆▄█▆▄▄ 
 pull request |          574 | ▼ -1%  | 82%            | 77%             | 79%     | 8%        | 25%    | ▇▇▇▇█▆▇▇▇▇▆▇▇▆▇▆▆▇▇▇▆▆▇▇▇▇▇█▇▇ 
 scheduled    |            7 | = 0%   | 60%            | 57%             | 75%     | 29%       | 0%     | ████████..█████████.█..█.██ .  
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-28 |   27 |      8 |     12 |         7 | 40%          | ████████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░░░ 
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
[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 pt (SuiteDeltaLakeDatabricks18)               |       35 |             34 |          1 | 12%          | ...▁▂▆...▄..█▄         
 test-other-modules                            |       16 |             15 |          1 | 4%           | ...▁..▁..▁.▁█.         
 maven-checks 28-ea                            |       13 |             13 |          0 | 5%           | .........█....         
 test (testing/trino-faul...ant-hive-adaptive) |        6 |              5 |          1 | 2%           | ..▄█.▄.▄▄.....         
 test (testing/trino-tests, test-core)         |        6 |              6 |          0 | 2%           | ...▄....▄▄▄.█.         
 test (plugin/trino-mysql)                     |        6 |              6 |          0 | 2%           | .........█.▄▄█         
 test (lib/trino-filesyst...blob-cache-memory) |        6 |              6 |          0 | 2%           | ..▃█▆.........         
 test (plugin/trino-mongodb)                   |        6 |              6 |          0 | 2%           | ...▄▄....█..█.         
 test (client/trino-jdbc,...core/trino-web-ui) |        6 |              5 |          1 | 2%           | ..▄▄..▄▄....█.         
 test (plugin/trino-hive, test-core)           |        5 |              5 |          0 | 2%           | ...▃....█▃....         
 test (plugin/trino-cassandra)                 |        4 |              4 |          0 | 1%           | ...██....█..█.         
 test (plugin/trino-oracle)                    |        4 |              3 |          1 | 1%           | .....▄...█..▄.         
 test (plugin/trino-delta-lake, test-core)     |        3 |              3 |          0 | 1%           | ...▄.█........         
 test (plugin/trino-iceberg, test-core)        |        3 |              3 |          0 | 1%           | ....█.......██         
 test (plugin/trino-bigquery)                  |        3 |              2 |          1 | 1%           | ...▄........█.         
 test (plugin/trino-opensearch)                |        2 |              2 |          0 | 1%           | ............██         
 test (plugin/trino-sqlserver)                 |        2 |              2 |          0 | 1%           | ....█....█....         
 test (plugin/trino-elasticsearch)             |        2 |              2 |          0 | 1%           | ............██         
 artifact-checks                               |        2 |              2 |          0 | &lt;1%          | █...█.........         
 pt (SuiteDeltaLakeAlluxioCaching)             |        1 |              1 |          0 | 3%           | █.............         
 test (plugin/trino-delta-lake)                |        1 |              1 |          0 | 2%           | █.............         
 test (plugin/trino-iceberg, test-orc)         |        1 |              1 |          0 | 1%           | ............█.         
 test (plugin/trino-faker...in/trino-redshift) |        1 |              1 |          0 | &lt;1%          | .........█....         
 test (plugin/trino-hive,...tore-and-datalake) |        1 |              1 |          0 | &lt;1%          | ............█.         
 pt (SuiteCompatibility)                       |        1 |              1 |          0 | &lt;1%          | .............█         
(25 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-28 |       2 | 33m 48s   | 33m 48s | █████████          |          8 | 22m 13s      | 49m 48s   | ██████░░░░░░░            
 2026-12-21 |     348 | 16m 55s   | 36m 16s | ████░░░░░░         |        123 | 19m 31s      | 33m 44s   | █████░░░░                
 2026-12-14 |     363 | 25m 40s   | 32m 44s | ███████░░          |        115 | 26m 32s      | 33m 44s   | ███████░░                
 2026-12-07 |     197 | 34m 34s   | 38m 27s | █████████░         |         70 | 45m 01s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 50s   | 39m 31s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 19s   | 37m 36s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 10s   | 41m 11s | ██████████░        |         85 | 50m 37s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 16s   | 40m 35s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 42s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 48s   | 41m 31s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 01s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 24s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 41s   | 41m 30s | ██████████░        |         93 | 52m 25s      | 1h 28m    | ██████████████░░░░░░░░░  
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-28 |          426 | 22%           | 74%         | 3%      |          7 |                  61 | ▓                              
 2026-12-21 |         9370 | 69%           | 29%         | 1%      |        107 |                  88 | █████████████████████▓▓▓▓▓▓▓▓▓ 
 2026-12-14 |         8845 | 74%           | 24%         | 1%      |        111 |                  80 | █████████████████████▓▓▓▓▓▓▓   
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | ████████████▓▓▓▓▒              
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | ████████████▓▓▓▓               
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ████████████▓▓▓▓               
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | ███████████████▓▓▓▓▓▓▒         
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | ████████████▓▓▓▓▓▓▒            
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (testing/trino-f...t-tolerant-hive) | 2483 | 99%    | 14m 15s | 23m 03s |   585 | 2.0%  | ▼ -55% | ██████▇▇████████▇▇▆▄▄▄▅▄▄▄▃▃▃▃ 
 pt (SuiteIceberg)                        | 2258 | 100%   | 7m 19s  | 27m 50s |   524 | 1.8%  | ▼ -73% | █████████████████▃▃▃▂▂▂▂▂▂▂▂▂▂ 
 maven-checks 25.0.5.1.2                  | 2691 | 97%    | 12m 25s | 14m 36s |   519 | 1.8%  | = 0%   | ▇█████▇██▇█▇██▇▇▇█▇▇████▇█▇██▇ 
 maven-checks 27                          | 2691 | 97%    | 12m 02s | 14m 40s |   515 | 1.8%  | ▲ +3%  | █▇█▇██████▇█▇██▅▇██▇█▇██▇██▇█▇ 
 pt (SuiteDeltaLakeDatabricks18)          | 1219 | 85%    | 17m 46s | 46m 49s |   515 | 1.8%  | ▼ -14% | █▃▄▄▄▅▄▄▃▄▄▄▄▄▃▃▁▁▁▁▁▂▂▁▂▂▂▂▂▃ 
 pt (SuiteDeltaLakeOss)                   | 2171 | 99%    | 8m 28s  | 26m 56s |   487 | 1.7%  | ▼ -60% | ██▇▇███▆█████▇▇▇█▃▃▃▃▃▃▃▃▃▃▃▃▃ 
 test (testing/trino-f...olerant-iceberg) | 2483 | 99%    | 11m 31s | 15m 06s |   460 | 1.6%  | ▼ -27% | █████████████▇██▇▇▇▆▆▆▆▆▆▆▆▅▅▆ 
 pt (SuiteIcebergVariants)                | 2263 | 100%   | 10m 05s | 17m 42s |   453 | 1.5%  | ▼ -45% | █████████████████▅▅▅▅▅▅▅▅▅▅▅▅▅ 
 maven-checks 28-ea                       | 2303 | 95%    | 12m 07s | 14m 56s |   439 | 1.5%  | ▼ -2%  | ▇████████▇▇▇▇▇▇▅▇▇▇▇███▇▇▇     
 test (plugin/trino-iceberg)              | 1160 | 97%    | 24m 37s | 28m 49s |   433 | 1.5%  | ▼ -7%  | ██████▇▇████▇▇▇█▇▇▇      ▇     
 test (plugin/trino-hive, fte-tests)      | 2203 | 99%    | 10m 29s | 16m 50s |   425 | 1.4%  | ▼ -42% | ███████████████▇▇▇▇▅▅▅▅▅▄▄▄▄▄▄ 
 test-other-modules                       | 2697 | 96%    | 10m 21s | 15m 25s |   423 | 1.4%  | ▼ -19% | ▇█████▇█▇▇████▇▇▇▇█▇██▇▇▆▆▆▆▆▆ 
 artifact-checks                          | 2686 | 98%    | 10m 07s | 11m 17s |   418 | 1.4%  | ▼ -1%  | ██████████████████████████████ 
 pt (SuiteHiveTransactional)              | 2125 | 100%   | 6m 11s  | 22m 51s |   418 | 1.4%  | ▼ -74% | █████████████████▃▃▂▂▂▂▃▃▃▂▂▂▃ 
 test (plugin/trino-oracle)               | 2039 | 99%    | 13m 33s | 16m 14s |   403 | 1.4%  | ▼ -43% | ███████████████████▇███▇▅▅▅▄▅▅ 
 test (plugin/trino-postgresql)           | 2035 | 99%    | 11m 52s | 16m 30s |   398 | 1.4%  | ▼ -25% | ███████████████▇▆▆▆▆▆▆▆▆▅▅▅▅▅▅ 
 test (plugin/trino-de...lake, fte-tests) | 2273 | 99%    | 9m 59s  | 14m 28s |   397 | 1.3%  | ▼ -34% | ██████████████████▇▅▆▆▅▅▅▅▅▅▅▅ 
 pt (SuiteCompatibility)                  | 2262 | 100%   | 10m 55s | 12m 11s |   396 | 1.3%  | ▼ -1%  | ██████████████████████████████ 
 test (plugin/trino-druid)                | 2023 | 99%    | 9m 23s  | 21m 12s |   392 | 1.3%  | ▼ -20% | ███████████████▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄ 
 test (testing/trino-tests)               | 1039 | 96%    | 24m 11s | 29m 20s |   389 | 1.3%  |        | █▇▇▇█▇▇█▇▇██▇█▇▇▇▇             
 test-jdbc-compatibility                  | 2676 | 99%    | 10m 15s | 12m 14s |   383 | 1.3%  | ▼ -2%  | ▇▇█▇▇█▇█▇▆██▇▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 
 test (plugin/trino-mysql)                | 2024 | 98%    | 11m 37s | 14m 17s |   371 | 1.3%  | ▼ -17% | ████████████████▇▇▇▇▇▇▇▇▆▆▆▇▆▇ 
 test (lib/trino-files...ob-cache-memory) | 2029 | 98%    | 10m 41s | 14m 44s |   366 | 1.2%  | ▼ -27% | ██████████████████▇▆▆▆▆▆▆▆▆▆▆▆ 
 test (plugin/trino-iceberg, fte-tests)   | 2346 | 99%    | 9m 04s  | 13m 27s |   365 | 1.2%  | ▼ -45% | █████████████████▇▇▅▅▅▅▅▄▅▄▅▅▅ 
 test (plugin/trino-lakehouse)            | 2410 | 99%    | 9m 30s  | 11m 00s |   365 | 1.2%  | ▼ -4%  | ████████████████▇█▇▇▇▇█▇▇▇▇█▇▇ 
 test (plugin/trino-ic... floci-and-avro) |  786 | 98%    | 30m 31s | 34m 25s |   352 | 1.2%  |        | ███████████████▇               
 test (plugin/trino-sqlserver)            | 2034 | 99%    | 10m 43s | 13m 10s |   351 | 1.2%  | ▼ -17% | ████████████████▇▇▇▇▇▇▇▇▆▆▆▆▆▆ 
 test (plugin/trino-hive, test-parquet)   | 2205 | 100%   | 10m 28s | 14m 01s |   350 | 1.2%  | ▼ -51% | ████████▇██▇▇▇▇▇▇▇▇▇▇▇▇▇▄▄▄▄▄▄ 
 pt (SuiteDeltaLakeDatabricks154)         | 1123 | 100%   | 14m 39s | 42m 53s |   350 | 1.2%  | ▼ -14% | █▄▄▄▄▄▄▄▄▄▃▄▄▄▄▃▁▁▁▁▂▂▂▁▁▂▂▂▂▂ 
 error-prone-checks                       | 2680 | 98%    | 8m 43s  | 11m 43s |   349 | 1.2%  | ▼ -2%  | ▇████████▆██████▇▇████▇▇▇█████ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>39%</td><td>4m 55s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>19%</td><td>2m 18s</td></tr>
<tr><td>Maven Install</td><td>12%</td><td>1m 29s</td></tr>
<tr><td>Maven Checks</td><td>4%</td><td>10m 24s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>4%</td><td>22s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>22s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>23s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>5m 41s</td></tr>
<tr><td>Build Trino Docker image for product tests</td><td>1%</td><td>26s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>5s</td></tr>
<tr><td>Build trinodb/github-actions/action-surefire-report</td><td>1%</td><td>6s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/07-runner-time-by-step.sql)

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
[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">253301</td><td>4s</td><td>7s</td><td>16m 36s</td><td style="text-align: right">6654</td></tr>
<tr><td>ubuntu-24.04-arm</td><td style="text-align: right">1051</td><td>4s</td><td>5s</td><td>46s</td><td style="text-align: right">0</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">565</td><td>2s</td><td>3s</td><td>9s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/37be44cb86b1a1ec6cf0713b4a2d57f1b9a62ed5/sql/ci-cd/09-queue-time.sql)

Generated on Mon Dec 28 06:18:54 UTC 2026
