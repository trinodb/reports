---
title: Trino Clients and Tools
---

## Activity per repository

Pull requests and issues of people in the clients and tools of Trino in the last 12 months, what is open now, and the median time until another person commented or reviewed a pull request. Pull requests of bots, like dependency updates, are counted on their own.
A repository with many open pull requests or issues, or a slow first response, needs more maintainers; ask for help in #dev on Slack.

<pre><code>
     Repository      | People | PRs | Merged | First response | Open PRs | Issues | Open issues | Bot PRs / open | PRs per month, 24 months chart 
---------------------+--------+-----+--------+----------------+----------+--------+-------------+----------------+--------------------------------
 trino-gateway       |     86 | 223 |    174 | 20h 09m        |       24 |     78 |         124 | 477 / 0        | ▄▃▂▂▄▅▃▂▃▂▃▅▅▃▂▂▃▃▂▄██▇.       
 trino-go-client     |      9 | 110 |     96 | 2d 17h         |        7 |     38 |           0 | 0 / 0          | ▁▁▁▁.▁▁▁.▂▁...▁..▁▁▄█▄▃.       
 trino-python-client |     45 |  68 |     38 | 4d 1h          |       30 |     28 |          29 | 0 / 0          | ▅▂▃▂▃▃▂.▁.▂▂▁▃▂▂▄█▆▄▄▄█▂       
 charts              |     47 |  65 |     46 | 17h 10m        |        5 |     14 |          10 | 27 / 2         | ▃▆▄█▃▄.▃..▂▄▁▄▆▃▄▂▂▂█.▄▁       
 grafana-trino       |     22 |  32 |     31 | 3d 16h         |        0 |      8 |           2 | 38 / 4         | ▁.▂▁.▂.▂▂▁▂..▁▁..▁▄▂█▅▁.       
 trino-query-ui      |      9 |  35 |     30 | 20h 38m        |        2 |      5 |           5 | 35 / 5         | ..▃▁.▁.▁▁▁▅....▂▂▂▇█▂▁..       
 trino-js-client     |     17 |  15 |     11 | 14h 25m        |        5 |      9 |          14 | 41 / 11        | ▁▁▂..▁▂.▁▅▁....▄..▁█▁...       
 trino-csharp-client |     12 |   6 |      0 | 7d 12h         |       12 |      3 |          14 | 0 / 0          | ▆██.....▃..▃▃......▆..▆.       
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/repositories/01-activity.sql)

## Open pull requests

Pull requests of people that aren't drafts, at most 8 per repository: approved ones first, because they only need a merge, then the ones without any response, oldest first, and then the ones that waited the longest since another person last commented or reviewed. Without commits, it doesn't show whether the author pushed changes since then.
Merge or close approved pull requests, answer the ones without a response, and ask the authors of the others whether they still work on them.

<table>
<thead>
<tr><th>Repository</th><th>PR</th><th>Title</th><th>Author</th><th>Open for</th><th>Review</th><th>Last response</th></tr>
</thead>
<tbody>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/pull/494">#494</a></td><td>Support additional JVM options in the Trino Gateway chart</td><td><a href="https://github.com/arturmkr">arturmkr</a></td><td>18h 17m</td><td>no response</td><td></td></tr>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/pull/178">#178</a></td><td>Test with dynamic catalogs</td><td><a href="https://github.com/nineinchnick">nineinchnick</a></td><td>944d 18h</td><td>commented</td><td>942d 14h</td></tr>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/pull/409">#409</a></td><td>Add query-manager.required-workers guidance to KEDA documentation</td><td><a href="https://github.com/jmealo">jmealo</a></td><td>280d 11h</td><td>commented</td><td>83d 16h</td></tr>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/pull/483">#483</a></td><td>Fix optional per-node memory config</td><td><a href="https://github.com/DanielWidawski">DanielWidawski</a></td><td>29d 20h</td><td>commented</td><td>10d 22h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/4">#4</a></td><td>Add release labelling</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>744d 9h</td><td>approved</td><td>742d 5h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/15">#15</a></td><td>Fix error deserialization with non-empty suppressed filed</td><td><a href="https://github.com/stelmukhov">stelmukhov</a></td><td>672d 19h</td><td>approved</td><td>650d 10h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/21">#21</a></td><td>Add the toString override to build the role header string</td><td><a href="https://github.com/SaravananPrasadh-SP">SaravananPrasadh-SP</a></td><td>648d 15h</td><td>approved</td><td>641d 9h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/13">#13</a></td><td>Fix NaN values handling in the progressPercentage property</td><td><a href="https://github.com/stelmukhov">stelmukhov</a></td><td>679d 19h</td><td>approved</td><td>316d 16h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/34">#34</a></td><td>Add release flow for nuget.org</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>316d 3h</td><td>approved</td><td>315d 20h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/26">#26</a></td><td>Fix httpClient initialization in StatementClientV1 class.</td><td><a href="https://github.com/Szychulski">Szychulski</a></td><td>612d 19h</td><td>approved</td><td>1d 17h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/33">#33</a></td><td>bugfix: json response fails because of wrong field type "suppressed"</td><td><a href="https://github.com/razgaou">razgaou</a></td><td>338d 19h</td><td>no response</td><td></td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/25">#25</a></td><td>Fix case when cancellation token was requested but query was not ca...</td><td><a href="https://github.com/MAF1N">MAF1N</a></td><td>630d 15h</td><td>commented</td><td>622d 11h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1543">#1543</a></td><td>Add additionalHeaders to external routing configuration</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td>17d 20h</td><td>approved</td><td>4d 0h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/938">#938</a></td><td>Add API specific endpoints for routing rules</td><td><a href="https://github.com/koszti">koszti</a></td><td>312d 7h</td><td>approved</td><td>1d 12h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1544">#1544</a></td><td>Add Trino Gateway 24 release notes</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>17d 14h</td><td>no response</td><td></td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1551">#1551</a></td><td>Correct the authentication docs for resources in io.trino.gateway</td><td><a href="https://github.com/ma7bor">ma7bor</a></td><td>15d 7h</td><td>no response</td><td></td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1568">#1568</a></td><td>Fix statement handling for backend base paths</td><td><a href="https://github.com/Harsh-pa-thak">Harsh-pa-thak</a></td><td>10d 23h</td><td>no response</td><td></td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/1574">#1574</a></td><td>Throttle steady-state cluster monitor logs</td><td><a href="https://github.com/AndyJiang99">AndyJiang99</a></td><td>8d 8h</td><td>no response</td><td></td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/940">#940</a></td><td>Add config for USER query history visibility</td><td><a href="https://github.com/koszti">koszti</a></td><td>311d 22h</td><td>changes requested</td><td>94d 23h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/pull/669">#669</a></td><td>Add launcher and create tar for trino-gateway</td><td><a href="https://github.com/anilsomisetty">anilsomisetty</a></td><td>626d 17h</td><td>commented</td><td>94d 1h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/326">#326</a></td><td>Correct where the OAuth2 client secret is sent</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>7d 12h</td><td>approved</td><td>6d 22h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/327">#327</a></td><td>Keep more idle connections in the TLS and proxy transports</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>7d 5h</td><td>approved</td><td>6d 22h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/320">#320</a></td><td>Reject an empty SSLCertPath file</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>7d 14h</td><td>approved</td><td>6d 22h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/323">#323</a></td><td>Look up NullRow struct fields in a map</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>7d 14h</td><td>approved</td><td>6d 22h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/325">#325</a></td><td>Check VARIANT lengths and row counts without overflowing a 32-bit int</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>7d 12h</td><td>approved</td><td>6d 22h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/321">#321</a></td><td>Apply query_timeout to spooled segment downloads</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>7d 14h</td><td>changes requested</td><td>6d 22h</td></tr>
<tr><td>trino-go-client</td><td><a href="https://github.com/trinodb/trino-go-client/pull/319">#319</a></td><td>Cancel a running query on Close without waiting for its next rows</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td>7d 14h</td><td>changes requested</td><td>6d 22h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/994">#994</a></td><td>Export the Trino header names</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>95d 6h</td><td>no response</td><td></td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/1003">#1003</a></td><td>Add AbortSignal support to query</td><td><a href="https://github.com/arcman7">arcman7</a></td><td>85d 9h</td><td>no response</td><td></td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/944">#944</a></td><td>add abortSignal support to query()</td><td><a href="https://github.com/SamBove">SamBove</a></td><td>403d 9h</td><td>commented</td><td>120d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/956">#956</a></td><td>Remove axios in favor of native fetch + undici</td><td><a href="https://github.com/GeoBradDev">GeoBradDev</a></td><td>226d 5h</td><td>commented</td><td>84d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/pull/855">#855</a></td><td>feat: add jwt auth (#524)</td><td><a href="https://github.com/emmc15">emmc15</a></td><td>533d 2h</td><td>commented</td><td>37d 19h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/400">#400</a></td><td>add an option to deferred fetch result in Cursor.execute()</td><td><a href="https://github.com/dungdm93">dungdm93</a></td><td>1242d 20h</td><td>approved</td><td>1191d 21h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/656">#656</a></td><td>Add PARAMETRIC_INTERVAL client capability</td><td><a href="https://github.com/azawlocki-sbdt">azawlocki-sbdt</a></td><td>36d 17h</td><td>approved</td><td>2d 20h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/322">#322</a></td><td>Add type hints for sqlalchemy</td><td><a href="https://github.com/damian3031">damian3031</a></td><td>1449d 20h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/631">#631</a></td><td>Add literal_processor to TIMESTAMP, TIME and DATE SQLAlchemy types</td><td><a href="https://github.com/hashhar">hashhar</a></td><td>136d 15h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/646">#646</a></td><td>Use GitHub App token in Python versions update workflow</td><td><a href="https://github.com/hashhar">hashhar</a></td><td>91d 13h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/669">#669</a></td><td>Fix isolation levels in SQLAlchemy and the DBAPI</td><td><a href="https://github.com/hashhar">hashhar</a></td><td>15d 14h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/670">#670</a></td><td>Raise TrinoAuthError on invalid OAuth2 token responses</td><td><a href="https://github.com/brijeshd16">brijeshd16</a></td><td>11d 14h</td><td>no response</td><td></td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/pull/672">#672</a></td><td>Expose HTTP status code on HttpError</td><td><a href="https://github.com/ShafigullinIK">ShafigullinIK</a></td><td>11d 14h</td><td>no response</td><td></td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/pull/100">#100</a></td><td>Remove the duplicate Ctrl+Enter command</td><td><a href="https://github.com/BobDu">BobDu</a></td><td>45d 0h</td><td>no response</td><td></td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/pull/93">#93</a></td><td>Verify formatted SQL with the lexer</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>79d 1h</td><td>commented</td><td>28d 18h</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/repositories/02-open-pull-requests.sql)

## Issues without an answer

Issues of people opened in the last 12 months that are still open and that no other person commented on, at most 8 per repository, oldest first. Older ones are counted in "Activity per repository".
An answer, even a question or a label, tells the reporter that someone read it. Close the ones that are fixed or can't be reproduced.

<table>
<thead>
<tr><th>Repository</th><th>Issue</th><th>Title</th><th>Author</th><th>Open for</th></tr>
</thead>
<tbody>
<tr><td>charts</td><td><a href="https://github.com/trinodb/charts/issues/473">#473</a></td><td>`maxHeapSize: null` is ignored with Helm `4.2+` when Trino is a subchart</td><td><a href="https://github.com/didinator">didinator</a></td><td>64d 9h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/issues/32">#32</a></td><td>bug: failed json response parsing (Hive metastore connector)</td><td><a href="https://github.com/razgaou">razgaou</a></td><td>338d 19h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/issues/35">#35</a></td><td>IsTimeout check is not platform independent</td><td><a href="https://github.com/petr-pokorny-absa">petr-pokorny-absa</a></td><td>268d 22h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/trinodb/trino-csharp-client/issues/36">#36</a></td><td>Nuget package</td><td><a href="https://github.com/jzabroski">jzabroski</a></td><td>260d 12h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/822">#822</a></td><td>Avoid FixedHostPortGenericContainer in TestOIDC</td><td><a href="https://github.com/ebyhr">ebyhr</a></td><td>363d 20h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/878">#878</a></td><td>Routing rules execute all matching rules' actions instead of stopping at firs...</td><td><a href="https://github.com/Setsushin">Setsushin</a></td><td>337d 20h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1171">#1171</a></td><td>Extending Trino Gateway to route to Kyuubi (and beyond Trino)</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td>176d 2h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1217">#1217</a></td><td>Allow a backend cluster to belong to multiple routing groups (1:1 -&gt; 1:N)</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td>150d 23h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1235">#1235</a></td><td>Routing group follow-up requests fail in multi-pod trino-gateway's</td><td><a href="https://github.com/hpopuri2">hpopuri2</a></td><td>141d 21h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1346">#1346</a></td><td>Replace backend wording for Trino clusters in the docs</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>74d 4h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1362">#1362</a></td><td>Add web UI tests against a running Trino Gateway</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>68d 9h</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/trinodb/trino-gateway/issues/1383">#1383</a></td><td>Migrate from OkHttp to the Airlift HttpClient</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>65d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/979">#979</a></td><td>Track the downstream move to @trinodb/trino-js-client</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>120d 6h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/992">#992</a></td><td>Session statements are dropped when their iterator is never drained</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>95d 10h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/993">#993</a></td><td>Columns omits typeSignature, and next() yields any</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>95d 10h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/1012">#1012</a></td><td>Datetime values are rounded to milliseconds because the client doesn't declar...</td><td><a href="https://github.com/turbolytics">turbolytics</a></td><td>10d 4h</td></tr>
<tr><td>trino-js-client</td><td><a href="https://github.com/trinodb/trino-js-client/issues/1015">#1015</a></td><td>A running query can't be cancelled until it returns rows: the query ID isn't ...</td><td><a href="https://github.com/turbolytics">turbolytics</a></td><td>7d 10h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/602">#602</a></td><td>SQLAlchemy bulk insert is executed per row</td><td><a href="https://github.com/varvarvarvar">varvarvarvar</a></td><td>246d 20h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/644">#644</a></td><td>Final spooled segment is not acknowledged when reading stops at the last row</td><td><a href="https://github.com/aminghadersohi">aminghadersohi</a></td><td>97d 16h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/671">#671</a></td><td>Expose the HTTP status code on HttpError</td><td><a href="https://github.com/ShafigullinIK">ShafigullinIK</a></td><td>11d 14h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/675">#675</a></td><td>SQLAlchemy: reflecting a table fails when a `row` column has unnamed fields</td><td><a href="https://github.com/Tharun2075">Tharun2075</a></td><td>4d 0h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/676">#676</a></td><td>SQLAlchemy: `JSON` `as_string()`, `as_integer()` etc. fail to compile with `T...</td><td><a href="https://github.com/Tharun2075">Tharun2075</a></td><td>4d 0h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/677">#677</a></td><td>`with connect(...)` commits the transaction when the block raises an exception</td><td><a href="https://github.com/Tharun2075">Tharun2075</a></td><td>4d 0h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/trinodb/trino-python-client/issues/678">#678</a></td><td>TIME and TIMESTAMP values round sub-microsecond ties to even</td><td><a href="https://github.com/hashhar">hashhar</a></td><td>2d 21h</td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/issues/91">#91</a></td><td>Format SQL ignores the selection</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>79d 2h</td></tr>
<tr><td>trino-query-ui</td><td><a href="https://github.com/trinodb/trino-query-ui/issues/92">#92</a></td><td>Verify that formatting preserves the query tokens</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>79d 2h</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/repositories/03-unanswered-issues.sql)

## First-time contributors

People whose first pull request to a repository was opened in the last 12 months, newest first, what happened to it, and how long it waited for a first response.
A quick first response keeps new people coming back. Thank them, and point them to issues they could help with next.

<table>
<thead>
<tr><th>Repository</th><th>Author</th><th>First PR</th><th>Opened</th><th>State</th><th>First response</th></tr>
</thead>
<tbody>
<tr><td>trino-python-client</td><td><a href="https://github.com/AJ-ing">AJ-ing</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/680">#680</a></td><td>2026-12-31</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/SAMARTHJAISWAL">SAMARTHJAISWAL</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/679">#679</a></td><td>2026-12-31</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/auricp">auricp</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1590">#1590</a></td><td>2026-12-30</td><td>draft</td><td>none yet</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/eason1128">eason1128</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/674">#674</a></td><td>2026-12-24</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/danielbelchior">danielbelchior</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1569">#1569</a></td><td>2026-12-22</td><td>open</td><td>5d 10h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/ShafigullinIK">ShafigullinIK</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/672">#672</a></td><td>2026-12-21</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/brijeshd16">brijeshd16</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/670">#670</a></td><td>2026-12-21</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/ma7bor">ma7bor</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1551">#1551</a></td><td>2026-12-17</td><td>open</td><td>none yet</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/DP23112000">DP23112000</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1549">#1549</a></td><td>2026-12-16</td><td>open</td><td>5h 30m</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/skavade00">skavade00</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1546">#1546</a></td><td>2026-12-16</td><td>merged</td><td>2h 04m</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/Harsh-pa-thak">Harsh-pa-thak</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1545">#1545</a></td><td>2026-12-15</td><td>open</td><td>8h 11m</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/junho0831">junho0831</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1542">#1542</a></td><td>2026-12-15</td><td>open</td><td>35m 34s</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/joshijigar">joshijigar</a></td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/40">#40</a></td><td>2026-12-14</td><td>open</td><td>7d 12h</td></tr>
<tr><td>trino-csharp-client</td><td><a href="https://github.com/sf-jigar">sf-jigar</a></td><td><a href="https://github.com/trinodb/trino-csharp-client/pull/39">#39</a></td><td>2026-12-14</td><td>closed</td><td>none</td></tr>
<tr><td>trino-gateway</td><td><a href="https://github.com/Imcharan17">Imcharan17</a></td><td><a href="https://github.com/trinodb/trino-gateway/pull/1525">#1525</a></td><td>2026-12-10</td><td>open</td><td>5h 55m</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/sachinsharma3191">sachinsharma3191</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/660">#660</a></td><td>2026-12-06</td><td>merged</td><td>5d 3h</td></tr>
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
<tr><td>trino-python-client</td><td><a href="https://github.com/RaphaelFakhri">RaphaelFakhri</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/650">#650</a></td><td>2026-10-25</td><td>merged</td><td>46d 22h</td></tr>
<tr><td>trino-python-client</td><td><a href="https://github.com/Shahzeb-DataEngineer">Shahzeb-DataEngineer</a></td><td><a href="https://github.com/trinodb/trino-python-client/pull/648">#648</a></td><td>2026-10-23</td><td>open</td><td>55d 8h</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/repositories/04-first-time-contributors.sql)

## Who reviews

People who reviewed or commented on pull requests of other people in the last 12 months, per repository, and the share of reviewed pull requests the top reviewer saw.
When one person reviews almost everything, the repository stops when they're away. Reviews from users of a client count too: ask them to review.

<table>
<thead>
<tr><th>Repository</th><th style="text-align: right">Reviewed PRs</th><th style="text-align: right">Reviewers</th><th>Seen by the top reviewer</th><th>Top reviewers (PRs)</th></tr>
</thead>
<tbody>
<tr><td>trino-gateway</td><td style="text-align: right">219</td><td style="text-align: right">34</td><td>50%</td><td>Chaho12 (109), mosabua (100), ebyhr (82), vishalya (28)</td></tr>
<tr><td>trino-go-client</td><td style="text-align: right">69</td><td style="text-align: right">3</td><td>91%</td><td>nineinchnick (63), Flgado (10), slachiewicz (9)</td></tr>
<tr><td>trino-python-client</td><td style="text-align: right">60</td><td style="text-align: right">12</td><td>48%</td><td>hashhar (29), azawlocki-sbdt (24), wendigo (16), findepi (6)</td></tr>
<tr><td>charts</td><td style="text-align: right">54</td><td style="text-align: right">6</td><td>87%</td><td>nineinchnick (47), mosabua (5), wendigo (2), electrum (1)</td></tr>
<tr><td>trino-query-ui</td><td style="text-align: right">26</td><td style="text-align: right">4</td><td>62%</td><td>mosabua (16), koszti (12), wendigo (3), RotRotAl (1)</td></tr>
<tr><td>grafana-trino</td><td style="text-align: right">18</td><td style="text-align: right">12</td><td>94%</td><td>nineinchnick (17), Flgado (2), vfauth (2), ForTheYin (1)</td></tr>
<tr><td>trino-js-client</td><td style="text-align: right">14</td><td style="text-align: right">6</td><td>36%</td><td>mosabua (5), wendigo (5), koszti (4), martint (1)</td></tr>
<tr><td>trino-csharp-client</td><td style="text-align: right">4</td><td style="text-align: right">4</td><td>50%</td><td>wendigo (2), PaulHatch (1), QimbE (1), simon-ponitzki (1)</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/4fe70b1d42f577750359c1568b601d88d24c7a62/sql/repositories/05-reviewers.sql)

Generated on Sat Jan 02 06:13:55 UTC 2027
