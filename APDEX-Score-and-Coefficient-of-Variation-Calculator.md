# Introduction
This JMeter plugin calculates both the Apdex Scores and the Coefficient of Variation of samplers from a JMeter test results file.
It lets you specifiy thresholds that will be used for a pass/fail test.
It presents the results in a table so that this helps you in deciding how close or far your application is from your SLAs.

# Apdex
The Application Performance Index [Apdex](https://www.apdex.org/) defines [ratings](https://www.dynatrace.com/support/help/how-to-use-dynatrace/real-user-monitoring/basic-concepts/ratings/apdex-ratings/) from "Unacceptable" up to "Excellent" given a Tolerated threshold that you specify.

# Usage
## Input

## Results table
When the number of samples is less than 100, the plugin will mark them as "Small Group" as a precaution.
You can export the table in to a file should you wish to add the Apdex and CoV results in your test report.

# See also
* Apdex in [Apache JMeter Dashboard](https://jmeter.apache.org/usermanual/generating-dashboard.html).
