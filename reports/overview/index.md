---
title: Trino Overview
---

## What needs attention now

Work that waits on maintainers, reviewers, or anyone who can answer, and how much of it there is now. Follow the link to the list, and start from the top. Pull requests, issues, and questions of bots are not counted.

<table>
<thead>
<tr><th>What</th><th style="text-align: right">Now</th><th>Notes</th><th>Where</th></tr>
</thead>
<tbody>
<tr><td>First pull requests without any response</td><td style="text-align: right">41</td><td>oldest waits 191 days, 9 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#first-pull-requests-without-any-response">First pull requests without any response</a></td></tr>
<tr><td>Approved pull requests, not merged</td><td style="text-align: right">96</td><td>88 approved by a maintainer, oldest approval 917 days ago</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#approved-not-merged">Approved, not merged</a></td></tr>
<tr><td>Pull requests waiting on reviewers</td><td style="text-align: right">177</td><td>102 wait over a week, 25 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a></td></tr>
<tr><td>Pull requests waiting on the author for over 4 weeks</td><td style="text-align: right">65</td><td>oldest waits 1168 days, 37 labeled stale-ignore</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-the-author-for-over-4-weeks">Waiting on the author for over 4 weeks</a></td></tr>
<tr><td>Issues of the last 90 days without an answer</td><td style="text-align: right">69</td><td>oldest waits 86 days</td><td><a href="https://trinodb.github.io/reports/reports/community/#issues-waiting-for-a-first-answer">Issues waiting for a first answer</a></td></tr>
<tr><td>Slack questions of the last 4 weeks without a reply</td><td style="text-align: right">7</td><td>of 10 questions, 3 in troubleshooting</td><td><a href="https://trinodb.github.io/reports/reports/community/#slack-questions-without-an-answer">Slack questions without an answer</a></td></tr>
<tr><td>Jobs failing in the merge queue and nightly runs in the last 14 days</td><td style="text-align: right">67</td><td>most often pt (SuiteDeltaLakeDatabricks18), 48 times</td><td><a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a></td></tr>
<tr><td>Pull requests in clients and tools, approved or without a response</td><td style="text-align: right">78</td><td>most in airlift, 33, oldest open 4209 days</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#open-pull-requests">Open pull requests</a></td></tr>
<tr><td>Issues in clients and tools of the last 12 months without an answer</td><td style="text-align: right">50</td><td>most in trino-gateway, 19</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#issues-without-an-answer">Issues without an answer</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/bf48a56c06f6482ff134dbe5da2510c31d1bd6ce/sql/overview/01-needs-attention.sql)

## The project in numbers

Each number is for the last 30 days and for the last 12 months, with the change against the same time before, and a trend of the last 12 periods of 30 days, oldest on the left. The arrows show only the direction, and the word after them says if the change is better or worse for the project. A change under 5% (2 points for a share) is steady. Small numbers swing a lot in 30 days, so a change that the last 12 months don't show is likely noise; follow the link to see what is behind a number.
Response numbers are for pull requests opened at least 7 days before the end of the period, so that each one had a week to get an answer; a response is the first review or comment from another person, or the merge. Bots are not counted. Open now counts what is open at the end of each period. CI runs are kept for a year, and the merge queue started in May 2026, so CI numbers have no change over 12 months. A blank mark means there is no data yet.

<pre><code>
     Area      |               Measure               | Last 30 days |     Change      | Last 12 x 30 days | Last 12 months |     Change     |                       Details                       
---------------+-------------------------------------+--------------+-----------------+-------------------+----------------+----------------+-----------------------------------------------------
 Pull requests | Opened by people                    | 916          | ▲ +120% better  | ▂▂▃▂▃▃▃▃▃▄▄█      | 3863           | ▲ +90% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Merged                              | 621          | ▲ +138% better  | ▂▂▃▂▃▃▃▂▄▄▄█      | 2541           | ▲ +66% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Median time to merge                | 23h 44m      | ▼ -13% better   | █▂▄▅▅▇▅▆▆▅▇▆      | 21h 36m        | ▲ +65% worse   | <a href="https://trinodb.github.io/reports/reports/contributing/#time-to-merge-per-quarter">Time to merge per quarter</a>                           
               | Median time to first response       | 11h 38m      | ▼ -7% better    | ▇▂▃▃▃▄▇▆▆▄██      | 7h 25m         | ▲ +162% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-fast-do-reviewers-respond">How fast do reviewers respond?</a>                      
               | No response within 7 days           | 20%          | ▼ -4 pts better | ▄▄▄▅▅▅█▇▄▄▆▅      | 20%            | ▲ +8 pts worse | <a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a>             
               | Open now                            | 523          | ▲ +45% worse    | ▃▃▃▄▄▅▅▅▅▅▆█      | 523            | ▲ +202% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#is-the-backlog-growing">Is the backlog growing?</a>                             
 People        | Opened a pull request               | 97           | ▲ +1% steady    | ▄▆▆▆▆▆▆▇████      | 449            | ▲ +83% better  | <a href="https://trinodb.github.io/reports/reports/community/#is-the-community-growing">Is the community growing?</a>                           
               | Reviewed a pull request             | 41           | ▲ +28% better   | █▇▇▆▇▇▇▆██▇█      | 107            | ▲ +2% steady   | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-concentrated-is-reviewing">How concentrated is reviewing?</a>                      
               | Had their first pull request merged | 12           | ▲ +33% better   | ▄▂▂▂▂▆▆▅██▄▅      | 130            | ▲ +76% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#is-it-getting-better-for-newcomers">Is it getting better for newcomers?</a>                 
 Issues        | Opened                              | 141          | ▲ +53%          | ▄▅▄▃▃▃▃▅▅▅▆█      | 865            | ▲ +15%         | <a href="https://trinodb.github.io/reports/reports/community/#are-issues-handled-as-fast-as-they-come-in">Are issues handled as fast as they come in?</a>         
               | Open now                            | 2550         | ▲ +2% steady    | ████████████      | 2550           | ▲ +8% worse    | <a href="https://trinodb.github.io/reports/reports/community/#which-areas-get-the-most-issues">Which areas get the most issues?</a>                    
 CI            | Merge queue success rate            | 67%          | ▼ -1 pts steady |     ▆▆▇▄▆███      | 53%            |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a> 
               | Median duration of a passing PR run | 18m 28s      | ▼ -48% better   | ████████▆▆▆▃      | 36m 29s        |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#how-long-a-ci-run-takes">How long a CI run takes</a>                             
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/bf48a56c06f6482ff134dbe5da2510c31d1bd6ce/sql/overview/02-headline-numbers.sql)

## The last 30 days

What happened, and who made it happen. Say thanks, and welcome the people who just started. Bots are not counted. Companies come from GitHub profiles, public organization memberships, and commit emails, so people without one are not counted there.

<table>
<thead>
<tr><th>What</th><th>Details</th><th>More</th></tr>
</thead>
<tbody>
<tr><td>Releases</td><td>none</td><td><a href="https://trinodb.github.io/reports/reports/community/#how-often-does-trino-release">How often does Trino release?</a></td></tr>
<tr><td>First pull request merged: 12 people</td><td><a href="https://github.com/Akanksha-kedia">Akanksha-kedia</a> · <a href="https://github.com/FreakingMind">FreakingMind</a> · <a href="https://github.com/rajaranjanmr">rajaranjanmr</a> · <a href="https://github.com/wangkangmao">wangkangmao</a> · <a href="https://github.com/tahaberkamcadev">tahaberkamcadev</a> · <a href="https://github.com/wozhenbang2004">wozhenbang2004</a> · <a href="https://github.com/jatinmangla26">jatinmangla26</a> · <a href="https://github.com/atishay-kasliwal">atishay-kasliwal</a> · <a href="https://github.com/Ankit-dmc">Ankit-dmc</a> · <a href="https://github.com/ajayvembu">ajayvembu</a> · <a href="https://github.com/Indian-boult">Indian-boult</a> · <a href="https://github.com/harryZhuangTW">harryZhuangTW</a></td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#welcome">Welcome</a></td></tr>
<tr><td>Milestones of merged pull requests</td><td><a href="https://github.com/dain">dain</a> (500th), <a href="https://github.com/marcinsbd">marcinsbd</a> (25th), <a href="https://github.com/nanjeshramesh">nanjeshramesh</a> (10th)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#milestones">Milestones</a></td></tr>
<tr><td>Most pull requests merged, of 621</td><td><a href="https://github.com/dain">dain</a> (230), <a href="https://github.com/wendigo">wendigo</a> (142), <a href="https://github.com/findepi">findepi</a> (85), <a href="https://github.com/chenjian2664">chenjian2664</a> (28), <a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (26)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-authors-of-the-last-12-months">Top authors of the last 12 months</a></td></tr>
<tr><td>Most pull requests reviewed, by 41 people</td><td><a href="https://github.com/wendigo">wendigo</a> (313), <a href="https://github.com/dain">dain</a> (187), <a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (157), <a href="https://github.com/findepi">findepi</a> (94), <a href="https://github.com/ebyhr">ebyhr</a> (86)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-reviewers-of-the-last-12-months">Top reviewers of the last 12 months</a></td></tr>
<tr><td>Areas with the most merged pull requests</td><td>docs (63), iceberg (56), hive (51), delta-lake (33), jdbc (13)</td><td><a href="https://trinodb.github.io/reports/reports/contributing/#where-is-the-focus">Where is the focus?</a></td></tr>
<tr><td>Companies with the most merged pull requests, of 19</td><td>IceGuard (384), Starburst (180), Stony Brook University (4), Amazon (2), Cloudera (2)</td><td><a href="https://trinodb.github.io/reports/reports/community/#which-companies-contribute">Which companies contribute?</a></td></tr>
<tr><td>Pull requests merged in clients and tools: 188</td><td>regulator (56), airlift (25), trino-gateway (25), classfile (17), slice (13), zest (11), airbase (9), trino-go-client (9), aircompressor (8), trino-python-client (8), charts (7)</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#activity-per-repository">Activity per repository</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/bf48a56c06f6482ff134dbe5da2510c31d1bd6ce/sql/overview/03-highlights.sql)

Generated on Fri Jan 01 06:14:55 UTC 2027
