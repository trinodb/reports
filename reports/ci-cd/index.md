---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |           74 | ▼ -33% | 79%            | 76%             | 69%     | 16%       | 0%     | ▅▅▅▇▇█.▆█▇▄▆▆▇▇▂▅█▇██████▆▄ ▇  
 pull request |          260 | ▼ -21% | 82%            | 79%             | 79%     | 19%       | 4%     | ▆▆▇▇▇███▇▇▇▇▇▇▆▆▇▇▇▆▇▇▇▇█▆▇▇▇█ 
 scheduled    |            7 | = 0%   | 71%            | 71%             | 73%     | 0%        | 0%     | █...███████.████..██████████.. 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
 2026-12-07 |   16 |     13 |      2 |         1 | 87%          | █████████████████████████████████▒▒▒▒▒░░ 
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
[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 test (plugin/trino-bigquery)                  |       17 |             15 |          2 | 13%          | █........▁..▁.         
 test (plugin/trino-cassandra)                 |        7 |              6 |          1 | 5%           | .........█▆.▃▃         
 test (plugin/trino-googl...eets, cloud-tests) |        4 |              4 |          0 | 3%           | █.............         
 test (plugin/trino-exasol)                    |        2 |              2 |          0 | 2%           | .........█....         
 artifact-checks                               |        2 |              1 |          1 | 1%           | .█....█.......         
 test (plugin/trino-bigquery, cloud-tests-2)   |        1 |              0 |          1 | 7%           | █.............         
 test (core/trino-main)                        |        1 |              1 |          0 | 1%           | ..█...........         
 test (plugin/trino-oracle)                    |        1 |              1 |          0 | 1%           | .........█....         
 pt (SuiteHiveBasic)                           |        1 |              1 |          0 | 1%           | ............█.         
 pt (SuiteExasol)                              |        1 |              1 |          0 | 1%           | .........█....         
 pt (SuiteFunctions)                           |        1 |              1 |          0 | 1%           | █.............         
 pt (SuiteStorageFormatsDetailed)              |        1 |              1 |          0 | 1%           | ..█...........         
 pt (SuiteTpch)                                |        1 |              1 |          0 | 1%           | ........█.....         
 maven-checks 25.0.5.1.2                       |        1 |              1 |          0 | 1%           | .......█......         
(14 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-07 |      24 | 33m 21s   | 36m 51s | █████████░         |         13 | 36m 56s      | 51m 42s   | ██████████░░░░           
 2026-11-30 |     206 | 34m 48s   | 39m 31s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 19s   | 37m 39s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 06s   | 41m 08s | █████████░░        |         85 | 50m 43s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 17s   | 40m 21s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 47s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 44s   | 41m 31s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 00s   | 45m 05s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 24s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 42s   | 41m 30s | ██████████░        |         93 | 52m 25s      | 1h 28m    | ██████████████░░░░░░░░░  
 2026-09-28 |     168 | 37m 42s   | 41m 46s | ██████████░        |         63 | 50m 39s      | 56m 45s   | █████████████░░          
 2026-09-21 |     137 | 38m 12s   | 43m 05s | ██████████░        |         55 | 47m 21s      | 1h 03m    | ████████████░░░░░        
 2026-09-14 |     231 | 37m 46s   | 41m 39s | ██████████░        |         99 | 54m 26s      | 1h 20m    | ██████████████░░░░░░░    
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-07 |          598 | 55%           | 39%         | 6%      |         13 |                  46 | █▓▒                            
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | ████████████████▓▓▓▓▓▒         
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ███████████████▓▓▓▓▓▓▒         
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | █████████████████████▓▓▓▓▓▓▓▓░ 
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████████████████▓▓▓▓▓▓▓▓      
 2026-11-02 |         5164 | 71%           | 26%         | 3%      |         58 |                  89 | ████████████████▓▓▓▓▓▒         
 2026-10-26 |         6553 | 68%           | 30%         | 2%      |         76 |                  86 | ███████████████████▓▓▓▓▓▓▓▓▒   
 2026-10-19 |         7055 | 64%           | 31%         | 2%      |         71 |                  99 | ███████████████████▓▓▓▓▓▓▓▓▓▓░ 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (plugin/trino-ic... floci-and-avro) | 1728 | 98%    | 30m 24s | 34m 04s |   731 | 3.1%  | ▲ +2%  | ▇████▇███████▇███▇████████████ 
 test (testing/trino-tests)               | 1800 | 93%    | 26m 03s | 31m 01s |   685 | 2.9%  | ▼ -8%  | ██████▇████▇██▇███▇██▇▇▇█▇▇█▇▇ 
 test (plugin/trino-iceberg)              | 1730 | 98%    | 25m 24s | 29m 03s |   628 | 2.7%  | ▼ -1%  | █▇█████████▇▇████▇████████▇▇█▇ 
 pt (SuiteIceberg)                        | 1538 | 100%   | 26m 15s | 29m 02s |   600 | 2.5%  | = 0%   | ██████████████████████████████ 
 test (testing/trino-f...t-tolerant-hive) | 1849 | 99%    | 21m 00s | 23m 49s |   570 | 2.4%  | ▲ +3%  | █████▇▇██████████▇████████▇▇██ 
 pt (SuiteDeltaLakeOss)                   | 1472 | 99%    | 25m 45s | 30m 46s |   554 | 2.3%  | ▼ -9%  | ██████▆████████▇█▇▇██▇▇▇▇▇█▆▇▇ 
 test (plugin/trino-delta-lake)           | 1669 | 98%    | 20m 45s | 23m 28s |   501 | 2.1%  | ▼ -1%  | ████████▇█▇██████▇███▇▇██▇█▇██ 
 test (plugin/trino-hive)                 | 1601 | 97%    | 20m 34s | 24m 07s |   489 | 2.1%  | ▼ -1%  | ██▇█▇▇████▇▇▇█▇████▇█▇██▇▇████ 
 pt (SuiteHiveTransactional)              | 1414 | 100%   | 22m 18s | 23m 48s |   474 | 2.0%  | ▼ -1%  | ██████████████████████████████ 
 maven-checks 28-ea                       | 2161 | 97%    | 13m 39s | 16m 17s |   438 | 1.8%  | ▼ -7%  | █████▇████▇██▇▇█▇▇▇▇▇█▇▇█▇██▇█ 
 test (core/trino-main)                   | 1271 | 97%    | 24m 00s | 28m 29s |   438 | 1.8%  | = 0%   | ██▇▇▇▇██▇██▇█▇███▇▇▇██▇███▇██▇ 
 maven-checks 27                          | 2161 | 97%    | 13m 23s | 15m 59s |   431 | 1.8%  | ▼ -9%  | ████▇██▇▇█▇▇▇█▇██▇▇▇▇▆▇▆▇▇▇▇▇▆ 
 pt (SuiteIcebergVariants)                | 1540 | 99%    | 17m 08s | 18m 51s |   409 | 1.7%  | ▼ -1%  | ██████████████████████████████ 
 test (plugin/trino-druid)                | 1356 | 99%    | 20m 49s | 22m 04s |   406 | 1.7%  | ▼ -1%  | ██████████████████████████████ 
 test (testing/trino-f...olerant-iceberg) | 1848 | 98%    | 14m 05s | 15m 35s |   391 | 1.6%  | ▲ +5%  | ██████████████████████████████ 
 test (plugin/trino-hive, test-parquet)   | 1595 | 99%    | 15m 13s | 22m 46s |   389 | 1.6%  | ▼ -29% | ███████████▇█▇▅▅▅▅▅▅▅▅▅▅▅▅▆▅▅▆ 
 test (plugin/trino-hive, fte-tests)      | 1595 | 99%    | 16m 21s | 17m 37s |   387 | 1.6%  | ▲ +1%  | ██████████████████████████████ 
 error-prone-checks                       | 2136 | 96%    | 9m 11s  | 26m 21s |   372 | 1.6%  | ▼ -3%  | ▇▇▄▄▄█▆▅▇█▃▃▃▃▃▃▄▂▃▃▃▃▃▃▃▃▃▃▃▂ 
 test (plugin/trino-de...lake, fte-tests) | 1668 | 99%    | 14m 01s | 15m 25s |   354 | 1.5%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-iceberg, fte-tests)   | 1728 | 99%    | 13m 12s | 14m 36s |   349 | 1.5%  | ▼ -1%  | ██████████████████████████████ 
 test-other-modules                       | 2137 | 97%    | 11m 29s | 16m 57s |   341 | 1.4%  | ▲ +5%  | ██▆▄▅█▇▅▇█▇▇█▇▇▅█▃▆█▇▇▇▇█▇▇█▇▃ 
 artifact-checks                          | 2142 | 97%    | 10m 21s | 11m 29s |   330 | 1.4%  | ▼ -4%  | ███████████████████████████▇██ 
 test (plugin/trino-postgresql)           | 1362 | 98%    | 15m 41s | 18m 01s |   321 | 1.4%  | ▼ -1%  | ████▇█████████████▇▇▇███▇██▇██ 
 test (plugin/trino-oracle)               | 1364 | 99%    | 15m 21s | 17m 04s |   314 | 1.3%  | ▲ +2%  | ██████▇██████████▇████████████ 
 test-jdbc-compatibility                  | 2138 | 98%    | 10m 11s | 12m 52s |   302 | 1.3%  | ▲ +5%  | ██▇▆▆█▇▇██▆▇▇▇▇▆█▅▆█▇▇█▇▇█▇█▇▃ 
 pt (SuiteStorageFormatsDetailed)         | 1539 | 99%    | 11m 47s | 13m 31s |   290 | 1.2%  | ▼ -2%  | ████████████▇▇▇▇▇▇▇▇▇▇▇▇▇█▇▇██ 
 test (lib/trino-files...ob-cache-memory) | 1432 | 98%    | 13m 55s | 15m 05s |   289 | 1.2%  | ▲ +3%  | ██████████████████████████████ 
 maven-checks 25.0.5.1.2                  | 1487 | 97%    | 12m 57s | 14m 56s |   287 | 1.2%  | ▼ -4%  |          █▇██▇▇██▇▇▇▇▇█▇▇█▇███ 
 test (plugin/trino-lakehouse)            | 1794 | 98%    | 10m 05s | 11m 24s |   280 | 1.2%  | = 0%   | █████▇▇████▇████████████████▇█ 
 pt (SuiteDeltaLakeDatabricks18)          |  548 | 99%    | 37m 44s | 1h 05m  |   278 | 1.2%  | ▲ +11% | ▁▁▄▅▄▄▄▃▄▅▅▄▄▃▄▄▆▄▄▄█▃▄▄▄▅▄▄▃▃ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>37%</td><td>4m 38s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>24%</td><td>2m 47s</td></tr>
<tr><td>Maven Install</td><td>12%</td><td>1m 51s</td></tr>
<tr><td>Maven Checks</td><td>5%</td><td>10m 42s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>28s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>3%</td><td>21s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>28s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>11s</td></tr>
<tr><td>Load Trino Docker image for product tests</td><td>1%</td><td>15s</td></tr>
<tr><td>Error Prone Checks</td><td>1%</td><td>4m 54s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>4m 37s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░░▒▒▓▒▒▓▒▒▒▒▒▒▒░░▒░▒     |                   32 |  291 
 Tuesday   | ▒░░░░▒▒▒▒▒▓▒██▓██▒▒▒▒▒░▒     |                   44 |  489 
 Wednesday | ▒▒░░░▓██▓▓▒▓▒░▒▒▒▒▒▒▒▒▓░     |                   41 |  479 
 Thursday  | ▒░▒▒░▒▓▓▒▒▓▓▓▒▒▓▓▓▒▓░▓▒▓     |                   47 |  380 
 Friday    | █▒░▒▒▓▓▒▓▓▒░▒█▓▒▒▓░░▒░░░     |                   42 |  428 
 Saturday  | ▒░░░░▒▒░░░░░░░░░░░░░░▒░░     |                   16 |  275 
 Sunday    | ▒░░░░░░░░░░░░░░░▒▒░░░░░▒     |                   17 |  467 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">161994</td><td>2s</td><td>2s</td><td>5m 03s</td><td style="text-align: right">15</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">517</td><td>2s</td><td>3s</td><td>16s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/9729d97692fe2a66024ec89bfdc6498d9c79ae1a/sql/ci-cd/09-queue-time.sql)

Generated on Tue Dec 08 06:15:24 UTC 2026
