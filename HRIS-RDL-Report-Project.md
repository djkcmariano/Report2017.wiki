<html>
<body>
<!--StartFragment--><h1 data-start="205" data-end="230">HRIS RDL Report Project</h1>
<h2 data-start="232" data-end="255"><strong data-start="235" data-end="255">Project Overview</strong></h2>
<p data-start="256" data-end="357">This project contains all <strong data-start="282" data-end="298">HRIS reports</strong> in <strong data-start="302" data-end="316">RDL format</strong>, created using <strong data-start="332" data-end="354">Visual Studio 2017</strong>.</p>
<ul data-start="358" data-end="529">
<li data-start="358" data-end="389">
<p data-start="360" data-end="389"><strong data-start="360" data-end="376">Report type:</strong> RDL (SSRS)</p>
</li>
<li data-start="390" data-end="424">
<p data-start="392" data-end="424"><strong data-start="392" data-end="414">Shared datasource:</strong> <code data-start="415" data-end="422">dsRpt</code></p>
</li>
<li data-start="425" data-end="529">
<p data-start="427" data-end="453"><strong data-start="427" data-end="451">Dataset conventions:</strong></p>
<ul data-start="456" data-end="529">
<li data-start="456" data-end="486">
<p data-start="458" data-end="486"><code data-start="458" data-end="462">ds</code> → main report dataset</p>
</li>
<li data-start="489" data-end="529">
<p data-start="491" data-end="529"><code data-start="491" data-end="496">ds1</code>, <code data-start="498" data-end="503">ds2</code>, … → subreport datasets</p>
</li>
</ul>
</li>
</ul>
<p data-start="531" data-end="647"><strong data-start="531" data-end="543">Purpose:</strong> Centralized reporting for HRIS, including payroll, attendance, leave balances, and other HR operations.</p>
<hr data-start="649" data-end="652">
<h2 data-start="654" data-end="679"><strong data-start="657" data-end="679">Project Guidelines</strong></h2>
<ul data-start="680" data-end="1000">
<li data-start="680" data-end="759">
<p data-start="682" data-end="759">All reports use the <strong data-start="702" data-end="731">shared datasource <code data-start="722" data-end="729">dsRpt</code></strong>; no embedded connections.</p>
</li>
<li data-start="760" data-end="852">
<p data-start="762" data-end="852"><strong data-start="762" data-end="776">Subreports</strong> use separate datasets (<code data-start="800" data-end="805">ds1</code>, <code data-start="807" data-end="812">ds2</code>, …), while the main report uses <code data-start="845" data-end="849">ds</code>.</p>
</li>
<li data-start="853" data-end="925">
<p data-start="855" data-end="925">SQL logic should be kept in <strong data-start="883" data-end="904">stored procedures</strong> whenever possible.</p>
</li>
<li data-start="926" data-end="1000">
<p data-start="928" data-end="1000">Report <strong data-start="935" data-end="949">parameters</strong> must be clearly defined and consistently mapped.</p>
</li>
</ul>
<hr data-start="1002" data-end="1005">
<h2 data-start="1007" data-end="1022"><strong data-start="1010" data-end="1022">Datasets</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Dataset Name | Purpose | Notes
-- | -- | --
ds | Main report dataset | Always used in main reports. Contains primary data for the report.
ds1 | Subreport dataset 1 | Used for subreports; parameters must be mapped from main report.
ds2 | Subreport dataset 2 | Additional subreport dataset, optional. Follow naming convention for consistency.

</div></div>
<blockquote data-start="1408" data-end="1494">
<p data-start="1410" data-end="1494"><strong data-start="1410" data-end="1419">Note:</strong> Additional subreport datasets should follow the pattern <code data-start="1476" data-end="1481">ds3</code>, <code data-start="1483" data-end="1488">ds4</code>, etc.</p>
</blockquote>
<hr data-start="1496" data-end="1499">
<h2 data-start="1501" data-end="1525"><strong data-start="1504" data-end="1525">Report Parameters</strong></h2>
<ul data-start="1526" data-end="1801">
<li data-start="1526" data-end="1559">
<p data-start="1528" data-end="1559">Use clear, descriptive names.</p>
</li>
<li data-start="1560" data-end="1726">
<p data-start="1562" data-end="1580">Common examples:</p>
<ul data-start="1583" data-end="1726">
<li data-start="1583" data-end="1633">
<p data-start="1585" data-end="1633"><code data-start="1585" data-end="1598">@EmployeeID</code> → filter for a specific employee</p>
</li>
<li data-start="1636" data-end="1672">
<p data-start="1638" data-end="1672"><code data-start="1638" data-end="1646">@Month</code> → monthly report filter</p>
</li>
<li data-start="1675" data-end="1726">
<p data-start="1677" data-end="1726"><code data-start="1677" data-end="1684">@Year</code> → yearly reports (e.g., 13th month pay)</p>
</li>
</ul>
</li>
<li data-start="1727" data-end="1801">
<p data-start="1729" data-end="1801">Ensure subreport parameters are correctly mapped from the main report.</p>
</li>
</ul>
<hr data-start="1803" data-end="1806">
<h2 data-start="1808" data-end="1829"><strong data-start="1811" data-end="1829">Best Practices</strong></h2>
<ol data-start="1830" data-end="2174">
<li data-start="1830" data-end="1880">
<p data-start="1833" data-end="1880">Always use the <strong data-start="1848" data-end="1877">shared datasource <code data-start="1868" data-end="1875">dsRpt</code></strong>.</p>
</li>
<li data-start="1881" data-end="1926">
<p data-start="1884" data-end="1926">Keep SQL logic in <strong data-start="1902" data-end="1923">stored procedures</strong>.</p>
</li>
<li data-start="1927" data-end="2000">
<p data-start="1930" data-end="2000">Maintain consistent naming for datasets, parameters, and subreports.</p>
</li>
<li data-start="2001" data-end="2058">
<p data-start="2004" data-end="2058">Test all reports in Visual Studio before deployment.</p>
</li>
<li data-start="2001" data-end="2058">
<p data-start="2004" data-end="2058">Change rdl to rdlc before deployment.</p>
</li>
<li data-start="2059" data-end="2129">
<p data-start="2062" data-end="2129">Include screenshots for complex layouts or groupings, if helpful.</p>
</li>
<li data-start="2130" data-end="2174">
<p data-start="2133" data-end="2174">Track changes using <strong data-start="2153" data-end="2171">GitHub commits</strong>.</p>
</li>
</ol>
<hr data-start="2176" data-end="2179">
<h2 data-start="2181" data-end="2198"><strong data-start="2184" data-end="2198">Deployment</strong></h2>
<ul data-start="2199" data-end="2431">
<li data-start="2199" data-end="2243">
<p data-start="2201" data-end="2243">Deploy RDL files to the <strong data-start="2225" data-end="2240">SSRS server</strong>.</p>
</li>
<li data-start="2244" data-end="2300">
<p data-start="2246" data-end="2300">Use the <strong data-start="2254" data-end="2283">shared datasource <code data-start="2274" data-end="2281">dsRpt</code></strong> on the server.</p>
</li>
<li data-start="2301" data-end="2378">
<p data-start="2303" data-end="2378">Subreport datasets (<code data-start="2323" data-end="2328">ds1</code>, <code data-start="2330" data-end="2335">ds2</code>, …) do not require separate datasources.</p>
</li>
<li data-start="2379" data-end="2431">
<p data-start="2381" data-end="2431">Verify all parameter mappings during deployment.</p></li></ul><!--EndFragment-->
</body>
</html>