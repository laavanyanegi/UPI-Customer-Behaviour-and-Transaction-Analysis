<h1>UPI Customer Behaviour &amp; Transaction Analysis</h1>
<p><strong>Title</strong>: SchnellPe &mdash; UPI Customer Behaviour &amp; Transaction Analysis<br /><strong>Project</strong>: Product Analytics Case Study<br /><strong>Role</strong>: Product Analyst (Simulated)<br /><strong>Tools</strong>: MySQL 8, Microsoft Excel, Power BI<br /><strong>Portfolio page</strong>: <a href="https://laavanyanegi.vercel.app/projects/schnellpe-upi-payment-analysis">Full case study</a></p>
<p><em>DATA DISCLAIMER: All customer, transaction, bank and merchant-level records used in this project are synthetic and fictional. The findings represent patterns within a simulated dataset and do not reflect actual UPI market performance.</em></p>
<h2>1. Business Context</h2>
<p><strong>SchnellPe </strong>is a fictional consumer fintech application seeking to understand payment reliability and identify friction in its UPI payment journey. The product team wants to understand transaction outcomes, payment failures, bank and device-level performance, and retry behaviour to identify areas requiring further investigation.</p>
<p>Business question: Where does payment friction occur, how effectively are unsuccessful transactions recovered, and what product improvement should be prioritised?</p>
<h2>2. Objective</h2>
<p>The objective of the project is to investigate UPI payment behaviour, distinguish logical transaction outcomes from individual payment attempts, identify segments with comparatively weaker performance, and develop an evidence-based product recommendation.</p>
<h2>3. Methodology</h2>
<h3>SQL (Data Exploration and Analysis)</h3>
<ul>
<li>Explored customer, bank, merchant, transaction and payment-attempt datasets.</li>
<li>Used joins, aggregations, CTEs, subqueries and window functions.</li>
<li>Analysed transaction outcomes, bank performance, failure response codes and retry recovery.</li>
<li>Separated transaction-level metrics from attempt-level metrics.</li>
</ul>
<h3>Excel (Validation and Data Reconciliation)</h3>
<ul>
<li>Used Pivot Tables to examine transaction status and monthly trends.</li>
<li>Independently reconciled selected SQL outputs against spreadsheet calculations.</li>
<li>Reviewed transaction counts, values and status distributions.</li>
</ul>
<h3>Power BI (Dashboard and Performance Monitoring)</h3>
<ul>
<li>Developed a two-page dashboard:</li>
<ul>
<li>Executive Overview: transaction volume, transaction value, success share and monthly trends.</li>
<li>Payment Reliability: bank, device and app-version performance, failure response codes and retry recovery.</li>
</ul>
<li>Added date and payment-type slicers for interactive analysis.</li>
<li>Used explicit DAX measures for key metrics.</li>
</ul>
<h2>4. Key Findings</h2>
<ol>
<li><strong> Retry recovery</strong></li>
</ol>
<p>Of 319 eligible transactions whose first attempt was FAILED or PENDING, 94 were subsequently recovered.</p>
<ul>
<li>Overall recovery rate: 29.47%.</li>
<li>First-attempt FAILED recovery: 88 of 272 (32.35%).</li>
<li>First-attempt PENDING recovery: 6 of 47 (12.77%).</li>
</ul>
<p>This indicates that retry outcomes differ by initial transaction status.</p>
<ol start="2">
<li><strong> Device-level performance</strong></li>
</ol>
<ul>
<li>Android: 89.37% success rate.</li>
<li>iOS: 88.90%.</li>
<li>Web: 86.11%.</li>
</ul>
<p>Web recorded the lowest observed success rate, a 3.26 percentage-point difference from Android. This warrants further investigation but does not establish a causal relationship.</p>
<ol start="3">
<li><strong> App-version performance</strong></li>
</ol>
<ul>
<li>Version 5.8.1: 90.50% success rate.</li>
<li>Version 5.8.2: 88.20%.</li>
</ul>
<p>The observed difference of 2.30 percentage points suggests an area for monitoring and further investigation. The dataset does not establish that the app version caused the difference.</p>
<h2>5. Product Recommendation</h2>
<p>To prioritise payment-specific retry eligibility logic, converting the bumps in the experience into clearer communication. Rather than automatically retrying every unsuccessful payment, the product should distinguish between FAILED and PENDING outcomes, verify transaction status before another attempt, and provide appropriate customer guidance.</p>
<p>The objective is to improve successful payment completion while avoiding unnecessary retries and duplicate debits.</p>
<h2>6. Measurement Framework</h2>
<p><strong>Primary metric: Retry Recovery Rate.</strong></p>
<p>Baseline: 29.47% (94 recovered transactions out of 319 eligible transactions).</p>
<p><strong>Guardrail metrics:</strong></p>
<ul>
<li>Duplicate payment/debit rate.</li>
<li>Reversal rate (current: 1.23%).</li>
<li>Time taken to reach a final transaction outcome.</li>
</ul>
<p>Any proposed improvement should be evaluated through a controlled experiment before wider rollout.</p>
<h2>7. Limitations and Next Investigation</h2>
<p>This is a synthetic case study with simplified response-code categories and simulated transaction behaviour.&nbsp;</p>
<p>In a real product environment, I would investigate:</p>
<ul>
<li>Failure patterns by NPCI-approved response code category and payment participant.</li>
<li>Transaction lifecycle events and pending-to-final resolution times.</li>
<li>Analyse device performance using comparable transaction cohorts and bridging the gap between app-versions for smoother conduct.</li>
<li>Duplicate debit and reversal outcomes following retries.</li>
</ul>
<p>I would also validate the proposed retry intervention with engineering and operations teams before defining an experiment and rollout.</p>
<h2>8. Key Learning</h2>
<p>This project strengthened my ability to translate a product problem into analytical questions, work with relational data, define and validate product metrics, identify customer experience opportunities, and translate findings into measurable product recommendations.</p>
<p><strong>Key Takeaway</strong>: An overall success rate can hide different failure patterns. Separating logical transactions from individual payment attempts provides a more useful understanding of payment reliability and retry behaviour.</p>
