---
title: Trino Tests Reports
---

## Tests failing in the merge queue and nightly runs

Tests that failed at least twice in the last 30 days in the merge queue or the nightly run, after the code passed its own checks, so they are broken or flaky. Fix the top rows first.
Failed runs is of the runs of the test's job, one chart character is one day (oldest on the left, a dot for none), In PRs counts pull request branches with the same failure, and Last links to the latest one.

<pre><code>
                                   Test                                   | Failed runs |     Failures per day chart     | First  | In PRs |  Last  
--------------------------------------------------------------------------+-------------+--------------------------------+--------+--------+--------
 TestBigQueryAvroConnectorTest.initializationError                        | 18 of 297   | ...........▂....▆█............ | Nov 19 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45567568396/job/139046756981">Nov 25</a> 
 TestBigQueryWithBothProjectIdsSet.initializationError                    | 17 of 297   | ................▆█............ | Nov 24 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45567568396/job/139046756981">Nov 25</a> 
 TestBigQueryParentProjectId.initializationError                          | 17 of 297   | ................▆█............ | Nov 24 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45567568396/job/139046756981">Nov 25</a> 
 TestWorkerRestart.testStartDuringQuery                                   | 9 of 320    | .......▂...▆▂▂▂▄.............. | Nov 15 |     37 | <a href="https://github.com/trinodb/trino/actions/runs/45169743065/job/137676709225">Nov 23</a> 
 TestHiveDynamicRowFiltering.testJoinWithMultipleDynamicFilters           | 8 of 308    | .▂█.▆......................... | Nov 09 |      6 | <a href="https://github.com/trinodb/trino/actions/runs/43187874314/job/131080341970">Nov 12</a> 
 TestSystemCachedKnownToken.testGetTokenConcurrentWithSetupToken          | 6 of 425    | ........▂..▄▂.▂▂.............. | Nov 16 |      4 | <a href="https://github.com/trinodb/trino/actions/runs/45125672111/job/137529401461">Nov 23</a> 
 TestMemoryConnectorTest.testJoinLargeBuildSideDynamicFiltering           | 5 of 365    | ..█▂.......................... | Nov 10 |     13 | <a href="https://github.com/trinodb/trino/actions/runs/42982636482/job/130397019713">Nov 11</a> 
 TestMemoryConnectorTest.testSemiJoinLargeBuildSideDynamicFiltering       | 5 of 365    | ..█▂.......................... | Nov 10 |     13 | <a href="https://github.com/trinodb/trino/actions/runs/42982636482/job/130397019713">Nov 11</a> 
 TestCassandraTls.testCon...ltTrustAnchorsWithTrustedCertificateAuthority | 4 of 315    | ..........................▆▂.. | Dec 04 |      8 | <a href="https://github.com/trinodb/trino/actions/runs/47489131041/job/145578023396">Dec 05</a> 
 TestWorkerRestart.testRestartDuringQuery                                 | 4 of 320    | .▆▂........................... | Nov 09 |      9 | <a href="https://github.com/trinodb/trino/actions/runs/42822485808/job/129852067424">Nov 10</a> 
 TestExasolCaseInsensitiveMapping.initializationError                     | 3 of 324    | ............▂.............▄... | Nov 20 |      5 | <a href="https://github.com/trinodb/trino/actions/runs/47258229439/job/144791721576">Dec 04</a> 
 TestGcsFileSystemGcpWithEncryption.initializationError                   | 3 of 326    | ................▆............. | Nov 24 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45404251019/job/138693364913">Nov 24</a> 
 TestGcsFileSystemGcp.initializationError                                 | 3 of 326    | ................▆............. | Nov 24 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45404251019/job/138693364913">Nov 24</a> 
 TestIcebergBigLakeMetastoreConnectorSmokeTest.initializationError        | 3 of 373    | ................▆............. | Nov 24 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45451099114/job/138649078782">Nov 24</a> 
 TestIcebergBigLakeVendedCredentials.initializationError                  | 3 of 373    | ................▆............. | Nov 24 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45451099114/job/138649078782">Nov 24</a> 
 TestBigQueryAvroConnectorTest.testExecuteProcedure                       | 3 of 297    | .▂▂........▂.................. | Nov 09 |      1 | <a href="https://github.com/trinodb/trino/actions/runs/44567263991/job/135713400523">Nov 19</a> 
 TestOracleConnectorTest.testInsertRowConcurrently                        | 2 of 288    | ..▂.......................▂... | Nov 10 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/47276726993/job/144852960885">Dec 04</a> 
 TestExasolTypeMapping.initializationError                                | 2 of 324    | ..........................▄... | Dec 04 |      5 | <a href="https://github.com/trinodb/trino/actions/runs/47258229439/job/144791721576">Dec 04</a> 
 TestExasolConnectorTest.initializationError                              | 2 of 324    | ..........................▄... | Dec 04 |      5 | <a href="https://github.com/trinodb/trino/actions/runs/47258229439/job/144791721576">Dec 04</a> 
 TestBigQueryAvroConnectorTest.testLimitPushdownWithExternalTable         | 2 of 297    | .....▂...........▂............ | Nov 13 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45659572289/job/139366622637">Nov 25</a> 
 TestGoogleSheetsInsert.testInsertIntoTable                               | 2 of 368    | .................▄............ | Nov 25 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/45571611609/job/139060109219">Nov 25</a> 
 TestFakerQueries.testCreateTableAsSelect                                 | 2 of 365    | ..▂.▂......................... | Nov 10 |      0 | <a href="https://github.com/trinodb/trino/actions/runs/43167732658/job/131014106147">Nov 12</a> 
 TestHive3OnDataLake.testFlushPartitionCache                              | 2 of 308    | ..▂▂.......................... | Nov 10 |      2 | <a href="https://github.com/trinodb/trino/actions/runs/42929383265/job/130224672041">Nov 11</a> 
(23 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/52101da17b4357bdccaa3ec8cda41d074a7d6395/sql/tests/01-failing-tests.sql)

## Is a test failure in my pull request known?

Tests that are flaky or broken for everyone: if your pull request fails in one of them with the same error, re-run the job and mention the test in the pull request.
Retried counts failures where the same job then passed on the same commit, which shows that the test is flaky; In PRs and In master count pull request branches and merge queue or nightly runs with the failure, in the last 30 days. Listed are tests with a pass on retry, or with failures in 3 changes including a pull request.

<table>
<thead>
<tr><th>Test</th><th style="text-align: right">Retried</th><th style="text-align: right">In PRs</th><th style="text-align: right">In master</th><th>Job</th><th>Latest error</th><th>Last failed</th></tr>
</thead>
<tbody>
<tr><td>TestWorkerRestart.testStartDuringQuery</td><td style="text-align: right">18</td><td style="text-align: right">37</td><td style="text-align: right">9</td><td>testing/trino-tests</td><td>io.trino.testing.QueryFailedException: Could not communicate with the remote task. The node may have crashed or be under</td><td><a href="https://github.com/trinodb/trino/actions/runs/45599177133/job/139153969355">Nov 25</a></td></tr>
<tr><td>TestMemoryConnectorTest.testSemiJoinLargeBuildSideDynamicFiltering</td><td style="text-align: right">6</td><td style="text-align: right">13</td><td style="text-align: right">5</td><td>plugin/trino-base-jdbc, plugin/trino-faker, plugin/trino-geospatial, plugin/trino-memory, plugin/trino-openlineage, plugin/trino-thrift</td><td>expected: [60139, 3977] but was: [60175, 3977]</td><td><a href="https://github.com/trinodb/trino/actions/runs/43212839825/job/131165334696">Nov 12</a></td></tr>
<tr><td>TestMemoryConnectorTest.testJoinLargeBuildSideDynamicFiltering</td><td style="text-align: right">6</td><td style="text-align: right">13</td><td style="text-align: right">5</td><td>plugin/trino-base-jdbc, plugin/trino-faker, plugin/trino-geospatial, plugin/trino-memory, plugin/trino-openlineage, plugin/trino-thrift</td><td>expected: [60139, 3977] but was: [60175, 3977]</td><td><a href="https://github.com/trinodb/trino/actions/runs/43212839825/job/131165334696">Nov 12</a></td></tr>
<tr><td>TestHiveDynamicRowFiltering.testJoinWithMultipleDynamicFilters</td><td style="text-align: right">5</td><td style="text-align: right">6</td><td style="text-align: right">8</td><td>plugin/trino-hive</td><td>Expecting actual: 1500L to be less than: 1500L</td><td><a href="https://github.com/trinodb/trino/actions/runs/43216434632/job/131180200309">Nov 12</a></td></tr>
<tr><td>TestWorkerRestart.testRestartDuringQuery</td><td style="text-align: right">6</td><td style="text-align: right">9</td><td style="text-align: right">4</td><td>testing/trino-tests</td><td>testRestartDuringQuery() timed out after 90 seconds</td><td><a href="https://github.com/trinodb/trino/actions/runs/42853752706/job/129961952299">Nov 10</a></td></tr>
<tr><td>TestCassandraTls.testConnectorWithDefaultTrustAnchorsWithTrustedCertificateAuthority</td><td style="text-align: right">3</td><td style="text-align: right">8</td><td style="text-align: right">4</td><td>plugin/trino-cassandra</td><td>Error listing schemas for catalog cassandra_7: Could not reach any contact point, make sure you've provided valid addres</td><td><a href="https://github.com/trinodb/trino/actions/runs/47489131041/job/145578023396">Dec 05</a></td></tr>
<tr><td>TestSystemCachedKnownToken.testGetTokenConcurrentWithSetupToken</td><td style="text-align: right">0</td><td style="text-align: right">4</td><td style="text-align: right">6</td><td>test-other-modules</td><td>testGetTokenConcurrentWithSetupToken(java.nio.file.Path) timed out after 30 seconds</td><td><a href="https://github.com/trinodb/trino/actions/runs/45125672111/job/137529401461">Nov 23</a></td></tr>
<tr><td>TestFlociAzureTls.testClientTrustIsIsolated</td><td style="text-align: right">0</td><td style="text-align: right">8</td><td style="text-align: right">1</td><td>lib/trino-filesystem, lib/trino-filesystem-azure, lib/trino-filesystem-gcs, lib/trino-filesystem-manager, lib/trino-filesystem-s3, lib/trino-hdfs, lib/trino-hive-formats, plugin/trino-blob-cache-alluxio, plugin/trino-blob-cache-memory</td><td>io.netty.channel.StacklessClosedChannelException</td><td><a href="https://github.com/trinodb/trino/actions/runs/47468927692/job/145512997126">Dec 05</a></td></tr>
<tr><td>TestExasolCaseInsensitiveMapping.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">3</td><td>plugin/trino-exasol</td><td>Can't get Docker image: RemoteDockerImage(imageName=exadockerci4/docker-db:2025.1.8_dev_java_slc_only, imagePullPolicy=D</td><td><a href="https://github.com/trinodb/trino/actions/runs/47252004393/job/145029209843">Dec 04</a></td></tr>
<tr><td>TestGcsFileSystemGcp.initializationError</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td style="text-align: right">3</td><td>lib/trino-filesystem-gcs, cloud-tests</td><td>Unterminated string at line 5 column 603 path $.private_key See https://github.com/google/gson/blob/main/Troubleshooting</td><td><a href="https://github.com/trinodb/trino/actions/runs/45404251019/job/138693364913">Nov 24</a></td></tr>
<tr><td>TestGcsFileSystemGcpWithEncryption.initializationError</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td style="text-align: right">3</td><td>lib/trino-filesystem-gcs, cloud-tests</td><td>Unterminated string at line 5 column 603 path $.private_key See https://github.com/google/gson/blob/main/Troubleshooting</td><td><a href="https://github.com/trinodb/trino/actions/runs/45404251019/job/138693364913">Nov 24</a></td></tr>
<tr><td>TestExasolConnectorTest.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">2</td><td>plugin/trino-exasol</td><td>Can't get Docker image: RemoteDockerImage(imageName=exadockerci4/docker-db:2025.1.8_dev_java_slc_only, imagePullPolicy=D</td><td><a href="https://github.com/trinodb/trino/actions/runs/47252004393/job/145029209843">Dec 04</a></td></tr>
<tr><td>TestExasolTypeMapping.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">2</td><td>plugin/trino-exasol</td><td>Can't get Docker image: RemoteDockerImage(imageName=exadockerci4/docker-db:2025.1.8_dev_java_slc_only, imagePullPolicy=D</td><td><a href="https://github.com/trinodb/trino/actions/runs/47252004393/job/145029209843">Dec 04</a></td></tr>
<tr><td>TestLakehouseDeltaConnectorSmokeTest.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">6</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestHive3OnDataLake.testFlushPartitionCache</td><td style="text-align: right">2</td><td style="text-align: right">2</td><td style="text-align: right">2</td><td>plugin/trino-hive</td><td>class io.trino.spi.block.StridedVariableWidthBlock cannot be cast to class io.trino.spi.block.VariableWidthBlock (io.tri</td><td><a href="https://github.com/trinodb/trino/actions/runs/45715684903/job/139561629971">Nov 25</a></td></tr>
<tr><td>TestLakehouseFileConnectorSmokeTest.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestLakehouseConnectorTest.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestLakehouseFlociConnectorSmokeTest.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestLakehouseHiveConnectorSmokeTest.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestLakehouseIcebergConnectorSmokeTest.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestStaggeredExitSynchronousQueue.testIdleThreadWaitingToExitRunsNewTask</td><td style="text-align: right">1</td><td style="text-align: right">4</td><td style="text-align: right">0</td><td>core/trino-main</td><td>Expecting KeySetView: [Thread[#217804,pool-11732-thread-3,5,main], Thread[#217802,pool-11732-thread-1,5,], Thread[#21780</td><td><a href="https://github.com/trinodb/trino/actions/runs/45386772021/job/138420354817">Nov 24</a></td></tr>
<tr><td>TestLakehousePlugin.testCreateConnector</td><td style="text-align: right">0</td><td style="text-align: right">4</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestLakehouseObjectStoreLayout.initializationError</td><td style="text-align: right">0</td><td style="text-align: right">4</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestLakehousePlugin.testCreateConnectorWithIcebergObjectStoreLayout</td><td style="text-align: right">0</td><td style="text-align: right">4</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestLakehousePlugin.testCreateConnectorWithDeltaObjectStoreLayout</td><td style="text-align: right">0</td><td style="text-align: right">4</td><td style="text-align: right">0</td><td>plugin/trino-lakehouse</td><td>Unable to create injector, see the following errors: 1) [Guice/JitDisabled]: Explicit bindings are required and FileMeta</td><td><a href="https://github.com/trinodb/trino/actions/runs/46858081262/job/143380603110">Dec 02</a></td></tr>
<tr><td>TestDeltaLakeConnectorTest.testMetastoreAfterDataManipulation</td><td style="text-align: right">1</td><td style="text-align: right">2</td><td style="text-align: right">1</td><td>plugin/trino-delta-lake</td><td>Expecting map: {"location"="s3://test-bucket-oj0crcwhk5/test_schema/test_cache_metastore22u10uips8-953a01af1e9e46fdaeca4</td><td><a href="https://github.com/trinodb/trino/actions/runs/46042944214/job/140655624079">Nov 27</a></td></tr>
<tr><td>TestMongoPrivileges.initializationError</td><td style="text-align: right">2</td><td style="text-align: right">2</td><td style="text-align: right">0</td><td>plugin/trino-mongodb</td><td>Timed out while waiting for a server that matches ReadPreferenceServerSelector{readPreference=primary}. Client view of c</td><td><a href="https://github.com/trinodb/trino/actions/runs/45208646304/job/137812228142">Nov 23</a></td></tr>
<tr><td>TestBigQueryAvroConnectorTest.testExecuteProcedure</td><td style="text-align: right">0</td><td style="text-align: right">1</td><td style="text-align: right">3</td><td>plugin/trino-bigquery</td><td>Multiple Failures (1 failure) -- failure 1 --Rows for query [CALL system.execute('INSERT INTO tpch.test_execute3vzc8laqt</td><td><a href="https://github.com/trinodb/trino/actions/runs/44583613834/job/135771637161">Nov 19</a></td></tr>
<tr><td>TestOracleConnectorTest.testInsertRowConcurrently</td><td style="text-align: right">1</td><td style="text-align: right">0</td><td style="text-align: right">2</td><td>plugin/trino-oracle</td><td>Wait timed out</td><td><a href="https://github.com/trinodb/trino/actions/runs/47276726993/job/144852960885">Dec 04</a></td></tr>
<tr><td>TestIcebergLocalConcurrentWrites.testConcurrentTruncateAndInserts</td><td style="text-align: right">1</td><td style="text-align: right">2</td><td style="text-align: right">0</td><td>plugin/trino-iceberg</td><td>Rows for query 20261201_165232_00503_j9ncm [SELECT * FROM test_concurrent_truncate_and_inserts_table_p2xpd1jp4u] do not </td><td><a href="https://github.com/trinodb/trino/actions/runs/46693105424/job/142807007646">Dec 01</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/52101da17b4357bdccaa3ec8cda41d074a7d6395/sql/tests/02-flaky-tests.sql)

## New test failures

Test classes whose tests started to fail in the last 7 days, after no failures in the 4 weeks before, in at least 2 changes. When many tests of a class fail from the same day, one change or an outside service broke them: find it, and fix or revert it.
Columns count as in the report above.

<table>
<thead>
<tr><th>Test class</th><th style="text-align: right">New failing tests</th><th>For example</th><th>First failed</th><th style="text-align: right">In master</th><th style="text-align: right">In PRs</th><th style="text-align: right">Retried</th><th>Latest error</th><th>Last failed</th></tr>
</thead>
<tbody>
<tr><td>TestCassandraTls</td><td style="text-align: right">2</td><td>testConnectorWithDefaultTrustAnchorsWithTrustedCertificateAuthority, testDefaultTrustAnchorsWithTrustedCertificateAuthority</td><td>Dec 02</td><td style="text-align: right">4</td><td style="text-align: right">8</td><td style="text-align: right">3</td><td>Error listing schemas for catalog cassandra_7: Could not reach any contact point, make sure you've provided valid addres</td><td><a href="https://github.com/trinodb/trino/actions/runs/47489131041/job/145578023396">Dec 05</a></td></tr>
<tr><td>TestExasolConnectorTest</td><td style="text-align: right">1</td><td>initializationError</td><td>Dec 04</td><td style="text-align: right">2</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td>Can't get Docker image: RemoteDockerImage(imageName=exadockerci4/docker-db:2025.1.8_dev_java_slc_only, imagePullPolicy=D</td><td><a href="https://github.com/trinodb/trino/actions/runs/47252004393/job/145029209843">Dec 04</a></td></tr>
<tr><td>TestExasolTypeMapping</td><td style="text-align: right">1</td><td>initializationError</td><td>Dec 04</td><td style="text-align: right">2</td><td style="text-align: right">5</td><td style="text-align: right">0</td><td>Can't get Docker image: RemoteDockerImage(imageName=exadockerci4/docker-db:2025.1.8_dev_java_slc_only, imagePullPolicy=D</td><td><a href="https://github.com/trinodb/trino/actions/runs/47252004393/job/145029209843">Dec 04</a></td></tr>
<tr><td>TestDruidTypeMapping</td><td style="text-align: right">2</td><td>initializationError, testLong</td><td>Dec 01</td><td style="text-align: right">0</td><td style="text-align: right">2</td><td style="text-align: right">1</td><td>line 1:15: Table 'druid.druid.test_bigintjdw01mnlg2' does not exist</td><td><a href="https://github.com/trinodb/trino/actions/runs/46866074926/job/143408704844">Dec 02</a></td></tr>
<tr><td>TestBigQueryAvroConnectorTest</td><td style="text-align: right">3</td><td>testCreateTable, testCreateTableAsSelectWithTableCommentSpecialCharacter, testRowFieldName</td><td>Dec 04</td><td style="text-align: right">2</td><td style="text-align: right">0</td><td style="text-align: right">1</td><td>Error encountered during execution. Retrying may solve the problem.</td><td><a href="https://github.com/trinodb/trino/actions/runs/47720786232/job/146308146368">Dec 07</a></td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/52101da17b4357bdccaa3ec8cda41d074a7d6395/sql/tests/03-new-failures.sql)

## Flaky jobs

Jobs that failed in the last 30 days and then passed on the same commit, in a re-run or in another run. Rate is such failures of all the runs of the job, and Time lost the runner time of the failed attempts; few failures are retried on the same commit, so the real rates are higher.
Attempts where more than 4 jobs failed like this are outages, and are left out. One chart character is one day (oldest on the left, a dot for none); open the latest failures to find the flaky test or step.

<pre><code>
                   Job                    | Flaky | Runs | Rate | Time lost |         Per day chart          |   Latest flaky failures   
------------------------------------------+-------+------+------+-----------+--------------------------------+---------------------------
 test (testing/trino-tests)               |    26 | 1391 | 1.9% | 11h 44m   | ▃▆█........██▃▃█▆▆.....▃...... | <a href="https://github.com/trinodb/trino/actions/runs/46680447374/job/142761305368">Dec 01 15:35</a> <a href="https://github.com/trinodb/trino/actions/runs/45588132725/job/139115842446">Nov 25 09:45</a> 
 build-pt                                 |     9 | 1914 | 0.5% | 46m 28s   | ..........▃.....█.....▃▃...... | <a href="https://github.com/trinodb/trino/actions/runs/46657829550/job/142679047622">Dec 01 13:35</a> <a href="https://github.com/trinodb/trino/actions/runs/46525240805/job/142224466326">Nov 30 22:15</a> 
 test (plugin/trino-hive)                 |     8 | 1268 | 0.6% | 2h 49m    | .▃▆▆▃....▃.......▃............ | <a href="https://github.com/trinodb/trino/actions/runs/45651471263/job/139337510446">Nov 25 16:11</a> <a href="https://github.com/trinodb/trino/actions/runs/44045324257/job/133910574269">Nov 17 08:18</a> 
 artifact-checks                          |     8 | 1842 | 0.4% | 40m 17s   | ................█.▃...▃▃...... | <a href="https://github.com/trinodb/trino/actions/runs/46599686554/job/142477523894">Dec 01 07:36</a> <a href="https://github.com/trinodb/trino/actions/runs/46475095730/job/142047462734">Nov 30 17:36</a> 
 test (plugin/trino-base-jdbc, plugin/... |     7 | 1402 | 0.5% | 1h 07m    | .▃█▆▃......................... | <a href="https://github.com/trinodb/trino/actions/runs/43197750832/job/131113654984">Nov 12 10:10</a> <a href="https://github.com/trinodb/trino/actions/runs/43046518360/job/130612694612">Nov 11 15:16</a> 
 test (lib/trino-filesystem-gcs, cloud... |     5 | 1233 | 0.4% | 19m 47s   | ................█............. | <a href="https://github.com/trinodb/trino/actions/runs/45404251019/job/138693364913">Nov 24 18:50</a>              
 test (plugin/trino-cassandra)            |     3 | 1164 | 0.3% | 34m 43s   | .........................█.... | <a href="https://github.com/trinodb/trino/actions/runs/47224767687/job/144676939518">Dec 03 23:11</a> <a href="https://github.com/trinodb/trino/actions/runs/47050746811/job/144064654082">Dec 03 06:38</a> 
 pt (SuiteIcebergVariants)                |     2 | 1302 | 0.2% | 53m 42s   | .........▃...............▃.... | <a href="https://github.com/trinodb/trino/actions/runs/47123183858/job/144317251223">Dec 03 14:15</a> <a href="https://github.com/trinodb/trino/actions/runs/44118445667/job/134167643895">Nov 17 15:55</a> 
 test (plugin/trino-delta-lake)           |     2 | 1322 | 0.2% | 43m 15s   | ▃.............▃............... | <a href="https://github.com/trinodb/trino/actions/runs/44984730084/job/137093095492">Nov 22 04:23</a> <a href="https://github.com/trinodb/trino/actions/runs/42520646379/job/128853568091">Nov 08 20:34</a> 
 test (plugin/trino-oracle)               |     2 | 1113 | 0.2% | 33m 12s   | ..▃.......................▃... | <a href="https://github.com/trinodb/trino/actions/runs/47376399653/job/145193642803">Dec 04 16:30</a> <a href="https://github.com/trinodb/trino/actions/runs/42726296593/job/129533377136">Nov 10 00:12</a> 
 pt (SuiteHive4)                          |     2 | 1334 | 0.1% | 32m 03s   | .......................▆...... | <a href="https://github.com/trinodb/trino/actions/runs/46707651544/job/142861946061">Dec 01 17:55</a> <a href="https://github.com/trinodb/trino/actions/runs/46683279600/job/142775906518">Dec 01 15:55</a> 
 test (plugin/trino-mongodb)              |     2 | 1163 | 0.2% | 21m 12s   | ▃..............▃.............. | <a href="https://github.com/trinodb/trino/actions/runs/45208646304/job/137812228142">Nov 23 15:46</a> <a href="https://github.com/trinodb/trino/actions/runs/42507546979/job/128813711051">Nov 08 17:59</a> 
 test (plugin/trino-elasticsearch)        |     2 | 1197 | 0.2% | 13m 33s   | ...........▃.▃................ | <a href="https://github.com/trinodb/trino/actions/runs/44914728561/job/136878187733">Nov 21 14:37</a> <a href="https://github.com/trinodb/trino/actions/runs/44468153644/job/135371404799">Nov 19 05:54</a> 
(13 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/52101da17b4357bdccaa3ec8cda41d074a7d6395/sql/tests/04-flaky-jobs.sql)

## Why CI jobs fail

Failed jobs of the `ci` workflow per week, by the cause in their error messages: █ tests (product test jobs included), ▓ compile errors and code checks, ▒ infrastructure (runners, downloads, containers), ░ timeouts, · other (mostly test jobs that failed without naming a test).
In pull requests most failures come from unfinished changes; in the merge queue and nightly runs the code already passed its checks, so failing tests there are flaky or broken. Jobs cancelled by a newer push or by another failed job are not counted, and the newest week is not complete.

<pre><code>
    Week    |       Runs of        | Failed runs | Failed jobs | Tests | Compile | Infra | Timeouts | Other |          Causes chart          
------------+----------------------+-------------+-------------+-------+---------+-------+----------+-------+--------------------------------
 2026-12-07 | merge queue, nightly |           1 |           1 | 100%  | 0%      | 0%    | 0%       | 0%    | ██████████████████████████████ 
 2026-12-07 | pull requests        |           1 |           1 | 100%  | 0%      | 0%    | 0%       | 0%    | ██████████████████████████████ 
 2026-11-30 | merge queue, nightly |          15 |          16 | 69%   | 13%     | 0%    | 19%      | 0%    | █████████████████████▓▓▓░░░░░░ 
 2026-11-30 | pull requests        |          91 |         185 | 36%   | 45%     | 1%    | 12%      | 6%    | ███████████▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░·· 
 2026-11-23 | merge queue, nightly |          49 |          55 | 73%   | 25%     | 2%    | 0%       | 0%    | ██████████████████████▓▓▓▓▓▓▓▒ 
 2026-11-23 | pull requests        |         122 |         308 | 44%   | 56%     | 0%    | 1%       | 0%    | █████████████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ 
 2026-11-16 | merge queue, nightly |          42 |          42 | 62%   | 14%     | 19%   | 0%       | 5%    | ███████████████████▓▓▓▓▒▒▒▒▒▒· 
 2026-11-16 | pull requests        |         142 |         497 | 20%   | 75%     | 2%    | 2%       | 0%    | ██████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░ 
 2026-11-09 | merge queue, nightly |          40 |          46 | 89%   | 7%      | 2%    | 2%       | 0%    | ███████████████████████████▓▓░ 
 2026-11-09 | pull requests        |         126 |         592 | 23%   | 64%     | 1%    | 2%       | 10%   | ███████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░··· 
 2026-11-02 | merge queue, nightly |          25 |          32 | 84%   | 0%      | 9%    | 6%       | 0%    | █████████████████████████▒▒▒░░ 
 2026-11-02 | pull requests        |         111 |         396 | 15%   | 67%     | 0%    | 3%       | 15%   | █████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓····· 
 2026-10-26 | merge queue, nightly |          42 |          42 | 81%   | 2%      | 17%   | 0%       | 0%    | ████████████████████████▓▒▒▒▒▒ 
 2026-10-26 | pull requests        |         148 |         771 | 10%   | 79%     | 1%    | 1%       | 9%    | ███▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓··· 
 2026-10-19 | merge queue, nightly |          45 |          53 | 42%   | 0%      | 55%   | 4%       | 0%    | ████████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░ 
 2026-10-19 | pull requests        |         138 |         580 | 10%   | 73%     | 5%    | 1%       | 10%   | ███▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒··· 
 2026-10-12 | merge queue, nightly |          38 |          42 | 83%   | 0%      | 5%    | 12%      | 0%    | █████████████████████████▒░░░░ 
 2026-10-12 | pull requests        |         100 |         265 | 32%   | 41%     | 2%    | 2%       | 22%   | ██████████▓▓▓▓▓▓▓▓▓▓▓▓▒······· 
 2026-10-05 | merge queue, nightly |          52 |          55 | 87%   | 2%      | 9%    | 2%       | 0%    | ██████████████████████████▓▒▒░ 
 2026-10-05 | pull requests        |         114 |         468 | 23%   | 48%     | 27%   | 2%       | 0%    | ███████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒▒▒▒▒▒░ 
 2026-09-28 | merge queue, nightly |          29 |          33 | 67%   | 0%      | 12%   | 18%      | 3%    | ████████████████████▒▒▒▒░░░░░· 
 2026-09-28 | pull requests        |         163 |         781 | 22%   | 66%     | 1%    | 2%       | 9%    | ██████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒··· 
 2026-09-21 | merge queue, nightly |          31 |          32 | 75%   | 0%      | 3%    | 19%      | 3%    | ███████████████████████░░░░░░· 
 2026-09-21 | pull requests        |         139 |         486 | 23%   | 51%     | 4%    | 6%       | 17%   | ███████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒░░····· 
 2026-09-14 | merge queue, nightly |         185 |         210 | 84%   | 9%      | 7%    | 0%       | 0%    | █████████████████████████▓▓▓▒▒ 
 2026-09-14 | pull requests        |         195 |        1468 | 12%   | 59%     | 6%    | 3%       | 20%   | ████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒░······ 
(26 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/52101da17b4357bdccaa3ec8cda41d074a7d6395/sql/tests/05-failure-categories.sql)

Generated on Mon Dec 07 06:21:10 UTC 2026
