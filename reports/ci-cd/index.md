---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |          168 | ▲ +51% | 72%            | 87%             | 74%     | 18%       | 2%     | ▂▅█▇██████▆▄ ▇▇▆█▇█▅▆██▇▅▆▅█▇█ 
 pull request |          453 | ▼ -15% | 77%            | 77%             | 78%     | 9%        | 9%     | ▆▇▇▇▆▇▇▇▇█▆▇▇▇▇▆▇▇▆▇▆▆▇▇▇▆▆▇▇▆ 
 scheduled    |            7 | = 0%   | 43%            | 100%            | 73%     | 0%        | 0%     | █..██████████..█████████.█..█. 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-21 |   44 |     37 |      4 |         3 | 90%          | ██████████████████████████████████▒▒▒░░░ 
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
[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 pt (SuiteDeltaLakeDatabricks18)               |       11 |             11 |          0 | 5%           | ........▁▂█...         
 test (testing/trino-faul...ant-hive-adaptive) |        6 |              5 |          1 | 5%           | .......▄█.▄.▄▄         
 test (lib/trino-filesyst...blob-cache-memory) |        6 |              6 |          0 | 3%           | .......▃█▆....         
 artifact-checks                               |        6 |              6 |          0 | 2%           | ...██▄...▄....         
 test (client/trino-jdbc,...core/trino-web-ui) |        4 |              3 |          1 | 2%           | .......██..██.         
 build-pt                                      |        4 |              4 |          0 | 1%           | .█.▃..........         
 test (plugin/trino-delta-lake, test-core)     |        3 |              3 |          0 | 3%           | ........▄.█...         
 test (plugin/trino-cassandra)                 |        2 |              2 |          0 | 1%           | ........██....         
 test (plugin/trino-mongodb)                   |        2 |              2 |          0 | 1%           | ........██....         
 test-other-modules                            |        2 |              2 |          0 | 1%           | ........█..█..         
 pt (SuiteDeltaLakeAlluxioCaching)             |        1 |              1 |          0 | 1%           | .....█........         
 pt (SuiteStorageFormatsDetailed)              |        1 |              1 |          0 | 1%           | ....█.........         
 test (plugin/trino-delta-lake)                |        1 |              1 |          0 | 1%           | .....█........         
 test (plugin/trino-hive, test-core)           |        1 |              1 |          0 | 1%           | ........█.....         
 test (testing/trino-tests, test-core)         |        1 |              1 |          0 | 1%           | ........█.....         
 test (plugin/trino-iceberg, test-core)        |        1 |              1 |          0 | 1%           | .........█....         
 test (plugin/trino-bigquery)                  |        1 |              0 |          1 | 1%           | ........█.....         
 test (plugin/trino-oracle)                    |        1 |              0 |          1 | 1%           | ..........█...         
 test (plugin/trino-sqlserver)                 |        1 |              1 |          0 | 1%           | .........█....         
 test (plugin/trino-postgresql)                |        1 |              1 |          0 | &lt;1%          | .█............         
 test (plugin/trino-iceberg, cloud-tests)      |        1 |              1 |          0 | &lt;1%          | ..........█...         
 pt (SuiteMysql)                               |        1 |              1 |          0 | &lt;1%          | ........█.....         
 pt (SuiteRanger)                              |        1 |              1 |          0 | &lt;1%          | ............█.         
 pt (SuiteHiveSpark)                           |        1 |              1 |          0 | &lt;1%          | ....█.........         
 maven-checks 25.0.5.1.2                       |        1 |              1 |          0 | &lt;1%          | ............█.         
(25 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-21 |     111 | 16m 25s   | 19m 03s | ████░              |         36 | 17m 52s      | 23m 22s   | █████░                   
 2026-12-14 |     363 | 25m 43s   | 32m 39s | ███████░░          |        115 | 26m 32s      | 33m 44s   | ███████░░                
 2026-12-07 |     197 | 34m 34s   | 38m 32s | █████████░         |         70 | 45m 14s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 49s   | 39m 27s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 18s   | 37m 42s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 07s   | 41m 08s | █████████░░        |         85 | 50m 43s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 19s   | 40m 39s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 44s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 56s   | 41m 31s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 02s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 26s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 41s   | 41m 30s | ██████████░        |         93 | 52m 25s      | 1h 28m    | ██████████████░░░░░░░░░  
 2026-09-28 |     168 | 37m 39s   | 41m 46s | ██████████░        |         63 | 50m 39s      | 56m 45s   | █████████████░░          
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-21 |         2028 | 75%           | 23%         | 2%      |         37 |                  55 | █████▓▓                        
 2026-12-14 |         8845 | 74%           | 24%         | 1%      |        111 |                  80 | ██████████████████████▓▓▓▓▓▓▓▒ 
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | █████████████▓▓▓▓▒             
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | █████████████▓▓▓▓              
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ████████████▓▓▓▓▓              
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | ████████████████▓▓▓▓▓▓▓░       
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████████████▓▓▓▓▓▓▓           
 2026-11-02 |         5164 | 71%           | 26%         | 3%      |         58 |                  89 | ████████████▓▓▓▓▓░             
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (testing/trino-f...t-tolerant-hive) | 2121 | 99%    | 19m 09s | 23m 28s |   580 | 2.3%  | ▼ -45% | ██▇████████▇▇████████▇▇▆▄▄▄▅▄▄ 
 pt (SuiteIceberg)                        | 1834 | 100%   | 24m 20s | 28m 20s |   539 | 2.1%  | ▼ -74% | ██████████████████████▃▃▃▂▂▂▂▃ 
 test (plugin/trino-iceberg)              | 1455 | 97%    | 24m 46s | 28m 50s |   531 | 2.1%  | ▼ -10% | ██▇████████▇▇████▇▇▇█▇▇▇       
 test (testing/trino-tests)               | 1347 | 95%    | 24m 36s | 29m 26s |   495 | 2.0%  |        | ███▇██▇▇▇█▇▇█▇▇██▇█▇▇▇▇        
 pt (SuiteDeltaLakeOss)                   | 1763 | 99%    | 20m 26s | 27m 28s |   487 | 1.9%  | ▼ -67% | ▇█▇████▇▇███▆█████▇▇▇█▃▃▃▃▃▃▃▃ 
 test (plugin/trino-ic... floci-and-avro) | 1086 | 98%    | 30m 25s | 34m 20s |   467 | 1.8%  |        | ██████████████████▇▇▇          
 maven-checks 28-ea                       | 2349 | 97%    | 12m 19s | 15m 01s |   452 | 1.8%  | = 0%   | ██▇██▇█▇▇█▇██▇▇▇▇▇▇▇▅▇▇▇▇███▇▇ 
 maven-checks 25.0.5.1.2                  | 2346 | 97%    | 12m 14s | 14m 39s |   449 | 1.8%  | ▼ -1%  | ███▇▇▇█████▇██▇█▇▇▇▇▇▇█▇▇█████ 
 maven-checks 27                          | 2347 | 97%    | 12m 07s | 14m 45s |   447 | 1.8%  | ▲ +1%  | ████▇█▇█▇██████▇▇▇▇█▅▇█▇▇▇▇██▇ 
 pt (SuiteHiveTransactional)              | 1710 | 100%   | 21m 35s | 23m 07s |   427 | 1.7%  | ▼ -75% | ██████████████████████▃▃▂▂▂▂▃▂ 
 test (testing/trino-f...olerant-iceberg) | 2121 | 99%    | 12m 58s | 15m 20s |   419 | 1.7%  | ▼ -25% | ██████████████████▇██▇▇▇▆▆▆▆▆▅ 
 pt (SuiteIcebergVariants)                | 1838 | 99%    | 16m 34s | 18m 05s |   414 | 1.6%  | ▼ -45% | ██████████████████████▅▅▅▅▅▅▅▅ 
 test (plugin/trino-delta-lake)           | 1386 | 98%    | 19m 43s | 22m 56s |   411 | 1.6%  | ▼ -7%  | ████████████████████▇▇▇▇       
 test (plugin/trino-hive)                 | 1332 | 98%    | 20m 26s | 24m 06s |   407 | 1.6%  | ▼ -6%  | ████▇█▇██▇▇████▇██▇▇▇▇▇▇       
 test (plugin/trino-hive, fte-tests)      | 1850 | 99%    | 15m 08s | 17m 10s |   399 | 1.6%  | ▼ -39% | ████████████████████▇▇▇▇▅▅▅▅▅▄ 
 test (core/trino-main)                   | 1141 | 96%    | 22m 36s | 28m 03s |   389 | 1.5%  | ▲ +2%  | ██▇▇▇██▇███▇██▇▇▇▇▇▇▇▆▇▇       
 test-other-modules                       | 2344 | 97%    | 11m 07s | 16m 27s |   381 | 1.5%  | ▼ -5%  | ▆█▃▆█▇█████▇█▇▇████▇▇▇▇█▇██▇▇▆ 
 test (plugin/trino-oracle)               | 1693 | 99%    | 14m 35s | 16m 41s |   376 | 1.5%  | ▼ -9%  | ████████████████████████▇███▇▅ 
 test (plugin/trino-druid)                | 1681 | 99%    | 13m 27s | 21m 45s |   376 | 1.5%  | ▼ -57% | ████████████████████▄▄▄▄▄▄▄▄▄▄ 
 test (plugin/trino-de...lake, fte-tests) | 1923 | 99%    | 12m 59s | 14m 51s |   367 | 1.4%  | ▼ -35% | ███████████████████████▇▅▆▆▅▅▅ 
 artifact-checks                          | 2344 | 97%    | 10m 01s | 11m 17s |   361 | 1.4%  | ▼ -1%  | ██████████████████████████████ 
 test (plugin/trino-postgresql)           | 1693 | 98%    | 13m 32s | 17m 18s |   357 | 1.4%  | ▼ -24% | ████████████████████▇▆▆▆▆▆▆▆▆▆ 
 test (plugin/trino-iceberg, fte-tests)   | 1989 | 99%    | 12m 07s | 13m 50s |   349 | 1.4%  | ▼ -41% | ██████████████████████▇▇▅▅▅▅▅▄ 
 test (plugin/trino-hive, test-parquet)   | 1852 | 100%   | 11m 45s | 14m 19s |   339 | 1.3%  | ▼ -8%  | ▇▇▇▇▇████████▇██▇▇▇▇▇▇▇▇▇▇▇▇▇▄ 
 test-jdbc-compatibility                  | 2332 | 99%    | 10m 06s | 12m 28s |   330 | 1.3%  | ▼ -2%  | ▆█▅▆█▇▇█▇▇█▇█▇▆██▇▇█▇▇▇▇▇▇▇▇▇▇ 
 test (lib/trino-files...ob-cache-memory) | 1713 | 98%    | 13m 04s | 14m 55s |   327 | 1.3%  | ▼ -28% | ███████████████████████▇▆▆▆▆▆▆ 
 pt (SuiteCompatibility)                  | 1837 | 100%   | 10m 56s | 12m 11s |   321 | 1.3%  | ▲ +1%  | ██████████████████████████████ 
 test (plugin/trino-mysql)                | 1679 | 99%    | 12m 14s | 14m 42s |   320 | 1.3%  | ▼ -11% | █████████████████████▇▇▇▇▇▇▇▇▇ 
 test (plugin/trino-lakehouse)            | 2054 | 99%    | 9m 38s  | 11m 09s |   312 | 1.2%  | ▼ -6%  | █████████████████████▇█▇▇▇▇█▇▇ 
 test (plugin/trino-sqlserver)            | 1692 | 99%    | 11m 33s | 13m 40s |   306 | 1.2%  | ▼ -13% | █████████████████████▇▇▇▇▇▇▇▇▇ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>39%</td><td>5m 14s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>20%</td><td>2m 27s</td></tr>
<tr><td>Maven Install</td><td>11%</td><td>1m 33s</td></tr>
<tr><td>Maven Checks</td><td>5%</td><td>10m 19s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>24s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>4%</td><td>21s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>23s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>2%</td><td>5m 38s</td></tr>
<tr><td>Build Trino Docker image for product tests</td><td>1%</td><td>26s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>6s</td></tr>
<tr><td>Build and Test Docker Image</td><td>1%</td><td>5m 24s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░░▒▒▒▒▒▓▓▒▒░▒▒▒░▒▒▒░     |                   33 |  486 
 Tuesday   | ▒░░░▒▓▓▓▒▒▒▒▓▓▓▓█▓▓▓▓▓▓▓     |                   51 |  481 
 Wednesday | ▒░░░░▓▓███▓▓▓▒▓▓░░▒▒▒░▒▒     |                   48 |  479 
 Thursday  | ▒░▒░░▒▒░░▒▒▒▓▒▒░▒▒▒▓▒▒▓▒     |                   35 |  500 
 Friday    | ▓▒░▒▒▓█▓▓▓░░▒█▓▒▒█▒▒▒▒▒░     |                   45 |  479 
 Saturday  | ▒░▒░▒▒▒░░░░░░░░░░░░░▒▓░▒     |                   21 |  499 
 Sunday    | ▒░▒░░░░░░▒░░░░░░░▒▒▒░▒▓▒     |                   22 |  494 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">204338</td><td>2s</td><td>7s</td><td>5m 23s</td><td style="text-align: right">721</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">544</td><td>2s</td><td>3s</td><td>8s</td><td style="text-align: right">0</td></tr>
<tr><td>ubuntu-24.04-arm</td><td style="text-align: right">339</td><td>4s</td><td>5s</td><td>15s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/a9180ebb0bffaf53f233b477310010c89bc026ff/sql/ci-cd/09-queue-time.sql)

Generated on Wed Dec 23 06:14:07 UTC 2026
