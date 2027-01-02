---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change  | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+---------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |         1203 | ▲ +514% | 65%            | 67%             | 68%     | 34%       | 1%     | ▆▄ ▇▇▆█▇█▅▆██▇▅▆▅█▇▆▄█▆▄▅▆▆▆▆▄ 
 pull request |         1551 | ▲ +162% | 84%            | 80%             | 81%     | 14%       | 15%    | ▆▇▇▇▇▆▇▇▆▇▆▆▇▇▇▆▆▇▇▇▇▇█▇▇▇▇▇▇█ 
 scheduled    |            7 | = 0%    | 33%            | 50%             | 64%     | 14%       | 0%     | ███..█████████.█..█.██ . ██... 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-28 | 1096 |    488 |    238 |       370 | 67%          | ██████████████████▒▒▒▒▒▒▒▒░░░░░░░░░░░░░░ 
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
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 pt (SuiteDeltaLakeDatabricks18)               |       46 |             45 |          1 | 19%          | ▄...▃..▅█.....         
 test-other-modules                            |       42 |             41 |          1 | 4%           | .▁..▁.▁█▄█▃▃..         
 test (testing/trino-tests, test-v2)           |       30 |             29 |          1 | 8%           | ..........██▂▁         
 test-arm                                      |       29 |             29 |          0 | 2%           | ........▄█....         
 test (plugin/trino-oracle)                    |       22 |             20 |          2 | 2%           | ▁...▂..▁▁▂▁▁█.         
 test (core/trino-main, test-core)             |       21 |             20 |          1 | 3%           | ........▂▁▄█▃▁         
 error-prone-checks                            |       20 |             20 |          0 | 2%           | ........▄█....         
 test (testing/trino-tests, test-core)         |       18 |             18 |          0 | 2%           | ...▁▁▁.▂▁▁.▃█.         
 test (plugin/trino-mongodb)                   |       17 |             17 |          0 | 2%           | ....▃..▃.▃▃▄█.         
 test-jdbc-compatibility                       |       15 |             15 |          0 | 1%           | ........▆█....         
 maven-checks 28-ea                            |       13 |             13 |          0 | 10%          | ....█.........         
 test (plugin/trino-bigquery)                  |       12 |             12 |          0 | 2%           | .......▄▆█▂▂▂.         
 artifact-checks                               |       12 |             12 |          0 | 1%           | ........▃█....         
 test (plugin/trino-mysql)                     |       10 |             10 |          0 | 1%           | ....█.▄▄██.▄▄.         
 test (plugin/trino-postgresql)                |        8 |              8 |          0 | 1%           | ........▆▃.█▆.         
 test (plugin/trino-cassandra)                 |        7 |              7 |          0 | 1%           | ....▂..▂█..▂..         
 test (plugin/trino-elasticsearch)             |        6 |              6 |          0 | 1%           | .......▄██▄...         
 test (plugin/trino-sqlserver)                 |        5 |              5 |          0 | 1%           | ....▄....█..█.         
 test (client/trino-jdbc,...core/trino-web-ui) |        5 |              4 |          1 | 1%           | .▄▄....█▄.....         
 pt (SuiteAzure)                               |        5 |              5 |          0 | &lt;1%          | .........▂..█.         
 test (lib/trino-filesyst...blob-cache-memory) |        4 |              4 |          0 | 1%           | ...........██.         
 test (plugin/trino-hive,...tore-and-datalake) |        4 |              4 |          0 | &lt;1%          | .......▄.█▄...         
 test (plugin/trino-hive, test-core)           |        4 |              4 |          0 | &lt;1%          | ...█▃.........         
 test (plugin/trino-iceberg, test-core)        |        4 |              4 |          0 | &lt;1%          | .......▄█.▄...         
 test (testing/trino-faul...ant-hive-adaptive) |        4 |              3 |          1 | &lt;1%          | █.██....█.....         
(25 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-28 |     886 | 17m 08s   | 31m 12s | █████░░░           |        484 | 16m 28s      | 26m 03s   | ████░░░                  
 2026-12-21 |     348 | 16m 57s   | 35m 49s | ████░░░░░          |        123 | 19m 31s      | 33m 44s   | █████░░░░                
 2026-12-14 |     363 | 25m 24s   | 32m 44s | ███████░░          |        115 | 26m 32s      | 33m 44s   | ███████░░                
 2026-12-07 |     197 | 34m 35s   | 38m 31s | █████████░         |         70 | 45m 12s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 49s   | 39m 28s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 17s   | 37m 39s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 06s   | 41m 08s | █████████░░        |         85 | 50m 43s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 18s   | 40m 21s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 44s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 57s   | 41m 29s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 03s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 24s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 42s   | 41m 30s | ██████████░        |         93 | 52m 25s      | 1h 28m    | ██████████████░░░░░░░░░  
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-28 |        23585 | 56%           | 43%         | 0%      |        412 |                  57 | █████████████████▓▓▓▓▓▓▓▓▓▓▓▓▓ 
 2026-12-21 |         9370 | 69%           | 29%         | 1%      |        107 |                  88 | ████████▓▓▓▓                   
 2026-12-14 |         8845 | 74%           | 24%         | 1%      |        111 |                  80 | ████████▓▓▓                    
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | █████▓▓                        
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | █████▓▒                        
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | █████▓░                        
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | ██████▓▓▓                      
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████▓▓▒                       
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 maven-checks 25.0.5.1.2                  | 4903 | 98%    | 12m 46s | 15m 25s |   947 | 2.0%  | ▲ +8%  | █▇██▇█▇██▇▇▇█▇▇████▇█▇████████ 
 maven-checks 27                          | 4901 | 98%    | 12m 31s | 15m 22s |   943 | 1.9%  | ▲ +8%  | ▇▇███▇▇▇▇█▅▇█▇▇▇▇██▇▇▇▇▇▇▇████ 
 test (testing/trino-f...t-tolerant-hive) | 4468 | 99%    | 9m 08s  | 20m 31s |   778 | 1.6%  | ▼ -38% | █▇▇████████▇▇▆▄▄▄▅▄▄▄▃▃▃▃▃▃▃▃▄ 
 artifact-checks                          | 4880 | 98%    | 10m 03s | 11m 21s |   749 | 1.5%  | ▲ +1%  | ██████████████████████████████ 
 test (testing/trino-f...olerant-iceberg) | 4466 | 99%    | 9m 49s  | 13m 46s |   710 | 1.5%  | ▼ -20% | ███████████▇█▇▆▆▆▆▆▆▆▆▅▅▅▅▅▅▅▅ 
 test-other-modules                       | 4896 | 96%    | 9m 30s  | 13m 22s |   683 | 1.4%  | ▼ -13% | █▇█▇▇████▇▇▇▇█▇██▇▇▆▆▆▆▆▆▆▆▆▆▇ 
 pt (SuiteCompatibility)                  | 4009 | 100%   | 10m 50s | 12m 07s |   679 | 1.4%  | ▼ -2%  | ██████████████████████████████ 
 pt (SuiteIcebergVariants)                | 4011 | 100%   | 9m 20s  | 16m 55s |   668 | 1.4%  | ▼ -9%  | ████████████▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▅▄ 
 test-jdbc-compatibility                  | 4866 | 99%    | 10m 01s | 11m 50s |   661 | 1.4%  | ▼ -1%  | █▇█▇▆██▇▇█▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 
 test (plugin/trino-hive, fte-tests)      | 4021 | 99%    | 9m 15s  | 15m 22s |   635 | 1.3%  | ▼ -19% | ██████████▇▇▇▇▅▅▅▅▅▄▄▄▄▄▄▄▄▄▄▄ 
 test (plugin/trino-lakehouse)            | 4318 | 99%    | 9m 23s  | 10m 44s |   634 | 1.3%  | ▼ -1%  | ███████████▇█▇▇▇▇██▇▇████████▇ 
 pt (SuiteDeltaLakeOss)                   | 3929 | 100%   | 8m 01s  | 22m 10s |   633 | 1.3%  | ▼ -7%  | ██▆█████▇▇▇█▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▃▂ 
 pt (SuiteIceberg)                        | 4006 | 100%   | 6m 49s  | 25m 16s |   632 | 1.3%  | ▼ -8%  | ████████████▃▃▃▂▂▂▂▂▂▂▂▂▂▂▃▂▂▃ 
 test (plugin/trino-postgresql)           | 3676 | 98%    | 10m 43s | 14m 08s |   626 | 1.3%  | ▼ -14% | ██████████▇▆▆▆▆▆▆▆▆▅▅▅▅▅▅▅▅▅▅▆ 
 error-prone-checks                       | 4876 | 98%    | 8m 42s  | 11m 50s |   624 | 1.3%  | ▲ +4%  | ████▆██████▇▇████▇▇▇████▇█████ 
 pt (SuiteDeltaLakeDatabricks18)          | 1350 | 81%    | 16m 52s | 44m 16s |   621 | 1.3%  | ▲ +28% | █▇▇▅▆▇▇▇▇▆▅▂▂▂▂▂▃▃▂▃▄▃▃▄▄▂     
 test (plugin/trino-de...lake, fte-tests) | 4141 | 99%    | 8m 54s  | 13m 19s |   616 | 1.3%  | ▼ -13% | █████████████▇▅▆▆▅▅▅▅▅▅▅▅▅▅▅▅▆ 
 test (plugin/trino-mysql)                | 3656 | 98%    | 10m 44s | 13m 00s |   612 | 1.3%  | ▼ -11% | ███████████▇▇▇▇▇▇▇▇▆▆▆▇▆▆▆▆▇▆▆ 
 test (plugin/trino-oracle)               | 3685 | 97%    | 8m 56s  | 15m 05s |   584 | 1.2%  | ▼ -39% | ██████████████▇███▇▅▅▅▅▅▅▅▅▅▅▅ 
 test (plugin/trino-sqlserver)            | 3657 | 99%    | 10m 06s | 12m 12s |   572 | 1.2%  | ▼ -11% | ███████████▇▇▇▇▇▇▇▇▆▆▆▆▆▆▆▆▆▆▇ 
 test (plugin/trino-cassandra)            | 3594 | 98%    | 10m 23s | 11m 16s |   570 | 1.2%  | ▲ +1%  | ████████████▇█████████████████ 
 test (testing/trino-f...t-hive-adaptive) | 3527 | 99%    | 10m 21s | 12m 06s |   565 | 1.2%  | ▼ -6%  |            ██▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇▇ 
 test (plugin/trino-ic...g, test-parquet) | 3316 | 99%    | 10m 52s | 13m 00s |   564 | 1.2%  | ▼ -2%  |              ███▇█████████████ 
 test (plugin/trino-druid)                | 3640 | 99%    | 9m 01s  | 16m 14s |   564 | 1.2%  | ▼ -5%  | ██████████▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄▄ 
 test (testing/trino-t...ution-and-joins) | 3406 | 99%    | 10m 30s | 12m 45s |   561 | 1.2%  | ▲ +10% |             ▇▇▇▇▆▇▇███▇███████ 
 test (plugin/trino-de...lake, test-core) | 3324 | 99%    | 10m 31s | 12m 23s |   545 | 1.1%  | = 0%   |            █▆▇▇▇▇▆▇▇▇▇▇▇▇▇▇▇▇▇ 
 test (plugin/trino-opensearch)           | 3589 | 99%    | 9m 57s  | 11m 10s |   545 | 1.1%  | ▼ -1%  | ███████████▇███▇██▇█▇▇▇████▇██ 
 test (plugin/trino-hi...re-and-datalake) | 3231 | 99%    | 10m 55s | 13m 02s |   542 | 1.1%  | ▲ +1%  |            ████████▇▇█▇▇▇▇████ 
 test (plugin/trino-ic...g, test-catalog) | 3316 | 99%    | 10m 37s | 12m 02s |   540 | 1.1%  | = 0%   |              █████████████████ 
 test (plugin/trino-iceberg, fte-tests)   | 4214 | 99%    | 7m 07s  | 12m 26s |   534 | 1.1%  | ▼ -22% | ████████████▇▇▅▅▅▅▅▄▅▄▅▅▅▅▅▅▅▅ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>40%</td><td>4m 38s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>15%</td><td>2m 15s</td></tr>
<tr><td>Maven Install</td><td>14%</td><td>1m 30s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>5%</td><td>23s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>21s</td></tr>
<tr><td>Maven Checks</td><td>4%</td><td>10m 26s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>23s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>9s</td></tr>
<tr><td>Build Trino Docker image for product tests</td><td>2%</td><td>26s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>5m 47s</td></tr>
<tr><td>Build trinodb/github-actions/action-surefire-report</td><td>1%</td><td>6s</td></tr>
<tr><td>Build and Test Docker Image</td><td>1%</td><td>5m 21s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░▒▒▒▒░▒▓▒▒▒░▒▒▒░▓▒▓▓     |                   78 |  609 
 Tuesday   | ▓▓▓▒▒▒▒▒░▒▒░░░▒▒▒▓██▓▓▓▓     |                  104 |  793 
 Wednesday | ▒▒░░░▒▒▒▒░▒▒░░▒▒▒▒▓▒▓▒▒▒     |                   70 |  549 
 Thursday  | ▒▒▒▒░░░░▒▒▒▓█▓▓▓█▓▓█▓▒▒▒     |                  104 |  601 
 Friday    | ▒░▒▓▒▒▓▒▓▒░░▒░▒▒▒▒▒▒▒▒░░     |                   71 |  514 
 Saturday  | ░░░░░░░░░░░░░░░░░░░░░░░░     |                   26 |  500 
 Sunday    | ░░░░░░░░░░░░░░▒░░▒▒▒░▒▒▒     |                   39 |  516 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">454984</td><td>6s</td><td>1m 50s</td><td>24m 46s</td><td style="text-align: right">56411</td></tr>
<tr><td>ubuntu-24.04-arm</td><td style="text-align: right">3546</td><td>4s</td><td>6s</td><td>3m 08s</td><td style="text-align: right">6</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">721</td><td>2s</td><td>3s</td><td>2m 50s</td><td style="text-align: right">4</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/ci-cd/09-queue-time.sql)

Generated on Sat Jan 02 06:13:00 UTC 2027
