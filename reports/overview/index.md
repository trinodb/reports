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
<tr><td>First pull requests without any response</td><td style="text-align: right">43</td><td>oldest waits 176 days, 10 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#first-pull-requests-without-any-response">First pull requests without any response</a></td></tr>
<tr><td>Approved pull requests, not merged</td><td style="text-align: right">41</td><td>32 approved by a maintainer, oldest approval 902 days ago</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#approved-not-merged">Approved, not merged</a></td></tr>
<tr><td>Pull requests waiting on reviewers</td><td style="text-align: right">140</td><td>102 wait over a week, 31 marked stale</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a></td></tr>
<tr><td>Pull requests waiting on the author for over 4 weeks</td><td style="text-align: right">68</td><td>oldest waits 1153 days, 41 labeled stale-ignore</td><td><a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-the-author-for-over-4-weeks">Waiting on the author for over 4 weeks</a></td></tr>
<tr><td>Issues of the last 90 days without an answer</td><td style="text-align: right">71</td><td>oldest waits 89 days</td><td><a href="https://trinodb.github.io/reports/reports/community/#issues-waiting-for-a-first-answer">Issues waiting for a first answer</a></td></tr>
<tr><td>Slack questions of the last 4 weeks without a reply</td><td style="text-align: right">6</td><td>of 7 questions, 2 in troubleshooting</td><td><a href="https://trinodb.github.io/reports/reports/community/#slack-questions-without-an-answer">Slack questions without an answer</a></td></tr>
<tr><td>Jobs failing in the merge queue and nightly runs in the last 14 days</td><td style="text-align: right">17</td><td>most often test (plugin/trino-cassandra), 7 times</td><td><a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a></td></tr>
<tr><td>Pull requests in clients and tools, approved or without a response</td><td style="text-align: right">66</td><td>most in airlift, 33, oldest open 4194 days</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#open-pull-requests">Open pull requests</a></td></tr>
<tr><td>Issues in clients and tools of the last 12 months without an answer</td><td style="text-align: right">42</td><td>most in trino-gateway, 17</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#issues-without-an-answer">Issues without an answer</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/d9e0ada7f48155c4cb265c72ec5873a142da8431/sql/overview/01-needs-attention.sql)

## The project in numbers

Each number is for the last 30 days and for the last 12 months, with the change against the same time before, and a trend of the last 12 periods of 30 days, oldest on the left. The arrows show only the direction, and the word after them says if the change is better or worse for the project. A change under 5% (2 points for a share) is steady. Small numbers swing a lot in 30 days, so a change that the last 12 months don't show is likely noise; follow the link to see what is behind a number.
Response numbers are for pull requests opened at least 7 days before the end of the period, so that each one had a week to get an answer; a response is the first review or comment from another person, or the merge. Bots are not counted. Open now counts what is open at the end of each period. CI runs are kept for a year, and the merge queue started in May 2026, so CI numbers have no change over 12 months. A blank mark means there is no data yet.

<pre><code>
     Area      |               Measure               | Last 30 days |     Change      | Last 12 x 30 days | Last 12 months |     Change     |                       Details                       
---------------+-------------------------------------+--------------+-----------------+-------------------+----------------+----------------+-----------------------------------------------------
 Pull requests | Opened by people                    | 448          | ▲ +10% better   | ▃▄▄▅▅▄▅▅▆▅██      | 3235           | ▲ +60% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Merged                              | 275          | ▲ +11% better   | ▃▄▄▅▅▅▆▄▆▇██      | 2106           | ▲ +37% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#pull-requests-per-quarter">Pull requests per quarter</a>                           
               | Median time to merge                | 1d 5h        | ▲ +54% worse    | █▂▂▂▄▅▃▃▅▄▃▅      | 21h 25m        | ▲ +62% worse   | <a href="https://trinodb.github.io/reports/reports/contributing/#time-to-merge-per-quarter">Time to merge per quarter</a>                           
               | Median time to first response       | 10h 08m      | ▼ -15% better   | ▆▄▃▃▂▅▆▅▇▄█▇      | 6h 43m         | ▲ +129% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-fast-do-reviewers-respond">How fast do reviewers respond?</a>                      
               | No response within 7 days           | 22%          | ▼ -1 pts steady | ▄▅▃▄▅▆█▆▆▄▆▆      | 20%            | ▲ +7 pts worse | <a href="https://trinodb.github.io/reports/reports/maintaining/#waiting-on-reviewers-pick-from-the-top">Waiting on reviewers: pick from the top</a>             
               | Open now                            | 371          | ▲ +18% worse    | ▄▄▅▅▅▆▆▇█▇▇█      | 371            | ▲ +122% worse  | <a href="https://trinodb.github.io/reports/reports/maintaining/#is-the-backlog-growing">Is the backlog growing?</a>                             
 People        | Opened a pull request               | 107          | ▲ +26% better   | ▄▄▅▅▅▆▅▆▇▇▇█      | 433            | ▲ +77% better  | <a href="https://trinodb.github.io/reports/reports/community/#is-the-community-growing">Is the community growing?</a>                           
               | Reviewed a pull request             | 39           | ▲ +11% better   | ▇▇█▇▇█▇▇████      | 109            | ▲ +3% steady   | <a href="https://trinodb.github.io/reports/reports/maintaining/#how-concentrated-is-reviewing">How concentrated is reviewing?</a>                      
               | Had their first pull request merged | 15           | ▲ +114% better  | ▂▂▁▂▃▃▅▃▅█▂▅      | 128            | ▲ +71% better  | <a href="https://trinodb.github.io/reports/reports/contributing/#is-it-getting-better-for-newcomers">Is it getting better for newcomers?</a>                 
 Issues        | Opened                              | 123          | ▲ +66%          | ▃▆▆▄▄▄▃▄▆▅▅█      | 803            | ▲ +6%          | <a href="https://trinodb.github.io/reports/reports/community/#are-issues-handled-as-fast-as-they-come-in">Are issues handled as fast as they come in?</a>         
               | Open now                            | 2508         | ▲ +2% steady    | ████████████      | 2508           | ▲ +7% worse    | <a href="https://trinodb.github.io/reports/reports/community/#which-areas-get-the-most-issues">Which areas get the most issues?</a>                    
 CI            | Merge queue success rate            | 73%          | ▲ +5 pts better |     ▅▅▇▆▃███      | 50%            |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#which-jobs-fail-in-the-merge-queue-and-nightly-runs">Which jobs fail in the merge queue and nightly runs</a> 
               | Median duration of a passing PR run | 33m 42s      | ▼ -7% better    | ████████▇▆▆▆      | 38m 50s        |                | <a href="https://trinodb.github.io/reports/reports/ci-cd/#how-long-a-ci-run-takes">How long a CI run takes</a>                             
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/d9e0ada7f48155c4cb265c72ec5873a142da8431/sql/overview/02-headline-numbers.sql)

## The last 30 days

What happened, and who made it happen. Say thanks, and welcome the people who just started. Bots are not counted. Companies come from GitHub profiles, public organization memberships, and commit emails, so people without one are not counted there.

<table>
<thead>
<tr><th>What</th><th>Details</th><th>More</th></tr>
</thead>
<tbody>
<tr><td>Releases</td><td>none</td><td><a href="https://trinodb.github.io/reports/reports/community/#how-often-does-trino-release">How often does Trino release?</a></td></tr>
<tr><td>First pull request merged: 15 people</td><td><a href="https://github.com/seokyoung-naver">seokyoung-naver</a> · <a href="https://github.com/arvindKandpal-ksolves">arvindKandpal-ksolves</a> · <a href="https://github.com/akmhmgc">akmhmgc</a> · <a href="https://github.com/leekyungryul">leekyungryul</a> · <a href="https://github.com/Ebel-24">Ebel-24</a> · <a href="https://github.com/lavkushry">lavkushry</a> · <a href="https://github.com/Akanksha-kedia">Akanksha-kedia</a> · <a href="https://github.com/FreakingMind">FreakingMind</a> · <a href="https://github.com/rajaranjanmr">rajaranjanmr</a> · <a href="https://github.com/wangkangmao">wangkangmao</a> · <a href="https://github.com/tahaberkamcadev">tahaberkamcadev</a> · <a href="https://github.com/wozhenbang2004">wozhenbang2004</a> · <a href="https://github.com/jatinmangla26">jatinmangla26</a> · <a href="https://github.com/atishay-kasliwal">atishay-kasliwal</a> · <a href="https://github.com/Ankit-dmc">Ankit-dmc</a></td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#welcome">Welcome</a></td></tr>
<tr><td>Milestones of merged pull requests</td><td><a href="https://github.com/gertjanal">gertjanal</a> (50th), <a href="https://github.com/p3tr0sz">p3tr0sz</a> (25th), <a href="https://github.com/marcinsbd">marcinsbd</a> (25th), <a href="https://github.com/andrewdibiasio6">andrewdibiasio6</a> (10th), <a href="https://github.com/nanjeshramesh">nanjeshramesh</a> (10th)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#milestones">Milestones</a></td></tr>
<tr><td>Most pull requests merged, of 275</td><td><a href="https://github.com/findepi">findepi</a> (49), <a href="https://github.com/wendigo">wendigo</a> (48), <a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (28), <a href="https://github.com/electrum">electrum</a> (21), <a href="https://github.com/chenjian2664">chenjian2664</a> (11)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-authors-of-the-last-12-months">Top authors of the last 12 months</a></td></tr>
<tr><td>Most pull requests reviewed, by 39 people</td><td><a href="https://github.com/findepi">findepi</a> (99), <a href="https://github.com/ebyhr">ebyhr</a> (92), <a href="https://github.com/wendigo">wendigo</a> (92), <a href="https://github.com/raunaqmorarka">raunaqmorarka</a> (71), <a href="https://github.com/dain">dain</a> (55)</td><td><a href="https://trinodb.github.io/reports/reports/hall-of-fame/#top-reviewers-of-the-last-12-months">Top reviewers of the last 12 months</a></td></tr>
<tr><td>Areas with the most merged pull requests</td><td>iceberg (32), docs (30), hive (27), delta-lake (23), mongodb (8)</td><td><a href="https://trinodb.github.io/reports/reports/contributing/#where-is-the-focus">Where is the focus?</a></td></tr>
<tr><td>Companies with the most merged pull requests, of 21</td><td>Starburst (133), IceGuard (29), Amazon (6), Visa (2), Zoox (2)</td><td><a href="https://trinodb.github.io/reports/reports/community/#which-companies-contribute">Which companies contribute?</a></td></tr>
<tr><td>Pull requests merged in clients and tools: 205</td><td>trino-gateway (60), regulator (40), airlift (33), slice (14), trino-go-client (10), classfile (8), grafana-trino (8), charts (7), aircompressor (6), zest (6), airbase (5), trino-python-client (5), provisio (2), launcher (1)</td><td><a href="https://trinodb.github.io/reports/reports/repositories/#activity-per-repository">Activity per repository</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/d9e0ada7f48155c4cb265c72ec5873a142da8431/sql/overview/03-highlights.sql)

Generated on Thu Dec 17 06:14:02 UTC 2026
