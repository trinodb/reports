---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |           85 | ▼ -40% | 83%            | 59%             | 69%     | 15%       | 0%     | ▅▇▅▅▅▇▇█.▆█▇▄▆▆▇▇▂▅█▇██████▆▄  
 pull request |          327 | ▼ -9%  | 82%            | 75%             | 79%     | 19%       | 5%     | ▆▇▆▆▇▇▇███▇▇▇▇▇▇▆▆▇▇▇▆▇▇▇▇█▆▇█ 
 scheduled    |            7 | = 0%   | 100%           | 71%             | 80%     | 0%        | 0%     | ███...███████.████..██████████ 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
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
 2026-09-21 |   91 |     55 |     30 |         6 | 65%          | ████████████████████████▒▒▒▒▒▒▒▒▒▒▒▒▒░░░ 
 2026-09-14 |  373 |    100 |    180 |        93 | 36%          | ███████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░░░ 
 2026-09-07 |  198 |     54 |     90 |        54 | 38%          | ███████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░░░░ 
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 test (plugin/trino-bigquery)                  |       19 |             18 |          1 | 14%          | .▂█........▁..         
 artifact-checks                               |        9 |              8 |          1 | 5%           | .█.▂....▂.....         
 test (lib/trino-filesystem-gcs, cloud-tests)  |        7 |              7 |          0 | 5%           | .█............         
 build-pt                                      |        6 |              6 |          0 | 3%           | .█............         
 test (plugin/trino-cassandra)                 |        5 |              5 |          0 | 4%           | ...........█▆.         
 test (plugin/trino-googl...eets, cloud-tests) |        4 |              4 |          0 | 2%           | ..█...........         
 test (plugin/trino-iceberg, cloud-tests)      |        3 |              3 |          0 | 2%           | .█............         
 test (testing/trino-tests)                    |        2 |              2 |          0 | 2%           | █.............         
 test (plugin/trino-exasol)                    |        2 |              2 |          0 | 2%           | ...........█..         
 test (plugin/trino-bigquery, cloud-tests-2)   |        1 |              0 |          1 | 7%           | ..█...........         
 test (core/trino-main)                        |        1 |              1 |          0 | 1%           | ....█.........         
 test (plugin/trino-oracle)                    |        1 |              1 |          0 | 1%           | ...........█..         
 pt (SuiteExasol)                              |        1 |              1 |          0 | 1%           | ...........█..         
 pt (SuiteFunctions)                           |        1 |              1 |          0 | 1%           | ..█...........         
 pt (SuiteStorageFormatsDetailed)              |        1 |              1 |          0 | 1%           | ....█.........         
 pt (SuiteTpch)                                |        1 |              1 |          0 | 1%           | ..........█...         
 test (plugin/trino-base-...ugin/trino-thrift) |        1 |              1 |          0 | 1%           | █.............         
 pt (SuiteGcs)                                 |        1 |              1 |          0 | 1%           | █.............         
 test-other-modules                            |        1 |              1 |          0 | 1%           | █.............         
 maven-checks 25.0.5.1.2                       |        1 |              1 |          0 | 1%           | .........█....         
(20 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-11-30 |     203 | 34m 48s   | 39m 21s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 16s   | 37m 42s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 10s   | 41m 18s | ██████████░        |         85 | 50m 37s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 18s   | 40m 19s | ██████████░        |         75 | 45m 56s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 44s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 52s   | 41m 33s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 02s   | 45m 05s | ██████████░░       |         72 | 52m 30s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 24s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 42s   | 41m 30s | ██████████░        |         93 | 52m 27s      | 1h 28m    | ██████████████░░░░░░░░░  
 2026-09-28 |     168 | 37m 41s   | 41m 46s | ██████████░        |         63 | 50m 39s      | 56m 45s   | █████████████░░          
 2026-09-21 |     137 | 38m 10s   | 43m 05s | ██████████░        |         55 | 47m 21s      | 1h 03m    | ████████████░░░░░        
 2026-09-14 |     231 | 37m 45s   | 41m 39s | ██████████░        |         99 | 54m 46s      | 1h 20m    | ██████████████░░░░░░░    
 2026-09-07 |     125 | 38m 49s   | 43m 52s | ██████████░░       |         54 | 51m 21s      | 1h 06m    | █████████████░░░░        
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-11-30 |         5097 | 73%           | 24%         | 3%      |         63 |                  81 | ████████████████▓▓▓▓▓▒         
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ███████████████▓▓▓▓▓▓▒         
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | █████████████████████▓▓▓▓▓▓▓▓░ 
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████████████████▓▓▓▓▓▓▓▓      
 2026-11-02 |         5164 | 71%           | 26%         | 3%      |         58 |                  89 | ████████████████▓▓▓▓▓▒         
 2026-10-26 |         6553 | 68%           | 30%         | 2%      |         76 |                  86 | ███████████████████▓▓▓▓▓▓▓▓▒   
 2026-10-19 |         7055 | 64%           | 31%         | 2%      |         71 |                  99 | ███████████████████▓▓▓▓▓▓▓▓▓▓░ 
 2026-10-12 |         6117 | 59%           | 38%         | 2%      |         69 |                  89 | ███████████████▓▓▓▓▓▓▓▓▓▓▒     
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (plugin/trino-ic... floci-and-avro) | 1753 | 98%    | 30m 21s | 34m 04s |   740 | 3.1%  | ▲ +3%  | ▇██████▇███████▇█████████████▇ 
 test (testing/trino-tests)               | 1822 | 93%    | 26m 15s | 31m 05s |   695 | 2.9%  | ▼ -10% | ████████▇████▇██▇███▇██▇▇▇█▇▇█ 
 test (plugin/trino-iceberg)              | 1755 | 98%    | 25m 22s | 29m 00s |   637 | 2.6%  | = 0%   | █▇█▇█████████▇▇████▇████████▇▇ 
 pt (SuiteIceberg)                        | 1561 | 99%    | 26m 16s | 29m 04s |   609 | 2.5%  | = 0%   | ██████████████████████████████ 
 test (testing/trino-f...t-tolerant-hive) | 1871 | 99%    | 20m 53s | 23m 47s |   576 | 2.4%  | ▲ +2%  | ▇██████▇█████████████████████▇ 
 pt (SuiteDeltaLakeOss)                   | 1500 | 99%    | 25m 48s | 30m 49s |   567 | 2.3%  | ▼ -7%  | ████████▆████████▇█▇▇██▇▇▇▇▇█▆ 
 test (plugin/trino-delta-lake)           | 1698 | 98%    | 20m 44s | 23m 28s |   510 | 2.1%  | ▼ -2%  | ██████████████████████████████ 
 test (plugin/trino-hive)                 | 1628 | 97%    | 20m 32s | 24m 04s |   497 | 2.1%  | = 0%   | ▇▇██▇█▇▇████▇▇▇█▇████▇█▇██▇███ 
 pt (SuiteHiveTransactional)              | 1441 | 99%    | 22m 19s | 23m 50s |   484 | 2.0%  | ▼ -1%  | ██████████████████████████████ 
 test (core/trino-main)                   | 1296 | 97%    | 24m 02s | 28m 26s |   446 | 1.8%  | ▼ -2%  | █▇██▇▇▇▇██▇██▇▇▇███▇▇▇█▇▇███▆█ 
 maven-checks 28-ea                       | 2178 | 96%    | 13m 40s | 16m 20s |   443 | 1.8%  | ▼ -6%  | ▇██████▇████▇██▇▇█▇▇▇▇▇█▇▇█▇██ 
 maven-checks 27                          | 2178 | 97%    | 13m 24s | 16m 00s |   437 | 1.8%  | ▼ -9%  | ▇█████▇██▇▇█▇▇▇█▇██▇▇▇▇▆▇▆▇▇▇▇ 
 pt (SuiteIcebergVariants)                | 1563 | 99%    | 17m 10s | 18m 53s |   416 | 1.7%  | ▼ -1%  | ██████████████████████████████ 
 test (plugin/trino-druid)                | 1381 | 99%    | 20m 50s | 22m 05s |   414 | 1.7%  | ▼ -1%  | █████████████████████████████▇ 
 test (plugin/trino-hive, test-parquet)   | 1622 | 99%    | 15m 48s | 22m 55s |   402 | 1.7%  | ▼ -31% | ▇████████████▇█▇▅▅▅▅▅▅▅▅▅▅▅▅▆▅ 
 test (testing/trino-f...olerant-iceberg) | 1870 | 99%    | 14m 09s | 15m 35s |   396 | 1.6%  | ▲ +5%  | ██████████████████████████████ 
 test (plugin/trino-hive, fte-tests)      | 1622 | 99%    | 16m 20s | 17m 36s |   394 | 1.6%  | ▲ +1%  | ██████████████████████████████ 
 error-prone-checks                       | 2152 | 96%    | 9m 18s  | 26m 57s |   388 | 1.6%  | ▼ -5%  | █▇▇▇▄▄▄█▆▅▇█▃▃▃▃▃▃▃▂▃▃▃▃▃▃▃▃▃▃ 
 test (plugin/trino-de...lake, fte-tests) | 1696 | 99%    | 14m 00s | 15m 24s |   360 | 1.5%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-iceberg, fte-tests)   | 1753 | 99%    | 13m 13s | 14m 37s |   355 | 1.5%  | ▼ -2%  | ██████████████████████████████ 
 test-other-modules                       | 2153 | 98%    | 11m 37s | 16m 57s |   346 | 1.4%  | ▲ +8%  | ████▆▄▅█▇▅▇█▇▇▇▇▇▅█▃▆█▆▇▇▇█▇▇█ 
 artifact-checks                          | 2158 | 97%    | 10m 23s | 11m 30s |   334 | 1.4%  | ▼ -2%  | █████████████████████████████▇ 
 test (plugin/trino-postgresql)           | 1387 | 98%    | 15m 41s | 18m 02s |   327 | 1.4%  | ▲ +1%  | ██████████████████████████████ 
 test (plugin/trino-oracle)               | 1389 | 99%    | 15m 18s | 17m 05s |   320 | 1.3%  | ▲ +3%  | ████████▇█████████████████████ 
 test-jdbc-compatibility                  | 2154 | 99%    | 10m 14s | 12m 53s |   307 | 1.3%  | ▲ +5%  | ████▇▆▆█▇▇██▆▇▇▇▇▆█▅▆█▇▇█▇▇█▇█ 
 pt (SuiteStorageFormatsDetailed)         | 1562 | 99%    | 11m 49s | 13m 33s |   295 | 1.2%  | ▼ -3%  | ██████████████▇▇▇▇▇▇▇▇▇▇▇▇▇█▇█ 
 test (lib/trino-files...ob-cache-memory) | 1454 | 98%    | 13m 55s | 15m 03s |   294 | 1.2%  | ▲ +2%  | █████████████████████████████▇ 
 test (plugin/trino-lakehouse)            | 1819 | 98%    | 10m 09s | 11m 24s |   284 | 1.2%  | ▲ +1%  | ███████▇██████████████████████ 
 test (plugin/trino-singlestore)          | 1379 | 99%    | 13m 20s | 15m 20s |   282 | 1.2%  | ▲ +3%  | ▇██████▇██████████████████████ 
 pt (SuiteDeltaLakeDatabricks18)          |  598 | 99%    | 35m 13s | 1h 02m  |   279 | 1.2%  | ▲ +21% | ▁▁▁▁▄▅▄▄▄▃▄▅▅▄▄▃▄▄▆▄▄▄█▃▄▄▄▅▄▃ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>37%</td><td>4m 38s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>23%</td><td>2m 44s</td></tr>
<tr><td>Maven Install</td><td>12%</td><td>1m 52s</td></tr>
<tr><td>Maven Checks</td><td>5%</td><td>10m 42s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>28s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>3%</td><td>21s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>29s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>11s</td></tr>
<tr><td>Load Trino Docker image for product tests</td><td>1%</td><td>15s</td></tr>
<tr><td>Error Prone Checks</td><td>1%</td><td>4m 58s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>4m 50s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░░▒▒▓▒▒▓▓▒▓▒▓▒▒░░▒░▒     |                   34 |  291 
 Tuesday   | ▒░░░░▒▒▒▒▒▓▒██▓██▒▒▒▒▒░▒     |                   44 |  489 
 Wednesday | ▒▒░░░▓██▓▓▒▓▒░▒▒▒▒▒▒▒▒▓░     |                   41 |  479 
 Thursday  | ▒░▒▒░▒▓▓▒▒▓▓▓▒▒▓▓▓▒▓░▓▒▓     |                   47 |  380 
 Friday    | █▒░▒▒▓▓▒▓▓▒░▒█▓▒▒▓░░▒░░░     |                   42 |  428 
 Saturday  | ▒░░░░▒▒░░░░░░░░░░░░░░▒░░     |                   16 |  275 
 Sunday    | ░░░░░░░░░░░░░░▒░▓▒▒▒▒░░▒     |                   24 |  467 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">159018</td><td>2s</td><td>2s</td><td>5m 03s</td><td style="text-align: right">15</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">510</td><td>2s</td><td>3s</td><td>16s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4445e35742a79d03f2cb8b7fe20dbba4251f8240/sql/ci-cd/09-queue-time.sql)

Generated on Sun Dec 06 06:14:26 UTC 2026
