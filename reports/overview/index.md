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
<tr><td>First pull requests without any response</td><td style="text-align: right">32</td><td>oldest waits 163 days, 7 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#first-pull-requests-without-any-response">First pull requests without any response</a></td></tr>
<tr><td>Approved pull requests, not merged</td><td style="text-align: right">36</td><td>26 approved by a maintainer, oldest approval 889 days ago</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#approved-not-merged">Approved, not merged</a></td></tr>
<tr><td>Pull requests waiting on reviewers</td><td style="text-align: right">120</td><td>93 wait over a week, 18 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a></td></tr>
<tr><td>Pull requests waiting on the author for over 4 weeks</td><td style="text-align: right">67</td><td>oldest waits 1140 days, 40 labeled stale-ignore</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-the-author-for-over-4-weeks">Waiting on the author for over 4 weeks</a></td></tr>
<tr><td>Issues of the last 90 days without an answer</td><td style="text-align: right">68</td><td>oldest waits 89 days</td><td><a href="https://trinodb.github.io/reports/reports/community/#issues-waiting-for-a-first-answer">Issues waiting for a first answer</a></td></tr>
<tr><td>Slack questions of the last 4 weeks without a reply</td><td style="text-align: right">1</td><td>of 4 questions, 0 in troubleshooting</td><td><a href="https://trinodb.github.io/reports/reports/community/#slack-questions-without-an-answer">Slack questions without an answer</a></td></tr>
<tr><td>Jobs failing in the merge queue and nightly runs in the last 14 days</td><td style="text-align: right">20</td><td>most often test (plugin/trino-bigquery), 18 times</td><td><a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a></td></tr>
<tr><td>Pull requests in clients and tools, approved or without a response</td><td style="text-align: right">88</td><td>most in airlift, 39, oldest open 4181 days</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#open-pull-requests">Open pull requests</a></td></tr>
<tr><td>Issues in clients and tools of the last 12 months without an answer</td><td style="text-align: right">44</td><td>most in trino-gateway, 19</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#issues-without-an-answer">Issues without an answer</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/overview/01-needs-attention.sql)

## The project in numbers

Each number is for the last 30 days and for the last 12 months, with the change against the same time before, and a trend of the last 12 periods of 30 days, oldest on the left. The arrows show only the direction, and the word after them says if the change is better or worse for the project. A change under 5% (2 points for a share) is steady. Small numbers swing a lot in 30 days, so a change that the last 12 months don't show is likely noise; follow the link to see what is behind a number.
Response numbers are for pull requests opened at least 7 days before the end of the period, so that each one had a week to get an answer; a response is the first review or comment from another person, or the merge. Bots are not counted. Open now counts what is open at the end of each period. CI runs are kept for a year, and the merge queue started in May 2026, so CI numbers have no change over 12 months. A blank mark means there is no data yet.

<pre><code>
     Area      |               Measure               | Last 30 days |     Change     | Last 12 x 30 days | Last 12 months |     Change     |                       Details                       
---------------+-------------------------------------+--------------+----------------+-------------------+----------------+----------------+-----------------------------------------------------
 Pull requests | Opened by people                    | 415          | ▲ +10% better  | ▄▃▄▆▄▅▆▅▆▆██      | 3126           | ▲ +53% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Merged                              | 260          | ▲ +2% steady   | ▄▄▅▆▄▅▆▆▅▇██      | 2040           | ▲ +32% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Median time to merge                | 1d 4h        | ▲ +40% worse   | ▇█▃▄▆▆▇▆▇▇▆█      | 20h 46m        | ▲ +54% worse   | <a href="https://trinodb.github.io/reports/reports/contributing/#time-to-merge-per-quarter">Time to merge per quarter</a>                           
               | Median time to first response       | 12h 28m      | ▲ +108% worse  | ▄▆▂▂▃▃▅▇▆▆▄█      | 6h 25m         | ▲ +117% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-fast-do-reviewers-respond">How fast do reviewers respond?</a>                      
               | No response within 7 days           | 24%          | ▲ +8 pts worse | ▃▄▄▃▅▅▅█▆▄▄▆      | 19%            | ▲ +7 pts worse | <a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a>             
               | Open now                            | 351          | ▲ +17% worse   | ▅▄▅▅▅▆▇▇██▇█      | 351            | ▲ +106% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#is-the-backlog-growing">Is the backlog growing?</a>                             
 People        | Opened a pull request               | 98           | ▲ +13% better  | ▄▃▆▆▆▆▆▅▇███      | 417            | ▲ +72% better  | <a href="https://trinodb.github.io/reports/reports/community/#is-the-community-growing">Is the community growing?</a>                           
               | Reviewed a pull request             | 34           | ▼ -15% worse   | █▇▇▇▇▇▇▇▆██▇      | 108            | ▼ -3% steady   | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-concentrated-is-reviewing">How concentrated is reviewing?</a>                      
               | Had their first pull request merged | 9            | ▼ -55% worse   | ▂▄▂▂▃▂▆▆▆██▄      | 122            | ▲ +67% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#is-it-getting-better-for-newcomers">Is it getting better for newcomers?</a>                 
 Issues        | Opened                              | 102          | ▲ +23%         | ▃▆▇▆▄▄▄▄▆▇▇█      | 770            | ▼ -2%          | <a href="https://trinodb.github.io/reports/reports/community/#are-issues-handled-as-fast-as-they-come-in">Are issues handled as fast as they come in?</a>         
               | Open now                            | 2503         | ▲ +2% steady   | ████████████      | 2503           | ▲ +6% worse    | <a href="https://trinodb.github.io/reports/reports/community/#which-areas-get-the-most-issues">Which areas get the most issues?</a>                    
 CI            | Merge queue success rate            | 69%          | = 0 pts steady |     ▇▆▆▇▄▆██      | 49%            |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a> 
               | Median duration of a passing PR run | 35m 06s      | ▼ -5% better   | █████████▇▆▆      | 39m 57s        |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#how-long-a-ci-run-takes">How long a CI run takes</a>                             
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/overview/02-headline-numbers.sql)

## The last 30 days

What happened, and who made it happen. Say thanks, and welcome the people who just started. Bots are not counted. Companies come from GitHub profiles, public organization memberships, and commit emails, so people without one are not counted there.

<table>
<thead>
<tr><th>What</th><th>Details</th><th>More</th></tr>
</thead>
<tbody>
<tr><td>Releases</td><td>none</td><td><a href="https://trinodb.github.io/reports/reports/community/#how-often-does-trino-release">How often does Trino release?</a></td></tr>
<tr><td>First pull request merged: 9 people</td><td><a href="https://github.com/wombatu-kun">wombatu-kun</a> · <a href="https://github.com/baptistegh">baptistegh</a> · <a href="https://github.com/sachinsharma3191">sachinsharma3191</a> · <a href="https://github.com/seokyoung-naver">seokyoung-naver</a> · <a href="https://github.com/arvindKandpal-ksolves">arvindKandpal-ksolves</a> · <a href="https://github.com/akmhmgc">akmhmgc</a> · <a href="https://github.com/leekyungryul">leekyungryul</a> · <a href="https://github.com/Ebel-24">Ebel-24</a> · <a href="https://github.com/lavkushry">lavkushry</a></td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#welcome">Welcome</a></td></tr>
<tr><td>Milestones of merged pull requests</td><td><a href="https://github.com/gertjanal">gertjanal</a> (50th), <a href="https://github.com/JohnFitzpatrick44">JohnFitzpatrick44</a> (25th), <a href="https://github.com/p3tr0sz">p3tr0sz</a> (25th), <a href="https://github.com/andrewdibiasio6">andrewdibiasio6</a> (10th)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#milestones">Milestones</a></td></tr>
<tr><td>Most pull requests merged, of 260</td><td><a href="https://github.com/findepi">findepi</a> (49), <a href="https://github.com/wendigo">wendigo</a> (45), <a href="https://github.com/chenjian2664">chenjian2664</a> (22), <a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (18), <a href="https://github.com/electrum">electrum</a> (15)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-authors-of-the-last-12-months">Top authors of the last 12 months</a></td></tr>
<tr><td>Most pull requests reviewed, by 34 people</td><td><a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (101), <a href="https://github.com/ebyhr">ebyhr</a> (92), <a href="https://github.com/findepi">findepi</a> (90), <a href="https://github.com/wendigo">wendigo</a> (89), <a href="https://github.com/chenjian2664">chenjian2664</a> (42)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-reviewers-of-the-last-12-months">Top reviewers of the last 12 months</a></td></tr>
<tr><td>Areas with the most merged pull requests</td><td>iceberg (34), docs (29), delta-lake (24), hive (22), bigquery (9)</td><td><a href="https://trinodb.github.io/reports/reports/contributing/#where-is-the-focus">Where is the focus?</a></td></tr>
<tr><td>Companies with the most merged pull requests, of 16</td><td>Starburst (136), IceGuard (20), Amazon (5), DataDog (3), Netflix (2)</td><td><a href="https://trinodb.github.io/reports/reports/community/#which-companies-contribute">Which companies contribute?</a></td></tr>
<tr><td>Pull requests merged in clients and tools: 318</td><td>regulator (179), trino-gateway (44), trino-go-client (33), airlift (26), grafana-trino (10), aircompressor (8), slice (4), classfile (3), zest (3), airbase (2), provisio (2), vthreadtime (2), launcher (1), trino-python-client (1)</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#activity-per-repository">Activity per repository</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/overview/03-highlights.sql)

Generated on Fri Dec 04 06:14:31 UTC 2026
