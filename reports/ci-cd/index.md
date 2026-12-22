---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |          159 | ▲ +27% | 72%            | 80%             | 73%     | 18%       | 1%     | ▇▂▅█▇██████▆▄ ▇▇▆█▇█▅▆██▇▅▆▅██ 
 pull request |          453 | ▼ -11% | 78%            | 74%             | 77%     | 11%       | 7%     | ▆▆▇▇▇▆▇▇▇▇█▆▇▇▇▇▆▇▇▆▇▆▆▇▇▇▆▆▇▆ 
 scheduled    |            7 | = 0%   | 57%            | 100%            | 77%     | 0%        | 0%     | ██..██████████..█████████.█..█ 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-21 |   17 |     16 |      1 |         0 | 94%          | ██████████████████████████████████████▒▒ 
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
[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 pt (SuiteDeltaLakeDatabricks18)               |       11 |             11 |          0 | 5%           | .........▁▂█..         
 test (lib/trino-filesyst...blob-cache-memory) |        9 |              9 |          0 | 4%           | █.......▃█▆...         
 artifact-checks                               |        6 |              6 |          0 | 2%           | ....██▄...▄...         
 test (testing/trino-faul...ant-hive-adaptive) |        4 |              4 |          0 | 4%           | ........▄█.▄..         
 build-pt                                      |        4 |              4 |          0 | 1%           | ..█.▃.........         
 test (plugin/trino-delta-lake, test-core)     |        3 |              3 |          0 | 3%           | .........▄.█..         
 test (plugin/trino-bigquery)                  |        3 |              2 |          1 | 2%           | █........▄....         
 test (client/trino-jdbc,...core/trino-web-ui) |        3 |              2 |          1 | 1%           | ........██..█.         
 pt (SuiteStorageFormatsDetailed)              |        2 |              2 |          0 | 2%           | █....█........         
 test (plugin/trino-cassandra)                 |        2 |              2 |          0 | 1%           | .........██...         
 test (plugin/trino-postgresql)                |        2 |              2 |          0 | 1%           | █.█...........         
 test (plugin/trino-mongodb)                   |        2 |              2 |          0 | 1%           | .........██...         
 test (plugin/trino-iceberg, cloud-tests)      |        2 |              2 |          0 | 1%           | █..........█..         
 test-other-modules                            |        2 |              2 |          0 | 1%           | .........█..█.         
 test (plugin/trino-hive, test-core)           |        1 |              1 |          0 | 1%           | .........█....         
 test (testing/trino-tests, test-core)         |        1 |              1 |          0 | 1%           | .........█....         
 test (testing/trino-tests)                    |        1 |              1 |          0 | 1%           | █.............         
 test (plugin/trino-iceberg, test-core)        |        1 |              1 |          0 | 1%           | ..........█...         
 pt (SuiteDeltaLakeAlluxioCaching)             |        1 |              1 |          0 | 1%           | ......█.......         
 test (plugin/trino-delta-lake)                |        1 |              1 |          0 | 1%           | ......█.......         
 test (plugin/trino-oracle)                    |        1 |              0 |          1 | 1%           | ...........█..         
 test (plugin/trino-sqlserver)                 |        1 |              1 |          0 | &lt;1%          | ..........█...         
 pt (SuiteMysql)                               |        1 |              1 |          0 | &lt;1%          | .........█....         
 pt (SuiteHiveSpark)                           |        1 |              1 |          0 | &lt;1%          | .....█........         
(24 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-21 |      46 | 16m 32s   | 19m 36s | ████░              |         16 | 19m 02s      | 21m 32s   | █████░                   
 2026-12-14 |     363 | 25m 27s   | 32m 47s | ███████░░          |        115 | 26m 27s      | 33m 44s   | ███████░░                
 2026-12-07 |     197 | 34m 33s   | 38m 32s | █████████░         |         70 | 45m 14s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 46s   | 39m 27s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 16s   | 37m 39s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 08s   | 41m 12s | █████████░░        |         85 | 50m 43s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 16s   | 40m 19s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 42s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 43s   | 41m 29s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 04s   | 45m 09s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 25s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 42s   | 41m 30s | ██████████░        |         93 | 52m 25s      | 1h 28m    | ██████████████░░░░░░░░░  
 2026-09-28 |     168 | 37m 37s   | 41m 46s | ██████████░        |         63 | 50m 39s      | 56m 45s   | █████████████░░          
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-21 |          813 | 71%           | 26%         | 3%      |         16 |                  51 | ██▓                            
 2026-12-14 |         8845 | 74%           | 24%         | 1%      |        111 |                  80 | ██████████████████████▓▓▓▓▓▓▓▒ 
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | █████████████▓▓▓▓▒             
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | █████████████▓▓▓▓              
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ████████████▓▓▓▓▓              
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | ████████████████▓▓▓▓▓▓▓░       
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████████████▓▓▓▓▓▓▓           
 2026-11-02 |         5164 | 71%           | 26%         | 3%      |         58 |                  89 | ████████████▓▓▓▓▓░             
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (testing/trino-f...t-tolerant-hive) | 2074 | 99%    | 19m 32s | 23m 32s |   582 | 2.3%  | ▼ -40% | ███▇████████▇▇████████▇▇▆▄▄▄▅▄ 
 test (plugin/trino-iceberg)              | 1523 | 97%    | 24m 46s | 28m 52s |   557 | 2.2%  | ▼ -10% | ███▇████████▇▇████▇▇▇█▇▇▇      
 pt (SuiteIceberg)                        | 1799 | 100%   | 24m 37s | 28m 24s |   553 | 2.2%  | ▼ -74% | ███████████████████████▃▃▃▂▂▂▂ 
 test (testing/trino-tests)               | 1420 | 94%    | 24m 34s | 29m 26s |   524 | 2.1%  | ▼ -10% | ▇███▇██▇▇▇█▇▇█▇▇██▇█▇▇▇▇       
 test (plugin/trino-ic... floci-and-avro) | 1154 | 98%    | 30m 45s | 34m 18s |   498 | 2.0%  |        | ███████████████████▇▇▇         
 pt (SuiteDeltaLakeOss)                   | 1728 | 99%    | 21m 22s | 27m 38s |   498 | 2.0%  | ▼ -67% | █▇█▇████▇▇███▆█████▇▇▇█▃▃▃▃▃▃▃ 
 maven-checks 28-ea                       | 2320 | 96%    | 12m 21s | 15m 03s |   447 | 1.8%  | ▲ +1%  | ███▇██▇█▇▇█▇██▇▇▇▇▇▇▇▅▇▇▇▇████ 
 maven-checks 25.0.5.1.2                  | 2317 | 96%    | 12m 14s | 14m 41s |   443 | 1.8%  | ▼ -1%  | ████▇▇▇█████▇██▇█▇▇▇▇▇▇█▇▇████ 
 maven-checks 27                          | 2318 | 96%    | 12m 05s | 14m 46s |   440 | 1.8%  | ▲ +1%  | █████▇█▇█▇██████▇▇▇▇█▅▇█▇▇▇▇██ 
 pt (SuiteHiveTransactional)              | 1675 | 100%   | 21m 43s | 23m 10s |   437 | 1.7%  | ▼ -75% | ███████████████████████▃▃▂▂▂▂▃ 
 test (plugin/trino-delta-lake)           | 1452 | 98%    | 19m 49s | 23m 08s |   432 | 1.7%  | ▼ -10% | █████████████████████▇▇▇▇      
 test (plugin/trino-hive)                 | 1395 | 98%    | 20m 18s | 24m 06s |   427 | 1.7%  | ▼ -8%  | ▇████▇█▇██▇▇████▇██▇▇▇▇▇▇      
 pt (SuiteIcebergVariants)                | 1803 | 99%    | 16m 40s | 18m 11s |   415 | 1.7%  | ▼ -46% | ███████████████████████▅▅▅▅▅▅▅ 
 test (testing/trino-f...olerant-iceberg) | 2074 | 99%    | 13m 10s | 15m 23s |   415 | 1.7%  | ▼ -22% | ███████████████████▇██▇▇▇▆▆▆▆▆ 
 test (core/trino-main)                   | 1195 | 96%    | 22m 42s | 28m 06s |   410 | 1.6%  | ▼ -6%  | ███▇▇▇██▇███▇██▇▇▇▇▇▇▇▆▇▇      
 test (plugin/trino-hive, fte-tests)      | 1807 | 99%    | 15m 20s | 17m 14s |   399 | 1.6%  | ▼ -38% | █████████████████████▇▇▇▇▅▅▅▅▅ 
 test (plugin/trino-druid)                | 1644 | 99%    | 18m 10s | 21m 48s |   381 | 1.5%  | ▼ -58% | █████████████████████▄▄▄▄▄▄▄▄▄ 
 test-other-modules                       | 2309 | 97%    | 11m 17s | 16m 39s |   378 | 1.5%  | ▼ -4%  | █▆█▃▆█▇█████▇█▇▇████▇▇▇▇█▇██▇▇ 
 test (plugin/trino-oracle)               | 1655 | 99%    | 14m 41s | 16m 44s |   372 | 1.5%  | ▼ -8%  | █████████████████████████▇████ 
 test (plugin/trino-de...lake, fte-tests) | 1878 | 99%    | 13m 09s | 14m 56s |   366 | 1.5%  | ▼ -32% | ████████████████████████▇▅▆▆▅▆ 
 artifact-checks                          | 2311 | 97%    | 10m 02s | 11m 17s |   357 | 1.4%  | ▼ -1%  | ██████████████████████████████ 
 test (plugin/trino-postgresql)           | 1655 | 98%    | 13m 46s | 17m 23s |   354 | 1.4%  | ▼ -23% | █████████████████████▇▆▆▆▆▆▆▆▆ 
 test (plugin/trino-iceberg, fte-tests)   | 1943 | 99%    | 12m 16s | 13m 59s |   350 | 1.4%  | ▼ -38% | ███████████████████████▇▇▅▅▅▅▅ 
 test (plugin/trino-hive, test-parquet)   | 1809 | 99%    | 11m 52s | 14m 24s |   336 | 1.3%  | ▼ -8%  | █▇▇▇▇▇████████▇██▇▇▇▇▇▇▇▇▇▇▇▇▇ 
 test-jdbc-compatibility                  | 2301 | 99%    | 10m 10s | 12m 31s |   326 | 1.3%  | ▼ -3%  | ▇▆█▅▆█▇▇█▇▇█▇█▇▆██▇▇█▇▇▇▇▇▇▇▇▇ 
 test (lib/trino-files...ob-cache-memory) | 1678 | 97%    | 13m 19s | 14m 56s |   325 | 1.3%  | ▼ -27% | ████████████████████████▇▆▆▆▆▆ 
 test (plugin/trino-mysql)                | 1645 | 99%    | 12m 21s | 14m 45s |   317 | 1.3%  | ▼ -10% | ██████████████████████▇▇▇▇▇▇▇▇ 
 pt (SuiteCompatibility)                  | 1802 | 100%   | 10m 56s | 12m 11s |   314 | 1.3%  | ▲ +1%  | ██████████████████████████████ 
 test (plugin/trino-lakehouse)            | 2008 | 98%    | 9m 42s  | 11m 10s |   306 | 1.2%  | ▼ -6%  | ██████████████████████▇█▇▇▇▇██ 
 test (plugin/trino-ba...in/trino-thrift) | 1838 | 99%    | 11m 02s | 13m 27s |   303 | 1.2%  | ▼ -8%  | ███▇▇███▇██████▇██▇▇▇▇▇▇▇▇▇▇▇▇ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>39%</td><td>4m 58s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>21%</td><td>2m 30s</td></tr>
<tr><td>Maven Install</td><td>11%</td><td>1m 35s</td></tr>
<tr><td>Maven Checks</td><td>5%</td><td>10m 19s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>25s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>4%</td><td>22s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>23s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>2%</td><td>5m 37s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>7s</td></tr>
<tr><td>Build Trino Docker image for product tests</td><td>1%</td><td>27s</td></tr>
<tr><td>Build and Test Docker Image</td><td>1%</td><td>5m 24s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░░▒▒▒▒▒▓▓▒▒░▒▒▒░▒▒▒░     |                   33 |  486 
 Tuesday   | ▒░░░░▓▓▒▒▒▒▒▓▓▓▓█▓▓▓▓▒▒▒     |                   47 |  481 
 Wednesday | ▒░░░░▓▓███▓▓▓▒▓▓░░▒▒▒░▒▒     |                   48 |  479 
 Thursday  | ▒░▒░░▒▒░░▒▒▒▓▒▒░▒▒▒▓▒▒▓▒     |                   35 |  500 
 Friday    | ▓▒░▒▒▓█▓▓▓░░▒█▓▒▒█▒▒▒▒▒░     |                   45 |  479 
 Saturday  | ▒░▒░▒▒▒░░░░░░░░░░░░░▒▓░▒     |                   21 |  499 
 Sunday    | ▒░▒░░░░░░▒░░░░░░░▒▒▒░▒▓▒     |                   22 |  494 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">200133</td><td>2s</td><td>6s</td><td>5m 23s</td><td style="text-align: right">721</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">566</td><td>2s</td><td>3s</td><td>8s</td><td style="text-align: right">0</td></tr>
<tr><td>ubuntu-24.04-arm</td><td style="text-align: right">219</td><td>4s</td><td>5s</td><td>15s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/651ca7f764be0149aa16cf0ec1e9f577cf5379bf/sql/ci-cd/09-queue-time.sql)

Generated on Tue Dec 22 06:14:21 UTC 2026
