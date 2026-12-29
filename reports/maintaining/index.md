---
title: Maintaining Trino
---

## Open pull requests by who has to act next

Work from the top: the first three rows wait on maintainers and reviewers. Approved: the last verdict is an approval, and only approvers spoke after it. No response yet: nobody who reviews in this project commented or reviewed. Waiting on reviewers or on the author: who spoke or pushed last. CLA not signed: it can't be merged until the author signs.
The age columns count from when the pull request got into its state. Newcomers have no merged pull request yet. The stale bot closes pull requests 21 days after marking them stale, unless someone acts, and never closes those labeled stale-ignore. Bots' pull requests are not counted.

<table>
<thead>
<tr><th>State</th><th>Next step by</th><th style="text-align: right">Pull requests</th><th style="text-align: right">From newcomers</th><th style="text-align: right">Under 1 week</th><th style="text-align: right">1 to 4 weeks</th><th style="text-align: right">1 to 3 months</th><th style="text-align: right">3 to 12 months</th><th style="text-align: right">Over 1 year</th><th>Median wait</th><th style="text-align: right">Marked stale</th><th style="text-align: right">Labeled stale-ignore</th></tr>
</thead>
<tbody>
<tr><td>Approved, not merged</td><td>Maintainers</td><td style="text-align: right">74</td><td style="text-align: right">12</td><td style="text-align: right">45</td><td style="text-align: right">10</td><td style="text-align: right">9</td><td style="text-align: right">5</td><td style="text-align: right">5</td><td>1d 19h</td><td style="text-align: right">8</td><td style="text-align: right">9</td></tr>
<tr><td>No response yet</td><td>Reviewers</td><td style="text-align: right">202</td><td style="text-align: right">41</td><td style="text-align: right">118</td><td style="text-align: right">32</td><td style="text-align: right">36</td><td style="text-align: right">16</td><td style="text-align: right">0</td><td>18h 24m</td><td style="text-align: right">24</td><td style="text-align: right">4</td></tr>
<tr><td>Author replied, waiting on reviewers</td><td>Reviewers</td><td style="text-align: right">95</td><td style="text-align: right">29</td><td style="text-align: right">31</td><td style="text-align: right">15</td><td style="text-align: right">25</td><td style="text-align: right">17</td><td style="text-align: right">7</td><td>29d 3h</td><td style="text-align: right">18</td><td style="text-align: right">16</td></tr>
<tr><td>Reviewer replied, waiting on the author</td><td>Author</td><td style="text-align: right">87</td><td style="text-align: right">15</td><td style="text-align: right">32</td><td style="text-align: right">16</td><td style="text-align: right">14</td><td style="text-align: right">10</td><td style="text-align: right">15</td><td>15d 20h</td><td style="text-align: right">16</td><td style="text-align: right">29</td></tr>
<tr><td>CLA not signed</td><td>Author</td><td style="text-align: right">47</td><td style="text-align: right">46</td><td style="text-align: right">14</td><td style="text-align: right">20</td><td style="text-align: right">12</td><td style="text-align: right">0</td><td style="text-align: right">1</td><td>12d 16h</td><td style="text-align: right">6</td><td style="text-align: right">1</td></tr>
<tr><td>Draft</td><td>Author</td><td style="text-align: right">93</td><td style="text-align: right">4</td><td style="text-align: right">68</td><td style="text-align: right">10</td><td style="text-align: right">9</td><td style="text-align: right">5</td><td style="text-align: right">1</td><td>18h 15m</td><td style="text-align: right">12</td><td style="text-align: right">11</td></tr>
<tr><td>All open pull requests</td><td></td><td style="text-align: right">598</td><td style="text-align: right">147</td><td style="text-align: right">308</td><td style="text-align: right">103</td><td style="text-align: right">105</td><td style="text-align: right">53</td><td style="text-align: right">29</td><td>6d 4h</td><td style="text-align: right">84</td><td style="text-align: right">70</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/01-triage.sql)

## First pull requests without any response

Pull requests of people with no merged pull request yet, with a signed CLA, that no one who reviews in this project has commented on or reviewed. Newcomers whose first pull request gets no response open another one less often than those who get one, so reply here first, even if only to say who will review it.
Marked stale: the stale bot closes it 21 days after marking it, unless someone acts.

<table>
<thead>
<tr><th>Pull request</th><th>Title</th><th>Author</th><th style="text-align: right">Days waiting</th><th>Size</th><th>Areas</th><th>Requested reviewers</th><th>Stale bot</th></tr>
</thead>
<tbody>
<tr><td><a href="https://github.com/trinodb/trino/pull/30024">#30024</a></td><td>Store authenticated OAuth2 access token in session extra credentials</td><td><a href="https://github.com/louis-pie">louis-pie</a></td><td style="text-align: right">188</td><td>M</td><td>docs</td><td>electrum, dain</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30688">#30688</a></td><td>Resolve secrets in S3 security mapping JSON</td><td><a href="https://github.com/schjan79">schjan79</a></td><td style="text-align: right">138</td><td>M</td><td>docs</td><td>electrum, wendigo</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30707">#30707</a></td><td>Add ExtraCredentialsProvider SPI for server-side per-user credentials</td><td><a href="https://github.com/PascalThesing">PascalThesing</a></td><td style="text-align: right">137</td><td>XL</td><td>docs</td><td>dain</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30864">#30864</a></td><td>Propagate Hudi split loader failures from isFinished</td><td><a href="https://github.com/slachiewicz">slachiewicz</a></td><td style="text-align: right">127</td><td>M</td><td>hudi</td><td>wendigo</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30898">#30898</a></td><td>Add theta_sketch_jaccard_similarity to DataSketches plugin</td><td><a href="https://github.com/abhijit360">abhijit360</a></td><td style="text-align: right">125</td><td>M</td><td>docs</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30899">#30899</a></td><td>Add theta_sketch_intersection to DataSketches plugin</td><td><a href="https://github.com/abhijit360">abhijit360</a></td><td style="text-align: right">125</td><td>L</td><td>docs</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30900">#30900</a></td><td>Add theta_sketch_cardinality bounds to DataSketches plugin</td><td><a href="https://github.com/abhijit360">abhijit360</a></td><td style="text-align: right">125</td><td>M</td><td>docs</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30901">#30901</a></td><td>Add theta_sketch_a_not_b to DataSketches plugin</td><td><a href="https://github.com/abhijit360">abhijit360</a></td><td style="text-align: right">125</td><td>M</td><td>docs</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31051">#31051</a></td><td>Add timeout and retries to Hive directory listing</td><td><a href="https://github.com/evgenii-tregubov">evgenii-tregubov</a></td><td style="text-align: right">110</td><td>XL</td><td>docs, hive</td><td>raunaqmorarka</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31052">#31052</a></td><td>Add paged search to LDAP client</td><td><a href="https://github.com/evgenii-tregubov">evgenii-tregubov</a></td><td style="text-align: right">110</td><td>L</td><td>docs</td><td>Praveen2112</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31463">#31463</a></td><td>Add JWT groups-field to map a token claim to user groups</td><td><a href="https://github.com/vinzee">vinzee</a></td><td style="text-align: right">83</td><td>M</td><td>docs</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31583">#31583</a></td><td>Register access control in Lakehouse connector</td><td><a href="https://github.com/vinogradov-m">vinogradov-m</a></td><td style="text-align: right">76</td><td>M</td><td>lakehouse</td><td>raunaqmorarka, Praveen2112</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31614">#31614</a></td><td>Add extra-credentials groups support to Ranger plugin</td><td><a href="https://github.com/doplear">doplear</a></td><td style="text-align: right">74</td><td>M</td><td>docs</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31687">#31687</a></td><td>Remove unused argument from ANTLR grammar's predicate rule</td><td><a href="https://github.com/BobDu">BobDu</a></td><td style="text-align: right">69</td><td>S</td><td></td><td>martint, kasiafi</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31824">#31824</a></td><td>Add schema registry auth and TLS configuration</td><td><a href="https://github.com/krickert">krickert</a></td><td style="text-align: right">62</td><td>XL</td><td>docs, kafka</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31825">#31825</a></td><td>Support Confluent protobuf without licensed JARs</td><td><a href="https://github.com/krickert">krickert</a></td><td style="text-align: right">62</td><td>XL</td><td>docs, kafka</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31980">#31980</a></td><td>Invalidate GlueCache on Iceberg Glue catalog operations</td><td><a href="https://github.com/tomtomesteves">tomtomesteves</a></td><td style="text-align: right">55</td><td>M</td><td>iceberg, lakehouse</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31981">#31981</a></td><td>Support disabling caching missing objects in Glue v2 metastore</td><td><a href="https://github.com/tomtomesteves">tomtomesteves</a></td><td style="text-align: right">55</td><td>M</td><td>hive</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31994">#31994</a></td><td>Add support for WHEN NOT MATCHED BY SOURCE in MERGE</td><td><a href="https://github.com/raphaelauv">raphaelauv</a></td><td style="text-align: right">54</td><td>M</td><td>docs</td><td>martint</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32072">#32072</a></td><td>Add support for reading ClickHouse Map columns</td><td><a href="https://github.com/andraopensourcelungu">andraopensourcelungu</a></td><td style="text-align: right">48</td><td>M</td><td>docs, clickhouse</td><td>martint, ssheikin</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32110">#32110</a></td><td>Add Iceberg REST remote signing for S3</td><td><a href="https://github.com/baptistegh">baptistegh</a></td><td style="text-align: right">46</td><td>XL</td><td>docs, iceberg</td><td>electrum, findepi, chenjian2664, grantatspothero, findinpath</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32191">#32191</a></td><td>Add Iceberg GPU connector</td><td><a href="https://github.com/mikepapadim">mikepapadim</a></td><td style="text-align: right">41</td><td>XL</td><td>docs</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32195">#32195</a></td><td>Merge similar UNION ALL aggregations</td><td><a href="https://github.com/ajayvembu">ajayvembu</a></td><td style="text-align: right">41</td><td>L</td><td></td><td>martint</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32291">#32291</a></td><td>Finish drained tasks before acknowledging result destruction</td><td><a href="https://github.com/bohdan-pd">bohdan-pd</a></td><td style="text-align: right">37</td><td>S</td><td></td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32294">#32294</a></td><td>Add multi_match_any function</td><td><a href="https://github.com/bohdan-pd">bohdan-pd</a></td><td style="text-align: right">37</td><td>L</td><td>docs</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32296">#32296</a></td><td>Add hard memory limit for resource groups</td><td><a href="https://github.com/bohdan-pd">bohdan-pd</a></td><td style="text-align: right">37</td><td>M</td><td>docs</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32369">#32369</a></td><td>Keep Let-local dereferences out of pushdown</td><td><a href="https://github.com/wozhenbang2004">wozhenbang2004</a></td><td style="text-align: right">34</td><td>S</td><td></td><td>martint</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32404">#32404</a></td><td>Fix ORC pruning of bounded varchar columns</td><td><a href="https://github.com/Indian-boult">Indian-boult</a></td><td style="text-align: right">32</td><td>S</td><td></td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32426">#32426</a></td><td>Add path prefix support to Elasticsearch connector</td><td><a href="https://github.com/DipPansuriya">DipPansuriya</a></td><td style="text-align: right">32</td><td>M</td><td>docs, elasticsearch</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32483">#32483</a></td><td>Add MongoDB table cache TTL configuration</td><td><a href="https://github.com/ChiruGuru99">ChiruGuru99</a></td><td style="text-align: right">28</td><td>S</td><td>docs, mongodb</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32563">#32563</a></td><td>Add Array type support to ClickHouse connector</td><td><a href="https://github.com/wonju-dev">wonju-dev</a></td><td style="text-align: right">25</td><td>L</td><td>docs, clickhouse</td><td>krvikash</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32650">#32650</a></td><td>Wait for active tasks when shutting down drained worker</td><td><a href="https://github.com/Miraines">Miraines</a></td><td style="text-align: right">19</td><td>S</td><td></td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32669">#32669</a></td><td>Support Kafka inserts without key definition</td><td><a href="https://github.com/krickert">krickert</a></td><td style="text-align: right">18</td><td>M</td><td>docs, kafka</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32670">#32670</a></td><td>Map protobuf Struct types to JSON in Kafka</td><td><a href="https://github.com/krickert">krickert</a></td><td style="text-align: right">18</td><td>M</td><td>docs, kafka</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32692">#32692</a></td><td>Test Parquet statistics without a null count</td><td><a href="https://github.com/rdtr">rdtr</a></td><td style="text-align: right">17</td><td>S</td><td></td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32695">#32695</a></td><td>Fix CTAS failure on ViewFS by creating staging as sibling</td><td><a href="https://github.com/kafka171">kafka171</a></td><td style="text-align: right">16</td><td>S</td><td></td><td>Praveen2112</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32715">#32715</a></td><td>Wire encryption manager into REST catalog</td><td><a href="https://github.com/sergeymaslov">sergeymaslov</a></td><td style="text-align: right">14</td><td>M</td><td>iceberg</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32716">#32716</a></td><td>Fix NEAREST subquery planning with left-side operands</td><td><a href="https://github.com/harryZhuangTW">harryZhuangTW</a></td><td style="text-align: right">14</td><td>M</td><td></td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32735">#32735</a></td><td>Read Parquet maps without a value field</td><td><a href="https://github.com/akarazhev">akarazhev</a></td><td style="text-align: right">14</td><td>S</td><td></td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32736">#32736</a></td><td>Ignore unrecognized Parquet logical types</td><td><a href="https://github.com/akarazhev">akarazhev</a></td><td style="text-align: right">14</td><td>S</td><td></td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32970">#32970</a></td><td>Avoid scheduler spin during worker drain</td><td><a href="https://github.com/gjesse">gjesse</a></td><td style="text-align: right">5</td><td>M</td><td></td><td></td><td></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/02-newcomers-without-response.sql)

## Approved, not merged

Pull requests whose last verdict is an approval, where only the approvers spoke after it. Those approved by a maintainer come first, then the oldest approval. If a maintainer approved, merge it or say what is missing; if not, a maintainer has to review it.
Check that the author answered all comments and that CI passed. Bots' pull requests are not included.

<table>
<thead>
<tr><th>Pull request</th><th>Title</th><th>Author</th><th style="text-align: right">Days since approval</th><th>Approved by maintainers</th><th>Approved by others</th><th>Acted last</th><th>Size</th><th>Areas</th><th>Stale bot</th></tr>
</thead>
<tbody>
<tr><td><a href="https://github.com/trinodb/trino/pull/22519">#22519</a></td><td>Enable JDBC statistics cache by default</td><td><a href="https://github.com/raunaqmorarka">raunaqmorarka</a></td><td style="text-align: right">914</td><td>findepi, hashhar</td><td></td><td>author</td><td>M</td><td>docs, postgresql, sqlserver</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/18457">#18457</a></td><td>Use Aircompressor in Avro library code</td><td><a href="https://github.com/jklamer">jklamer</a></td><td style="text-align: right">816</td><td>wendigo</td><td></td><td>author</td><td>L</td><td>hudi, iceberg, hive</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/19365">#19365</a></td><td>Load default Java truststore for --use-system-truststore</td><td><a href="https://github.com/oneonestar">oneonestar</a></td><td style="text-align: right">740</td><td>electrum</td><td></td><td>author</td><td>S</td><td></td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/25968">#25968</a></td><td>Remove Teradata functions plugin from binaries</td><td><a href="https://github.com/mosabua">mosabua</a></td><td style="text-align: right">521</td><td>electrum</td><td></td><td>author</td><td>S</td><td>docs</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/27666">#27666</a></td><td>Minor improvement for Iceberg S3 Tables</td><td><a href="https://github.com/ebyhr">ebyhr</a></td><td style="text-align: right">372</td><td>findepi, chenjian2664</td><td></td><td>reviewer</td><td>M</td><td>iceberg</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/29207">#29207</a></td><td>Add support for customer-supplied encryption keys (CSEK) to the GCS fi</td><td><a href="https://github.com/kaveti">kaveti</a></td><td style="text-align: right">173</td><td>wendigo</td><td>findinpath</td><td>author</td><td>L</td><td>docs, iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30838">#30838</a></td><td>Cancel Redshift UNLOAD statement when split source is closed</td><td><a href="https://github.com/jayceslesar">jayceslesar</a></td><td style="text-align: right">117</td><td>findepi, ebyhr</td><td></td><td>author</td><td>M</td><td>redshift</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31693">#31693</a></td><td>Close HTTP responses when local redirects are rejected</td><td><a href="https://github.com/fallintoplace">fallintoplace</a></td><td style="text-align: right">69</td><td>wendigo</td><td></td><td>author</td><td>S</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31509">#31509</a></td><td>Treat now() as a current time function in materialized views</td><td><a href="https://github.com/okayhooni">okayhooni</a></td><td style="text-align: right">56</td><td>hashhar</td><td>findinpath</td><td>author</td><td>M</td><td>iceberg</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31750">#31750</a></td><td>Recover from abandoned lock file in SYSTEM token cache</td><td><a href="https://github.com/developer-Bushido">developer-Bushido</a></td><td style="text-align: right">42</td><td>kokosing</td><td>ssheikin</td><td>reviewer</td><td>M</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30324">#30324</a></td><td>Convert char values through the engine's cast in JSON path predicates</td><td><a href="https://github.com/martint">martint</a></td><td style="text-align: right">39</td><td>wendigo</td><td></td><td>reviewer</td><td>M</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32368">#32368</a></td><td>Avoid mutating the input to ST_SetSRID</td><td><a href="https://github.com/wozhenbang2004">wozhenbang2004</a></td><td style="text-align: right">33</td><td>wendigo</td><td></td><td>author</td><td>S</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30930">#30930</a></td><td>Fix connector scalar functions with columns and session properties</td><td><a href="https://github.com/1fanwang">1fanwang</a></td><td style="text-align: right">33</td><td>wendigo</td><td></td><td>author</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32523">#32523</a></td><td>Avoid unbounded parser lookahead for parentheses</td><td><a href="https://github.com/owenmonn">owenmonn</a></td><td style="text-align: right">26</td><td>findepi</td><td></td><td>author</td><td>S</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32435">#32435</a></td><td>Support ViewFS mount links to object storage with native file systems</td><td><a href="https://github.com/marcinsbd">marcinsbd</a></td><td style="text-align: right">24</td><td>Praveen2112</td><td></td><td>author</td><td>XL</td><td>docs, iceberg, hive</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32145">#32145</a></td><td>Add table and column statistics support to Oracle connector</td><td><a href="https://github.com/mrtozkl">mrtozkl</a></td><td style="text-align: right">19</td><td>raunaqmorarka</td><td></td><td>reviewer</td><td>XL</td><td>docs, oracle</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32644">#32644</a></td><td>Support nullable-return and TRY_CAST preimages</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">10</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td>docs, iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32784">#32784</a></td><td>Add sequential rule groups to IterativeOptimizer</td><td><a href="https://github.com/martint">martint</a></td><td style="text-align: right">10</td><td>findepi</td><td></td><td>author</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32778">#32778</a></td><td>Fix IN subquery matching NaN</td><td><a href="https://github.com/atishay-kasliwal">atishay-kasliwal</a></td><td style="text-align: right">9</td><td>raunaqmorarka</td><td></td><td>author</td><td>S</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32079">#32079</a></td><td>Add partial scalar function evaluation and migrate regexp functions</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">9</td><td>dain</td><td></td><td>author</td><td>XL</td><td>docs, postgresql</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32803">#32803</a></td><td>Describe parameters of a WITH SESSION clause</td><td><a href="https://github.com/martint">martint</a></td><td style="text-align: right">7</td><td>wendigo, findepi, chenjian2664</td><td></td><td>reviewer</td><td>M</td><td>jdbc</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31895">#31895</a></td><td>Estimate data size of nested Iceberg columns</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td style="text-align: right">7</td><td>raunaqmorarka</td><td></td><td>author</td><td>L</td><td>iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32366">#32366</a></td><td>Derive pushable domains from the date of a `timestamp with time zone`</td><td><a href="https://github.com/guyco33">guyco33</a></td><td style="text-align: right">6</td><td>raunaqmorarka</td><td></td><td>author</td><td>M</td><td>docs, iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32711">#32711</a></td><td>Reuse Parquet footer tail bytes for page indexes</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">4</td><td>dain</td><td></td><td>reviewer</td><td>L</td><td>docs, iceberg, delta-lake</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31788">#31788</a></td><td>Retry S3 batch deletes after per-key internal errors</td><td><a href="https://github.com/bvolpato">bvolpato</a></td><td style="text-align: right">4</td><td>raunaqmorarka</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32374">#32374</a></td><td>Add option to read Delta log tail in parallel</td><td><a href="https://github.com/srstrickland">srstrickland</a></td><td style="text-align: right">4</td><td>raunaqmorarka</td><td></td><td>reviewer</td><td>XL</td><td>docs, delta-lake</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32788">#32788</a></td><td>Ignore Parquet statistics with unknown column order</td><td><a href="https://github.com/atishay-kasliwal">atishay-kasliwal</a></td><td style="text-align: right">4</td><td>raunaqmorarka</td><td></td><td>author</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32451">#32451</a></td><td>Stream input of table functions with row semantics</td><td><a href="https://github.com/tbaeg">tbaeg</a></td><td style="text-align: right">2</td><td>raunaqmorarka</td><td></td><td>author</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33013">#33013</a></td><td>Fuse flat aggregation updates while in cache</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">1</td><td>wendigo</td><td></td><td>author</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33027">#33027</a></td><td>Report page memory coverage from readers</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">1</td><td>wendigo</td><td></td><td>reviewer</td><td>XL</td><td>iceberg, delta-lake, hive</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33006">#33006</a></td><td>Update flat aggregation state in strips</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">1</td><td>wendigo</td><td></td><td>author</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33036">#33036</a></td><td>Add V2 sort and top-N</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">1</td><td>wendigo</td><td></td><td>reviewer</td><td>XL</td><td>hive</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33053">#33053</a></td><td>Add V2 table writers</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">1</td><td>wendigo</td><td></td><td>reviewer</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33140">#33140</a></td><td>Fix Hive ACID tables under hidden-looking paths</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">0</td><td>wendigo</td><td></td><td>author</td><td>S</td><td>hive</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32654">#32654</a></td><td>Fix untracked memory in window aggregations like count(DISTINCT) OVER</td><td><a href="https://github.com/jiwen624">jiwen624</a></td><td style="text-align: right">0</td><td>raunaqmorarka, dain</td><td></td><td>author</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33165">#33165</a></td><td>Speed up TestBitUnpackers and AbstractColumnReaderRowRangesTest</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>author</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33172">#33172</a></td><td>Optimize ClusterMemoryManager periodic checks</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>author</td><td>L</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33202">#33202</a></td><td>Avoid redundant getTableHandle in JDBC listing</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td>druid, postgresql, sqlserver</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33168">#33168</a></td><td>Use S3 GetObjectResponse content length for drain decision</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>author</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33193">#33193</a></td><td>Cache SessionRepresentation in HttpRemoteTask</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33196">#33196</a></td><td>Remove redundant MySQL histogram probe query</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td>mysql</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33200">#33200</a></td><td>Optimize Iceberg relation column/comment listing</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td>iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32849">#32849</a></td><td>Prune Parquet by timestamp with time zone statistics</td><td><a href="https://github.com/nanjeshramesh">nanjeshramesh</a></td><td style="text-align: right">0</td><td>raunaqmorarka</td><td></td><td>reviewer</td><td>M</td><td>iceberg, delta-lake</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33258">#33258</a></td><td>Coalesce encrypted Parquet Bloom filter reads</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33161">#33161</a></td><td>Disable Maven incremental compilation by default</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>S</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32836">#32836</a></td><td>Support LIMIT-aware Parquet pruning in Iceberg</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td>iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32570">#32570</a></td><td>Fix remote task cancellation delivery and heartbeat refresh</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td>p3tr0sz</td><td>author</td><td>XL</td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33255">#33255</a></td><td>Return empty metadata locally in JDBC driver</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>L</td><td>jdbc</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33265">#33265</a></td><td>Use binary search for Delta temporal time travel</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td>delta-lake</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32064">#32064</a></td><td>Skip filters decided by page value bounds</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>author</td><td>XL</td><td>iceberg</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33306">#33306</a></td><td>Fix race in TestStaggeredExitSynchronousQueue</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>S</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33311">#33311</a></td><td>Avoid quadratic tree hashing in AggregationAnalyzer</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33220">#33220</a></td><td>Fix decimal/number test bugs and clean up operator duplication</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33297">#33297</a></td><td>Batch output buffer map updates in setOutputBuffers</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33312">#33312</a></td><td>Cache PlanNode output symbols and avoid quadratic validation</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33299">#33299</a></td><td>Cache verified JWT identities in JwtAuthenticator</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33223">#33223</a></td><td>Fix and deduplicate Hive and join query tests</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>L</td><td>hive</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33216">#33216</a></td><td>Fix session validation, page serde, and spiller bugs and clean up test</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33224">#33224</a></td><td>Fix planner stats and test bugs and deduplicate planner code</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33219">#33219</a></td><td>Fix Iceberg metadata and statistics bugs and deduplicate reader code</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td>iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33331">#33331</a></td><td>Decode NUMBER and COLOR map keys in the client</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">0</td><td>wendigo</td><td></td><td>reviewer</td><td>S</td><td>jdbc</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33294">#33294</a></td><td>Avoid linear scans in EqualityInference.getScopedCanonical</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33290">#33290</a></td><td>Avoid O(N^2) rescans in first_value with frame exclusion</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>L</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33320">#33320</a></td><td>Optimize SortedRangeSet.subtract and TupleDomain.intersect</td><td><a href="https://github.com/wendigo">wendigo</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>XL</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31909">#31909</a></td><td>Fix query failure on unsigned Parquet integers</td><td><a href="https://github.com/wombatu-kun">wombatu-kun</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td>hive</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31949">#31949</a></td><td>Fix pruning of decimal over Parquet integer column</td><td><a href="https://github.com/wombatu-kun">wombatu-kun</a></td><td style="text-align: right">0</td><td>dain</td><td></td><td>reviewer</td><td>M</td><td>hive</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/33248">#33248</a></td><td>Add test for comparisons with casts to TIME WITH TIME ZONE</td><td><a href="https://github.com/chenjian2664">chenjian2664</a></td><td style="text-align: right">0</td><td>ebyhr</td><td></td><td>reviewer</td><td>S</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/27922">#27922</a></td><td>Support region, endpoint, and cross-region access from Iceberg REST ca</td><td><a href="https://github.com/kaveti">kaveti</a></td><td style="text-align: right">306</td><td>none</td><td>kekwan</td><td>author</td><td>XL</td><td>5 areas</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/28793">#28793</a></td><td>Support vended SSE encryption keys from Iceberg REST catalog</td><td><a href="https://github.com/kaveti">kaveti</a></td><td style="text-align: right">250</td><td>none</td><td>findinpath</td><td>author</td><td>XL</td><td>docs, iceberg</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30911">#30911</a></td><td>Fix the Web UI authentication status endpoint incorrectly reporting JW</td><td><a href="https://github.com/a-narsudinov">a-narsudinov</a></td><td style="text-align: right">123</td><td>none</td><td>koszti</td><td>author</td><td>S</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30330">#30330</a></td><td>Restore Hive HTTP/HTTPS Thrift metastore support</td><td><a href="https://github.com/niteshy">niteshy</a></td><td style="text-align: right">80</td><td>none</td><td>findinpath</td><td>author</td><td>XL</td><td>docs, hudi, hive</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31313">#31313</a></td><td>Add query queue position to query info and web ui</td><td><a href="https://github.com/gertjanal">gertjanal</a></td><td style="text-align: right">74</td><td>none</td><td>RoeyoOgen, koszti</td><td>author</td><td>M</td><td>ui</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30477">#30477</a></td><td>Use virtual threads for split execution</td><td><a href="https://github.com/dain">dain</a></td><td style="text-align: right">53</td><td>none</td><td>lukasz-stec</td><td>author</td><td>L</td><td>docs</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32632">#32632</a></td><td>Make table_location optional in Iceberg register_table</td><td><a href="https://github.com/ramakrishnavaradarajan">ramakrishnavaradarajan</a></td><td style="text-align: right">18</td><td>none</td><td>JohnFitzpatrick44</td><td>author</td><td>M</td><td>docs, iceberg</td><td></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/03-approved-not-merged.sql)

## Waiting on reviewers: pick from the top

Pull requests where the next step is a review: nobody reviewed them yet, or the author replied or pushed after the last review. Days waiting count from that reply. Newcomers' first pull requests without a response are listed above.
First come authors with fewer than 10 merged pull requests whose pull request the stale bot already marked, because it will close it although the author is not the one who has to act; then their other pull requests; then everyone else's. The longest wait comes first in each group. Pull requests labeled stale-ignore come last.

<table>
<thead>
<tr><th>Pull request</th><th>Title</th><th>Author</th><th>Author has</th><th style="text-align: right">Days waiting</th><th>State</th><th>Size</th><th>Requested reviewers</th><th>Areas</th><th>Stale bot</th></tr>
</thead>
<tbody>
<tr><td><a href="https://github.com/trinodb/trino/pull/30740">#30740</a></td><td>Add timestamp support to DuckDB connector</td><td><a href="https://github.com/daviddallakyan2005">daviddallakyan2005</a></td><td>no merged PRs yet</td><td style="text-align: right">134</td><td>author replied</td><td>M</td><td></td><td>docs, duckdb</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30881">#30881</a></td><td>Resolve Pinot server host from instance config</td><td><a href="https://github.com/xiangfu0">xiangfu0</a></td><td>1-9 merged PRs</td><td style="text-align: right">125</td><td>no response yet</td><td>L</td><td>electrum, wendigo</td><td>docs, pinot</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30973">#30973</a></td><td>Prevent query failure after transaction commit starts</td><td><a href="https://github.com/BackendArchitectX">BackendArchitectX</a></td><td>no merged PRs yet</td><td style="text-align: right">82</td><td>author replied</td><td>XL</td><td>electrum, dain</td><td>hive</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31644">#31644</a></td><td>Fix writing minimum nanosecond timestamp in Parquet</td><td><a href="https://github.com/werellel">werellel</a></td><td>no merged PRs yet</td><td style="text-align: right">70</td><td>author replied</td><td>S</td><td>findepi</td><td>iceberg</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31691">#31691</a></td><td>Fix legacy day-time interval decimal separator parsing</td><td><a href="https://github.com/fallintoplace">fallintoplace</a></td><td>1-9 merged PRs</td><td style="text-align: right">69</td><td>no response yet</td><td>S</td><td></td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31692">#31692</a></td><td>Cap HTTP event listener first retry delay</td><td><a href="https://github.com/fallintoplace">fallintoplace</a></td><td>1-9 merged PRs</td><td style="text-align: right">69</td><td>no response yet</td><td>S</td><td></td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32245">#32245</a></td><td>Add password authentication metrics</td><td><a href="https://github.com/arturmkr">arturmkr</a></td><td>1-9 merged PRs</td><td style="text-align: right">39</td><td>no response yet</td><td>M</td><td></td><td>docs</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32231">#32231</a></td><td>Fix wrong results for FETCH FIRST WITH TIES</td><td><a href="https://github.com/akasakariko">akasakariko</a></td><td>no merged PRs yet</td><td style="text-align: right">39</td><td>author replied</td><td>M</td><td></td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32308">#32308</a></td><td>Allow anonymous access to metrics endpoint</td><td><a href="https://github.com/arturmkr">arturmkr</a></td><td>1-9 merged PRs</td><td style="text-align: right">36</td><td>author replied</td><td>S</td><td>electrum, mosabua</td><td>docs</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32348">#32348</a></td><td>Add inference connector</td><td><a href="https://github.com/shohamyamin">shohamyamin</a></td><td>1-9 merged PRs</td><td style="text-align: right">35</td><td>no response yet</td><td>XL</td><td></td><td>docs</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31677">#31677</a></td><td>Add Google Cloud Lakehouse Hive metastore</td><td><a href="https://github.com/maksymlyashko-cpu">maksymlyashko-cpu</a></td><td>no merged PRs yet</td><td style="text-align: right">34</td><td>author replied</td><td>XL</td><td></td><td>5 areas</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32338">#32338</a></td><td>Fix iceberg time travel partition types</td><td><a href="https://github.com/yut-4">yut-4</a></td><td>no merged PRs yet</td><td style="text-align: right">32</td><td>author replied</td><td>S</td><td>ebyhr, chenjian2664</td><td>iceberg</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32528">#32528</a></td><td>Derive missing Hive statistics from file footers.</td><td><a href="https://github.com/sug-ghosh">sug-ghosh</a></td><td>1-9 merged PRs</td><td style="text-align: right">26</td><td>no response yet</td><td>XL</td><td></td><td>docs, hive</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32584">#32584</a></td><td>Fix Stack Overflow When Skipping Recursive Avro Schemas</td><td><a href="https://github.com/Richard-Durkee">Richard-Durkee</a></td><td>1-9 merged PRs</td><td style="text-align: right">24</td><td>no response yet</td><td>M</td><td></td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/32587">#32587</a></td><td>Log authentication attempts in FileAuthenticator</td><td><a href="https://github.com/lazyfetch">lazyfetch</a></td><td>1-9 merged PRs</td><td style="text-align: right">23</td><td>no response yet</td><td>XS</td><td></td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31588">#31588</a></td><td>Detect flat Azure accounts with blob soft delete</td><td><a href="https://github.com/jmealo">jmealo</a></td><td>no merged PRs yet</td><td style="text-align: right">0</td><td>author replied</td><td>M</td><td></td><td></td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/27768">#27768</a></td><td>New Sqlite connector</td><td><a href="https://github.com/prrvchr">prrvchr</a></td><td>1-9 merged PRs</td><td style="text-align: right">360</td><td>author replied</td><td>XL</td><td>findepi, chenjian2664</td><td>12 areas</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/28958">#28958</a></td><td>Add copy-on-write mode for Iceberg row-level DELETE, UPDATE, and MERGE</td><td><a href="https://github.com/kaveti">kaveti</a></td><td>1-9 merged PRs</td><td style="text-align: right">252</td><td>author replied</td><td>XL</td><td>electrum, dain, xkrogen, hashhar, jackye1995, findinpath</td><td>docs, iceberg, lakehouse</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/29845">#29845</a></td><td>Add support for case sensitive identifiers</td><td><a href="https://github.com/prrvchr">prrvchr</a></td><td>1-9 merged PRs</td><td style="text-align: right">200</td><td>no response yet</td><td>XL</td><td>electrum, martint</td><td>33 areas</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30483">#30483</a></td><td>New Firebird connector</td><td><a href="https://github.com/prrvchr">prrvchr</a></td><td>1-9 merged PRs</td><td style="text-align: right">155</td><td>author replied</td><td>XL</td><td></td><td>11 areas</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/27321">#27321</a></td><td>Improvement of ResultSet metadata</td><td><a href="https://github.com/prrvchr">prrvchr</a></td><td>1-9 merged PRs</td><td style="text-align: right">145</td><td>author replied</td><td>XL</td><td>martint, losipiuk</td><td>4 areas</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30916">#30916</a></td><td>Juda (Java Unified Database Access)</td><td><a href="https://github.com/prrvchr">prrvchr</a></td><td>1-9 merged PRs</td><td style="text-align: right">124</td><td>no response yet</td><td>XL</td><td></td><td>33 areas</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/28962">#28962</a></td><td>Add view redirection support for Iceberg connector</td><td><a href="https://github.com/kaveti">kaveti</a></td><td>1-9 merged PRs</td><td style="text-align: right">104</td><td>author replied</td><td>XL</td><td>electrum, martint, findepi, liianghuang, chenjian2664, soooojinlee</td><td>4 areas</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30682">#30682</a></td><td>Move Hudi connector implementation to org.apache.hudi:hudi-trino</td><td><a href="https://github.com/voonhous">voonhous</a></td><td>no merged PRs yet</td><td style="text-align: right">101</td><td>author replied</td><td>XL</td><td>electrum, chenjian2664, findinpath</td><td>hudi, lakehouse</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31317">#31317</a></td><td>Simple table property implementation for oracle index</td><td><a href="https://github.com/yudhiwidyatama">yudhiwidyatama</a></td><td>no merged PRs yet</td><td style="text-align: right">96</td><td>author replied</td><td>M</td><td></td><td>docs, oracle</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31208">#31208</a></td><td>Add start and end values to query periods</td><td><a href="https://github.com/lovasoa">lovasoa</a></td><td>no merged PRs yet</td><td style="text-align: right">88</td><td>author replied</td><td>M</td><td>martint</td><td>docs</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31721">#31721</a></td><td>[WIP] Add Arrow IPC encoding to spooling protocol</td><td><a href="https://github.com/choseungyoon">choseungyoon</a></td><td>1-9 merged PRs</td><td style="text-align: right">68</td><td>no response yet</td><td>L</td><td></td><td>docs</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31727">#31727</a></td><td>Migrate Hive view creation to SaveMode</td><td><a href="https://github.com/nanjeshramesh">nanjeshramesh</a></td><td>1-9 merged PRs</td><td style="text-align: right">68</td><td>no response yet</td><td>S</td><td></td><td>4 areas</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31830">#31830</a></td><td>Allow multiple input files for CLI execution</td><td><a href="https://github.com/dedyoc">dedyoc</a></td><td>1-9 merged PRs</td><td style="text-align: right">62</td><td>no response yet</td><td>M</td><td>wendigo</td><td>docs</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/31352">#31352</a></td><td>Access definer view tables as the view owner</td><td><a href="https://github.com/ch-v">ch-v</a></td><td>no merged PRs yet</td><td style="text-align: right">56</td><td>author replied</td><td>XL</td><td>martint, findepi, findinpath</td><td>iceberg, delta-lake, hive</td><td></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/04-waiting-on-reviewers.sql)

## Waiting on the author for over 4 weeks

Pull requests where a reviewer spoke last, the CLA is not signed, or the draft has not changed, for over 4 weeks, oldest first. Ping the author, offer to take the pull request over, or close it.
The stale bot closes inactive pull requests by itself, but never those labeled stale-ignore, so most of the oldest ones here are kept open on purpose: decide if they still should be.

<table>
<thead>
<tr><th>Pull request</th><th>Title</th><th>Author</th><th>State</th><th style="text-align: right">Days waiting</th><th>Last reviewer</th><th>Size</th><th>Stale bot</th></tr>
</thead>
<tbody>
<tr><td><a href="https://github.com/trinodb/trino/pull/19161">#19161</a></td><td>Reintroduce HiveTableRedirectionsProvider interface</td><td><a href="https://github.com/architgyl">architgyl</a></td><td>reviewer replied</td><td style="text-align: right">1165</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/20203">#20203</a></td><td>Add timestamp with tz to JSON cast</td><td><a href="https://github.com/CapCaWork">CapCaWork</a></td><td>reviewer replied</td><td style="text-align: right">1082</td><td><a href="https://github.com/findepi">findepi</a></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/15288">#15288</a></td><td>Add a new optimization rule: query fusion</td><td><a href="https://github.com/weiatwork">weiatwork</a></td><td>reviewer replied</td><td style="text-align: right">1082</td><td><a href="https://github.com/SongChujun">SongChujun</a></td><td>XL</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/16558">#16558</a></td><td>add header authentication support for the web-ui</td><td><a href="https://github.com/kenandominic">kenandominic</a></td><td>reviewer replied</td><td style="text-align: right">1042</td><td><a href="https://github.com/Chaho12">Chaho12</a></td><td>S</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/21243">#21243</a></td><td>include null audience only if no additional audiences configured</td><td><a href="https://github.com/PratikDeshpande">PratikDeshpande</a></td><td>CLA not signed</td><td style="text-align: right">1008</td><td></td><td>XS</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/17288">#17288</a></td><td>Fill TupleDomain and expression in Constraint passed to ConnectorSplit</td><td><a href="https://github.com/findepi">findepi</a></td><td>reviewer replied</td><td style="text-align: right">997</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>S</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/21060">#21060</a></td><td>Add writer and scale writer stats</td><td><a href="https://github.com/gaurav8297">gaurav8297</a></td><td>reviewer replied</td><td style="text-align: right">993</td><td><a href="https://github.com/sopel39">sopel39</a></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/21196">#21196</a></td><td>Use only single-parameter argument conventions</td><td><a href="https://github.com/kasiafi">kasiafi</a></td><td>reviewer replied</td><td style="text-align: right">966</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>S</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/21558">#21558</a></td><td>Fix table function execution without partitioning (v2)</td><td><a href="https://github.com/findepi">findepi</a></td><td>reviewer replied</td><td style="text-align: right">942</td><td><a href="https://github.com/tbaeg">tbaeg</a></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/21892">#21892</a></td><td>Allow complex expression rewrites with approximate numeric constant</td><td><a href="https://github.com/Praveen2112">Praveen2112</a></td><td>reviewer replied</td><td style="text-align: right">907</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/23206">#23206</a></td><td>Adaptive broadcast to partitioned</td><td><a href="https://github.com/gaurav8297">gaurav8297</a></td><td>reviewer replied</td><td style="text-align: right">819</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>L</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/12369">#12369</a></td><td>Write statistics to ORC file for TINYINT</td><td><a href="https://github.com/oneonestar">oneonestar</a></td><td>reviewer replied</td><td style="text-align: right">811</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>S</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/24616">#24616</a></td><td>Add like_regex predicate to JSON path</td><td><a href="https://github.com/piotrrzysko">piotrrzysko</a></td><td>reviewer replied</td><td style="text-align: right">699</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>XL</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/21550">#21550</a></td><td>Add declared decomposition to aggregate functions</td><td><a href="https://github.com/dain">dain</a></td><td>reviewer replied</td><td style="text-align: right">678</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>XL</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/25276">#25276</a></td><td>Add map literal syntax</td><td><a href="https://github.com/dain">dain</a></td><td>reviewer replied</td><td style="text-align: right">655</td><td><a href="https://github.com/findepi">findepi</a></td><td>M</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/25009">#25009</a></td><td>Use bloom filters to collect large DFs</td><td><a href="https://github.com/raunaqmorarka">raunaqmorarka</a></td><td>draft</td><td style="text-align: right">643</td><td></td><td>XL</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/25259">#25259</a></td><td>Add support for PostgreSQL `::` style casts</td><td><a href="https://github.com/dain">dain</a></td><td>reviewer replied</td><td style="text-align: right">563</td><td><a href="https://github.com/findepi">findepi</a></td><td>S</td><td>marked stale</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/27026">#27026</a></td><td>Support Iceberg Identifier fields</td><td><a href="https://github.com/7hong">7hong</a></td><td>reviewer replied</td><td style="text-align: right">364</td><td><a href="https://github.com/raunaqmorarka">raunaqmorarka</a></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/28782">#28782</a></td><td>Coerce NUMBER to DOUBLE</td><td><a href="https://github.com/findepi">findepi</a></td><td>draft</td><td style="text-align: right">283</td><td></td><td>S</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/28811">#28811</a></td><td>Parquet reader - avoid redundant dictionary reads</td><td><a href="https://github.com/ShubhamChaurasia">ShubhamChaurasia</a></td><td>reviewer replied</td><td style="text-align: right">278</td><td><a href="https://github.com/raunaqmorarka">raunaqmorarka</a></td><td>L</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/28917">#28917</a></td><td>Retain precision when casting JSON number to VARCHAR</td><td><a href="https://github.com/findepi">findepi</a></td><td>draft</td><td style="text-align: right">251</td><td></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/28791">#28791</a></td><td>Prefer the most specific function overload during coercion</td><td><a href="https://github.com/dain">dain</a></td><td>reviewer replied</td><td style="text-align: right">251</td><td><a href="https://github.com/martint">martint</a></td><td>L</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/29758">#29758</a></td><td>Allow OAuth2 authenticated user tokens to be used with Iceberg REST ca</td><td><a href="https://github.com/louis-pie">louis-pie</a></td><td>draft</td><td style="text-align: right">188</td><td></td><td>XL</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30113">#30113</a></td><td>Convert SQL examples to interactive trysql.io ones</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>reviewer replied</td><td style="text-align: right">179</td><td><a href="https://github.com/mosabua">mosabua</a></td><td>XL</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30289">#30289</a></td><td>Dissolve boolean CASE/COALESCE</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>reviewer replied</td><td style="text-align: right">168</td><td><a href="https://github.com/findepi">findepi</a></td><td>L</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/27830">#27830</a></td><td>Enable Kafka Transport for OpenLineage Event Listener </td><td><a href="https://github.com/kekwan">kekwan</a></td><td>reviewer replied</td><td style="text-align: right">160</td><td><a href="https://github.com/chenjian2664">chenjian2664</a></td><td>L</td><td></td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30219">#30219</a></td><td>Parallelize chained aggregations with a local round-robin exchange</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>reviewer replied</td><td style="text-align: right">152</td><td><a href="https://github.com/findepi">findepi</a></td><td>M</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30300">#30300</a></td><td>Constant specialized functions</td><td><a href="https://github.com/dain">dain</a></td><td>reviewer replied</td><td style="text-align: right">130</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>XL</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/30960">#30960</a></td><td>Optimize row construction for input references</td><td><a href="https://github.com/Max-Cheng">Max-Cheng</a></td><td>reviewer replied</td><td style="text-align: right">110</td><td><a href="https://github.com/electrum">electrum</a></td><td>L</td><td>stale-ignore</td></tr>
<tr><td><a href="https://github.com/trinodb/trino/pull/26519">#26519</a></td><td>Support RSA private key authentication in Snowflake connector</td><td><a href="https://github.com/parthshyara">parthshyara</a></td><td>reviewer replied</td><td style="text-align: right">103</td><td><a href="https://github.com/dprophet">dprophet</a></td><td>M</td><td></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/05-waiting-on-author.sql)

## Review requests and review load per person

Open, non-draft pull requests that request a review from each person, and how many pull requests they reviewed in the last 90 days. Waiting on you counts the requests where the next step is a review; find yours, and if someone has many more requests than reviews, ask others to take some over.
GitHub drops a request once the person reviews, so old requests mean nobody answered them. Team requests are not counted. All maintainers are listed, and others with open requests.

<table>
<thead>
<tr><th>Reviewer</th><th>Role</th><th style="text-align: right">Waiting on you</th><th style="text-align: right">All open requests</th><th style="text-align: right">Longest wait in days</th><th style="text-align: right">Reviewed PRs, last 90 days</th><th>Change</th><th>Reviewed PRs</th></tr>
</thead>
<tbody>
<tr><td><a href="https://github.com/raunaqmorarka">raunaqmorarka</a></td><td>maintainer</td><td style="text-align: right">141</td><td style="text-align: right">160</td><td style="text-align: right">1011</td><td style="text-align: right">324</td><td>▲ +88%</td><td>████████████████████</td></tr>
<tr><td><a href="https://github.com/electrum">electrum</a></td><td>maintainer</td><td style="text-align: right">127</td><td style="text-align: right">146</td><td style="text-align: right">816</td><td style="text-align: right">28</td><td>▼ -32%</td><td>██</td></tr>
<tr><td><a href="https://github.com/wendigo">wendigo</a></td><td>maintainer</td><td style="text-align: right">124</td><td style="text-align: right">137</td><td style="text-align: right">914</td><td style="text-align: right">326</td><td>▲ +65%</td><td>████████████████████</td></tr>
<tr><td><a href="https://github.com/ebyhr">ebyhr</a></td><td>maintainer</td><td style="text-align: right">35</td><td style="text-align: right">46</td><td style="text-align: right">424</td><td style="text-align: right">292</td><td>▲ +2%</td><td>██████████████████</td></tr>
<tr><td><a href="https://github.com/martint">martint</a></td><td>maintainer</td><td style="text-align: right">29</td><td style="text-align: right">50</td><td style="text-align: right">958</td><td style="text-align: right">34</td><td>▼ -8%</td><td>██</td></tr>
<tr><td><a href="https://github.com/chenjian2664">chenjian2664</a></td><td>maintainer</td><td style="text-align: right">24</td><td style="text-align: right">28</td><td style="text-align: right">424</td><td style="text-align: right">99</td><td>▲ +87%</td><td>██████</td></tr>
<tr><td><a href="https://github.com/findepi">findepi</a></td><td>maintainer</td><td style="text-align: right">22</td><td style="text-align: right">29</td><td style="text-align: right">958</td><td style="text-align: right">213</td><td>▲ +101%</td><td>█████████████</td></tr>
<tr><td><a href="https://github.com/Praveen2112">Praveen2112</a></td><td>maintainer</td><td style="text-align: right">14</td><td style="text-align: right">19</td><td style="text-align: right">424</td><td style="text-align: right">26</td><td>▼ -26%</td><td>██</td></tr>
<tr><td><a href="https://github.com/findinpath">findinpath</a></td><td>regular contributor</td><td style="text-align: right">13</td><td style="text-align: right">20</td><td style="text-align: right">252</td><td style="text-align: right">37</td><td>▼ -16%</td><td>██</td></tr>
<tr><td><a href="https://github.com/dain">dain</a></td><td>maintainer</td><td style="text-align: right">11</td><td style="text-align: right">12</td><td style="text-align: right">740</td><td style="text-align: right">162</td><td>▲ +604%</td><td>██████████</td></tr>
<tr><td><a href="https://github.com/losipiuk">losipiuk</a></td><td>maintainer</td><td style="text-align: right">9</td><td style="text-align: right">15</td><td style="text-align: right">958</td><td style="text-align: right">66</td><td>▲ +89%</td><td>████</td></tr>
<tr><td><a href="https://github.com/kasiafi">kasiafi</a></td><td>maintainer</td><td style="text-align: right">8</td><td style="text-align: right">12</td><td style="text-align: right">91</td><td style="text-align: right">11</td><td>▲ +57%</td><td>█</td></tr>
<tr><td><a href="https://github.com/hashhar">hashhar</a></td><td>maintainer</td><td style="text-align: right">7</td><td style="text-align: right">9</td><td style="text-align: right">958</td><td style="text-align: right">13</td><td>▲ +63%</td><td>█</td></tr>
<tr><td><a href="https://github.com/lukasz-stec">lukasz-stec</a></td><td>regular contributor</td><td style="text-align: right">4</td><td style="text-align: right">7</td><td style="text-align: right">83</td><td style="text-align: right">8</td><td>= 0%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/piotrrzysko">piotrrzysko</a></td><td>regular contributor</td><td style="text-align: right">4</td><td style="text-align: right">8</td><td style="text-align: right">53</td><td style="text-align: right">0</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/krvikash">krvikash</a></td><td>regular contributor</td><td style="text-align: right">3</td><td style="text-align: right">5</td><td style="text-align: right">306</td><td style="text-align: right">9</td><td>▲ +125%</td><td>█</td></tr>
<tr><td><a href="https://github.com/pettyjamesm">pettyjamesm</a></td><td>maintainer</td><td style="text-align: right">3</td><td style="text-align: right">5</td><td style="text-align: right">958</td><td style="text-align: right">5</td><td>= 0%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/sopel39">sopel39</a></td><td>regular contributor</td><td style="text-align: right">3</td><td style="text-align: right">7</td><td style="text-align: right">1011</td><td style="text-align: right">0</td><td>▼ -100%</td><td></td></tr>
<tr><td><a href="https://github.com/p3tr0sz">p3tr0sz</a></td><td>regular contributor</td><td style="text-align: right">2</td><td style="text-align: right">3</td><td style="text-align: right">0</td><td style="text-align: right">25</td><td>▲ +525%</td><td>██</td></tr>
<tr><td><a href="https://github.com/grantatspothero">grantatspothero</a></td><td>regular contributor</td><td style="text-align: right">2</td><td style="text-align: right">3</td><td style="text-align: right">46</td><td style="text-align: right">4</td><td>= 0%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/alexjo2144">alexjo2144</a></td><td>regular contributor</td><td style="text-align: right">2</td><td style="text-align: right">3</td><td style="text-align: right">250</td><td style="text-align: right">0</td><td></td><td></td></tr>
<tr><td><a href="https://github.com/ssheikin">ssheikin</a></td><td>regular contributor</td><td style="text-align: right">1</td><td style="text-align: right">1</td><td style="text-align: right">48</td><td style="text-align: right">6</td><td>▲ +500%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/jiwen624">jiwen624</a></td><td>regular contributor</td><td style="text-align: right">1</td><td style="text-align: right">1</td><td style="text-align: right">10</td><td style="text-align: right">5</td><td></td><td>▏</td></tr>
<tr><td><a href="https://github.com/mosabua">mosabua</a></td><td>maintainer</td><td style="text-align: right">1</td><td style="text-align: right">5</td><td style="text-align: right">36</td><td style="text-align: right">5</td><td>▼ -62%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/raphaelsolarski">raphaelsolarski</a></td><td>contributor</td><td style="text-align: right">1</td><td style="text-align: right">1</td><td style="text-align: right">10</td><td style="text-align: right">4</td><td>▼ -50%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/tbaeg">tbaeg</a></td><td>regular contributor</td><td style="text-align: right">1</td><td style="text-align: right">1</td><td style="text-align: right">7</td><td style="text-align: right">4</td><td>▲ +100%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/koszti">koszti</a></td><td>regular contributor</td><td style="text-align: right">1</td><td style="text-align: right">2</td><td style="text-align: right">123</td><td style="text-align: right">3</td><td>▼ -67%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/lukasz-walkiewicz">lukasz-walkiewicz</a></td><td>regular contributor</td><td style="text-align: right">1</td><td style="text-align: right">4</td><td style="text-align: right">42</td><td style="text-align: right">2</td><td>= 0%</td><td>▏</td></tr>
<tr><td><a href="https://github.com/vlad-lyutenko">vlad-lyutenko</a></td><td>regular contributor</td><td style="text-align: right">1</td><td style="text-align: right">1</td><td style="text-align: right">143</td><td style="text-align: right">1</td><td></td><td>▏</td></tr>
<tr><td><a href="https://github.com/Dith3r">Dith3r</a></td><td>regular contributor</td><td style="text-align: right">1</td><td style="text-align: right">1</td><td style="text-align: right">958</td><td style="text-align: right">0</td><td></td><td></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/06-review-queue.sql)

## Is the backlog growing?

Pull requests opened, merged, and closed without merging per month, and how many were open at the end of the month. When the net change stays above zero, the project gets more pull requests than it can review: look at what waits on reviewers above.
Closed by the stale bot is part of closed. Bots' pull requests are not counted. The current month is not complete.

<pre><code>
  Month  | Opened | Merged | Closed | By stale bot | Net change | Open at end |       Open at the end of the month       
---------+--------+--------+--------+--------------+------------+-------------+------------------------------------------
 2026-12 |    723 |    375 |    107 |           45 | ▲ +241     |         598 | ████████████████████████████████████████ 
 2026-11 |    404 |    252 |    118 |           38 | ▲ +34      |         357 | ████████████████████████                 
 2026-10 |    384 |    265 |    115 |           45 | ▲ +4       |         323 | ██████████████████████                   
 2026-09 |    305 |    218 |     91 |           49 | ▼ -4       |         319 | █████████████████████                    
 2026-08 |    277 |    144 |     89 |           31 | ▲ +44      |         323 | ██████████████████████                   
 2026-07 |    274 |    167 |     66 |           30 | ▲ +41      |         279 | ███████████████████                      
 2026-06 |    266 |    193 |     81 |           52 | ▼ -8       |         238 | ████████████████                         
 2026-05 |    225 |    145 |     39 |            4 | ▲ +41      |         246 | ████████████████                         
 2026-04 |    199 |    116 |     85 |           32 | ▼ -2       |         205 | ██████████████                           
 2026-03 |    271 |    170 |     75 |           18 | ▲ +26      |         207 | ██████████████                           
 2026-02 |    186 |    133 |     42 |           13 | ▲ +11      |         181 | ████████████                             
 2026-01 |    137 |    104 |     36 |           20 | ▼ -3       |         170 | ███████████                              
 2025-12 |    179 |    120 |     57 |           25 | ▲ +2       |         173 | ████████████                             
 2025-11 |    190 |    137 |     44 |           12 | ▲ +9       |         171 | ███████████                              
 2025-10 |    210 |    150 |     51 |           16 | ▲ +9       |         162 | ███████████                              
 2025-09 |    179 |    131 |     48 |           20 | = 0        |         153 | ██████████                               
 2025-08 |    137 |     89 |     38 |           16 | ▲ +10      |         153 | ██████████                               
 2025-07 |    143 |    104 |     35 |           13 | ▲ +4       |         143 | ██████████                               
 2025-06 |    142 |    112 |     48 |           24 | ▼ -18      |         139 | █████████                                
 2025-05 |    118 |     84 |     42 |           17 | ▼ -8       |         157 | ███████████                              
 2025-04 |    149 |    115 |     58 |           29 | ▼ -24      |         165 | ███████████                              
 2025-03 |    172 |    148 |     76 |           56 | ▼ -52      |         189 | █████████████                            
 2025-02 |    229 |    175 |     48 |            7 | ▲ +6       |         241 | ████████████████                         
 2025-01 |    183 |    166 |     36 |            6 | ▼ -19      |         235 | ████████████████                         
(24 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/07-backlog-trend.sql)

## How fast do reviewers respond?

Time from an author's update (opening the pull request, a push, or a reply) to the next review, comment, or merge by someone who reviews in this project, for responses in the last 12 months. Cumulative shows the share of updates answered within that time.
Authors who wait days for each round lose context and interest; if the share answered within a day drops, review more often in smaller sessions. Updates still without a response are not counted; they are in the lists above. Draft periods count as waiting, because the data has no record of them.

<pre><code>
    Response time    | Responses | Share | Cumulative |                Histogram                 
---------------------+-----------+-------+------------+------------------------------------------
 under 1 hour        |      1591 | 23%   | 23%        | █████████████████████████████████        
 1 to 4 hours        |      1517 | 22%   | 46%        | ███████████████████████████████          
 4 to 24 hours       |      1929 | 28%   | 74%        | ████████████████████████████████████████ 
 1 to 2 days         |       433 | 6%    | 81%        | █████████                                
 2 to 4 days         |       436 | 6%    | 87%        | █████████                                
 4 to 7 days         |       242 | 4%    | 91%        | █████                                    
 1 to 2 weeks        |       221 | 3%    | 94%        | █████                                    
 2 to 4 weeks        |       207 | 3%    | 97%        | ████                                     
 4 weeks to 3 months |       160 | 2%    | 99%        | ███                                      
 over 3 months       |        52 | 1%    | 100%       | █                                        
(10 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/08-reviewer-response-time.sql)

## Reviews per merged pull request

How many people reviewed each pull request merged in the month, how many were merged without a review by a person, and how fast reviewers responded to authors' updates in the month (median and P90, as in the section above).
A rising share merged without a review means changes go in unchecked; a single reviewer on most pull requests means one person carries each change. Bots' pull requests and bot reviews are not counted. The current month is not complete.

<pre><code>
  Month  | Merged | No review | 1 reviewer |  2  | 3 or more |     None ·, 1 ▒, 2 ▓, 3+ █     | Median response | P90 response 
---------+--------+-----------+------------+-----+-----------+--------------------------------+-----------------+--------------
 2026-12 |    375 | 0%        | 66%        | 29% | 5%        | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓█ | 6h 51m          | 3d 20h       
 2026-11 |    252 | 0%        | 65%        | 28% | 7%        | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓██ | 7h 18m          | 6d 9h        
 2026-10 |    265 | 0%        | 64%        | 28% | 8%        | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓██ | 4h 36m          | 7d 6h        
 2026-09 |    218 | 0%        | 62%        | 31% | 6%        | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓██ | 5h 44m          | 6d 12h       
 2026-08 |    144 | 0%        | 54%        | 36% | 10%       | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓███ | 6h 30m          | 9d 14h       
 2026-07 |    167 | 0%        | 54%        | 33% | 13%       | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓████ | 3h 42m          | 14d 4h       
 2026-06 |    193 | 0%        | 63%        | 26% | 11%       | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓███ | 4h 47m          | 7d 1h        
 2026-05 |    145 | 0%        | 59%        | 29% | 12%       | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓████ | 4h 39m          | 4d 6h        
 2026-04 |    116 | 0%        | 45%        | 35% | 20%       | ▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓██████ | 3h 11m          | 5d 9h        
 2026-03 |    170 | 1%        | 48%        | 26% | 25%       | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓███████ | 2h 48m          | 4d 17h       
 2026-02 |    133 | 0%        | 55%        | 34% | 11%       | ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓███ | 2h 59m          | 8d 23h       
 2026-01 |    104 | 0%        | 38%        | 39% | 22%       | ▒▒▒▒▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓███████ | 7h 07m          | 6d 21h       
(12 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/09-review-coverage.sql)

## How concentrated is reviewing?

Share of reviews done by the 5 and the 10 busiest reviewers per quarter, and how many people did half of all reviews. One review is one person reviewing one pull request in the quarter, however many comments they left. Bots and authors replying in their own pull requests are not counted.
When a few people do most reviews, the project stalls when they are away, and they burn out: if the shares grow, ask regular contributors to review more in their areas. The current quarter is not complete.

<pre><code>
 Quarter | Reviewers | Reviews | Top 5 | Top 10 | Half done by |    Top 5 █, next 5 ▓, everyone else ░    
---------+-----------+---------+-------+--------+--------------+------------------------------------------
 2026 Q4 |        58 |    1778 | 74%   | 88%    |            3 | █████████████████████████████▓▓▓▓▓▓░░░░░ 
 2026 Q3 |        49 |    1219 | 69%   | 86%    |            3 | ████████████████████████████▓▓▓▓▓▓░░░░░░ 
 2026 Q2 |        49 |    1110 | 69%   | 88%    |            3 | ███████████████████████████▓▓▓▓▓▓▓▓░░░░░ 
 2026 Q1 |        55 |    1230 | 74%   | 89%    |            3 | █████████████████████████████▓▓▓▓▓▓▓░░░░ 
 2025 Q4 |        58 |    1171 | 75%   | 88%    |            3 | ██████████████████████████████▓▓▓▓▓░░░░░ 
 2025 Q3 |        49 |     680 | 74%   | 85%    |            3 | █████████████████████████████▓▓▓▓▓░░░░░░ 
 2025 Q2 |        47 |     594 | 68%   | 84%    |            3 | ███████████████████████████▓▓▓▓▓▓░░░░░░░ 
 2025 Q1 |        53 |     865 | 63%   | 80%    |            4 | █████████████████████████▓▓▓▓▓▓▓░░░░░░░░ 
(8 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/10-review-concentration.sql)

## Who reviews

Reviews per month by the role of the reviewer, as shares of all reviews, drawn as maintainers █, regular contributors ▓, contributors ▒, newcomers ░, and bots ·. One review is one reviewer reviewing one pull request in the month. Roles are as of today: maintainers merged pull requests of others in the last year, regular contributors have 10 or more merged pull requests, contributors 1 to 9, newcomers none.
A growing share of regular contributors and contributors takes load off maintainers. A growing share of bots adds comments for authors to read, but does not replace a review by a person.

<pre><code>
  Month  | Reviews | Maintainers | Regular | Contributors | Newcomers | Bots |             Share of reviews             
---------+---------+-------------+---------+--------------+-----------+------+------------------------------------------
 2026-12 |     777 | 90%         | 6%      | 1%           | 1%        | 3%   | ████████████████████████████████████▓▓▒· 
 2026-11 |     632 | 76%         | 6%      | 1%           | 0%        | 17%  | ███████████████████████████████▓▓······· 
 2026-10 |     764 | 63%         | 7%      | 1%           | 1%        | 28%  | █████████████████████████▓▓▓░··········· 
 2026-09 |     455 | 85%         | 9%      | 2%           | 0%        | 4%   | ██████████████████████████████████▓▓▓▓░· 
 2026-08 |     414 | 83%         | 7%      | 2%           | 3%        | 4%   | █████████████████████████████████▓▓▓▒░·· 
 2026-07 |     463 | 81%         | 8%      | 1%           | 1%        | 9%   | ████████████████████████████████▓▓▓▓···· 
 2026-06 |     494 | 79%         | 10%     | 1%           | 1%        | 9%   | ████████████████████████████████▓▓▓▒···· 
 2026-05 |     404 | 78%         | 10%     | 1%           | 1%        | 11%  | ███████████████████████████████▓▓▓▓░···· 
 2026-04 |     375 | 75%         | 9%      | 1%           | 1%        | 13%  | ██████████████████████████████▓▓▓▓░····· 
 2026-03 |     550 | 79%         | 7%      | 2%           | 1%        | 11%  | ████████████████████████████████▓▓▒░···· 
 2026-02 |     475 | 87%         | 6%      | 1%           | 0%        | 5%   | ███████████████████████████████████▓▓▒·· 
 2026-01 |     351 | 82%         | 11%     | 3%           | 1%        | 3%   | █████████████████████████████████▓▓▓▓▒░· 
 2025-12 |     392 | 87%         | 8%      | 1%           | 1%        | 3%   | ███████████████████████████████████▓▓▓░· 
 2025-11 |     417 | 85%         | 7%      | 1%           | 1%        | 6%   | ██████████████████████████████████▓▓▓░·· 
 2025-10 |     630 | 67%         | 3%      | 1%           | 1%        | 29%  | ███████████████████████████▓░··········· 
 2025-09 |     310 | 85%         | 5%      | 1%           | 2%        | 7%   | ██████████████████████████████████▓▓▒··· 
 2025-08 |     241 | 82%         | 10%     | 1%           | 0%        | 6%   | █████████████████████████████████▓▓▓▓░·· 
 2025-07 |     208 | 88%         | 6%      | 1%           | 1%        | 3%   | ███████████████████████████████████▓▓▓░· 
 2025-06 |     221 | 84%         | 7%      | 1%           | 1%        | 7%   | █████████████████████████████████▓▓▓▒··· 
 2025-05 |     202 | 78%         | 11%     | 2%           | 1%        | 7%   | ███████████████████████████████▓▓▓▓▒░··· 
 2025-04 |     240 | 84%         | 9%      | 1%           | 1%        | 5%   | ██████████████████████████████████▓▓▓▒·· 
 2025-03 |     267 | 80%         | 15%     | 2%           | 0%        | 4%   | ████████████████████████████████▓▓▓▓▓▓▒· 
 2025-02 |     339 | 87%         | 12%     | 1%           | 0%        | 0%   | ███████████████████████████████████▓▓▓▓▒ 
 2025-01 |     305 | 84%         | 13%     | 2%           | 1%        | 0%   | ██████████████████████████████████▓▓▓▓▓▒ 
(24 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/11-reviews-by-role.sql)

## What bots do

Pull requests opened by bots, and reviews and comments bots wrote in pull requests, in the last 12 months. Bots are counted nowhere else on this page. Use it to judge the load of dependency updates and how many bot comments authors and reviewers have to read.
Activity is the number of pull requests, reviews, and comments per month, one character per month, oldest first, scaled to each bot's busiest month. Time to merge is the median of merged pull requests.

<pre><code>
                Bot                 | PRs opened | Merged | Closed | Open | Time to merge | Reviews | Comments | Activity, 12 months 
------------------------------------+------------+--------+--------+------+---------------+---------+----------+---------------------
 github-actions[bot]                |          0 |      0 |      0 |    0 |               |       0 |     2073 | ▃▃▄▅▃█▆▇▇█▇█        
 coderabbitai[bot]                  |          0 |      0 |      0 |    0 |               |     931 |      990 | ..▁▂▁▁▂▁▁█▂▁        
 dependabot[bot]                    |       1033 |    816 |    217 |    0 | 3h 00m        |       0 |      222 | ▄████▇▅▅▃▅▃▃        
 cla-bot[bot]                       |          0 |      0 |      0 |    0 |               |       0 |      579 | ▇▅██▁.......        
 copilot-pull-request-reviewer[bot] |          0 |      0 |      0 |    0 |               |     242 |        0 | ▃▅█▄▇▄▁▁▁▃▅▄        
 chatgpt-codex-connector[bot]       |          0 |      0 |      0 |    0 |               |      72 |      165 | ..▁▂▁▂▃▂▆▆█▁        
 starburstdata-automation           |          0 |      0 |      0 |    0 |               |       0 |      183 | ▂▇▇▃.▂█.....        
(7 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/3448e95d437d10f95374f39f09485df68cf90d89/sql/maintaining/12-automation.sql)

Generated on Tue Dec 29 06:13:12 UTC 2026
