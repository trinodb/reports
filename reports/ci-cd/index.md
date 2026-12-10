---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |           91 | ▲ +26% | 72%            | 93%             | 71%     | 18%       | 1%     | ▅▇▇█.▆█▇▄▆▆▇▇▂▅█▇██████▆▄ ▇▇▆█ 
 pull request |          279 | ▼ -17% | 77%            | 81%             | 80%     | 27%       | 3%     | ▇▇▇███▇▇▇▇▇▇▆▆▇▇▇▆▇▇▇▇█▆▇▇▇▇▆█ 
 scheduled    |            7 | = 0%   | 71%            | 100%            | 77%     | 0%        | 0%     | ..███████.████..██████████..██ 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-07 |   58 |     39 |     12 |         7 | 76%          | ███████████████████████████▒▒▒▒▒▒▒▒░░░░░ 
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
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 test (plugin/trino-cassandra)                 |        7 |              6 |          1 | 5%           | .......█▆.▃▃..         
 test (plugin/trino-bigquery)                  |        4 |              3 |          1 | 3%           | .......▄..▄.█.         
 test (lib/trino-filesyst...blob-cache-memory) |        3 |              3 |          0 | 2%           | ............█.         
 pt (SuiteStorageFormatsDetailed)              |        2 |              2 |          0 | 2%           | █...........█.         
 test (plugin/trino-exasol)                    |        2 |              2 |          0 | 1%           | .......█......         
 test (core/trino-main)                        |        1 |              1 |          0 | 1%           | █.............         
 test (plugin/trino-postgresql)                |        1 |              1 |          0 | 1%           | ............█.         
 test (plugin/trino-oracle)                    |        1 |              1 |          0 | 1%           | .......█......         
 test (plugin/trino-iceberg)                   |        1 |              1 |          0 | 1%           | ...........█..         
 test (testing/trino-tests)                    |        1 |              1 |          0 | 1%           | ............█.         
 pt (SuiteHiveBasic)                           |        1 |              1 |          0 | 1%           | ..........█...         
 pt (SuiteExasol)                              |        1 |              1 |          0 | 1%           | .......█......         
 pt (SuiteTpch)                                |        1 |              1 |          0 | 1%           | ......█.......         
 test (plugin/trino-iceberg, cloud-tests)      |        1 |              1 |          0 | 1%           | ............█.         
 maven-checks 25.0.5.1.2                       |        1 |              1 |          0 | 1%           | .....█........         
 artifact-checks                               |        1 |              1 |          0 | 1%           | ....█.........         
(16 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-07 |      98 | 34m 49s   | 37m 47s | █████████░         |         39 | 41m 59s      | 1h 02m    | ███████████░░░░░         
 2026-11-30 |     206 | 34m 48s   | 39m 31s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 17s   | 37m 39s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 08s   | 41m 08s | █████████░░        |         85 | 50m 43s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 18s   | 40m 21s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 46s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 53s   | 41m 29s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 01s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 26s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 41s   | 41m 30s | ██████████░        |         93 | 52m 25s      | 1h 28m    | ██████████████░░░░░░░░░  
 2026-09-28 |     168 | 37m 41s   | 41m 46s | ██████████░        |         63 | 50m 39s      | 56m 45s   | █████████████░░          
 2026-09-21 |     137 | 38m 11s   | 43m 05s | ██████████░        |         55 | 47m 21s      | 1h 03m    | ████████████░░░░░        
 2026-09-14 |     231 | 37m 47s   | 41m 38s | ██████████░        |         99 | 54m 26s      | 1h 20m    | ██████████████░░░░░░░    
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-07 |         2586 | 64%           | 33%         | 3%      |         39 |                  66 | ███████▓▓▓▓                    
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | ████████████████▓▓▓▓▓▒         
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ███████████████▓▓▓▓▓▓▒         
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | █████████████████████▓▓▓▓▓▓▓▓░ 
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████████████████▓▓▓▓▓▓▓▓      
 2026-11-02 |         5164 | 71%           | 26%         | 3%      |         58 |                  89 | ████████████████▓▓▓▓▓▒         
 2026-10-26 |         6553 | 68%           | 30%         | 2%      |         76 |                  86 | ███████████████████▓▓▓▓▓▓▓▓▒   
 2026-10-19 |         7055 | 64%           | 31%         | 2%      |         71 |                  99 | ███████████████████▓▓▓▓▓▓▓▓▓▓░ 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (plugin/trino-ic... floci-and-avro) | 1685 | 98%    | 30m 24s | 34m 12s |   724 | 3.1%  | = 0%   | ███▇███████▇██████████████████ 
 test (testing/trino-tests)               | 1755 | 93%    | 25m 41s | 30m 57s |   671 | 2.9%  | ▼ -8%  | ████▇████▇██▇███▇██▇▇▇█▇▇█▇▇██ 
 test (plugin/trino-iceberg)              | 1687 | 97%    | 25m 39s | 29m 05s |   622 | 2.7%  | ▼ -1%  | █████████▇▇████▇████████▇▇████ 
 pt (SuiteIceberg)                        | 1520 | 100%   | 26m 12s | 28m 58s |   596 | 2.6%  | ▲ +1%  | ██████████████████████████████ 
 test (testing/trino-f...t-tolerant-hive) | 1805 | 98%    | 21m 09s | 23m 50s |   564 | 2.4%  | ▲ +1%  | ███▇▇█████████▇▇████████▇▇████ 
 pt (SuiteDeltaLakeOss)                   | 1455 | 99%    | 25m 41s | 30m 33s |   547 | 2.4%  | ▼ -4%  | ████▆████████▇█▇▇██▇▇▇▇▇█▆▇█▇█ 
 test (plugin/trino-delta-lake)           | 1631 | 98%    | 20m 40s | 23m 29s |   494 | 2.1%  | ▼ -3%  | ██████████████████████████████ 
 test (plugin/trino-hive)                 | 1567 | 97%    | 20m 32s | 24m 11s |   483 | 2.1%  | = 0%   | ▇█▇▇████▇▇▇█▇████▇█▇██▇▇████▇█ 
 pt (SuiteHiveTransactional)              | 1404 | 100%   | 22m 16s | 23m 43s |   473 | 2.0%  | = 0%   | ██████████████████████████████ 
 test (core/trino-main)                   | 1244 | 97%    | 23m 42s | 28m 35s |   433 | 1.9%  | ▼ -1%  | ▇▇▇▇██▇██▇█▇███▇▇▇██▇███▇██▇▇▇ 
 maven-checks 28-ea                       | 2124 | 96%    | 13m 24s | 15m 59s |   427 | 1.8%  | ▼ -9%  | ███▇████▇██▇▇█▇▇▇▇▇█▇▇█▇██▇▇▇█ 
 maven-checks 27                          | 2124 | 96%    | 13m 14s | 15m 39s |   421 | 1.8%  | ▼ -6%  | ██▇██▇▇█▇▇▇█▇██▇▇▇▇▆▇▆▇▇▇▇▇▇▆▆ 
 pt (SuiteIcebergVariants)                | 1522 | 99%    | 17m 06s | 18m 45s |   406 | 1.7%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-druid)                | 1331 | 99%    | 20m 48s | 22m 04s |   403 | 1.7%  | ▼ -1%  | ██████████████████████████████ 
 test (testing/trino-f...olerant-iceberg) | 1805 | 98%    | 14m 06s | 15m 39s |   386 | 1.7%  | ▼ -1%  | █████████████████████████████▇ 
 test (plugin/trino-hive, fte-tests)      | 1562 | 99%    | 16m 23s | 17m 41s |   383 | 1.6%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-hive, test-parquet)   | 1562 | 99%    | 14m 22s | 22m 38s |   372 | 1.6%  | ▼ -16% | █████████▇█▇▅▅▅▅▅▅▅▅▅▅▅▅▆▅▅▆▆▅ 
 test (plugin/trino-de...lake, fte-tests) | 1631 | 99%    | 14m 01s | 15m 25s |   350 | 1.5%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-iceberg, fte-tests)   | 1686 | 99%    | 13m 08s | 14m 33s |   341 | 1.5%  | ▼ -1%  | ██████████████████████████████ 
 error-prone-checks                       | 2102 | 96%    | 9m 01s  | 20m 50s |   339 | 1.5%  | ▼ -4%  | ▄▄▄█▆▅▇█▃▃▃▃▃▃▄▂▃▃▃▃▃▃▃▃▃▃▃▂▃▃ 
 test-other-modules                       | 2103 | 97%    | 11m 27s | 16m 52s |   337 | 1.4%  | ▲ +4%  | ▆▄▅█▆▅▇█▆▆▇▇▇▅▇▃▆▇▆▇▇▇▇▇▇▇▆▆▇█ 
 artifact-checks                          | 2107 | 97%    | 10m 19s | 11m 25s |   326 | 1.4%  | ▼ -1%  | █████████████████████████▇████ 
 maven-checks 25.0.5.1.2                  | 1670 | 96%    | 12m 49s | 14m 55s |   321 | 1.4%  | ▼ -7%  |        █▇██▇▇██▇▇▇▇▇█▇▇█▇██▇▇▇ 
 test (plugin/trino-postgresql)           | 1337 | 98%    | 15m 42s | 18m 04s |   318 | 1.4%  | = 0%   | █████████████████████████████▇ 
 test (plugin/trino-oracle)               | 1344 | 99%    | 15m 25s | 17m 11s |   314 | 1.3%  | ▲ +2%  | ████▇█████████████████████████ 
 test-jdbc-compatibility                  | 2103 | 98%    | 10m 09s | 12m 48s |   297 | 1.3%  | ▲ +5%  | ▇▆▆█▇▇██▆▇▇▇▇▆█▅▆█▇▇█▇▇█▇█▇▆▇█ 
 test (lib/trino-files...ob-cache-memory) | 1405 | 98%    | 13m 57s | 15m 06s |   287 | 1.2%  | ▲ +2%  | ██████████████████████████████ 
 pt (SuiteStorageFormatsDetailed)         | 1521 | 99%    | 11m 41s | 13m 12s |   284 | 1.2%  | ▼ -1%  | ██████████████████████████████ 
 test (plugin/trino-lakehouse)            | 1753 | 98%    | 10m 08s | 11m 22s |   276 | 1.2%  | ▼ -1%  | ██████████████████████████████ 
 test (plugin/trino-singlestore)          | 1330 | 99%    | 13m 22s | 15m 25s |   275 | 1.2%  | ▼ -1%  | ███▇██████████████████████▇███ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>37%</td><td>4m 46s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>23%</td><td>2m 45s</td></tr>
<tr><td>Maven Install</td><td>12%</td><td>1m 51s</td></tr>
<tr><td>Maven Checks</td><td>5%</td><td>10m 35s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>28s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>3%</td><td>21s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>27s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>11s</td></tr>
<tr><td>Load Trino Docker image for product tests</td><td>1%</td><td>15s</td></tr>
<tr><td>Error Prone Checks</td><td>1%</td><td>4m 52s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>4m 38s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░▒▒▒▓▒▓▓▓▒▒▒▓▒▒░▒▒░▒     |                   32 |  291 
 Tuesday   | ▒░░░░░▒▒░▒▓▒▓▓▓▓█▒▒▒▒░░░     |                   33 |  481 
 Wednesday | ▒░░░░▒████▓▓▓▒▓▓▒░▒▒▒▒▓░     |                   46 |  479 
 Thursday  | ▒░▓▒░▓▓▓▒▒▓▓▓▒▒▓▓▓▒▓░▓▒▓     |                   47 |  380 
 Friday    | █▒░▒▒██▒▓▓▒░▒█▓▒▓▓▒░▒░░░     |                   42 |  428 
 Saturday  | ▒░░░░▒▒░░░░░░░░░░░░░░▒░░     |                   16 |  275 
 Sunday    | ▒░░░░░░░░░░░░░░░▒▒░▒░░░▒     |                   17 |  467 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">170226</td><td>2s</td><td>2s</td><td>5m 03s</td><td style="text-align: right">7</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">545</td><td>2s</td><td>3s</td><td>16s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4ef719ab6186bb34b09113aad75930d940a082e0/sql/ci-cd/09-queue-time.sql)

Generated on Thu Dec 10 10:32:38 UTC 2026
