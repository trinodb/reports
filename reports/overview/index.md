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
<tr><td>First pull requests without any response</td><td style="text-align: right">43</td><td>oldest waits 175 days, 10 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#first-pull-requests-without-any-response">First pull requests without any response</a></td></tr>
<tr><td>Approved pull requests, not merged</td><td style="text-align: right">39</td><td>31 approved by a maintainer, oldest approval 901 days ago</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#approved-not-merged">Approved, not merged</a></td></tr>
<tr><td>Pull requests waiting on reviewers</td><td style="text-align: right">134</td><td>102 wait over a week, 34 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a></td></tr>
<tr><td>Pull requests waiting on the author for over 4 weeks</td><td style="text-align: right">67</td><td>oldest waits 1152 days, 41 labeled stale-ignore</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-the-author-for-over-4-weeks">Waiting on the author for over 4 weeks</a></td></tr>
<tr><td>Issues of the last 90 days without an answer</td><td style="text-align: right">69</td><td>oldest waits 88 days</td><td><a href="https://trinodb.github.io/reports/reports/community/#issues-waiting-for-a-first-answer">Issues waiting for a first answer</a></td></tr>
<tr><td>Slack questions of the last 4 weeks without a reply</td><td style="text-align: right">6</td><td>of 7 questions, 2 in troubleshooting</td><td><a href="https://trinodb.github.io/reports/reports/community/#slack-questions-without-an-answer">Slack questions without an answer</a></td></tr>
<tr><td>Jobs failing in the merge queue and nightly runs in the last 14 days</td><td style="text-align: right">18</td><td>most often test (plugin/trino-cassandra), 7 times</td><td><a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a></td></tr>
<tr><td>Pull requests in clients and tools, approved or without a response</td><td style="text-align: right">66</td><td>most in airlift, 32, oldest open 4193 days</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#open-pull-requests">Open pull requests</a></td></tr>
<tr><td>Issues in clients and tools of the last 12 months without an answer</td><td style="text-align: right">44</td><td>most in trino-gateway, 19</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#issues-without-an-answer">Issues without an answer</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/overview/01-needs-attention.sql)

## The project in numbers

Each number is for the last 30 days and for the last 12 months, with the change against the same time before, and a trend of the last 12 periods of 30 days, oldest on the left. The arrows show only the direction, and the word after them says if the change is better or worse for the project. A change under 5% (2 points for a share) is steady. Small numbers swing a lot in 30 days, so a change that the last 12 months don't show is likely noise; follow the link to see what is behind a number.
Response numbers are for pull requests opened at least 7 days before the end of the period, so that each one had a week to get an answer; a response is the first review or comment from another person, or the merge. Bots are not counted. Open now counts what is open at the end of each period. CI runs are kept for a year, and the merge queue started in May 2026, so CI numbers have no change over 12 months. A blank mark means there is no data yet.

<pre><code>
     Area      |               Measure               | Last 30 days |     Change      | Last 12 x 30 days | Last 12 months |     Change     |                       Details                       
---------------+-------------------------------------+--------------+-----------------+-------------------+----------------+----------------+-----------------------------------------------------
 Pull requests | Opened by people                    | 436          | ▲ +10% better   | ▃▄▅▅▄▅▆▅▆▆██      | 3212           | ▲ +58% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Merged                              | 272          | ▲ +15% better   | ▃▄▅▅▅▅▆▄▆█▇█      | 2095           | ▲ +36% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Median time to merge                | 1d 4h        | ▲ +55% worse    | █▂▂▂▄▅▃▄▄▅▃▅      | 21h 37m        | ▲ +63% worse   | <a href="https://trinodb.github.io/reports/reports/contributing/#time-to-merge-per-quarter">Time to merge per quarter</a>                           
               | Median time to first response       | 10h 29m      | ▼ -18% better   | ▆▄▂▂▂▄▆▆▆▄█▇      | 6h 40m         | ▲ +127% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-fast-do-reviewers-respond">How fast do reviewers respond?</a>                      
               | No response within 7 days           | 22%          | = 0 pts steady  | ▄▅▃▄▅▆█▇▆▄▆▆      | 20%            | ▲ +7 pts worse | <a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a>             
               | Open now                            | 366          | ▲ +15% worse    | ▄▄▅▅▅▆▆██▇▇█      | 366            | ▲ +115% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#is-the-backlog-growing">Is the backlog growing?</a>                             
 People        | Opened a pull request               | 106          | ▲ +26% better   | ▄▄▅▅▅▆▅▆▇▇▇█      | 432            | ▲ +76% better  | <a href="https://trinodb.github.io/reports/reports/community/#is-the-community-growing">Is the community growing?</a>                           
               | Reviewed a pull request             | 36           | = 0% steady     | ▇▇▇▇▆█▇▇▇███      | 108            | ▲ +2% steady   | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-concentrated-is-reviewing">How concentrated is reviewing?</a>                      
               | Had their first pull request merged | 15           | ▲ +150% better  | ▂▂▁▂▂▃▅▂▄█▂▄      | 127            | ▲ +69% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#is-it-getting-better-for-newcomers">Is it getting better for newcomers?</a>                 
 Issues        | Opened                              | 122          | ▲ +72%          | ▃▆▆▄▄▄▃▄▆▅▅█      | 799            | ▲ +5%          | <a href="https://trinodb.github.io/reports/reports/community/#are-issues-handled-as-fast-as-they-come-in">Are issues handled as fast as they come in?</a>         
               | Open now                            | 2511         | ▲ +2% steady    | ████████████      | 2511           | ▲ +7% worse    | <a href="https://trinodb.github.io/reports/reports/community/#which-areas-get-the-most-issues">Which areas get the most issues?</a>                    
 CI            | Merge queue success rate            | 72%          | ▲ +4 pts better |     ▅▅▇▆▄▇██      | 50%            |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a> 
               | Median duration of a passing PR run | 34m 08s      | ▼ -6% better    | ████████▇▆▆▆      | 39m 04s        |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#how-long-a-ci-run-takes">How long a CI run takes</a>                             
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/overview/02-headline-numbers.sql)

## The last 30 days

What happened, and who made it happen. Say thanks, and welcome the people who just started. Bots are not counted. Companies come from GitHub profiles, public organization memberships, and commit emails, so people without one are not counted there.

<table>
<thead>
<tr><th>What</th><th>Details</th><th>More</th></tr>
</thead>
<tbody>
<tr><td>Releases</td><td>none</td><td><a href="https://trinodb.github.io/reports/reports/community/#how-often-does-trino-release">How often does Trino release?</a></td></tr>
<tr><td>First pull request merged: 15 people</td><td><a href="https://github.com/sachinsharma3191">sachinsharma3191</a> · <a href="https://github.com/seokyoung-naver">seokyoung-naver</a> · <a href="https://github.com/arvindKandpal-ksolves">arvindKandpal-ksolves</a> · <a href="https://github.com/akmhmgc">akmhmgc</a> · <a href="https://github.com/leekyungryul">leekyungryul</a> · <a href="https://github.com/Ebel-24">Ebel-24</a> · <a href="https://github.com/lavkushry">lavkushry</a> · <a href="https://github.com/Akanksha-kedia">Akanksha-kedia</a> · <a href="https://github.com/FreakingMind">FreakingMind</a> · <a href="https://github.com/rajaranjanmr">rajaranjanmr</a> · <a href="https://github.com/wangkangmao">wangkangmao</a> · <a href="https://github.com/tahaberkamcadev">tahaberkamcadev</a> · <a href="https://github.com/wozhenbang2004">wozhenbang2004</a> · <a href="https://github.com/jatinmangla26">jatinmangla26</a> · <a href="https://github.com/atishay-kasliwal">atishay-kasliwal</a></td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#welcome">Welcome</a></td></tr>
<tr><td>Milestones of merged pull requests</td><td><a href="https://github.com/gertjanal">gertjanal</a> (50th), <a href="https://github.com/p3tr0sz">p3tr0sz</a> (25th), <a href="https://github.com/marcinsbd">marcinsbd</a> (25th), <a href="https://github.com/andrewdibiasio6">andrewdibiasio6</a> (10th)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#milestones">Milestones</a></td></tr>
<tr><td>Most pull requests merged, of 272</td><td><a href="https://github.com/wendigo">wendigo</a> (50), <a href="https://github.com/findepi">findepi</a> (48), <a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (26), <a href="https://github.com/electrum">electrum</a> (20), <a href="https://github.com/chenjian2664">chenjian2664</a> (10)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-authors-of-the-last-12-months">Top authors of the last 12 months</a></td></tr>
<tr><td>Most pull requests reviewed, by 36 people</td><td><a href="https://github.com/findepi">findepi</a> (97), <a href="https://github.com/ebyhr">ebyhr</a> (94), <a href="https://github.com/wendigo">wendigo</a> (93), <a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (70), <a href="https://github.com/dain">dain</a> (54)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-reviewers-of-the-last-12-months">Top reviewers of the last 12 months</a></td></tr>
<tr><td>Areas with the most merged pull requests</td><td>docs (33), iceberg (31), hive (27), delta-lake (25), mongodb (8)</td><td><a href="https://trinodb.github.io/reports/reports/contributing/#where-is-the-focus">Where is the focus?</a></td></tr>
<tr><td>Companies with the most merged pull requests, of 21</td><td>Starburst (127), IceGuard (28), Amazon (4), DataDog (3), Visa (2)</td><td><a href="https://trinodb.github.io/reports/reports/community/#which-companies-contribute">Which companies contribute?</a></td></tr>
<tr><td>Pull requests merged in clients and tools: 215</td><td>trino-gateway (62), regulator (43), airlift (36), slice (14), trino-go-client (10), grafana-trino (9), classfile (8), aircompressor (7), charts (7), zest (6), airbase (5), trino-python-client (5), provisio (2), launcher (1)</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#activity-per-repository">Activity per repository</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/overview/03-highlights.sql)

Generated on Wed Dec 16 06:13:11 UTC 2026
