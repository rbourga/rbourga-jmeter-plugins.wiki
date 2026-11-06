# Introduction
This JMeter plugin calculates the Apdex Scores of samplers from a JMeter test results file.
It lets you specify a default threshold or customised thresholds for each sampler in a test that will be used for a pass/fail test.
It presents the results in a table so that this helps you in deciding how close or far your application is from your SLAs.

## Apdex
Given a Tolerated threshold that you specify, the Application Performance Index [Apdex](https://www.apdex.org/) returns a score between 0 and 1. It defines ratings from "Unacceptable" up to "Excellent" which will help you find out where your application stands out depending on its score:

![Apdex Rating vs Score](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/QualityAnalysis/Apdex/wiki/images/apdex_ratings.png)

## Recommendation
Any outliers in the raw results file can skew the APDEX score, leading to an inaccurate representation of typical user experience. That's why we recommend removing upper outliers using the [Outlier Detector plugin](https://github.com/rbourga/rbourga-jmeter-plugins/wiki/Right-Tail-Outlier-Detection) to improve the relevance of the APDEX metric. By running the APDEX analysis on the "_clean" results file, you focus on the bulk of user experiences, excluding rare, extreme cases.

However, if outliers are suspected to be caused by systemic issues (e.g., server overloads), you can still calculate the APDEX on the original results file to reflect a worst-case scenario.

# Usage
## Via the GUI
### Adding the calculator to a Test Plan
Add the plugin to a Test Plan via the "Add > Non-Test Elements" menu and select then "Apdex Score Calculator".

![Apdex GUI](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/QualityAnalysis/Apdex/wiki/images/Screenshot.png)

### Specify the input fields
* **Apdex Target Threshold T (in seconds)**: default value is 4s.
If your target threshold is in milliseconds, then convert it to seconds before entering T. For instance, if you want to check APIs against a threshold of 500ms, enter T as "0.5".
* **Apdex Per Transaction**: an optional csv file where you can list the Apdex rules for specific transactions.
* **Filename**: JMeter results file you want to analyze.
### Specify your pass/fail criteria
* **Apdex Acceptable Quality Level**: minimum score to pass (default is 0.85).

### Apdex Per Transaction file
The headers of this file must contain:
sample_name_or_regex,apdex_target_threshold_seconds,apdex_minimum_quality_level,comments
* **sample_name_or_regex**: use sample names or regular expression. The first match wins, so if you want an exact match to win over a regex, put the exact match rule earlier in the CSV file.
* **apdex_target_threshold_seconds**: if not specified or invalid, the plugin will fall back to the global default.
* **apdex_minimum_quality_level**: if not specified or invalid, the plugin will fall back to the global default.
* **comments**: not used by the tool, only for your reference

Any samplers where their Apdex or CoV scores do not meet these criteria shall be marked as "failed" in the results table. By changing the default values, you can be more or less forgiving.
### Press the Calculate button
The plugin parses the data and shows the results in a grid with their Apdex ratings.
When the number of samples is less than 100, the plugin will mark them as "Small Group" as a precaution.
### Save the calculation results in a CSV file
By clicking on the "Save" button, the plugin will copy the results into a csv file with a suffix of "_ApdexScores.csv" to the input filename which you can then import into your final test report.

## Via Command line
In a script or in a Windows Powershell window, you can call the tool with the following command:

**java -jar $env:JMETER_HOME\lib\cmdrunner-x.y.jar --tool Apdex --input-file {filenameIn} [--apdex-tgt-thold-secs {T} --apdex-aql {ApdexMin} --apdex-per-trxn {apdexRuleFilename}]**

where:
* cmdrunner-x.y.jar: version of the cmdrunner you have in your jmeter/lib directory;
* --input-file: full path to your JMeter results file;
* --apdex-tgt-thold-secs: your Apdex Satisfied Threshold T in seconds;
* --apdex-aql: your minimum Apdex score to pass (any number between 0 and 1);
* --apdex-per-trxn: full path to your Apdex Per Transaction rules file;

The tool will save the results of the computation in an HTML file with a suffix of "_ApdexScores.html" to the input filename which can be imported into CI/CD tools as well as to a csv file for import into Power Bi. It will return the number of failed samplers in the exit code, allowing to fail the build step in the CI/CD tool if the build process of the tool uses a non-zero exit code as a failed indicator.
In the HTML file, the tool will highlight the "Small Group" rows in:
* if failed -> red
* if pass:
  * if < 30 rows -> orange
  * if > 30 rows -> yellow

Example:
![APDEX HTML Report](https://github.com/rbourga/rbourga-jmeter-plugins/blob/main/QualityAnalysis/Apdex/wiki/images/ApdexResults_ApdexScores.html)

# See also
* Apdex in [Apache JMeter Dashboard](https://jmeter.apache.org/usermanual/generating-dashboard.html).
* [Apdex Ratings](https://www.dynatrace.com/support/help/how-to-use-dynatrace/real-user-monitoring/basic-concepts/ratings/apdex-ratings/)
