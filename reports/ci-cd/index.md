---
title: Trino CI/CD Reports
---

## CI health at a glance

How often the `ci` workflow passes, by what started it. The pass rate is passed / (passed + failed) runs, for the last 7 days, the 7 days before, and the last 30 days. In the merge queue, a failing job cancels the rest of the run, so such runs count as failed; other cancelled runs (superseded or removed from the queue) are not counted.
A merge queue or nightly run that fails points to a broken or flaky test on master, not to an unfinished change: see "Which jobs fail in the merge queue and nightly runs" below. One character of the chart is one day; a dot is a day where every run failed.

<pre><code>
  Started by  | Runs, 7 days | Change | Passed, 7 days | Previous 7 days | 30 days | Cancelled | Re-run | Passed per day, 30 days chart  
--------------+--------------+--------+----------------+-----------------+---------+-----------+--------+--------------------------------
 merge queue  |           80 | ▼ -12% | 78%            | 82%             | 71%     | 9%        | 3%     | .▆█▇▄▆▆▇▇▂▅█▇██████▆▄ ▇▇▆█▇█▅  
 pull request |          341 | ▲ +8%  | 75%            | 82%             | 79%     | 24%       | 5%     | ██▇▇▇▇▇▇▆▆▇▇▇▆▇▇▇▇█▆▇▇▇▇▆▇▇▆▇▂ 
 scheduled    |            7 | = 0%   | 86%            | 86%             | 83%     | 0%        | 0%     | █████.████..██████████..██████ 
(3 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/01-health.sql)

## Merge queue outcomes per week

Every pull request is tested again in the merge queue before it is merged. In the bar, █ passed, ▒ failed, ░ cancelled. When a job fails, the merge queue cancels the rest of the run to save runners, so these runs count as failed. A run is cancelled without a failure when its queue entry is removed or rebuilt, for example because an entry ahead of it failed.
A low success rate means that pull requests that passed their own checks fail after they are combined with master: look for flaky tests in "Which jobs fail in the merge queue and nightly runs". The newest week is not complete.

<pre><code>
    Week    | Runs | Passed | Failed | Cancelled | Success rate |     Passed, failed, cancelled chart      
------------+------+--------+--------+-----------+--------------+------------------------------------------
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
 2026-09-21 |   91 |     55 |     30 |         6 | 65%          | ████████████████████████▒▒▒▒▒▒▒▒▒▒▒▒▒░░░ 
(12 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/02-merge-queue-outcomes.sql)

## Which jobs fail in the merge queue and nightly runs

Jobs that failed in the last 14 days in runs of master: the merge queue and the nightly scheduled run. These changes already passed their own checks, so a failure here points to a flaky test or a broken dependency, not to the change. Fix the top rows first.
Failure rate is failed / (passed + failed) runs of the job, re-runs included. One character of the chart is one day, oldest on the left; a dot is a day without failures. The `build-success` job, which only sums up the others, is left out.

<pre><code>
                      Job                      | Failures | In merge queue | In nightly | Failure rate | Failures per day chart 
-----------------------------------------------+----------+----------------+------------+--------------+------------------------
 test (plugin/trino-cassandra)                 |        7 |              6 |          1 | 5%           | ...█▆.▃▃......         
 test (plugin/trino-bigquery)                  |        4 |              3 |          1 | 3%           | ...▄..▄.█.....         
 build-pt                                      |        4 |              4 |          0 | 2%           | ..........█.▃.         
 test (lib/trino-filesyst...blob-cache-memory) |        3 |              3 |          0 | 2%           | ........█.....         
 artifact-checks                               |        3 |              3 |          0 | 2%           | ▄...........█.         
 test (plugin/trino-postgresql)                |        2 |              2 |          0 | 2%           | ........█.█...         
 test (plugin/trino-exasol)                    |        2 |              2 |          0 | 1%           | ...█..........         
 test (plugin/trino-oracle)                    |        1 |              1 |          0 | 1%           | ...█..........         
 test (plugin/trino-iceberg)                   |        1 |              1 |          0 | 1%           | .......█......         
 test (testing/trino-tests)                    |        1 |              1 |          0 | 1%           | ........█.....         
 pt (SuiteExasol)                              |        1 |              1 |          0 | 1%           | ...█..........         
 pt (SuiteHiveBasic)                           |        1 |              1 |          0 | 1%           | ......█.......         
 pt (SuiteStorageFormatsDetailed)              |        1 |              1 |          0 | 1%           | ........█.....         
 pt (SuiteTpch)                                |        1 |              1 |          0 | 1%           | ..█...........         
 test (plugin/trino-iceberg, cloud-tests)      |        1 |              1 |          0 | 1%           | ........█.....         
 maven-checks 25.0.5.1.2                       |        1 |              1 |          0 | 1%           | .█............         
(16 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/03-failing-jobs.sql)

## How long a CI run takes

Time from the start of a `ci` run until its result, for runs that passed on the first attempt, so it is how long you wait for a green build. In the bars, █ is the median and ░ reaches the P90 (one run in ten takes longer).
A pull request is tested twice: once on its own, and again in the merge queue before it is merged. The newest week is not complete.

<pre><code>
    Week    | PR runs | PR median | PR P90  | Pull request chart | Queue runs | Queue median | Queue P90 |    Merge queue chart     
------------+---------+-----------+---------+--------------------+------------+--------------+-----------+--------------------------
 2026-12-07 |     197 | 34m 34s   | 38m 32s | █████████░         |         70 | 45m 14s      | 1h 02m    | ████████████░░░░         
 2026-11-30 |     206 | 34m 48s   | 39m 31s | █████████░         |         60 | 48m 13s      | 1h 19m    | █████████████░░░░░░░░    
 2026-11-23 |     200 | 34m 18s   | 37m 42s | █████████░         |         68 | 40m 44s      | 1h 25m    | ███████████░░░░░░░░░░░░  
 2026-11-16 |     264 | 36m 10s   | 41m 11s | █████████░░        |         85 | 50m 43s      | 1h 08m    | █████████████░░░░░       
 2026-11-09 |     200 | 36m 16s   | 40m 35s | ██████████░        |         75 | 46m 23s      | 1h 23m    | ████████████░░░░░░░░░░   
 2026-11-02 |     171 | 36m 48s   | 44m 05s | ██████████░░       |         59 | 48m 20s      | 1h 05m    | █████████████░░░░        
 2026-10-26 |     263 | 35m 47s   | 41m 31s | █████████░░        |         76 | 53m 08s      | 1h 07m    | ██████████████░░░░       
 2026-10-19 |     163 | 38m 04s   | 45m 17s | ██████████░░       |         72 | 52m 40s      | 1h 10m    | ██████████████░░░░░      
 2026-10-12 |     162 | 37m 26s   | 41m 35s | ██████████░        |         74 | 1h 02m       | 1h 31m    | █████████████████░░░░░░░ 
 2026-10-05 |     195 | 37m 41s   | 41m 29s | ██████████░        |         93 | 52m 15s      | 1h 28m    | ██████████████░░░░░░░░░  
 2026-09-28 |     168 | 37m 37s   | 41m 46s | ██████████░        |         63 | 50m 39s      | 56m 45s   | █████████████░░          
 2026-09-21 |     137 | 38m 09s   | 43m 05s | ██████████░        |         55 | 47m 21s      | 1h 03m    | ████████████░░░░░        
(12 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/04-run-duration.sql)

## Runner hours per week

What CI costs: the time all jobs of all workflows ran on GitHub runners, by what started them. In the bar, █ is pull requests, ▓ the merge queue, ▒ nightly runs, and ░ everything else. Re-runs are included, cancelled jobs count for the time they ran.
"Hours per merged PR" divides the runner hours of the week by the pull requests merged that week, so it also carries the cost of pull requests that were closed or are still open. The newest week is not complete, and job data covers only the last 2 months.

<pre><code>
    Week    | Runner hours | Pull requests | Merge queue | Nightly | Merged PRs | Hours per merged PR |       Runner hours chart       
------------+--------------+---------------+-------------+---------+------------+---------------------+--------------------------------
 2026-12-14 |           94 | 80%           | %           | 20%     |          0 |                     |                                
 2026-12-07 |         5298 | 72%           | 26%         | 2%      |         70 |                  76 | ████████████████▓▓▓▓▓▓▒        
 2026-11-30 |         5153 | 74%           | 23%         | 3%      |         63 |                  82 | ████████████████▓▓▓▓▓▓         
 2026-11-23 |         5117 | 71%           | 25%         | 3%      |         63 |                  81 | ████████████████▓▓▓▓▓▒         
 2026-11-16 |         6969 | 69%           | 27%         | 2%      |         86 |                  81 | █████████████████████▓▓▓▓▓▓▓▓░ 
 2026-11-09 |         5949 | 65%           | 32%         | 2%      |         74 |                  80 | █████████████████▓▓▓▓▓▓▓▓░     
 2026-11-02 |         5164 | 71%           | 26%         | 3%      |         58 |                  89 | ████████████████▓▓▓▓▓▓         
 2026-10-26 |         6553 | 68%           | 30%         | 2%      |         76 |                  86 | ███████████████████▓▓▓▓▓▓▓▓▓   
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/05-runner-hours.sql)

## Which jobs take the most runner time

The 30 jobs of the `ci` workflow that used the most runner time in the last 30 days, in all runs. Share is the job's part of the runner time of all `ci` jobs. Median and P90 are for runs of the job that passed.
Change compares the median of the last 7 days with the 23 days before. Each character of the chart is the median duration on one day, oldest on the left, on the scale of that row; a space is a day without runs. Making a job at the top shorter, or running it less often, saves the most.

<pre><code>
                   Job                    | Runs | Passed | Median  |   P90   | Hours | Share | Change | Median per day, 30 days chart  
------------------------------------------+------+--------+---------+---------+-------+-------+--------+--------------------------------
 test (plugin/trino-ic... floci-and-avro) | 1635 | 98%    | 30m 47s | 34m 13s |   702 | 3.1%  | ▼ -2%  | ███████▇███████████████████▇▇▇ 
 test (testing/trino-tests)               | 1706 | 93%    | 25m 17s | 30m 32s |   645 | 2.8%  | ▼ -7%  | ▇████▇██▇███▇██▇▇▇█▇▇█▇▇█▇▇█▇█ 
 test (plugin/trino-iceberg)              | 1645 | 97%    | 25m 09s | 29m 06s |   605 | 2.7%  | ▼ -3%  | █████▇▇████▇████████▇▇████▇▇▇█ 
 pt (SuiteIceberg)                        | 1471 | 100%   | 26m 13s | 28m 54s |   574 | 2.5%  | = 0%   | ██████████████████████████████ 
 test (testing/trino-f...t-tolerant-hive) | 1755 | 99%    | 21m 03s | 23m 48s |   546 | 2.4%  | ▼ -1%  | ▇██████████▇████████▇▇███████▇ 
 pt (SuiteDeltaLakeOss)                   | 1414 | 99%    | 25m 25s | 29m 57s |   524 | 2.3%  | ▼ -6%  | ▆████████▇█▇▇██▇▇▇▇▇█▆▇█▇█▇▆▆▇ 
 test (plugin/trino-delta-lake)           | 1592 | 98%    | 20m 36s | 23m 36s |   482 | 2.1%  | ▼ -2%  | ██████████████████████████████ 
 test (plugin/trino-hive)                 | 1530 | 98%    | 20m 42s | 24m 16s |   472 | 2.1%  | ▼ -2%  | ████▇▇▇█▇████▇█▇██▇▇████▇██▇▇▇ 
 pt (SuiteHiveTransactional)              | 1368 | 100%   | 22m 14s | 23m 39s |   460 | 2.0%  | = 0%   | ██████████████████████████████ 
 test (core/trino-main)                   | 1260 | 97%    | 23m 42s | 28m 31s |   439 | 1.9%  | ▼ -7%  | ██▇██▇█▇███▇▇▇██▇███▇██▇▇▇▇▇▇▇ 
 test (plugin/trino-druid)                | 1342 | 99%    | 20m 45s | 22m 04s |   406 | 1.8%  | ▼ -1%  | ██████████████████████████████ 
 maven-checks 28-ea                       | 2054 | 96%    | 13m 02s | 15m 23s |   406 | 1.8%  | ▼ -9%  | ████▇██▇▇█▇▇▇▇▇█▇▇█▇██▇▇▇▇▇▇▇▆ 
 maven-checks 27                          | 2054 | 96%    | 13m 03s | 15m 07s |   400 | 1.8%  | ▼ -9%  | █▇▇█▇▇▇█▇██▇▇▇▇▆▇▆▇▇▇▇▇▇▆▇▇▇▇▅ 
 pt (SuiteIcebergVariants)                | 1473 | 99%    | 17m 03s | 18m 40s |   391 | 1.7%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-hive, fte-tests)      | 1528 | 99%    | 16m 22s | 17m 39s |   373 | 1.6%  | ▼ -1%  | ██████████████████████████████ 
 test (testing/trino-f...olerant-iceberg) | 1755 | 99%    | 14m 00s | 15m 37s |   373 | 1.6%  | ▼ -1%  | ███████████████████████████▇█▇ 
 maven-checks 25.0.5.1.2                  | 1908 | 96%    | 12m 55s | 14m 50s |   366 | 1.6%  | ▼ -7%  |    █▇██▇▇██▇▇▇▇▇█▇▇█▇██▇▇▇▇▇▇▇ 
 test (plugin/trino-de...lake, fte-tests) | 1593 | 99%    | 14m 00s | 15m 23s |   341 | 1.5%  | = 0%   | ██████████████████████████████ 
 test (plugin/trino-hive, test-parquet)   | 1529 | 99%    | 13m 41s | 21m 16s |   339 | 1.5%  | ▼ -11% | ███████▇▆▅▅▅▅▅▅▅▅▆▅▅▆▅▅▆▆▅▅▅▅▅ 
 test-other-modules                       | 2037 | 97%    | 11m 41s | 16m 56s |   332 | 1.5%  | ▲ +2%  | ▆▅▆▇▆▆▆▆▆▅▇▃▅▇▆▆▆▆▇▆▆▇▆▆▇▆▆▇▆█ 
 test (plugin/trino-iceberg, fte-tests)   | 1642 | 99%    | 13m 04s | 14m 28s |   330 | 1.5%  | ▼ -2%  | ██████████████████████████████ 
 test (plugin/trino-postgresql)           | 1349 | 98%    | 15m 40s | 18m 03s |   321 | 1.4%  | ▼ -2%  | █████████████████████████████▇ 
 test (plugin/trino-oracle)               | 1354 | 99%    | 15m 24s | 17m 08s |   316 | 1.4%  | = 0%   | ▇█████████████████████████████ 
 artifact-checks                          | 2042 | 96%    | 10m 16s | 11m 20s |   314 | 1.4%  | ▼ -2%  | █████████████████████▇██████▇█ 
 error-prone-checks                       | 2034 | 96%    | 8m 57s  | 13m 16s |   295 | 1.3%  | ▼ -1%  | ▆▅▇█▃▃▃▃▃▃▄▂▃▃▃▃▃▃▃▃▃▃▃▂▃▃▃▃▃▄ 
 test-jdbc-compatibility                  | 2035 | 98%    | 10m 24s | 12m 48s |   290 | 1.3%  | ▲ +2%  | ▇▇██▆▇▇▇▇▆█▅▆█▇▇█▇▇█▇█▇▆██▇▇██ 
 test (lib/trino-files...ob-cache-memory) | 1404 | 98%    | 14m 00s | 15m 08s |   288 | 1.3%  | ▲ +3%  | █████████████████████████████▇ 
 test (plugin/trino-singlestore)          | 1341 | 99%    | 13m 19s | 15m 22s |   277 | 1.2%  | ▼ -2%  | ████████████████████████████▇█ 
 test (plugin/trino-mysql)                | 1344 | 99%    | 13m 10s | 15m 06s |   271 | 1.2%  | ▼ -1%  | █████████████████████████████▇ 
 pt (SuiteStorageFormatsDetailed)         | 1464 | 99%    | 11m 34s | 12m 52s |   270 | 1.2%  | ▼ -2%  | ██████████████████████████████ 
(30 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/06-jobs-duration.sql)

## Where runner time goes, by step

The steps of `ci` jobs that used the most runner time in the last 4 weeks, summed over all jobs that run them, as a share of the runner time of all `ci` jobs. Steps are recorded only for some runs since 2026-10-15, so this is a sample.
Steps other than the tests, like building, checking out, and setting up, are paid again in every job: making them faster saves time in every run.

<table>
<thead>
<tr><th>Step</th><th>Share of runner time</th><th>Median</th></tr>
</thead>
<tbody>
<tr><td>Maven Tests</td><td>37%</td><td>4m 46s</td></tr>
<tr><td>Product Tests (JUnit suites)</td><td>23%</td><td>2m 41s</td></tr>
<tr><td>Maven Install</td><td>12%</td><td>1m 50s</td></tr>
<tr><td>Maven Checks</td><td>5%</td><td>10m 30s</td></tr>
<tr><td>Run .github/actions/setup</td><td>4%</td><td>28s</td></tr>
<tr><td>Run actions/checkout@v7.0.1</td><td>3%</td><td>21s</td></tr>
<tr><td>Product tests artifact</td><td>3%</td><td>25s</td></tr>
<tr><td>Set up job</td><td>2%</td><td>8s</td></tr>
<tr><td>Upload test results</td><td>1%</td><td>11s</td></tr>
<tr><td>Load Trino Docker image for product tests</td><td>1%</td><td>15s</td></tr>
<tr><td>Run .github/actions/compile-commit</td><td>1%</td><td>5m 01s</td></tr>
<tr><td>Build and Test Docker Image</td><td>1%</td><td>5m 22s</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/07-runner-time-by-step.sql)

## When CI is busy

How many jobs of all workflows run at the same time, by weekday and hour of the day (UTC), on average over the last 4 weeks. The darkest cells, █, have at least three quarters of the jobs of the busiest hour. Peak is the most jobs running at the same moment on that weekday.
So far, the number of running jobs has not gone above 500, and it stays at 500 for minutes when it gets there, so 500 looks like the most jobs that can run at once: then new jobs wait for a runner. Pushing many changes at the busiest hours makes this more likely.

<pre><code>
  Weekday  | Hours of the day, UTC, chart | Average jobs running | Peak 
-----------+------------------------------+----------------------+------
 Hour      | 0     6     12    18         |                      |      
 Monday    | ▒░░░░░▒▒▓▒▓▓▓▒▒▒▓▒▒░▒▒░▒     |                   32 |  291 
 Tuesday   | ▒░░░░░▒▒░▒▓▒▓▓▓▓█▒▒▒▒░░░     |                   33 |  481 
 Wednesday | ▒░░░░▒████▓▓▓▒▓▓▒░▒▒▒▒▓░     |                   46 |  479 
 Thursday  | ▒░▓▒░▒▒▒▒▒▓▒▒▒▒▓▓▓▓▓░▒▒▒     |                   39 |  380 
 Friday    | █▒░▒▒▓▓▓▒▓░░▒██▒▓█▒░▒░▒░     |                   46 |  479 
 Saturday  | ▒░░░▒▒▒░░░░░▒░░░░▒░░░▒░░     |                   17 |  275 
 Sunday    | ▒░░░░░░▒░░░▒░░░░▒▒░▒░░░▒     |                   21 |  467 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/08-busy-hours.sql)

## How long jobs wait for a runner

Time from when a job is queued until a runner starts it, by runner type, for jobs of all workflows in the last 4 weeks (wait times are recorded only for some runs since 2026-10-15). P90: one job in ten waits longer.
If waits grow, CI has reached the most jobs it can run at once: see the peaks in "When CI is busy".

<table>
<thead>
<tr><th>Runner type</th><th style="text-align: right">Jobs</th><th>Median wait</th><th>P90 wait</th><th>Longest wait</th><th style="text-align: right">Waited over a minute</th></tr>
</thead>
<tbody>
<tr><td>ubuntu-latest</td><td style="text-align: right">172694</td><td>2s</td><td>2s</td><td>5m 03s</td><td style="text-align: right">7</td></tr>
<tr><td>macos-latest</td><td style="text-align: right">523</td><td>2s</td><td>3s</td><td>8s</td><td style="text-align: right">0</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e50695ab892f4628c1ee1bc7b588e457ab51fb0a/sql/ci-cd/09-queue-time.sql)

Generated on Mon Dec 14 06:22:52 UTC 2026
