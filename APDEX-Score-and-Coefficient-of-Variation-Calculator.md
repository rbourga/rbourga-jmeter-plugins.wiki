# Introduction
This JMeter plugin calculates both the Apdex Scores and the Coefficient of Variation of samplers from a JMeter test results file.
It lets you specifiy thresholds that will be used for a pass/fail test.
It presents the results in a table so that this helps you in deciding how close or far your application is from your SLAs.

# Apdex
Given a Tolerated threshold that you specify, the Application Performance Index [Apdex](https://www.apdex.org/) returns a score between 0 and 1. It defines ratings from "Unacceptable" up to "Excellent" which will help you find out where your application stands out depending on its score:

![Apdex Rating vs Score](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/apdex_coeffvar_calculator/wiki_images/apdex_ratings.PNG)

# Coefficient of Variation
The [Coeeficient of Variation (CoV)](https://en.wikipedia.org/wiki/Coefficient_of_variation) will give you the variability of your test results. A low CoV inidcates a consistent and predictable application (good). The following table may serve as a guideline in your decision-making process whether the amount of variation is within a reasonable range or if it might be considered excessive:

![CoV Ratings](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/apdex_coeffvar_calculator/wiki_images/cov_ratings.PNG)

# Usage
## 

## Results table
When the number of samples is less than 100, the plugin will mark them as "Small Group" as a precaution.
You can export the table in to a file should you wish to add the Apdex and CoV results in your test report.

# See also
* Apdex in [Apache JMeter Dashboard](https://jmeter.apache.org/usermanual/generating-dashboard.html).
* [Apdex Ratings](https://www.dynatrace.com/support/help/how-to-use-dynatrace/real-user-monitoring/basic-concepts/ratings/apdex-ratings/)
