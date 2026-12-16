---
title: Trino Clients and Tools
---

## Activity per repository

Pull requests and issues of people in the clients and tools of Trino in the last 12 months, what is open now, and the median time until another person commented or reviewed a pull request. Pull requests of bots, like dependency updates, are counted on their own.
A repository with many open pull requests or issues, or a slow first response, needs more maintainers; ask for help in #dev on Slack.

<pre><code>
     Repository      | People | PRs | Merged | First response | Open PRs | Issues | Open issues | Bot PRs / open | PRs per month, 24 months chart 
---------------------+--------+-----+--------+----------------+----------+--------+-------------+----------------+--------------------------------
 trino-gateway       |     81 | 213 |    173 | 19h 52m        |       16 |     71 |         119 | 453 / 1        | ▄▄▃▂▂▄▅▃▂▃▂▃▅▅▃▂▂▃▃▂▄██▅       
 trino-go-client     |      9 | 100 |     89 | 5d 14h         |        5 |     38 |           0 | 0 / 0          | ▁▁▁▁▁.▁▁▁.▂▁...▁..▁▁▄█▄▁       
 trino-python-client |     40 |  60 |     34 | 4d 2h          |       29 |     23 |          25 | 0 / 0          | ▆▆▂▃▂▃▃▂.▁.▂▃▁▃▃▂▅█▆▅▄▄▃       
 charts              |     47 |  64 |     46 | 17h 10m        |        4 |     14 |          10 | 23 / 0         | ▆▃▆▄█▃▄.▃..▂▄▁▄▆▃▄▂▂▂█.▄       
 trino-query-ui      |      9 |  37 |     32 | 20h 38m        |        2 |      6 |           5 | 33 / 4         | ...▃▁.▁.▁▁▁▅....▂▂▂▇█▂▁.       
 grafana-trino       |     23 |  32 |     31 | 3d 16h         |        0 |      8 |           2 | 36 / 3         | .▁.▂▁.▂.▂▂▁▂..▁▁..▁▄▂█▅▁       
 trino-js-client     |     16 |  16 |     11 | 14h 25m        |        5 |      7 |          12 | 37 / 9         | .▁▁▂..▁▂.▁▅▁....▄..▁█▁..       
 trino-csharp-client |     10 |   6 |      0 | 7h 46m         |       12 |      3 |          14 | 0 / 0          | ▆▆██.....▃..▃▃......▆..▆       
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/repositories/01-activity.sql)

## Open pull requests

Pull requests of people that aren't drafts, at most 8 per repository: approved ones first, because they only need a merge, then the ones without any response, oldest first, and then the ones that waited the longest since another person last commented or reviewed. Without commits, it doesn't show whether the author pushed changes since then.
Merge or close approved pull requests, answer the ones without a response, and ask the authors of the others whether they still work on them.

<table>
<thead>
<tr><th>Repository</th><th>PR</th><th>Title</th><th>Author</th><th>Open for</th><th>Review</th><th>Last response</th></tr>
</thead>
<tbody>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/pull/178">#178</a></td><td>Test with dynamic catalogs</td><td><a href="https://github.com/nineinchnick">nineinchnick</a></td><td>927d 18h</td><td>commented</td><td>925d 14h</td></tr>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/pull/409">#409</a></td><td>Add query-manager.required-workers guidance to KEDA documentation</td><td><a href="https://github.com/jmealo">jmealo</a></td><td>263d 11h</td><td>commented</td><td>66d 16h</td></tr>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/pull/483">#483</a></td><td>Fix optional per-node memory config</td><td><a href="https://github.com/DanielWidawski">DanielWidawski</a></td><td>12d 20h</td><td>commented</td><td>6d 16h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/4">#4</a></td><td>Add release labelling</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>727d 9h</td><td>approved</td><td>725d 5h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/15">#15</a></td><td>Fix error deserialization with non-empty suppressed filed</td><td><a href="https://github.com/stelmukhov">stelmukhov</a></td><td>655d 19h</td><td>approved</td><td>633d 10h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/21">#21</a></td><td>Add the toString override to build the role header string</td><td><a href="https://github.com/SaravananPrasadh-SP">SaravananPrasadh-SP</a></td><td>631d 15h</td><td>approved</td><td>624d 9h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/26">#26</a></td><td>Fix httpClient initialization in StatementClientV1 class.</td><td><a href="https://github.com/Szychulski">Szychulski</a></td><td>595d 19h</td><td>approved</td><td>544d 10h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/13">#13</a></td><td>Fix NaN values handling in the progressPercentage property</td><td><a href="https://github.com/stelmukhov">stelmukhov</a></td><td>662d 19h</td><td>approved</td><td>299d 16h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/34">#34</a></td><td>Add release flow for nuget.org</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>299d 3h</td><td>approved</td><td>298d 20h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/33">#33</a></td><td>bugfix: json response fails because of wrong field type "suppressed"</td><td><a href="https://github.com/razgaou">razgaou</a></td><td>321d 19h</td><td>no response</td><td></td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/40">#40</a></td><td>Fix GetFieldType mapping for TIMESTAMP WITH TIME ZONE to return Dat...</td><td><a href="https://github.com/joshijigar">joshijigar</a></td><td>1d 7h</td><td>no response</td><td></td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1544">#1544</a></td><td>Add Trino Gateway 24 release notes</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>14h 35m</td><td>no response</td><td></td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1546">#1546</a></td><td>Declare JSON media types on remaining POST resources</td><td><a href="https://github.com/skavade00">skavade00</a></td><td>2h 49m</td><td>no response</td><td></td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/940">#940</a></td><td>Add config for USER query history visibility</td><td><a href="https://github.com/koszti">koszti</a></td><td>294d 22h</td><td>changes requested</td><td>77d 23h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/669">#669</a></td><td>Add launcher and create tar for trino-gateway</td><td><a href="https://github.com/anilsomisetty">anilsomisetty</a></td><td>609d 17h</td><td>commented</td><td>77d 1h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1172">#1172</a></td><td>Add PING monitor for backend liveness checks</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td>159d 2h</td><td>changes requested</td><td>75d 23h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1138">#1138</a></td><td>Check Web UI dependency licenses</td><td><a href="https://github.com/hhiamte">hhiamte</a></td><td>177d 4h</td><td>changes requested</td><td>50d 10h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/816">#816</a></td><td>Add table for Gateway audit logs</td><td><a href="https://github.com/kjsbot">kjsbot</a></td><td>348d 4h</td><td>commented</td><td>48d 22h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1462">#1462</a></td><td>Return 400 from GET /webapp/getRoutingRules for external rules (#1382)</td><td><a href="https://github.com/aryankalantri">aryankalantri</a></td><td>24d 4h</td><td>commented</td><td>24d 1h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/304">#304</a></td><td>Skip the cancel on Close when the server has ended a spooled query</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>37d 6h</td><td>approved</td><td>1d 19h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/313">#313</a></td><td>Redact credentials in FormatDSN and ParseDSN query errors</td><td><a href="https://github.com/rbenatti8">rbenatti8</a></td><td>9h 07m</td><td>no response</td><td></td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/314">#314</a></td><td>Redact userinfo and query parameters from request and segment errors</td><td><a href="https://github.com/rbenatti8">rbenatti8</a></td><td>9h 07m</td><td>no response</td><td></td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/315">#315</a></td><td>Validate redirect URLs in OpenBrowser and require HTTPS for x_redir...</td><td><a href="https://github.com/rbenatti8">rbenatti8</a></td><td>9h 07m</td><td>no response</td><td></td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/316">#316</a></td><td>Avoid upfront allocation of unverified zstd segment sizes</td><td><a href="https://github.com/rbenatti8">rbenatti8</a></td><td>9h 07m</td><td>no response</td><td></td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/994">#994</a></td><td>Export the Trino header names</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>78d 6h</td><td>no response</td><td></td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/1003">#1003</a></td><td>Add AbortSignal support to query</td><td><a href="https://github.com/arcman7">arcman7</a></td><td>68d 9h</td><td>no response</td><td></td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/944">#944</a></td><td>add abortSignal support to query()</td><td><a href="https://github.com/SamBove">SamBove</a></td><td>386d 9h</td><td>commented</td><td>103d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/956">#956</a></td><td>Remove axios in favor of native fetch + undici</td><td><a href="https://github.com/GeoBradDev">GeoBradDev</a></td><td>209d 5h</td><td>commented</td><td>67d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/855">#855</a></td><td>feat: add jwt auth (#524)</td><td><a href="https://github.com/emmc15">emmc15</a></td><td>516d 2h</td><td>commented</td><td>20d 19h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/400">#400</a></td><td>add an option to deferred fetch result in Cursor.execute()</td><td><a href="https://github.com/dungdm93">dungdm93</a></td><td>1225d 20h</td><td>approved</td><td>1174d 21h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/322">#322</a></td><td>Add type hints for sqlalchemy</td><td><a href="https://github.com/damian3031">damian3031</a></td><td>1432d 20h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/631">#631</a></td><td>Add literal_processor to TIMESTAMP, TIME and DATE SQLAlchemy types</td><td><a href="https://github.com/hashhar">hashhar</a></td><td>119d 15h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/646">#646</a></td><td>Use GitHub App token in Python versions update workflow</td><td><a href="https://github.com/hashhar">hashhar</a></td><td>74d 13h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/648">#648</a></td><td>docs: document all Connection parameters in docstring and README</td><td><a href="https://github.com/Shahzeb-DataEngineer">Shahzeb-DataEngineer</a></td><td>54d 1h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/654">#654</a></td><td>fix(sqlalchemy): quote schema and table names in _get_partitions</td><td><a href="https://github.com/Shahzeb-DataEngineer">Shahzeb-DataEngineer</a></td><td>31d 1h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/36">#36</a></td><td>Support self-signed SSL certificates</td><td><a href="https://github.com/mik-laj">mik-laj</a></td><td>2311d 16h</td><td>commented</td><td>2288d 14h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/18">#18</a></td><td>Add support for polling.</td><td><a href="https://github.com/matthewwardrop">matthewwardrop</a></td><td>2450d 11h</td><td>commented</td><td>2070d 14h</td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/pull/100">#100</a></td><td>Remove the duplicate Ctrl+Enter command</td><td><a href="https://github.com/BobDu">BobDu</a></td><td>28d 0h</td><td>no response</td><td></td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/pull/93">#93</a></td><td>Verify formatted SQL with the lexer</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>62d 1h</td><td>commented</td><td>11d 18h</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/repositories/02-open-pull-requests.sql)

## Issues without an answer

Issues of people opened in the last 12 months that are still open and that no other person commented on, at most 8 per repository, oldest first. Older ones are counted in "Activity per repository".
An answer, even a question or a label, tells the reporter that someone read it. Close the ones that are fixed or can't be reproduced.

<table>
<thead>
<tr><th>Repository</th><th>Issue</th><th>Title</th><th>Author</th><th>Open for</th></tr>
</thead>
<tbody>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/issues/473">#473</a></td><td>`maxHeapSize: null` is ignored with Helm `4.2+` when Trino is a subchart</td><td><a href="https://github.com/didinator">didinator</a></td><td>47d 9h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/issues/32">#32</a></td><td>bug: failed json response parsing (Hive metastore connector)</td><td><a href="https://github.com/razgaou">razgaou</a></td><td>321d 19h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/issues/35">#35</a></td><td>IsTimeout check is not platform independent</td><td><a href="https://github.com/petr-pokorny-absa">petr-pokorny-absa</a></td><td>251d 22h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/issues/36">#36</a></td><td>Nuget package</td><td><a href="https://github.com/jzabroski">jzabroski</a></td><td>243d 12h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/822">#822</a></td><td>Avoid FixedHostPortGenericContainer in TestOIDC</td><td><a href="https://github.com/ebyhr">ebyhr</a></td><td>346d 20h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/878">#878</a></td><td>Routing rules execute all matching rules' actions instead of stopping at firs...</td><td><a href="https://github.com/Setsushin">Setsushin</a></td><td>320d 20h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1171">#1171</a></td><td>Extending Trino Gateway to route to Kyuubi (and beyond Trino)</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td>159d 2h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1217">#1217</a></td><td>Allow a backend cluster to belong to multiple routing groups (1:1 -&gt; 1:N)</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td>133d 23h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1235">#1235</a></td><td>Routing group follow-up requests fail in multi-pod trino-gateway's</td><td><a href="https://github.com/hpopuri2">hpopuri2</a></td><td>124d 21h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1346">#1346</a></td><td>Replace backend wording for Trino clusters in the docs</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>57d 4h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1362">#1362</a></td><td>Add web UI tests against a running Trino Gateway</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>51d 9h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1383">#1383</a></td><td>Migrate from OkHttp to the Airlift HttpClient</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>48d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/979">#979</a></td><td>Track the downstream move to @trinodb/trino-js-client</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>103d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/992">#992</a></td><td>Session statements are dropped when their iterator is never drained</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>78d 10h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/993">#993</a></td><td>Columns omits typeSignature, and next() yields any</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>78d 10h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/602">#602</a></td><td>SQLAlchemy bulk insert is executed per row</td><td><a href="https://github.com/varvarvarvar">varvarvarvar</a></td><td>229d 20h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/643">#643</a></td><td>KerberosAuthentication default MUTUAL_REQUIRED always fails against Trino (no...</td><td><a href="https://github.com/aminghadersohi">aminghadersohi</a></td><td>80d 19h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/644">#644</a></td><td>Final spooled segment is not acknowledged when reading stops at the last row</td><td><a href="https://github.com/aminghadersohi">aminghadersohi</a></td><td>80d 16h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/649">#649</a></td><td>SQLAlchemy get_indexes returns no partition index when the schema name needs ...</td><td><a href="https://github.com/RaphaelFakhri">RaphaelFakhri</a></td><td>51d 22h</td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/issues/91">#91</a></td><td>Format SQL ignores the selection</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>62d 2h</td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/issues/92">#92</a></td><td>Verify that formatting preserves the query tokens</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>62d 2h</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/repositories/03-unanswered-issues.sql)

## First-time contributors

People whose first pull request to a repository was opened in the last 12 months, newest first, what happened to it, and how long it waited for a first response.
A quick first response keeps new people coming back. Thank them, and point them to issues they could help with next.

<table>
<thead>
<tr><th>Repository</th><th>Author</th><th>First PR</th><th>Opened</th><th>State</th><th>First response</th></tr>
</thead>
<tbody>
<tr><td>trino-gateway</td><td><a href="https://github.com/skavade00">skavade00</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1546">#1546</a></td><td>2026-12-16</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/Harsh-pa-thak">Harsh-pa-thak</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1545">#1545</a></td><td>2026-12-15</td><td>open</td><td>8h 11m</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/junho0831">junho0831</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1542">#1542</a></td><td>2026-12-15</td><td>open</td><td>35m 34s</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/joshijigar">joshijigar</a></td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/40">#40</a></td><td>2026-12-14</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/sf-jigar">sf-jigar</a></td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/39">#39</a></td><td>2026-12-14</td><td>closed</td><td>none</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/Imcharan17">Imcharan17</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1525">#1525</a></td><td>2026-12-10</td><td>open</td><td>5h 55m</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/sachinsharma3191">sachinsharma3191</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/660">#660</a></td><td>2026-12-06</td><td>open</td><td>5d 3h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/sachinsharma3191">sachinsharma3191</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1510">#1510</a></td><td>2026-12-06</td><td>open</td><td>1d 21h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/RotRotAl">RotRotAl</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1506">#1506</a></td><td>2026-12-04</td><td>merged</td><td>8h 56m</td></tr>
<tr><td>charts</td><td><a href="https://github.com/DanielWidawski">DanielWidawski</a></td><td><a href="https://github.com/trinodb/charts/pull/483">#483</a></td><td>2026-12-03</td><td>open</td><td>6d 3h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/aryankalantri">aryankalantri</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1461">#1461</a></td><td>2026-11-22</td><td>open</td><td>4h 16m</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/U-Ar">U-Ar</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1433">#1433</a></td><td>2026-11-16</td><td>merged</td><td>5h 36m</td></tr>
<tr><td>grafana-trino</td><td><a href="https://github.com/MaelNedellec">MaelNedellec</a></td><td><a href="https://github.com/trinodb/grafana-trino/pull/389">#389</a></td><td>2026-11-12</td><td>merged</td><td>6d 19h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/Yutong-1424">Yutong-1424</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1408">#1408</a></td><td>2026-11-06</td><td>closed</td><td>none</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/lucargir">lucargir</a></td><td><a href="https://github.com/trinodb/trino-go-client/pull/281">#281</a></td><td>2026-11-05</td><td>merged</td><td>27m 51s</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/partamonov">partamonov</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1403">#1403</a></td><td>2026-11-03</td><td>merged</td><td>16d 0h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/sdaberdaku">sdaberdaku</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1381">#1381</a></td><td>2026-10-28</td><td>merged</td><td>1d 12h</td></tr>
<tr><td>grafana-trino</td><td><a href="https://github.com/vinzee">vinzee</a></td><td><a href="https://github.com/trinodb/grafana-trino/pull/382">#382</a></td><td>2026-10-28</td><td>merged</td><td>5d 15h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/Kayvan-Zahiri">Kayvan-Zahiri</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/651">#651</a></td><td>2026-10-27</td><td>draft</td><td>none yet</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/RaphaelFakhri">RaphaelFakhri</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/650">#650</a></td><td>2026-10-25</td><td>open</td><td>46d 22h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/Shahzeb-DataEngineer">Shahzeb-DataEngineer</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/648">#648</a></td><td>2026-10-23</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/rebkwok">rebkwok</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/647">#647</a></td><td>2026-10-16</td><td>open</td><td>55d 16h</td></tr>
<tr><td>charts</td><td><a href="https://github.com/yrosemacbs">yrosemacbs</a></td><td><a href="https://github.com/trinodb/charts/pull/463">#463</a></td><td>2026-10-12</td><td>closed</td><td>50m 07s</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/arcman7">arcman7</a></td><td><a href="https://github.com/trinodb/trino-js-client/pull/1003">#1003</a></td><td>2026-10-08</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/Shivamrut">Shivamrut</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1320">#1320</a></td><td>2026-10-08</td><td>merged</td><td>1d 0h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/owenmonn">owenmonn</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1312">#1312</a></td><td>2026-10-03</td><td>merged</td><td>6d 11h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/developer-Bushido">developer-Bushido</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1294">#1294</a></td><td>2026-09-28</td><td>closed</td><td>1h 50m</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/heehehe">heehehe</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1289">#1289</a></td><td>2026-09-26</td><td>merged</td><td>2d 12h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/aminghadersohi">aminghadersohi</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/639">#639</a></td><td>2026-09-17</td><td>closed</td><td>none</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/nandaqmr">nandaqmr</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1269">#1269</a></td><td>2026-09-15</td><td>closed</td><td>none</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/repositories/04-first-time-contributors.sql)

## Who reviews

People who reviewed or commented on pull requests of other people in the last 12 months, per repository, and the share of reviewed pull requests the top reviewer saw.
When one person reviews almost everything, the repository stops when they're away. Reviews from users of a client count too: ask them to review.

<table>
<thead>
<tr><th>Repository</th><th style="text-align: right">Reviewed PRs</th><th style="text-align: right">Reviewers</th><th>Seen by the top reviewer</th><th>Top reviewers (PRs)</th></tr>
</thead>
<tbody>
<tr><td>trino-gateway</td><td style="text-align: right">215</td><td style="text-align: right">30</td><td>49%</td><td>Chaho12 (106), mosabua (96), ebyhr (86), vishalya (29)</td></tr>
<tr><td>trino-go-client</td><td style="text-align: right">56</td><td style="text-align: right">3</td><td>89%</td><td>nineinchnick (50), Flgado (10), slachiewicz (6)</td></tr>
<tr><td>charts</td><td style="text-align: right">54</td><td style="text-align: right">6</td><td>85%</td><td>nineinchnick (46), mosabua (5), wendigo (2), electrum (1)</td></tr>
<tr><td>trino-python-client</td><td style="text-align: right">53</td><td style="text-align: right">12</td><td>42%</td><td>azawlocki-sbdt (22), hashhar (20), wendigo (16), rahul05ranjan (6)</td></tr>
<tr><td>trino-query-ui</td><td style="text-align: right">26</td><td style="text-align: right">4</td><td>62%</td><td>mosabua (16), koszti (12), wendigo (3), RotRotAl (1)</td></tr>
<tr><td>grafana-trino</td><td style="text-align: right">18</td><td style="text-align: right">12</td><td>94%</td><td>nineinchnick (17), Flgado (2), vfauth (2), ForTheYin (1)</td></tr>
<tr><td>trino-js-client</td><td style="text-align: right">14</td><td style="text-align: right">6</td><td>36%</td><td>mosabua (5), wendigo (5), koszti (4), martint (1)</td></tr>
<tr><td>trino-csharp-client</td><td style="text-align: right">2</td><td style="text-align: right">2</td><td>100%</td><td>wendigo (2), QimbE (1)</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/07e7c744f651be9b09d967c459cd60380fb94863/sql/repositories/05-reviewers.sql)

Generated on Wed Dec 16 06:14:43 UTC 2026
