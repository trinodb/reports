---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |          185 | ▲ +11% | 67%            | 76%             | 76%     | 18%       | 2%     | ▇██████▆▄ ▇▇▆█▇█▅▆██▇▅▆▅█▇▆▄█  
 pull request |          534 | ▼ -12% | 79%            | 76%             | 78%     | 8%        | 20%    | ▇▆▇▇▇▇█▆▇▇▇▇▆▇▇▆▇▆▆▇▇▇▆▆▇▇▇▇▇█ 
 scheduled    |            7 | = 0%   | 50%            | 86%             | 79%     | 14%       | 0%     | ██████████..█████████.█..█.██  
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-21 |  148 |     90 |     40 |        18 | 69%          | ████████████████████████▒▒▒▒▒▒▒▒▒▒▒░░░░░ 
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
 2026-09-28 |   96 |     63 |     26 |         7 | 71%          | ██████████████████████████▒▒▒▒▒▒▒▒▒▒▒░░░ 
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 pt (SuiteDeltaLakeDatabricks18)               |       17 |             17 |          0 | 7%           | .....▁▂█...▆..         
 maven-checks 28-ea                            |       13 |             13 |          0 | 5%           | ...........█..         
 test (testing/trino-faul...ant-hive-adaptive) |        6 |              5 |          1 | 3%           | ....▄█.▄.▄▄...         
 test (lib/trino-filesyst...blob-cache-memory) |        6 |              6 |          0 | 2%           | ....▃█▆.......         
 artifact-checks                               |        6 |              6 |          0 | 2%           | ██▄...▄.......         
 test (plugin/trino-hive, test-core)           |        5 |              5 |          0 | 3%           | .....▃....█▃..         
 test (testing/trino-tests, test-core)         |        4 |              4 |          0 | 2%           | .....█....███.         
 test (plugin/trino-mongodb)                   |        4 |              4 |          0 | 2%           | .....▄▄....█..         
 test (client/trino-jdbc,...core/trino-web-ui) |        4 |              3 |          1 | 1%           | ....██..██....         
 test (plugin/trino-delta-lake, test-core)     |        3 |              3 |          0 | 2%           | .....▄.█......         
 test (plugin/trino-cassandra)                 |        3 |              3 |          0 | 1%           | .....██....█..         
 test (plugin/trino-oracle)                    |        3 |              2 |          1 | 1%           | .......▄...█..         
 test-other-modules                            |        3 |              3 |          0 | 1%           | .....█..█..█..         
 test (plugin/trino-mysql)                     |        2 |              2 |          0 | 1%           | ...........█..         
 test (plugin/trino-sqlserver)                 |        2 |              2 |          0 | 1%           | ......█....█..         
 pt (SuiteDeltaLakeAlluxioCaching)             |        1 |              1 |          0 | 2%           | ..█...........         
 pt (SuiteStorageFormatsDetailed)              |        1 |              1 |          0 | 2%           | .█............         
 test (plugin/trino-delta-lake)                |        1 |              1 |          0 | 1%           | ..█...........         
 test (plugin/trino-faker...in/trino-redshift) |        1 |              1 |          0 | 1%           | ...........█..         
 test (plugin/trino-iceberg, test-core)        |        1 |              1 |          0 | 1%           | ......█.......         
 test (plugin/trino-bigquery)                  |        1 |              0 |          1 | &lt;1%          | .....█........         
 test (plugin/trino-iceberg, cloud-tests)      |        1 |              1 |          0 | &lt;1%          | .......█......         
 pt (SuiteMysql)                               |        1 |              1 |          0 | &lt;1%          | .....█........         
 pt (SuiteRanger)                              |        1 |              1 |          0 | &lt;1%          | .........█....         
 maven-checks 25.0.5.1.2                       |        1 |              1 |          0 | &lt;1%          | .........█....         
(25 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-21 |     270 | 16m 35s   | 30m 51s | ████░░░░           |         89 | 17m 52s      | 33m 25s   | █████░░░░                
 2026-12-14 |     363 | 25m 36s   | 32m 43s | ███████░░          |        115 | 26m 11s      | 33m 44s   | ███████░░                
 2026-12-07 |     197 | 34m 36s   | 38m 32s | █████████░         |         70 | 45m 14s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 46s   | 39m 31s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 14s   | 37m 39s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 09s   | 41m 08s | █████████░░        |         85 | 50m 37s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 16s   | 40m 21s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 43s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 50s   | 41m 31s | █████████░░        |         76 | 52m 28s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 01s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 24s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 41s   | 41m 29s | ██████████░        |         93 | 52m 27s      | 1h 28m    | ██████████████░░░░░░░░░  
 2026-09-28 |     168 | 37m 42s   | 41m 46s | ██████████░        |         63 | 50m 39s      | 56m 45s   | █████████████░░          
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-21 |         6513 | 76%           | 22%         | 1%      |         86 |                  76 | █████████████████▓▓▓▓▓         
 2026-12-14 |         8845 | 74%           | 24%         | 1%      |        111 |                  80 | ██████████████████████▓▓▓▓▓▓▓▒ 
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | █████████████▓▓▓▓▒             
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | █████████████▓▓▓▓              
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ████████████▓▓▓▓▓              
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | ████████████████▓▓▓▓▓▓▓░       
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████████████▓▓▓▓▓▓▓           
 2026-11-02 |         5164 | 71%           | 26%         | 3%      |         58 |                  89 | ████████████▓▓▓▓▓░             
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (testing/trino-f...t-tolerant-hive) | 2263 | 99%    | 17m 08s | 23m 17s |   571 | 2.1%  | ▼ -51% | ████████▇▇████████▇▇▆▄▄▄▅▄▄▄▃▄ 
 pt (SuiteIceberg)                        | 2032 | 100%   | 10m 28s | 28m 01s |   517 | 1.9%  | ▼ -73% | ███████████████████▃▃▃▂▂▂▂▂▂▂▂ 
 pt (SuiteDeltaLakeOss)                   | 1962 | 99%    | 10m 23s | 27m 08s |   478 | 1.8%  | ▼ -64% | ████▇▇███▆█████▇▇▇█▃▃▃▃▃▃▃▃▃▃▃ 
 maven-checks 25.0.5.1.2                  | 2478 | 97%    | 12m 13s | 14m 36s |   477 | 1.8%  | ▼ -1%  | ▇▇▇█████▇██▇█▇▇█▇▇▇█▇▇████▇█▇█ 
 maven-checks 27                          | 2479 | 97%    | 12m 03s | 14m 39s |   474 | 1.7%  | ▲ +3%  | █▇█▇█▇██████▇█▇██▅▇██▇█▇██▇██▇ 
 test (plugin/trino-iceberg)              | 1227 | 97%    | 24m 48s | 28m 48s |   460 | 1.7%  | ▼ -8%  | ████████▇▇████▇▇▇█▇▇▇      ▇   
 maven-checks 28-ea                       | 2394 | 95%    | 12m 08s | 14m 56s |   457 | 1.7%  | = 0%   | ██▇████████▇▇▇▇▇▇▅▇▇▇▇███▇▇▇   
 test (testing/trino-f...olerant-iceberg) | 2263 | 99%    | 11m 56s | 15m 14s |   435 | 1.6%  | ▼ -26% | ███████████████▇██▇▇▇▆▆▆▆▆▆▆▆▆ 
 pt (SuiteIcebergVariants)                | 2036 | 99%    | 12m 35s | 17m 50s |   428 | 1.6%  | ▼ -45% | ███████████████████▅▅▅▅▅▅▅▅▅▅▅ 
 test (testing/trino-tests)               | 1106 | 96%    | 24m 13s | 29m 23s |   415 | 1.5%  |        | ▇██▇▇▇█▇▇█▇▇██▇█▇▇▇▇           
 pt (SuiteHiveTransactional)              | 1914 | 100%   | 7m 57s  | 22m 56s |   413 | 1.5%  | ▼ -74% | ███████████████████▃▃▂▂▂▂▃▃▃▂▂ 
 test (plugin/trino-hive, fte-tests)      | 2000 | 99%    | 14m 04s | 16m 56s |   406 | 1.5%  | ▼ -40% | █████████████████▇▇▇▇▅▅▅▅▅▄▄▄▅ 
 test-other-modules                       | 2481 | 96%    | 10m 32s | 15m 47s |   394 | 1.5%  | ▼ -16% | ▆█▇█████▇█▇▇████▇▇▇▇█▇██▇▇▆▆▆▆ 
 test (plugin/trino-oracle)               | 1842 | 99%    | 14m 03s | 16m 22s |   384 | 1.4%  | ▼ -39% | █████████████████████▇███▇▅▅▅▅ 
 artifact-checks                          | 2471 | 97%    | 10m 04s | 11m 16s |   384 | 1.4%  | ▼ -2%  | ██████████████████████████████ 
 test (plugin/trino-ic... floci-and-avro) |  853 | 98%    | 30m 22s | 34m 27s |   384 | 1.4%  |        | ███████████████▇▇▇             
 test (plugin/trino-de...lake, fte-tests) | 2069 | 99%    | 12m 06s | 14m 37s |   376 | 1.4%  | ▼ -35% | ████████████████████▇▅▆▆▅▅▅▅▅▅ 
 test (plugin/trino-druid)                | 1828 | 99%    | 9m 33s  | 21m 32s |   375 | 1.4%  | ▼ -55% | █████████████████▄▄▄▄▄▄▄▄▄▄▄▄▄ 
 test (plugin/trino-postgresql)           | 1839 | 98%    | 12m 26s | 16m 43s |   373 | 1.4%  | ▼ -25% | █████████████████▇▆▆▆▆▆▆▆▆▅▅▅▅ 
 pt (SuiteDeltaLakeDatabricks18)          |  939 | 90%    | 17m 59s | 45m 39s |   367 | 1.4%  | ▼ -35% | ▄▄█▃▄▄▄▅▄▄▃▄▄▄▄▄▃▃▁▁▁▁▁▂▂▁▂▂▂▂ 
 pt (SuiteCompatibility)                  | 2035 | 100%   | 10m 56s | 12m 11s |   359 | 1.3%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-delta-lake)           | 1170 | 98%    | 19m 32s | 22m 46s |   354 | 1.3%  | ▼ -1%  | █████████████████▇▇▇▇      █   
 test (plugin/trino-hive)                 | 1124 | 98%    | 20m 07s | 24m 01s |   352 | 1.3%  | ▲ +5%  | █▇█▇██▇▇████▇██▇▇▇▇▇▇      █   
 test-jdbc-compatibility                  | 2462 | 99%    | 10m 11s | 12m 20s |   351 | 1.3%  | ▼ -3%  | ▆█▇▇█▇▇█▇█▇▆██▇▇█▇▇▇▇▇▇▇▇▇▇▇▇█ 
 test (plugin/trino-iceberg, fte-tests)   | 2129 | 99%    | 11m 20s | 13m 35s |   349 | 1.3%  | ▼ -44% | ███████████████████▇▇▅▅▅▅▅▄▅▄▅ 
 test (lib/trino-files...ob-cache-memory) | 1844 | 98%    | 11m 49s | 14m 50s |   343 | 1.3%  | ▼ -29% | ████████████████████▇▆▆▆▆▆▆▆▆▆ 
 test (plugin/trino-mysql)                | 1827 | 99%    | 11m 47s | 14m 25s |   342 | 1.3%  | ▼ -16% | ██████████████████▇▇▇▇▇▇▇▇▆▆▆▇ 
 test (plugin/trino-hive, test-parquet)   | 2001 | 100%   | 11m 10s | 14m 07s |   338 | 1.2%  | ▼ -45% | ▇▇████████▇██▇▇▇▇▇▇▇▇▇▇▇▇▇▄▄▄▄ 
 test (core/trino-main)                   |  963 | 96%    | 22m 31s | 27m 58s |   336 | 1.2%  | ▼ -8%  | ▇▇██████▇█████▇▇█▇▆▇█      ▇   
 test (plugin/trino-lakehouse)            | 2192 | 99%    | 9m 32s  | 11m 04s |   334 | 1.2%  | ▼ -5%  | ██████████████████▇█▇▇▇▇█▇▇▇▇█ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>39%</td><td>5m 19s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>19%</td><td>2m 20s</td></tr>
<tr><td>Maven Install</td><td>12%</td><td>1m 30s</td></tr>
<tr><td>Maven Checks</td><td>5%</td><td>10m 23s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>22s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>4%</td><td>22s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>24s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>2%</td><td>5m 42s</td></tr>
<tr><td>Build Trino Docker image for product tests</td><td>1%</td><td>26s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>5s</td></tr>
<tr><td>Build and Test Docker Image</td><td>1%</td><td>5m 25s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░▒▒▒▒▒▒▓▓▓▒░▒▒▒░▒▒▒░     |                   33 |  486 
 Tuesday   | ▒░░░▒▓▓▓▒▒▒▒▓▓▓▓█▓▓▓▓▓▓▓     |                   51 |  481 
 Wednesday | ▒░░░▒▓▓▓▓▒▓▒▒░▓▒░▒▒▓▓▒▓▒     |                   44 |  494 
 Thursday  | ▒▓▓▒▒▒▒▒░▒▓▓█▒█▓█▓▒██▓█▓     |                   59 |  500 
 Friday    | ▓▒░▒▒▒█▓█▓░░▒▓▒▒▒█▒▓▒▒▒▒     |                   46 |  500 
 Saturday  | ▒░▒░▒▒▒░░░░░░░░░░░░░▒▓░▒     |                   21 |  499 
 Sunday    | ▓░▒░░░░░░▒░░░░░░░▒▒▒░▒▓▒     |                   22 |  494 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">227835</td><td>3s</td><td>7s</td><td>14m 07s</td><td style="text-align: right">3894</td></tr>
<tr><td>ubuntu-24.04-arm</td><td style="text-align: right">751</td><td>4s</td><td>5s</td><td>16s</td><td style="text-align: right">0</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">544</td><td>2s</td><td>3s</td><td>9s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/7db8302daa05580398529cafbc03408263536cb5/sql/ci-cd/09-queue-time.sql)

Generated on Sat Dec 26 06:13:28 UTC 2026
