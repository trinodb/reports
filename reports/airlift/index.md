---
title: Airlift
---

## Activity per repository

Pull requests and issues of people in the libraries of airlift, which Trino is built on, in the last 12 months, what is open now, and the median time until another person commented or reviewed a pull request. Pull requests of bots, like dependency updates, are counted on their own.
A repository with many open pull requests or issues, or a slow first response, needs more maintainers; ask for help in #dev on the Trino Slack.

<pre><code>
  Repository   | People | PRs | Merged | First response | Open PRs | Issues | Open issues | Bot PRs / open | PRs per month, 24 months chart 
---------------+--------+-----+--------+----------------+----------+--------+-------------+----------------+--------------------------------
 airlift       |     50 | 348 |    265 | 6h 05m         |       72 |     13 |          67 | 249 / 0        | ▃▄▃▁▁▁▂▂▄▄▄▅▆▃█▁▄█▅▃▅▄▆▁       
 regulator     |      4 | 291 |    283 | 13d 7h         |        3 |      1 |           1 | 0 / 0          | ..................▁.▁▃█▁       
 aircompressor |     37 |  53 |     39 | 16h 28m        |       12 |     12 |          24 | 67 / 0         | ..▁▁.▂.....▅▂▅▁.▁▂▂.▅█▄▂       
 airbase       |     12 |  36 |     32 | 15m 10s        |        4 |     11 |          13 | 416 / 0        | ▁▂▂.▁▁█▅▂▆▁▁▅.▂▃▅▅▁▅▂▅▁▁       
 airstyle      |      5 |  26 |     26 | 9h 40m         |        0 |      2 |           1 | 0 / 0          | ................█▁▁.....       
 slice         |     10 |  26 |     20 | 5h 26m         |        6 |      0 |           1 | 0 / 0          | .▂...▄.▂....▄▃█▃..▃▂▃▃▇▂       
 launcher      |     11 |  16 |     12 | 52m 34s        |        0 |      0 |           0 | 35 / 1         | ▂▄.▄.▄.▂▄▇▄▂.▄.▂.▂▄█▂▄▂.       
 zest          |      7 |  15 |      9 | 21h 43m        |        6 |      0 |           0 | 35 / 0         | ...................▃▁█.▃       
 vthreadtime   |      4 |   9 |      7 | 1d 13h         |        0 |      1 |           0 | 42 / 0         | ..................▂..██.       
 provisio      |      7 |   9 |      9 | 1h 30m         |        0 |      0 |          10 | 45 / 3         | ................▃▆█..▃▆.       
 classfile     |      2 |   7 |      4 |                |        3 |      0 |           0 | 20 / 3         | ....................▂.█▂       
(11 rows)
</code></pre>
[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/airlift/01-activity.sql)

## Open pull requests

Pull requests of people that aren't drafts, at most 8 per repository: approved ones first, because they only need a merge, then the ones without any response, oldest first, and then the ones that waited the longest since another person last commented or reviewed. Without commits, it doesn't show whether the author pushed changes since then.
Merge or close approved pull requests, answer the ones without a response, and ask the authors of the others whether they still work on them.

<table>
<thead>
<tr><th>Repository</th><th>PR</th><th>Title</th><th>Author</th><th>Open for</th><th>Review</th><th>Last response</th></tr>
</thead>
<tbody>
<tr><td>airbase</td><td><a href="https://github.com/airlift/airbase/pull/270">#270</a></td><td>Docker container builder/publish for Airlift</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>1946d 3h</td><td>no response</td><td></td></tr>
<tr><td>airbase</td><td><a href="https://github.com/airlift/airbase/pull/394">#394</a></td><td>Load junit-extensions for surefire tests</td><td><a href="https://github.com/findepi">findepi</a></td><td>1032d 17h</td><td>commented</td><td>367d 20h</td></tr>
<tr><td>airbase</td><td><a href="https://github.com/airlift/airbase/pull/1350">#1350</a></td><td>Move checkstyle cache to project root directory</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>99d 15h</td><td>commented</td><td>94d 17h</td></tr>
<tr><td>airbase</td><td><a href="https://github.com/airlift/airbase/pull/1409">#1409</a></td><td>Add dependabot cooldown</td><td><a href="https://github.com/findepi">findepi</a></td><td>49d 22h</td><td>changes requested</td><td>49d 15h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/155">#155</a></td><td>Add zlib decompressor</td><td><a href="https://github.com/electrum">electrum</a></td><td>1494d 7h</td><td>approved</td><td>709d 4h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/394">#394</a></td><td>Remove bundled PPC64LE native libraries</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>38d 11h</td><td>approved</td><td>15d 9h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/142">#142</a></td><td>Add support for LZ4 frame format</td><td><a href="https://github.com/findepi">findepi</a></td><td>1696d 14h</td><td>no response</td><td></td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/302">#302</a></td><td>Fix out-of-bounds read in ZstdIncrementalFrameDecompressor</td><td><a href="https://github.com/Marcono1234">Marcono1234</a></td><td>536d 16h</td><td>no response</td><td></td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/399">#399</a></td><td>[1/4] Fix compression buffer safety and resource lifetimes</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>36d 11h</td><td>no response</td><td></td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/400">#400</a></td><td>[2/4] Allow safepoints during long native codec and hash calls</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>36d 11h</td><td>no response</td><td></td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/401">#401</a></td><td>[3/4] Reuse staging buffers and avoid copies for simple heap blocks</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>36d 11h</td><td>no response</td><td></td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/pull/305">#305</a></td><td>Extend validation for user-provided `MemorySegment`</td><td><a href="https://github.com/Marcono1234">Marcono1234</a></td><td>363d 4h</td><td>commented</td><td>165d 13h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/566">#566</a></td><td>Update to Takari lifecycle</td><td><a href="https://github.com/electrum">electrum</a></td><td>3335d 10h</td><td>approved</td><td>3323d 7h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/843">#843</a></td><td>Add additional JAX-RS tests</td><td><a href="https://github.com/electrum">electrum</a></td><td>2409d 11h</td><td>approved</td><td>1852d 7h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/1207">#1207</a></td><td>Config option to enable setting IP_TOS on the http client socket</td><td><a href="https://github.com/wenjianhn">wenjianhn</a></td><td>893d 17h</td><td>approved</td><td>849d 15h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/1165">#1165</a></td><td>Fix HTTP request builder setHeader case sensitivity</td><td><a href="https://github.com/findepi">findepi</a></td><td>930d 20h</td><td>approved</td><td>765d 20h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/2031">#2031</a></td><td>Fix exception on empty TabularData, allow CompositeData in MetricsC...</td><td><a href="https://github.com/gertjanal">gertjanal</a></td><td>153d 11h</td><td>approved</td><td>129d 9h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/2227">#2227</a></td><td>Add AsyncBodyGenerator to HTTP client</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>21d 13h</td><td>approved</td><td>20d 21h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/2230">#2230</a></td><td>Log response size in HTTP client request log</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>17d 13h</td><td>approved</td><td>17d 12h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/pull/2232">#2232</a></td><td>Send JAX-RS responses in a single write</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>17d 12h</td><td>approved</td><td>8d 19h</td></tr>
<tr><td>classfile</td><td><a href="https://github.com/airlift/classfile/pull/21">#21</a></td><td>Add CompiledUnit rebind for bound constants</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>11d 5h</td><td>no response</td><td></td></tr>
<tr><td>classfile</td><td><a href="https://github.com/airlift/classfile/pull/25">#25</a></td><td>Split block runs that share scratch locals</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>10d 9h</td><td>no response</td><td></td></tr>
<tr><td>classfile</td><td><a href="https://github.com/airlift/classfile/pull/27">#27</a></td><td>Split oversized methods into continuation chunks</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>15h 17m</td><td>no response</td><td></td></tr>
<tr><td>regulator</td><td><a href="https://github.com/airlift/regulator/pull/291">#291</a></td><td>Avoid per-pattern allocation in PrefilterTree</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>12h 47m</td><td>no response</td><td></td></tr>
<tr><td>slice</td><td><a href="https://github.com/airlift/slice/pull/193">#193</a></td><td>Improve hashing performance</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>245d 10h</td><td>approved</td><td>245d 9h</td></tr>
<tr><td>slice</td><td><a href="https://github.com/airlift/slice/pull/196">#196</a></td><td>Speed up Slice search, UTF-8 case conversion, and trims</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>144d 7h</td><td>no response</td><td></td></tr>
<tr><td>slice</td><td><a href="https://github.com/airlift/slice/pull/173">#173</a></td><td>Move Slice to use MemorySegment</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>885d 16h</td><td>commented</td><td>885d 1h</td></tr>
<tr><td>slice</td><td><a href="https://github.com/airlift/slice/pull/206">#206</a></td><td>Optimize SliceUtf8 continuation-byte counting for AArch64 / Graviton</td><td><a href="https://github.com/wendigo">wendigo</a></td><td>9d 11h</td><td>commented</td><td>8d 18h</td></tr>
<tr><td>zest</td><td><a href="https://github.com/airlift/zest/pull/36">#36</a></td><td>Add binder attributes set with Guice.withAttribute</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>38d 18h</td><td>no response</td><td></td></tr>
<tr><td>zest</td><td><a href="https://github.com/airlift/zest/pull/38">#38</a></td><td>Add @EmptyIfUnbound for optional injection of unbound types</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>33d 20h</td><td>no response</td><td></td></tr>
<tr><td>zest</td><td><a href="https://github.com/airlift/zest/pull/34">#34</a></td><td>Add @BoundFor, a binding qualifier that takes a class</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>38d 19h</td><td>commented</td><td>38d 18h</td></tr>
<tr><td>zest</td><td><a href="https://github.com/airlift/zest/pull/33">#33</a></td><td>Add Binder.rebind() for replacing an existing binding</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>38d 20h</td><td>commented</td><td>38d 17h</td></tr>
<tr><td>zest</td><td><a href="https://github.com/airlift/zest/pull/32">#32</a></td><td>Add DynamicProvider, a provider with an injected @Provides method</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>38d 21h</td><td>commented</td><td>37d 10h</td></tr>
<tr><td>zest</td><td><a href="https://github.com/airlift/zest/pull/35">#35</a></td><td>Add Binder.asSingleton() and SingletonModule</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>38d 19h</td><td>commented</td><td>35d 11h</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/airlift/02-open-pull-requests.sql)

## Issues without an answer

Issues of people opened in the last 12 months that are still open and that no other person commented on, at most 8 per repository, oldest first. Older ones are counted in "Activity per repository".
An answer, even a question or a label, tells the reporter that someone read it. Close the ones that are fixed or can't be reproduced.

<table>
<thead>
<tr><th>Repository</th><th>Issue</th><th>Title</th><th>Author</th><th>Open for</th></tr>
</thead>
<tbody>
<tr><td>airbase</td><td><a href="https://github.com/airlift/airbase/issues/1120">#1120</a></td><td>Add checkstyle rule CommentsIndentation</td><td><a href="https://github.com/electrum">electrum</a></td><td>274d 22h</td></tr>
<tr><td>airbase</td><td><a href="https://github.com/airlift/airbase/issues/1177">#1177</a></td><td>Add additional check style rules</td><td><a href="https://github.com/electrum">electrum</a></td><td>222d 11h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/issues/432">#432</a></td><td>zstd decoder: Huffman table is not reset between frames</td><td><a href="https://github.com/whilo">whilo</a></td><td>2d 3h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/issues/433">#433</a></td><td>zstd decoders throw raw ArithmeticException / IllegalStateException / ArrayIn...</td><td><a href="https://github.com/whilo">whilo</a></td><td>2d 3h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/issues/434">#434</a></td><td>zstd compressor: latent output-limit and fallback gaps (SequenceEncoder limit...</td><td><a href="https://github.com/whilo">whilo</a></td><td>2d 3h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/airlift/aircompressor/issues/435">#435</a></td><td>zstd compressor: Huffman sort keeps symbol 0x00 at the front, costing compres...</td><td><a href="https://github.com/whilo">whilo</a></td><td>2d 3h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/issues/1887">#1887</a></td><td>Inconsistent http-client documentation</td><td><a href="https://github.com/shivamvishal">shivamvishal</a></td><td>239d 19h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/issues/2021">#2021</a></td><td>[MCP] 2026 protocol</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td>159d 23h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/airlift/airlift/issues/2273">#2273</a></td><td>Reset pooled HTTP connections after transport failures</td><td><a href="https://github.com/giggsoff">giggsoff</a></td><td>2d 15h</td></tr>
<tr><td>airstyle</td><td><a href="https://github.com/airlift/airstyle/issues/28">#28</a></td><td>Unused import is kept when its name appears elsewhere in the file</td><td><a href="https://github.com/findepi">findepi</a></td><td>43d 20h</td></tr>
<tr><td>regulator</td><td><a href="https://github.com/airlift/regulator/issues/290">#290</a></td><td>FilteredRe2 allocates memory for every pattern on each call</td><td><a href="https://github.com/adamczarkowski">adamczarkowski</a></td><td>14h 37m</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/airlift/03-unanswered-issues.sql)

## First-time contributors

People whose first pull request to a repository was opened in the last 12 months, newest first, what happened to it, and how long it waited for a first response.
A quick first response keeps new people coming back. Thank them, and point them to issues they could help with next.

<table>
<thead>
<tr><th>Repository</th><th>Author</th><th>First PR</th><th>Opened</th><th>State</th><th>First response</th></tr>
</thead>
<tbody>
<tr><td>aircompressor</td><td><a href="https://github.com/whilo">whilo</a></td><td><a href="https://github.com/airlift/aircompressor/pull/431">#431</a></td><td>2026-12-02</td><td>merged</td><td>1d 11h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/giggsoff">giggsoff</a></td><td><a href="https://github.com/airlift/airlift/pull/2274">#2274</a></td><td>2026-12-01</td><td>closed</td><td>none</td></tr>
<tr><td>classfile</td><td><a href="https://github.com/wendigo">wendigo</a></td><td><a href="https://github.com/airlift/classfile/pull/21">#21</a></td><td>2026-11-23</td><td>open</td><td>none yet</td></tr>
<tr><td>regulator</td><td><a href="https://github.com/wendigo">wendigo</a></td><td><a href="https://github.com/airlift/regulator/pull/289">#289</a></td><td>2026-11-22</td><td>draft</td><td>11d 1h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/2748109647">2748109647</a></td><td><a href="https://github.com/airlift/airlift/pull/2258">#2258</a></td><td>2026-11-21</td><td>open</td><td>none yet</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/2748109647">2748109647</a></td><td><a href="https://github.com/airlift/aircompressor/pull/412">#412</a></td><td>2026-11-13</td><td>open</td><td>3d 19h</td></tr>
<tr><td>slice</td><td><a href="https://github.com/a-narsudinov">a-narsudinov</a></td><td><a href="https://github.com/airlift/slice/pull/202">#202</a></td><td>2026-11-04</td><td>closed</td><td>7h 28m</td></tr>
<tr><td>zest</td><td><a href="https://github.com/Randgalt">Randgalt</a></td><td><a href="https://github.com/airlift/zest/pull/32">#32</a></td><td>2026-10-26</td><td>open</td><td>1d 10h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/motsc">motsc</a></td><td><a href="https://github.com/airlift/airlift/pull/2199">#2199</a></td><td>2026-10-25</td><td>closed</td><td>none</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/dajiaohuang">dajiaohuang</a></td><td><a href="https://github.com/airlift/aircompressor/pull/391">#391</a></td><td>2026-10-23</td><td>merged</td><td>3d 1h</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/PHJ2000">PHJ2000</a></td><td><a href="https://github.com/airlift/aircompressor/pull/390">#390</a></td><td>2026-10-22</td><td>closed</td><td>none</td></tr>
<tr><td>slice</td><td><a href="https://github.com/PHJ2000">PHJ2000</a></td><td><a href="https://github.com/airlift/slice/pull/200">#200</a></td><td>2026-10-22</td><td>merged</td><td>1d 1h</td></tr>
<tr><td>vthreadtime</td><td><a href="https://github.com/wendigo">wendigo</a></td><td><a href="https://github.com/airlift/vthreadtime/pull/29">#29</a></td><td>2026-10-21</td><td>merged</td><td>1d 22h</td></tr>
<tr><td>launcher</td><td><a href="https://github.com/Dith3r">Dith3r</a></td><td><a href="https://github.com/airlift/launcher/pull/68">#68</a></td><td>2026-10-19</td><td>merged</td><td>25m 22s</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/filowsky">filowsky</a></td><td><a href="https://github.com/airlift/airlift/pull/2192">#2192</a></td><td>2026-10-19</td><td>open</td><td>3h 48m</td></tr>
<tr><td>aircompressor</td><td><a href="https://github.com/nineinchnick">nineinchnick</a></td><td><a href="https://github.com/airlift/aircompressor/pull/385">#385</a></td><td>2026-10-16</td><td>merged</td><td>8m 10s</td></tr>
<tr><td>regulator</td><td><a href="https://github.com/electrum">electrum</a></td><td><a href="https://github.com/airlift/regulator/pull/11">#11</a></td><td>2026-10-08</td><td>closed</td><td>13d 7h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/vinzee">vinzee</a></td><td><a href="https://github.com/airlift/airlift/pull/2176">#2176</a></td><td>2026-10-05</td><td>open</td><td>56d 13h</td></tr>
<tr><td>launcher</td><td><a href="https://github.com/losipiuk">losipiuk</a></td><td><a href="https://github.com/airlift/launcher/pull/66">#66</a></td><td>2026-10-05</td><td>closed</td><td>52m 34s</td></tr>
<tr><td>classfile</td><td><a href="https://github.com/dain">dain</a></td><td><a href="https://github.com/airlift/classfile/pull/1">#1</a></td><td>2026-09-21</td><td>merged</td><td>none</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/arimu1">arimu1</a></td><td><a href="https://github.com/airlift/airlift/pull/2132">#2132</a></td><td>2026-09-13</td><td>open</td><td>none yet</td></tr>
<tr><td>slice</td><td><a href="https://github.com/arimu1">arimu1</a></td><td><a href="https://github.com/airlift/slice/pull/197">#197</a></td><td>2026-08-29</td><td>merged</td><td>none</td></tr>
<tr><td>zest</td><td><a href="https://github.com/wendigo">wendigo</a></td><td><a href="https://github.com/airlift/zest/pull/1">#1</a></td><td>2026-08-20</td><td>merged</td><td>4d 2h</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/niteshy">niteshy</a></td><td><a href="https://github.com/airlift/airlift/pull/2100">#2100</a></td><td>2026-08-17</td><td>open</td><td>10h 43m</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/cragkhit">cragkhit</a></td><td><a href="https://github.com/airlift/airlift/pull/2086">#2086</a></td><td>2026-08-01</td><td>closed</td><td>none</td></tr>
<tr><td>airlift</td><td><a href="https://github.com/hank199599">hank199599</a></td><td><a href="https://github.com/airlift/airlift/pull/2085">#2085</a></td><td>2026-08-01</td><td>merged</td><td>2d 4h</td></tr>
<tr><td>provisio</td><td><a href="https://github.com/mkuthan">mkuthan</a></td><td><a href="https://github.com/airlift/provisio/pull/178">#178</a></td><td>2026-07-31</td><td>merged</td><td>1h 30m</td></tr>
<tr><td>vthreadtime</td><td><a href="https://github.com/dain">dain</a></td><td><a href="https://github.com/airlift/vthreadtime/pull/1">#1</a></td><td>2026-07-30</td><td>merged</td><td>1d 13h</td></tr>
<tr><td>airstyle</td><td><a href="https://github.com/dain">dain</a></td><td><a href="https://github.com/airlift/airstyle/pull/27">#27</a></td><td>2026-07-26</td><td>merged</td><td>10m 44s</td></tr>
<tr><td>regulator</td><td><a href="https://github.com/dain">dain</a></td><td><a href="https://github.com/airlift/regulator/pull/1">#1</a></td><td>2026-07-25</td><td>merged</td><td>none</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/airlift/04-first-time-contributors.sql)

## Who reviews

People who reviewed or commented on pull requests of other people in the last 12 months, per repository, and the share of reviewed pull requests the top reviewer saw.
When one person reviews almost everything, the repository stops when they're away. Reviews from people who use a library count too: ask them to review.

<table>
<thead>
<tr><th>Repository</th><th style="text-align: right">Reviewed PRs</th><th style="text-align: right">Reviewers</th><th>Seen by the top reviewer</th><th>Top reviewers (PRs)</th></tr>
</thead>
<tbody>
<tr><td>airlift</td><td style="text-align: right">318</td><td style="text-align: right">29</td><td>44%</td><td>wendigo (140), findepi (52), Randgalt (51), electrum (45)</td></tr>
<tr><td>aircompressor</td><td style="text-align: right">46</td><td style="text-align: right">19</td><td>48%</td><td>electrum (22), dain (12), wendigo (11), raunaqmorarka (3)</td></tr>
<tr><td>airbase</td><td style="text-align: right">35</td><td style="text-align: right">9</td><td>60%</td><td>wendigo (21), findepi (11), electrum (4), martint (3)</td></tr>
<tr><td>slice</td><td style="text-align: right">24</td><td style="text-align: right">7</td><td>42%</td><td>dain (10), electrum (7), wendigo (5), findepi (3)</td></tr>
<tr><td>launcher</td><td style="text-align: right">13</td><td style="text-align: right">7</td><td>69%</td><td>findepi (9), martint (3), wendigo (3), electrum (1)</td></tr>
<tr><td>zest</td><td style="text-align: right">13</td><td style="text-align: right">6</td><td>31%</td><td>dain (4), jvanzyl (4), wendigo (3), electrum (2)</td></tr>
<tr><td>vthreadtime</td><td style="text-align: right">7</td><td style="text-align: right">4</td><td>57%</td><td>dain (4), raunaqmorarka (2), wendigo (2), electrum (1)</td></tr>
<tr><td>provisio</td><td style="text-align: right">6</td><td style="text-align: right">3</td><td>83%</td><td>wendigo (5), jvanzyl (1), mosabua (1)</td></tr>
<tr><td>airstyle</td><td style="text-align: right">4</td><td style="text-align: right">1</td><td>100%</td><td>electrum (4)</td></tr>
<tr><td>regulator</td><td style="text-align: right">2</td><td style="text-align: right">1</td><td>100%</td><td>dain (2)</td></tr>
</tbody>
</table>

[query](https://github.com/trinodb/reports/blob/e49ee4e488827edf71e26b0c59eafe797cf2c255/sql/airlift/05-reviewers.sql)

Generated on Fri Dec 04 06:16:19 UTC 2026
