---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change  | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+---------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |          668 | ▲ +263% | 59%            | 71%             | 67%     | 29%       | 2%     | ███▆▄ ▇▇▆█▇█▅▆██▇▅▆▅█▇▆▄█▆▄▅▆▅ 
 pull request |         1204 | ▲ +127% | 84%            | 78%             | 81%     | 14%       | 18%    | ▇▇█▆▇▇▇▇▆▇▇▆▇▆▆▇▇▇▆▆▇▇▇▇▇█▇▇▇█ 
 scheduled    |            7 | = 0%    | 80%            | 43%             | 75%     | 29%       | 0%     | ██████..█████████.█..█.██ . ██ 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-28 |  462 |    201 |    118 |       143 | 63%          | █████████████████▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░░░░░ 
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
[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 pt (SuiteDeltaLakeDatabricks18)               |       49 |             48 |          1 | 16%          | .▁▁▄...▃..▅█..         
 test-other-modules                            |       37 |             36 |          1 | 5%           | .▁..▁..▁.▁█▄█▂         
 test-arm                                      |       29 |             29 |          0 | 4%           | ...........▄█.         
 error-prone-checks                            |       20 |             20 |          0 | 3%           | ...........▄█.         
 test-jdbc-compatibility                       |       15 |             15 |          0 | 2%           | ...........▆█.         
 maven-checks 28-ea                            |       13 |             13 |          0 | 6%           | .......█......         
 artifact-checks                               |       13 |             13 |          0 | 2%           | ..▁........▃█.         
 test (plugin/trino-bigquery)                  |       11 |             10 |          1 | 2%           | .▂........▄▆█▂         
 test (plugin/trino-mongodb)                   |       10 |             10 |          0 | 2%           | .▄▄....█..█.██         
 test (plugin/trino-cassandra)                 |        8 |              8 |          0 | 1%           | .▂▂....▂..▂█..         
 test (plugin/trino-mysql)                     |        8 |              8 |          0 | 1%           | .......█.▄▄██.         
 test (testing/trino-tests, test-core)         |        8 |              8 |          0 | 1%           | .▄....▄▄▄.█▄▄.         
 test (plugin/trino-oracle)                    |        7 |              6 |          1 | 1%           | ...▄...█..▄▄█.         
 test (testing/trino-faul...ant-hive-adaptive) |        7 |              6 |          1 | 1%           | ▄█.▄.▄▄....▄..         
 test (client/trino-jdbc,...core/trino-web-ui) |        7 |              6 |          1 | 1%           | ▄▄..▄▄....█▄..         
 test (lib/trino-filesyst...blob-cache-memory) |        6 |              6 |          0 | 1%           | ▃█▆...........         
 test (plugin/trino-hive, test-core)           |        5 |              5 |          0 | 1%           | .▃....█▃......         
 test (plugin/trino-iceberg, test-core)        |        5 |              5 |          0 | 1%           | ..▄.......▄█.▄         
 test (plugin/trino-elasticsearch)             |        5 |              5 |          0 | 1%           | ..........▄██.         
 test (plugin/trino-sqlserver)                 |        4 |              4 |          0 | 1%           | ..▄....▄....█.         
 test (plugin/trino-delta-lake, test-core)     |        4 |              4 |          0 | 1%           | .▄.█........▄.         
 test (plugin/trino-iceberg, cloud-tests)      |        4 |              4 |          0 | 1%           | ...▄.......█▄.         
 pt (SuiteMysql)                               |        4 |              4 |          0 | 1%           | .▄.........▄█.         
 test (core/trino-main, test-core)             |        3 |              3 |          0 | 1%           | ...........█▄.         
 test (plugin/trino-postgresql)                |        3 |              3 |          0 | 1%           | ...........█▄.         
(25 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-28 |     495 | 18m 56s   | 40m 04s | █████░░░░░░        |        197 | 18m 08s      | 31m 40s   | █████░░░                 
 2026-12-21 |     348 | 16m 59s   | 35m 38s | ████░░░░░          |        123 | 19m 31s      | 33m 44s   | █████░░░░                
 2026-12-14 |     363 | 25m 29s   | 32m 51s | ███████░░          |        115 | 26m 41s      | 33m 44s   | ███████░░                
 2026-12-07 |     197 | 34m 32s   | 38m 32s | █████████░         |         70 | 45m 14s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 48s   | 39m 28s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 19s   | 37m 39s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 04s   | 41m 10s | █████████░░        |         85 | 50m 57s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 13s   | 40m 21s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 44s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 51s   | 41m 30s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 37m 59s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 23s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 42s   | 41m 31s | ██████████░        |         93 | 52m 25s      | 1h 28m    | ██████████████░░░░░░░░░  
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-28 |        11638 | 62%           | 37%         | 0%      |        167 |                  70 | ███████████████████▓▓▓▓▓▓▓▓▓▓▓ 
 2026-12-21 |         9370 | 69%           | 29%         | 1%      |        107 |                  88 | █████████████████▓▓▓▓▓▓▓       
 2026-12-14 |         8845 | 74%           | 24%         | 1%      |        111 |                  80 | █████████████████▓▓▓▓▓▒        
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | ██████████▓▓▓▒                 
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | ██████████▓▓▓                  
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | █████████▓▓▓▓                  
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | ████████████▓▓▓▓▓▒             
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | ██████████▓▓▓▓▓                
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 maven-checks 25.0.5.1.2                  | 3851 | 97%    | 12m 20s | 14m 42s |   737 | 1.9%  | ▲ +2%  | ████▇██▇█▇██▇▇▇█▇▇████▇█▇█████ 
 maven-checks 27                          | 3849 | 98%    | 12m 14s | 14m 45s |   733 | 1.9%  | ▲ +2%  | █▇██████▇█▇██▅▇██▇█▇██▇██▇████ 
 test (testing/trino-f...t-tolerant-hive) | 3528 | 99%    | 9m 36s  | 22m 18s |   700 | 1.8%  | ▼ -54% | ████▇▇████████▇▇▆▄▄▄▅▄▄▄▃▃▃▃▃▃ 
 pt (SuiteDeltaLakeDatabricks18)          | 1393 | 82%    | 17m 30s | 45m 37s |   650 | 1.6%  | ▲ +18% | ▇▇██▇▇▅▆▇▇▇▇▆▅▂▂▂▂▂▃▃▂▃▄▃▃▄▄▂  
 pt (SuiteIceberg)                        | 3191 | 100%   | 6m 58s  | 26m 42s |   605 | 1.5%  | ▼ -61% | ███████████████▃▃▃▂▂▂▂▂▂▂▂▂▂▂▃ 
 test (testing/trino-f...olerant-iceberg) | 3526 | 99%    | 10m 10s | 14m 43s |   597 | 1.5%  | ▼ -27% | ███████████▇██▇▇▇▆▆▆▆▆▆▆▆▅▅▅▅▅ 
 artifact-checks                          | 3832 | 98%    | 10m 02s | 11m 17s |   594 | 1.5%  | ▲ +1%  | ██████████████████████████████ 
 pt (SuiteDeltaLakeOss)                   | 3100 | 100%   | 8m 08s  | 25m 28s |   582 | 1.5%  | ▼ -41% | ▇▇███▆█████▇▇▇█▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃ 
 pt (SuiteIcebergVariants)                | 3196 | 100%   | 9m 33s  | 17m 17s |   581 | 1.5%  | ▼ -41% | ███████████████▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅ 
 test-other-modules                       | 3846 | 96%    | 9m 52s  | 14m 21s |   561 | 1.4%  | ▼ -18% | ████▇█▇▇████▇▇▇▇█▇██▇▇▆▆▆▆▆▆▆▆ 
 pt (SuiteCompatibility)                  | 3194 | 100%   | 10m 52s | 12m 12s |   553 | 1.4%  | ▼ -2%  | ██████████████████████████████ 
 test (plugin/trino-hive, fte-tests)      | 3142 | 99%    | 9m 29s  | 16m 26s |   541 | 1.4%  | ▼ -40% | █████████████▇▇▇▇▅▅▅▅▅▄▄▄▄▄▄▄▄ 
 test-jdbc-compatibility                  | 3819 | 98%    | 10m 01s | 11m 57s |   524 | 1.3%  | ▼ -2%  | █▇▇█▇█▇▆██▇▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 
 test (plugin/trino-de...lake, fte-tests) | 3248 | 99%    | 9m 03s  | 14m 06s |   516 | 1.3%  | ▼ -33% | ████████████████▇▅▆▆▅▅▅▅▅▅▅▅▅▅ 
 test (plugin/trino-postgresql)           | 2846 | 98%    | 11m 07s | 15m 47s |   516 | 1.3%  | ▼ -23% | █████████████▇▆▆▆▆▆▆▆▆▅▅▅▅▅▅▅▅ 
 test (plugin/trino-lakehouse)            | 3426 | 99%    | 9m 27s  | 10m 49s |   509 | 1.3%  | ▼ -2%  | ██████████████▇█▇▇▇▇█▇▇▇▇█▇▇█▇ 
 test (plugin/trino-oracle)               | 2848 | 98%    | 9m 52s  | 15m 44s |   498 | 1.3%  | ▼ -43% | █████████████████▇███▇▅▅▅▄▅▅▅▅ 
 test (plugin/trino-mysql)                | 2843 | 98%    | 11m 15s | 13m 49s |   494 | 1.3%  | ▼ -16% | ██████████████▇▇▇▇▇▇▇▇▆▆▆▇▆▆▆▆ 
 error-prone-checks                       | 3827 | 98%    | 8m 33s  | 11m 42s |   488 | 1.2%  | ▼ -1%  | ███████▆██████▇▇████▇▇▇████▇██ 
 pt (SuiteHiveTransactional)              | 3023 | 100%   | 5m 59s  | 22m 30s |   488 | 1.2%  | ▼ -64% | ███████████████▃▃▂▂▂▂▃▃▃▂▂▂▃▃▃ 
 test (plugin/trino-druid)                | 2829 | 99%    | 9m 15s  | 20m 34s |   487 | 1.2%  | ▼ -10% | █████████████▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄ 
 test (lib/trino-files...ob-cache-memory) | 2787 | 98%    | 10m 10s | 14m 30s |   471 | 1.2%  | ▼ -22% | ████████████████▇▆▆▆▆▆▆▆▆▆▆▆▆▆ 
 test (plugin/trino-sqlserver)            | 2845 | 99%    | 10m 21s | 12m 49s |   465 | 1.2%  | ▼ -17% | ██████████████▇▇▇▇▇▇▇▇▆▆▆▆▆▆▆▆ 
 test (plugin/trino-iceberg, fte-tests)   | 3321 | 99%    | 7m 17s  | 13m 09s |   459 | 1.2%  | ▼ -43% | ███████████████▇▇▅▅▅▅▅▄▅▄▅▅▅▅▄ 
 pt (SuiteDeltaLakeDatabricks154)         | 1308 | 100%   | 14m 23s | 44m 27s |   453 | 1.1%  | ▲ +4%  | ██████▇█▇████▅▂▂▂▂▃▃▃▂▂▃▃▄▃▃▅  
 test (plugin/trino-cassandra)            | 2791 | 98%    | 10m 25s | 11m 19s |   449 | 1.1%  | ▼ -1%  | ███████████████▇██████████████ 
 test (plugin/trino-hive, test-parquet)   | 3142 | 100%   | 7m 02s  | 13m 37s |   432 | 1.1%  | ▼ -48% | ██████▇██▇▇▇▇▇▇▇▇▇▇▇▇▇▄▄▄▄▄▄▄▄ 
 test (plugin/trino-opensearch)           | 2778 | 99%    | 10m 00s | 11m 14s |   429 | 1.1%  | ▼ -4%  | ██████████████▇███▇██▇█▇▇▇███▇ 
 maven-checks 28-ea                       | 2208 | 95%    | 12m 08s | 14m 56s |   419 | 1.1%  | ▼ -1%  | ███████▇█▇▇▇█▅▇█▇████▇▇▇   █   
 test (plugin/trino-exasol)               | 2832 | 99%    | 9m 22s  | 10m 12s |   409 | 1.0%  | ▼ -1%  | ████████████████▇██▇██████████ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>39%</td><td>4m 49s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>17%</td><td>2m 15s</td></tr>
<tr><td>Maven Install</td><td>13%</td><td>1m 30s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>5%</td><td>23s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>21s</td></tr>
<tr><td>Maven Checks</td><td>4%</td><td>10m 22s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>23s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>9s</td></tr>
<tr><td>Build Trino Docker image for product tests</td><td>2%</td><td>26s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>5m 38s</td></tr>
<tr><td>Build trinodb/github-actions/action-surefire-report</td><td>1%</td><td>6s</td></tr>
<tr><td>Build and Test Docker Image</td><td>1%</td><td>5m 24s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░▒▒▒▓▒▓▓▒▒▒░▓▒▓▒▓▓██     |                   78 |  609 
 Tuesday   | ██▓▒▒▓▒▒░▒▒▒░░▓▒▒███████     |                  104 |  793 
 Wednesday | ░░░░░▒▒▒▒░▒░░░▒▒░░▒▒▒░▒░     |                   44 |  494 
 Thursday  | ░▒▒░░░░░░░▒▒▒░▒▒▓▒▒▒▓▒▒▒     |                   59 |  500 
 Friday    | ▒░░░▒▒▒▒▒▒░░░▒▒░░▓░▒░░░░     |                   46 |  500 
 Saturday  | ░░░░░░░░░░▒░░░░░░░░░▒▒░░     |                   26 |  500 
 Sunday    | ▒░░░░░░░░░░░░░▒░░▒▒▒▒▒▓▒     |                   39 |  516 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">355275</td><td>6s</td><td>1m 41s</td><td>24m 46s</td><td style="text-align: right">40799</td></tr>
<tr><td>ubuntu-24.04-arm</td><td style="text-align: right">2277</td><td>4s</td><td>6s</td><td>1m 59s</td><td style="text-align: right">2</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">675</td><td>2s</td><td>3s</td><td>2m 50s</td><td style="text-align: right">2</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e06e8d483ed3d16395985e64b0a7dcc1b71c4012/sql/ci-cd/09-queue-time.sql)

Generated on Wed Dec 30 06:14:38 UTC 2026
