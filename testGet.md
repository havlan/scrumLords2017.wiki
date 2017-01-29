####Vi har prioritert testingen av hele rute-funksjonaliterer, fra request til spørring med MySQL og tilbake. Derfor vil rapporten gi litt feil fremstilling, vi skilte rutingen fra selve metodene, rutene henvendte seg til metoder, som behandlet forespørselen.  

####Så selv om coverage ikke ser så bra ut, så tester vi alle get metoder gjennom å teste rutingen


####GENERERT MED ISTANBUL
<html lang="en">
<head>
    <title>Code coverage report for scrumLords2017/controllers</title>
    <meta charset="utf-8" />
    <link rel="stylesheet" href="..\..\prettify.css" />
    <link rel="stylesheet" href="..\..\base.css" />
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style type='text/css'>
        .coverage-summary .sorter {
            background-image: url(..\..\sort-arrow-sprite.png);
        }
    </style>
</head>
<body>
<div class='wrapper'>
  <div class='pad1'>
    <h1>
      All files scrumLords2017/controllers
    </h1>
    <div class='clearfix'>
      <div class='fl pad1y space-right2'>
        <span class="strong">48.13% </span>
        <span class="quiet">Statements</span>
        <span class='fraction'>116/241</span>
      </div>
      <div class='fl pad1y space-right2'>
        <span class="strong">25% </span>
        <span class="quiet">Branches</span>
        <span class='fraction'>6/24</span>
      </div>
      <div class='fl pad1y space-right2'>
        <span class="strong">7.37% </span>
        <span class="quiet">Functions</span>
        <span class='fraction'>7/95</span>
      </div>
      <div class='fl pad1y space-right2'>
        <span class="strong">48.13% </span>
        <span class="quiet">Lines</span>
        <span class='fraction'>116/241</span>
      </div>
    </div>
  </div>
  <div class='status-line low'></div>
<div class="pad1">
<table class="coverage-summary">
<thead>
<tr>
   <th data-col="file" data-fmt="html" data-html="true" class="file">File</th>
   <th data-col="pic" data-type="number" data-fmt="html" data-html="true" class="pic"></th>
   <th data-col="statements" data-type="number" data-fmt="pct" class="pct">Statements</th>
   <th data-col="statements_raw" data-type="number" data-fmt="html" class="abs"></th>
   <th data-col="branches" data-type="number" data-fmt="pct" class="pct">Branches</th>
   <th data-col="branches_raw" data-type="number" data-fmt="html" class="abs"></th>
   <th data-col="functions" data-type="number" data-fmt="pct" class="pct">Functions</th>
   <th data-col="functions_raw" data-type="number" data-fmt="html" class="abs"></th>
   <th data-col="lines" data-type="number" data-fmt="pct" class="pct">Lines</th>
   <th data-col="lines_raw" data-type="number" data-fmt="html" class="abs"></th>
</tr>
</thead>
<tbody><tr>
	<td class="file high" data-value="configRoute.js">configRoute.js</a></td>
	<td data-value="89.17" class="pic high"><div class="chart"><div class="cover-fill" style="width: 89%;"></div><div class="cover-empty" style="width:11%;"></div></div></td>
	<td data-value="89.17" class="pct high">89.17%</td>
	<td data-value="120" class="abs high">107/120</td>
	<td data-value="30" class="pct low">30%</td>
	<td data-value="20" class="abs low">6/20</td>
	<td data-value="62.5" class="pct medium">62.5%</td>
	<td data-value="8" class="abs medium">5/8</td>
	<td data-value="89.17" class="pct high">89.17%</td>
	<td data-value="120" class="abs high">107/120</td>
	</tr>

<tr>
	<td class="file low" data-value="delReq.js">delReq.js</a></td>
	<td data-value="18.18" class="pic low"><div class="chart"><div class="cover-fill" style="width: 18%;"></div><div class="cover-empty" style="width:82%;"></div></div></td>
	<td data-value="18.18" class="pct low">18.18%</td>
	<td data-value="11" class="abs low">2/11</td>
	<td data-value="0" class="pct low">0%</td>
	<td data-value="2" class="abs low">0/2</td>
	<td data-value="0" class="pct low">0%</td>
	<td data-value="7" class="abs low">0/7</td>
	<td data-value="18.18" class="pct low">18.18%</td>
	<td data-value="11" class="abs low">2/11</td>
	</tr>

<tr>
	<td class="file low" data-value="getReq.js">getReq.js</a></td>
	<td data-value="8.47" class="pic low"><div class="chart"><div class="cover-fill" style="width: 8%;"></div><div class="cover-empty" style="width:92%;"></div></div></td>
	<td data-value="8.47" class="pct low">8.47%</td>
	<td data-value="59" class="abs low">5/59</td>
	<td data-value="0" class="pct low">0%</td>
	<td data-value="2" class="abs low">0/2</td>
	<td data-value="3.64" class="pct low">3.64%</td>
	<td data-value="55" class="abs low">2/55</td>
	<td data-value="8.47" class="pct low">8.47%</td>
	<td data-value="59" class="abs low">5/59</td>
	</tr>

<tr>
	<td class="file low" data-value="postReq.js">postReq.js</a></td>
	<td data-value="3.92" class="pic low"><div class="chart"><div class="cover-fill" style="width: 3%;"></div><div class="cover-empty" style="width:97%;"></div></div></td>
	<td data-value="3.92" class="pct low">3.92%</td>
	<td data-value="51" class="abs low">2/51</td>
	<td data-value="100" class="pct high">100%</td>
	<td data-value="0" class="abs high">0/0</td>
	<td data-value="0" class="pct low">0%</td>
	<td data-value="25" class="abs low">0/25</td>
	<td data-value="3.92" class="pct low">3.92%</td>
	<td data-value="51" class="abs low">2/51</td>
	</tr>

</tbody>
</table>
</div><div class='push'></div><!-- for sticky footer -->
</div><!-- /wrapper -->
<div class='footer quiet pad2 space-top1 center small'>
  Code coverage
  generated by <a href="http://istanbul-js.org/" target="_blank">istanbul</a> at Sun Jan 29 2017 20:56:46 GMT+0100 (Vest-Europa (normaltid))
</div>
</div>
<script src="..\..\prettify.js"></script>
<script>
window.onload = function () {
        if (typeof prettyPrint === 'function') {
            prettyPrint();
        }
};
</script>
<script src="..\..\sorter.js"></script>
</body>
</html>
